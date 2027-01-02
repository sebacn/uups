# Test plan

> Read the [disclaimer](../DISCLAIMER.md) first. Do not leave any of these tests unattended, and do not connect a NAS until every step passes.

Record the results in this file as tests are done.

## 1. TPS55289 converter

Test it alone, before the other parts are fitted. Use a laboratory supply set to 12.8 V and limited to 0.5 A instead of the battery, and any 3.3 V I2C controller.

- [ ] No short from VBAT, `TPS_VOUT` or SW1/SW2 to ground before the first power-up.
- [ ] It draws under 5 mA with the output off, and VCC (at C19) is about 5.2 V.
- [ ] It answers at address 0x75, and the output stays near 0 V until enabled.
- [ ] Set to 5 V first, then 14.8 V, the output follows within 2 %.
- [ ] Raise the supply limit. Output stays between 14.5 V and 15.2 V at 0.1 A, 1 A, 2 A and 3 A, from 10.5 V and from 14.4 V input.
- [ ] It supplies 3 A for 30 minutes. No part goes above 90 °C.
- [ ] A load step from 0.5 A to 2.5 A does not pull the output below 14.3 V, and it settles without ringing. Check with an oscilloscope.
- [ ] The current limit works at 3.5 A, and it recovers from a short circuit.
- [ ] It switches off at about 9.9 V input, and its output stays off when the voltage returns.
- [ ] It holds 14.8 V for 12 hours with **no load**.
- [ ] `TPS_INT` goes low during a fault.

## 2. Charger

- [ ] All checks in [charger-modification.md](charger-modification.md#4-checks) pass.
- [ ] Battery drain with the adapter unplugged is known.

## 3. Switchover, with a dummy load

- [ ] On mains, the battery supplies no current to the load at 0.4 A, 1 A and 3 A.
- [ ] Unplugging the adapter does not drop the output below 14.5 V. Check with an oscilloscope.
- [ ] Plugging it back in causes no dip or overshoot above 15.5 V.
- [ ] 20 unplug and replug cycles pass.
- [ ] With mains unplugged, `ADP_15V` falls to near 0 V, so nothing feeds back into the adapter side.
- [ ] The 12 V output stays between 11.4 V and 12.6 V at 0.5 A and 2 A, also during a switchover.

## 4. Control

- [ ] Both outputs stay on while the ESP32 restarts, and while it is unplugged.
- [ ] U4 and U5 are labelled. U4 gives 12 V and U5 gives 5 V, measured before anything is connected to them.
- [ ] U5 draws under 5 mA at 15 V with no load.
- [ ] The 12 V converter is on with EN unconnected, and off with EN pulled low.
- [ ] GPIO4 switches only the HC4 output, and GPIO13 only the HC2 output.
- [ ] After a power-on, the HC2 starts about 30 seconds after the HC4, and charging starts last.
- [ ] The three INA226 sensors match a multimeter.
- [ ] With the UPS running and no USB cable, `5V_ESP` is between 4.4 V and 5.2 V.
- [ ] Restarting the ESP32 20 times never interrupts either output. Check with an oscilloscope.
- [ ] Restarting it never triggers a NAS shutdown.
- [ ] The ESP32 reads the converter voltage back before enabling it, and does not change it after a restart.
- [ ] The ESP32 keeps running through a switchover.
- [ ] Mains sense reports an outage and a return correctly.
- [ ] A low battery triggers the shutdown request with Wi-Fi switched off.

## 5. With the NAS units

Test each one alone first, then both together.

- [ ] There is a current backup of the data.
- [ ] The plugs are labelled, and the voltage on each is measured just before connecting.
- [ ] Each NAS survives a short outage.
- [ ] A full outage ends in a clean shutdown.
- [ ] Each NAS boots when mains returns, including when mains returns in the middle of a shutdown.
- [ ] Spin-up of either disk on battery does not reset a NAS.
- [ ] The HC2 disk is in standby before its power is cut.
- [ ] Nothing gets too hot in the enclosure during a full discharge and recharge.
