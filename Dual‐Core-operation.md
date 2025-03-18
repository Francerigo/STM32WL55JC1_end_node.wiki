The dual core implementation relies on the utilization of MbMUX

Basically the CM4 core operates only on the application level, where the intervention for the user is easily done. Whenever it wants to transmit something, it sends a notification to CM0+, which takes the data to transmit from the shared buffer (built in the MBMUX initialization) and completes the transmission.

The most important parts are:

- the files mbmuxif_lora.c in both cores. In the MBMUXIF_LoRaInit function they both initialize some features through RegisterFeature. In particular CM4 registers features for the functions MBMUXIF_IsrLoraRespRcvCb and MBMUXIF_IsrLoraNotifRcvCb while CM0+ for MBMUXIF_IsrLoraAckRcvCb and MBMUXIF_IsrLoraCmdRcvCb. Refer to the attached pdf file to better understand what cmd, resp, notif, ack are. [en.STM32WL-System-Mailbox_Multiplexer_MBXMUX.pdf](https://github.com/user-attachments/files/19318599/en.STM32WL-System-Mailbox_Multiplexer_MBXMUX.pdf)

- whenever CM4 calls CM0+, it sends a command (cmd) -> CM0+ triggers the callback function MBMUXIF_IsrLoraCmdRcvCb
- whenever CM4 answers CM0+, it sends an acknowledgement (ack) -> CM0+ triggers the callback function MBMUXIF_IsrLoraAckRcvCb

- whenever CM0+ calls CM4, it sends a notification (Notif) -> CM4 triggers the callback function MBMUXIF_IsrLoraNotifRcvCb
- whenever CM0+ answers CM4, it sends a response (Resp) -> CM4 triggers the callback function MBMUXIF_IsrLoraRespRcvCb

- Whenever CM4 wants to transmit something, it calls SendTxData in lora_app.c. It sets the values to be sent in the shared memory and then it calls the LmHandlerSend function, which calls MBMUXIF_LoRaSendCmd. It basically sends a command to the CM0+ core, which then starts executing the LoRa transmission routine. While CM0+ transmits, the CM4 core calls UTIL_SEQ_WaitEvt and keeps executing the queued tasks in the sequencer. 

- Whenever CM0+ has finished the transmission, it sends back a response to CM4, which fires and interrupt and understands the transmission has been completed. 

- To operate more efficiently, not losing time while the transmission is being carried out, we want to set the ADC acquisition and peak processing in CM4 while the control of LoRa is in the hands of CM0+