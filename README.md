# LoRa Pump Controller — interactive demo

Animated explanation of an E22-900T22D LoRa link (India band, CH 16 · 866.125 MHz):
STM32 tank sensor nodes transmit water level, and an ESP32-C3 smart plug switches the pump.

- Turn sensor nodes ON/OFF and change channels to see what the plug receives
- First power-on / connection sequence of the smart plug
- 12-byte `LoraMessage` packet format, pump logic, and fail-safe timeout

**Live page:** https://mhmdrameez.github.io/lora-pump-controller-demo/
