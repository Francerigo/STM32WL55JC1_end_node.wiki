# Welcome to the STM32WL55JC1 End Node Wiki!

## Sequencer Overview

The sequencer provides a **robust and efficient framework** for executing tasks in the background while ensuring low-power operation when the system is idle. It also implements a mechanism to **prevent race conditions** and includes an event-handling feature, allowing functions to wait for specific events triggered by interrupts.

This approach optimizes both **CPU usage and power consumption**, making it ideal for applications that follow a **"run to completion"** execution model.

The sequencer provides the following features:

1. Support up to 32 tasks and 32 events
2. Task registration and execution
3. Wait for an event and set event
4. Task priority setting
5. Race condition safe low-power entry

To use the sequencer, the application must perform the following:

1. Set the maximum number of supported functions, by defining a value for `UTIL_SEQ_CONF_TASK_NBR` .
2. Register a function to be supported by the sequencer with `UTIL_SEQ_RegTask()` .
3. Start the sequencer by calling `UTIL_SEQ_Run()` to run a background while loop.
4. Call `UTIL_SEQ_SetTask()` when a function needs to be executed.

The sequencer utility is located in `Utilities > sequencer > stm32_seq.c`

## Configuration

The sequencer tasks and event IDs are configured in the `utilities_def.h` file, located at:

**Path:** `Core > Inc > utilities_def.h`

**Note:** Do **not** remove any existing task or event IDs.

Each task must be assigned a unique **Task ID** (a number between `0` and `31`). The following code snippet defines the structure for task registration:

```c
typedef enum
{
  CFG_SEQ_Task_LmHandlerProcess,
  CFG_SEQ_Task_LoRaSendOnTxTimerOrButtonEvent,
  CFG_SEQ_Task_LoRaStoreContextEvent,
  CFG_SEQ_Task_LoRaStopJoinEvent,
  /* USER CODE BEGIN CFG_SEQ_Task_Id_t */

  /* USER CODE END CFG_SEQ_Task_Id_t */
  CFG_SEQ_Task_NBR
} CFG_SEQ_Task_Id_t;

```

## Tasks insertion

In `LoRaWAN > App > lora_app.c` different functions interface with the sequencer operation. `LoRaWAN_Init(void)` registers the tasks, as follows:

```c
void LoRaWAN_Init(void)
{
  ...

  UTIL_SEQ_RegTask((1 << CFG_SEQ_Task_LmHandlerProcess), UTIL_SEQ_RFU, LmHandlerProcess);
  UTIL_SEQ_RegTask((1 << CFG_SEQ_Task_LoRaSendOnTxTimerOrButtonEvent), UTIL_SEQ_RFU, SendTxData);
  UTIL_SEQ_RegTask((1 << CFG_SEQ_Task_LoRaStoreContextEvent), UTIL_SEQ_RFU, StoreContext);
  UTIL_SEQ_RegTask((1 << CFG_SEQ_Task_LoRaStopJoinEvent), UTIL_SEQ_RFU, StopJoin);

  ...
}
```

The function which is called is:

```c
void UTIL_SEQ_RegTask(UTIL_SEQ_bm_t TaskId_bm, uint32_t Flags, void (*Task)( void ))
{
  (void)Flags;
  UTIL_SEQ_ENTER_CRITICAL_SECTION();

  TaskCb[SEQ_BitPosition(TaskId_bm)] = Task;

  UTIL_SEQ_EXIT_CRITICAL_SECTION();

  return;
}

```

Note that `CFG_SEQ_Task_LmHandlerProcess = 0`, `CFG_SEQ_Task_LoRaSendOnTxTimerOrButtonEvent = 1`, `CFG_SEQ_Task_LoRaStoreContextEvent = 2`, `CFG_SEQ_Task_LoRaStopJoinEvent = 3` are the ones we defined before in `utilities_def.h`.
They are passed to the function `void UTIL_SEQ_RegTask(UTIL_SEQ_bm_t TaskId_bm, uint32_t Flags, void (*Task)( void ))` as task ID bitmasks.
By doing `1 << your_task_ID` you give as input to the function a `uint32_t` value which is a bit mask created by shifting the binary value 1 to the left by the task ID. So if:

* CFG_SEQ_Task_LmHandlerProcess = 0:
(1 << 0) equals 1 (0x0001 in hexadecimal, 00000000000000000000000000000001 in binary).

* CFG_SEQ_Task_LoRaSendOnTxTimerOrButtonEvent = 1:
(1 << 1) equals 2 (0x0002, 0000000000000000000000000000010).

* CFG_SEQ_Task_LoRaStoreContextEvent = 2:
(1 << 2) equals 4 (0x0004, 0000000000000000000000000000100).

* CFG_SEQ_Task_LoRaStopJoinEvent = 3:
(1 << 3) equals 8 (0x0008, 0000000000000000000000000001000).

This bit mask indicates which task is being registered, with each bit corresponding to a specific task.

`UTIL_SEQ_RFU` is defined as 0 and serves as flag. The Flags parameter is present to allow for future expansion or configuration options. In the current implementation, it's deliberately not used as indicated by the line `(void)Flags;` but it exists so that if later versions of the sequencer require additional flags to modify task behavior.

Finally, the third parameter is a pointer to the Task function, which feeds `TaskCb[SEQ_BitPosition(TaskId_bm)] = Task;`.

`SEQ_BitPosition(TaskId_bm)` is implemented as:

```c
/**
 * @brief return the position of the first bit set to 1
 * @param Value 32 bit value
 * @retval bit position
 */
uint8_t SEQ_BitPosition(uint32_t Value)
{
uint8_t n = 0U;
uint32_t lvalue = Value;

  if ((lvalue & 0xFFFF0000U) == 0U)  { n  = 16U; lvalue <<= 16U;  }
  if ((lvalue & 0xFF000000U) == 0U)  { n +=  8U; lvalue <<=  8U;  }
  if ((lvalue & 0xF0000000U) == 0U)  { n +=  4U; lvalue <<=  4U;  }

  n += SEQ_clz_table_4bit[lvalue >> (32-4)];

  return (uint8_t)(31U-n);
}
```

Therefore, the number of the first bit different from 0, which was set by the bitmask we calculated, is used as index for the buffer TaskCb, defined as `static void (*TaskCb[UTIL_SEQ_CONF_TASK_NBR])( void );`. This declaration creates a static array of function pointers named TaskCb. As it's static, the array has internal linkage, so it is only visible within the file where it's declared. It is an array with `UTIL_SEQ_CONF_TASK_NBR` elements. Each element is a pointer to a function that takes no arguments (void) and returns void.


