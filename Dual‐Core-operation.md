# Dual Core Communication and LoRa Transmission Flow in STM32WL55JC1

This document explains the dual core implementation that relies on MBMUX for LoRa transmissions in the STM32WL55JC1. In this architecture, the CM4 core handles the application level—making it easy for user intervention—while the CM0+ core manages the LoRa stacks and radio drivers.

## Core Roles and Communication

- **CM4 Core (Application Level):**
  - Runs user interface and high-level processing.
  - When a transmission is needed, CM4 sends a command (Cmd) to CM0+.
  - CM4 registers features for:
    - `MBMUXIF_IsrLoraRespRcvCb` (LoRa Response Callback)
    - `MBMUXIF_IsrLoraNotifRcvCb` (LoRa Notification Callback)

- **CM0+ Core (LoRa/Radio Management):**
  - Runs the LoRa stack and radio drivers.
  - When CM0+ receives a command from CM4, it triggers the callback `MBMUXIF_IsrLoraCmdRcvCb`.
  - CM0+ registers features for:
    - `MBMUXIF_IsrLoraAckRcvCb` (LoRa Acknowledgement Callback)
    - `MBMUXIF_IsrLoraCmdRcvCb` (LoRa Command Callback)

Refer to the [en.STM32WL-System-Mailbox_Multiplexer_MBXMUX.pdf](https://github.com/user-attachments/files/19318599/en.STM32WL-System-Mailbox_Multiplexer_MBXMUX.pdf) for further details on the command, response, notification, and acknowledgement processes.

## Communication Flow Details

### 1. CM4 to CM0+ (Command and Acknowledgement)
- **Command (Cmd):**
  - CM4 calls a function (e.g., `LmHandlerSend` in `lora_app.c`).
  - It sets the values to be sent in the shared buffer (initialized during MBMUX initialization).
  - CM4 then calls `LmHandlerSend`, which internally calls `MBMUXIF_LoRaSendCmd` to send a command to CM0+.
- **On the CM0+ Side:**
  - The reception of a command triggers the callback `MBMUXIF_IsrLoraCmdRcvCb`.
  - This callback:
    - Assigns a pointer to an `MBMUX_ComParam_t` object (passed as a parameter) to a global variable (e.g., `LoraComObj`).
    - Sets the execution of the task associated with the bitmask `CFG_SEQ_Task_MbLoRaCmdRcv`.
  - The task `MBMUXIF_TaskLoraCmdRcv` is registered with the sequencer and, when executed, calls `Process_Lora_Cmd(LoraComObj)`.

### 2. Processing the Command (`Process_Lora_Cmd`)
- The function `Process_Lora_Cmd(LoraComObj)` examines the `MsgId` field within the `MBMUX_ComParam_t` structure (with various types defined in `msg_id.h`).
- A switch statement determines the operation to perform based on the command.
- For example, if `MsgId` equals `LMHANDLER_SEND_ID`, this indicates that CM4 is requesting a LoRa transmission.

### 3. Transmission Request on CM0+
When `LmHandlerSend` is called (with `LMHANDLER_SEND_ID`):
- **MAC Checks:**
  - The function calls `LoRaMacIsBusy()`. If busy, it returns `LORAMAC_HANDLER_BUSY_ERROR`.
  - It checks if the MAC is stopped via `LoRaMacIsStopped()`. If true, it returns `LORAMAC_HANDLER_NO_NETWORK_JOINED`.
  - It verifies join status using `LmHandlerJoinStatus()`. If not joined, it calls `LmHandlerJoin()` and returns `LORAMAC_HANDLER_NO_NETWORK_JOINED`.
- **Transmission Setup:**
  - The transmission type is set (confirmed or unconfirmed) based on the input.
  - Global parameters, such as data rate (`LmHandlerParams.TxDatarate`), are updated.
- **Payload Size Validation:**
  - The function calls `LoRaMacQueryTxPossible()` with the payload size.
  - If the payload is too long, an empty frame is prepared to flush pending MAC commands, and the status is set to `LORAMAC_HANDLER_PAYLOAD_LENGTH_RESTRICTED`.
- **Requesting Transmission:**
  - Global transmission parameters (TxParams) are updated.
  - The function calls `LoRaMacMcpsRequest()`, passing the request structure and an `allowDelayedTx` flag.
  - A global variable (`DutyCycleWaitTime`) is updated to enforce duty cycle restrictions.
- **Mapping and Returning Status:**
  - The returned MAC status is mapped to a handler status (e.g., `LORAMAC_HANDLER_SUCCESS`, `LORAMAC_HANDLER_BUSY_ERROR`, etc.) and returned to CM4.

### 4. Radio Transmission Sequence on CM0+
- After the MCPS request is configured, the CM0+ core starts the hardware transmission.
- While transmitting, CM0+ is in an idle state.
- When the transmission completes, an interrupt is fired:
  - `SUBGHZ_Radio_IRQHandler` is invoked (in `stm32wlxx_it.c`).
  - This calls `HAL_SUBGHZ_IRQHandler` (in `stm32wlxx_hal_subghz.c`), which in turn calls `HAL_SUBGHZ_TxCpltCallback` (in `radio_driver.c`).
  - The chain continues with `RadioOnDioIrq` and `RadioIrqProcess` (in `radio.c`), eventually triggering `OnRadioTxDone`.
- Following transmission, CM0+ may also enter an idle state or process reception in one or two Rx windows, triggering Rx callbacks if necessary.

### 5. CM4 Post-Transmission
- **Waiting:**
  - While waiting for a response, CM4 calls `UTIL_SEQ_WaitEvt`, entering an idle state while executing queued tasks.
- **Response Handling:**
  - When CM0+ sends back a response, CM4’s interrupt fires, and it resumes from the waiting state.
  - The event flags used by `UTIL_SEQ_WaitEvt` are cleared, and CM4 continues processing.
- **Additional Notifications:**
  - After sending the response, CM0+ might also send notifications for other events, which CM4 handles via the registered callback `MBMUXIF_IsrLoraNotifRcvCb`.

## Efficiency Considerations
- **CM4 Core:**  
  Continues with ADC acquisition and peak processing, running the application tasks.
- **CM0+ Core:**  
  Manages the LoRa transmission independently. This separation allows the CM4 to perform measurement-related tasks without waiting for the radio transmission to complete.

# Conclusion

This dual core architecture leverages MBMUX to facilitate efficient communication between the CM4 and CM0+ cores. CM4 handles high-level application functions and data processing while CM0+ manages the time-critical LoRa transmission. This division of tasks improves system responsiveness and ensures that radio operations do not interrupt or delay application-level processing.
