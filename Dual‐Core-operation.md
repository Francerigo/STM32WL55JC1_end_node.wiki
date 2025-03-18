The dual core implementation relies on the utilization of MbMUX

Basically the CM4 core operates only on the application level, where the intervention for the user is easily done. Whenever it wants to transmit something, it sends a notification to CM0+, which takes the data to transmit from the shared buffer (built in the MBMUX initialization) and completes the transmission.

The most important parts are:

- the files mbmuxif_lora.c in both cores. In the MBMUXIF_LoRaInit function they both initialize some features through RegisterFeature. In particular CM4 registers features for the functions MBMUXIF_IsrLoraRespRcvCb and MBMUXIF_IsrLoraNotifRcvCb while CM0+ for MBMUXIF_IsrLoraAckRcvCb and MBMUXIF_IsrLoraCmdRcvCb. Refer to the attached pdf file to better understand what cmd, resp, notif, ack are.
[en.STM32WL-System-Mailbox_Multiplexer_MBXMUX.pdf](https://github.com/user-attachments/files/19318599/en.STM32WL-System-Mailbox_Multiplexer_MBXMUX.pdf)
