# Test plan

> Read the [disclaimer](../DISCLAIMER.md) first. Do not leave any of these tests unattended, and do not connect a NAS until every step passes.

Record the results in this file as tests are done.

## 1. IP2368 module as the 15 V supply

Everything depends on this test, so do it first.

- [ ] The module is set to 4 cells and LiFePO4.
- [ ] The PD trigger is set to **15 V, not 20 V**, and measured with a multimeter before anything else is connected.
- [ ] The module supplies power from the battery. Some versions only charge, and some need one charge first.
- [ ] It holds 15 V for 12 hours with **no load**.
- [ ] It holds 15 V for 4 hours at 0.4 A, about the load of one idle NAS, and at 0.8 A, about the load of both.
- [ ] Output stays between 14.5 V and 15.5 V at 1 A and 2 A.
- [ ] It supplies 2.7 A at 15 V for 10 minutes without overheating. If it stops earlier, it is probably set to 20–30 W: see [IP2368 output power](design.md#ip2368-output-power).
- [ ] The maximum current before it shuts down is known.
- [ ] It starts up into the discharged bus capacitor C1 with no mains.
- [ ] Battery current with no load is known. The estimate is under 15 mA.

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
