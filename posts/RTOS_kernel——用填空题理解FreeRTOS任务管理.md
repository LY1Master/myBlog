## RTOS_kernel——用填空题理解FreeRTOS任务管理

### 范围

这篇聚焦 FreeRTOS 的任务创建、首次就绪和第一个任务的启动，后面再讲调度与 tickless。本文以 FreeRTOS-Kernel V11.3.3、单核 STM32F103（Cortex-M3）和 GCC 移植层为例，任务创建走动态分配的 `xTaskCreate()` 路径。文中的代码片段做了节选。[FreeRTOS-Kernel V11.3.3](https://github.com/FreeRTOS/FreeRTOS-Kernel/tree/V11.3.3)

### 第一道填空题

第一道填空题从任务控制块（TCB）开始。我们顺着创建路径，看看下面这些字段分别由谁填上。这里省略了与主线无关的条件编译字段，接下来就是做题时间了。

```c
/*
 * Task control block.  A task control block (TCB) is allocated for each task,
 * and stores task state information, including a pointer to the task's context
 * (the task's run time environment, including register values)
 */
typedef struct tskTaskControlBlock       /* The old naming convention is used to prevent breaking kernel aware debuggers. */
{
    volatile StackType_t * pxTopOfStack; /**< Points to the location of the last item placed on the tasks stack.  THIS MUST BE THE FIRST MEMBER OF THE TCB STRUCT. */
    ListItem_t xStateListItem;                  /**< The list that the state list item of a task is reference from denotes the state of that task (Ready, Blocked, Suspended ). */
    ListItem_t xEventListItem;                  /**< Used to reference a task from an event list. */
    UBaseType_t uxPriority;                     /**< The priority of the task.  0 is the lowest priority. */
    StackType_t * pxStack;                      /**< Points to the start of the stack. */
    char pcTaskName[ configMAX_TASK_NAME_LEN ]; /**< Descriptive name given to the task when created.  Facilitates debugging only. */
} tskTCB;

```
#### 任务创建

FreeRTOS 会在第一个任务加入就绪链表前初始化全局任务链表。本例中，这一步由 `main()` 里的第一次成功创建触发。如果应用直接启动调度器，Idle 任务的创建会触发这一步。我们先从 `xTaskCreate()` 开始。
```c
    BaseType_t xTaskCreate( TaskFunction_t pxTaskCode,
                            const char * const pcName,
                            const configSTACK_DEPTH_TYPE uxStackDepth,
                            void * const pvParameters,
                            UBaseType_t uxPriority,
                            TaskHandle_t * const pxCreatedTask )
```
参数依次是任务入口函数、任务名称、栈深度、任务入口参数、优先级，以及可选的任务句柄输出地址。栈深度按 `StackType_t` 元素计数，每个元素在这个移植层占 4 字节。调用者可以传入 `&xHandle` 接收句柄，也可以传入 `NULL`。接下来，`xTaskCreate()` 调用内部函数 `prvCreateTask()`。

在这个向低地址增长的栈上，内核先分配任务栈，再分配 TCB，并把栈缓冲区的低地址基址存入 `pxStack`。
```c
pxStack = ( StackType_t * ) pvPortMallocStack( ( ( ( size_t ) uxStackDepth ) * sizeof( StackType_t ) ) );

pxNewTCB = ( TCB_t * ) pvPortMalloc( sizeof( TCB_t ) );

pxNewTCB->pxStack = pxStack;
```
随后进入 `prvInitialiseNewTask()`，计算建栈起点，复制任务名，并设置优先级。建栈起点取栈缓冲区高地址一端，并按 Cortex-M3 移植层的要求向下做 8 字节对齐。
```c
pxTopOfStack = &( pxNewTCB->pxStack[ uxStackDepth - ( configSTACK_DEPTH_TYPE ) 1 ] );
pxTopOfStack = ( StackType_t * ) ( ( ( portPOINTER_SIZE_TYPE ) pxTopOfStack ) & ( ~( ( portPOINTER_SIZE_TYPE ) portBYTE_ALIGNMENT_MASK ) ) );

pxNewTCB->pcTaskName[ x ] = pcName[ x ];

pxNewTCB->uxPriority = uxPriority;
```
> 这里有三个容易混淆的值。`pxStack` 是栈缓冲区的固定低地址基址。局部变量 `pxTopOfStack` 此时是计算出来的建栈起点。TCB 成员 `pxNewTCB->pxTopOfStack` 保存的是构造或保存上下文后留下的栈指针。任务运行时，随压栈、出栈变化的是 CPU 的 `PSP`，PendSV 切出该任务时才把保存上下文后的栈指针写回 TCB。

此时，我们已经填好了 `pxStack`、`pcTaskName` 和 `uxPriority`。TCB 里的 `pxTopOfStack` 要等初始上下文构造完成后再填。

> 额外插一句，源码在这里还有与栈检查有关的条件编译。任务栈溢出在嵌入式系统中常见又棘手，FreeRTOS 的检查可以帮助发现部分溢出。栈大小怎么选、溢出怎么查，留到后面单独讲。

接下来会初始化任务控制块中两个重要的链表节点：`xStateListItem`与`xEventListItem`。
> `xStateListItem` 挂到内核的就绪、延时、挂起或待清理等链表，同一时刻最多属于一条链表。比如挂起一个就绪任务时，内核会把它的这个节点从就绪链表移到挂起链表。单核下，正在运行的任务也保留在对应优先级的就绪链表里，`pxCurrentTCB` 指向它。
>
> `xEventListItem` 可挂到内核对象的事件链表。比如带超时等待队列消息时，同一个 TCB 的状态节点挂在延时链表上，事件节点则挂在队列的接收等待链表上。对这种按优先级排序的事件链表，节点的排序值初始为 `configMAX_PRIORITIES - uxPriority`，优先级高的任务排在前面，事件到来时优先解除阻塞。它何时运行还由调度器决定。两个节点的 owner 都指回所属的 TCB。

然后我们补上栈中内容初始化剩下的一点：
```c
StackType_t * pxPortInitialiseStack( StackType_t * pxTopOfStack,
                                     TaskFunction_t pxCode,
                                     void * pvParameters )
{
    /* Simulate the stack frame as it would be created by a context switch
     * interrupt. */
    pxTopOfStack--;                                                      /* Offset added to account for the way the MCU uses the stack on entry/exit of interrupts. */
    *pxTopOfStack = portINITIAL_XPSR;                                    /* xPSR */
    pxTopOfStack--;
    *pxTopOfStack = ( ( StackType_t ) pxCode ) & portSTART_ADDRESS_MASK; /* PC */
    pxTopOfStack--;
    *pxTopOfStack = ( StackType_t ) portTASK_RETURN_ADDRESS;             /* LR */
    pxTopOfStack -= 5;                                                   /* R12, R3, R2 and R1. */
    *pxTopOfStack = ( StackType_t ) pvParameters;                        /* R0 */
    pxTopOfStack -= 8;                                                   /* R11, R10, R9, R8, R7, R6, R5 and R4. */
    return pxTopOfStack;
}
```
`pxPortInitialiseStack()` 从前面计算好的建栈起点往低地址构造初始上下文，把任务入口填进 `PC` 槽，把任务参数填进 `R0` 槽，并为 `R4–R11` 留出空间。函数返回的地址才写入 `pxNewTCB->pxTopOfStack`。这个栈帧会在启动任务时用到。

如果调用者提供了 `pxCreatedTask`，`prvInitialiseNewTask()` 会写回任务句柄。接着 `prvCreateTask()` 返回新 TCB，由外层 `xTaskCreate()` 把任务加入就绪链表。第一道填空题填完的是单个任务的 TCB，第二道题接着看内核如何把任务组织起来。

### 第二道填空题

成功创建任务时，内核会自动把它加入对应优先级的就绪链表。从启动代码一路看到 `main()`，专门的初始化入口藏在第一次添加就绪任务的路径里。全局任务链表有静态存储空间，首次使用前才由内核建立空链表结构。

第二道填空题看看 FreeRTOS 中这五类全局任务链表各有什么用。延时链表一类有两条，另有两个指针用来区分它们的当前角色。
```c
pxReadyTasksLists[ uxPriority ]
xDelayedTaskList1
xDelayedTaskList2
xPendingReadyList
xTasksWaitingTermination
xSuspendedTaskList
```
#### 链表初始化与任务就绪

`xTaskCreate()` 取得新任务的 TCB 后，调用 `prvAddNewTaskToReadyList()`。在本例走的单核分支里，第一次成功创建任务时，`pxCurrentTCB` 原本为空，任务计数刚好增到 1，于是先调用 `prvInitialiseTaskLists()`。
```c
STATIC void prvInitialiseTaskLists( void )
{
    UBaseType_t uxPriority;
    for( uxPriority = ( UBaseType_t ) 0U; uxPriority < ( UBaseType_t ) configMAX_PRIORITIES; uxPriority++ )
    {
        vListInitialise( &( pxReadyTasksLists[ uxPriority ] ) );
    }
    vListInitialise( &xDelayedTaskList1 );
    vListInitialise( &xDelayedTaskList2 );
    vListInitialise( &xPendingReadyList );
    #if ( INCLUDE_vTaskDelete == 1 )
        vListInitialise( &xTasksWaitingTermination );
    #endif /* INCLUDE_vTaskDelete */
    #if ( INCLUDE_vTaskSuspend == 1 )
        vListInitialise( &xSuspendedTaskList );
    #endif /* INCLUDE_vTaskSuspend */
    /* Start with pxDelayedTaskList using list1 and the pxOverflowDelayedTaskList
     * using list2. */
    pxDelayedTaskList = &xDelayedTaskList1;
    pxOverflowDelayedTaskList = &xDelayedTaskList2;
}
```
内核按 `configMAX_PRIORITIES` 初始化数组 `pxReadyTasksLists`，每个元素是一条对应优先级的 `List_t`。随后根据任务的优先级，将 TCB 的 `xStateListItem` 插入到对应的就绪链表。

入链前，单核分支还会更新首次启动的候选任务。当调度器尚未运行时，如果新任务的优先级大于或等于当前候选任务，`pxCurrentTCB` 就改为指向新任务。

剩下几类链表各有用途。

- `xPendingReadyList` 暂存调度器挂起期间已经满足唤醒条件、等待转为就绪的任务。以队列事件为例，`xTaskRemoveFromEventList()` 把 `xEventListItem` 从队列的事件链表移到 `xPendingReadyList`，此时 `xStateListItem` 还留在原来的状态链表中。等到调度器恢复，`xTaskResumeAll()` 移除暂存的事件节点，再把状态节点移到对应优先级的就绪链表。
- `xSuspendedTaskList` 挂的是 `xStateListItem`。显式挂起的任务和无限期等待的任务都可能在这条链表上。比如启用了 `INCLUDE_vTaskSuspend` 的工程中，任务用 `portMAX_DELAY` 等待队列消息时仍处于阻塞状态，消息到达就可以唤醒它。
- `xTasksWaitingTermination` 挂的是等待 Idle 任务回收资源的任务的 `xStateListItem`，例如单核下任务删除自身的情况。
- `xDelayedTaskList1` 和 `xDelayedTaskList2` 是两条延时链表，`pxDelayedTaskList` 和 `pxOverflowDelayedTaskList` 分别指出当前链表和溢出链表。跨过 tick 回绕点才到期的任务先挂到溢出链表。tick 回绕时，内核交换两个指针，原来的溢出链表就成了当前链表。

#### 启动调度器

应用调用 `vTaskStartScheduler()` 后，内核先创建 Idle 任务。开启 `configUSE_TIMERS` 时，还会创建软件定时器服务任务。两步成功后，内核设置 `xSchedulerRunning` 和初始的 `xTickCount`，再调用 `xPortStartScheduler()`。

GCC Cortex-M3 移植层把 PendSV 和 SysTick 设为最低异常优先级，把 SVCall 设为最高可配置优先级，再配置产生系统节拍的 SysTick 定时器。较高优先级的中断可以先得到处理，PendSV 请求可以保持挂起，等中断处理完成后再执行任务切换。最后，移植层通过 `prvPortStartFirstTask()` 启动第一个任务。

#### 启动第一个任务

从 `prvPortStartFirstTask()` 开始，启动流程就和 Cortex-M3 的异常机制直接相关了。
```c
static void prvPortStartFirstTask( void )
{
    __asm volatile (
        " ldr r0, =0xE000ED08   \n" /* Use the NVIC offset register to locate the stack. */
        " ldr r0, [r0]          \n"
        " ldr r0, [r0]          \n"
        " msr msp, r0           \n" /* Set the msp back to the start of the stack. */
        " cpsie i               \n" /* Globally enable interrupts. */
        " cpsie f               \n"
        " dsb                   \n"
        " isb                   \n"
        " svc 0                 \n" /* System call to start first task. */
        " nop                   \n"
        " .ltorg                \n"
        );
}
```
`0xE000ED08` 是 Cortex-M3 的 VTOR 寄存器地址，寄存器中存放向量表基址。前四条指令读取向量表第 0 项，把 MSP 重置为启动时的栈顶。接下来执行 `cpsie i` 和 `cpsie f`，再用 `svc 0` 触发同步的 SVCall 异常。在本工程里，`FreeRTOSConfig.h` 把 `vPortSVCHandler` 映射为启动向量表里的 `SVC_Handler`。
```c
void vPortSVCHandler( void )
{
    __asm volatile (
        "   ldr r3, =pxCurrentTCB           \n" /* Restore the context. */
        "   ldr r1, [r3]                    \n" /* Load the current task's TCB pointer. */
        "   ldr r0, [r1]                    \n" /* The first item in pxCurrentTCB is the task top of stack. */
        "   ldmia r0!, {r4-r11}             \n" /* Restore the software-saved registers. */
        "   msr psp, r0                     \n" /* Restore the task stack pointer. */
        "   isb                             \n"
        "   mov r0, #0                      \n"
        "   msr basepri, r0                 \n"
        "   orr r14, #0xd                   \n"
        "   bx r14                          \n"
        "                                   \n"
        "   .ltorg                          \n"
        );
}
```
回忆一下任务控制块的第一个字段。前三条汇编通过 `pxCurrentTCB` 找到第一个任务的 TCB，再把其中保存的栈指针读到 `r0`。`ldmia r0!, {r4-r11}` 恢复这组寄存器，并把 `r0` 推进到异常帧的 `R0` 槽。`msr psp, r0` 把该地址写入 PSP，随后将 `BASEPRI` 清零，解除这一级优先级屏蔽。

执行 `svc 0` 前，CPU 在使用 MSP 的线程模式下运行。进入 SVC 时，硬件把原来的基本异常栈帧压到 MSP 所指的栈上，并把 `EXC_RETURN = 0xFFFFFFF9` 写入 SVC 处理程序的 LR。这个值对应返回线程模式并使用 MSP。[Arm Cortex-M3 Devices Generic User Guide（DUI 0552A），§2.3.7「Exception entry」，第 2-26 页](https://www.keil.com/dd/docs/datashts/arm/cortex_m3/r2p1/dui0552a_cortex_m3_dgug.pdf#page=39) · [「Exception return」，表 2-17，第 2-27 页](https://www.keil.com/dd/docs/datashts/arm/cortex_m3/r2p1/dui0552a_cortex_m3_dgug.pdf#page=40)

`orr r14, #0xd` 将处理程序 LR 中的值改为 `0xFFFFFFFD`。执行 `bx r14` 时，硬件根据这个值启动异常返回，从 PSP 指向的任务栈帧弹出 `R0–R3`、`R12`、任务的 `LR`、`PC` 和 `xPSR`，并推进 PSP。这里弹出的任务 LR 来自预先构造的栈帧，处理程序 LR 中的 `EXC_RETURN` 用来选择返回模式和栈。[Arm Cortex-M3 Technical Reference Manual（DDI 0337E），第 5 章「Exceptions」，「Exception exit」](https://support.arm.com/documentation/ddi0337/e/Exceptions/Exit/Exception-exit)

栈帧里的 `PC` 和 `R0` 正是 `pxPortInitialiseStack()` 预先填好的任务入口和任务参数。异常返回一完成，CPU 就在使用 PSP 的线程模式下执行第一个任务。
