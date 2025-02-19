# Welcome to the STM32WL55JC1_end_node wiki!

## Sequencer operation:

The sequencer provides a robust and easy framework to execute tasks in the background and enters low-power
mode when there is no more activity. The sequencer implements a mechanism to prevent race conditions.
In addition, the sequencer provides an event feature allowing any function to wait for an event (where particular
event is set by interrupt) and MIPS and power to be easily saved in any application that implements “run to
completion” command.

The 'utilities_def.h' file located in Core > Inc > utilities_def.h is used to configure the task and event IDs. The
ones already listed must not be removed.

The code section given below includes the structure having the tasks. To each task a number between 0 and 31 needs to be associated.

```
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



The sequencer provides the following features:

1. Support up to 32 tasks and 32 events
2. Task registration and execution
3. Wait for an event and set event
4. Task priority setting
5. Race condition safe low-power entry

To use the sequencer, the application must perform the following:

1. Set the maximum number of supported functions, by defining a value for 'UTIL_SEQ_CONF_TASK_NBR' .
2. Register a function to be supported by the sequencer with 'UTIL_SEQ_RegTask()' .
3. Start the sequencer by calling 'UTIL_SEQ_Run()' to run a background while loop.
4. Call 'UTIL_SEQ_SetTask()' when a function needs to be executed.

The sequencer utility is located in Utilities > sequencer > stm32_seq.c


