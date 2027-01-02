# Test plan

> Read the [disclaimer](../DISCLAIMER.md) first. Do not leave any of these tests unattended, and do not connect the NAS until every step passes.

Record the results in this file as tests are done.

## 1. IP2368 module as the 15 V supply

Everything depends on this test, so do it first.

- [ ] The module is set to 4 cells and LiFePO4.
- [ ] The PD trigger is set to **15 V, not 20 V**, and measured with a multimeter before anything else is connected.
- [ ] The module supplies power from the battery. Some versions only charge, and some need one charge first.
- [ ] It holds 15 V for 12 hours with **no load**.
- [ ] It holds 15 V for 4 hours at 0.4 A, about the load of an idle NAS.
- [ ] Output stays between 14.5 V and 15.5 V at 1 A and 2 A.
- [ ] The maximum current before it shuts down is known.
- [ ] Battery current with no load is known. The estimate is under 15 mA.

## 2. Charger

- [ ] All checks in [charger-modification.md](charger-modification.md#4-checks) pass.
- [ ] Battery drain with the adapter unplugged is known.

## 3. Switchover, with a dummy load

- [ ] On mains, the battery supplies no current to the load at 0.4 A, 1 A and 3 A.
- [ ] Unplugging the adapter does not drop the output below 14.5 V. Check with an oscilloscope.
- [ ] Plugging it back in causes no dip or overshoot above 15.5 V.
- [ ] 20 unplug and replug cycles pass.

## 4. Control

- [ ] The load switch stays on while the ESP32 restarts, and while it is unplugged.
- [ ] The ESP32 keeps running through a switchover.
- [ ] Mains sense reports an outage and a return correctly.
- [ ] A low battery triggers the shutdown request with Wi-Fi switched off.

## 5. With the NAS

- [ ] There is a current backup of the data.
- [ ] The NAS survives a short outage.
- [ ] A full outage ends in a clean shutdown.
- [ ] The NAS boots when mains returns, including when mains returns in the middle of a shutdown.
- [ ] Disk spin-up on battery does not reset the NAS.
- [ ] Nothing gets too hot in the enclosure during a full discharge and recharge.
