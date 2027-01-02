# Disclaimer

**Use this project entirely at your own risk.**

This repository describes a hobby project. It is published for information and education only. It is not a finished product, and it is not professional engineering, electrical or safety advice.

## No warranty

Everything in this repository, including designs, schematics, component values, instructions, software and estimates, is provided **"as is"**, without warranty of any kind, express or implied. In particular, there is no warranty that it:

- is correct, complete or up to date;
- is safe, or suitable for any particular purpose, device, battery or environment;
- will work with your parts, including modules that look the same but have different components;
- will keep equipment running, protect data or perform a clean shutdown;
- meets any law, standard or certification, such as CE, UKCA, FCC, UL or RoHS.

The design has not been certified or independently reviewed. Unless a document says otherwise, it has not been built or tested.

## No liability

To the fullest extent permitted by applicable law, the authors and contributors are not liable for any loss or damage arising from the use of, misuse of, or inability to use anything in this repository. This includes:

- injury or death;
- fire, explosion, electric shock or damage to property;
- damage to a NAS, disks, batteries, chargers, power supplies or other equipment;
- loss or corruption of data;
- downtime, lost profit, or other direct, indirect, incidental or consequential loss.

Nothing here excludes liability that cannot be excluded by law.

## Main hazards

- **Lithium batteries** can catch fire or explode if they are overcharged, short-circuited, reversed, overheated, damaged or charged below 0 °C. Always use a suitable BMS and a fuse at the pack, and never leave early tests unattended.
- **Wrong charger setting.** The IP2365 charger module is made for Li-ion cells. Its 4S setting charges to 16.8 V, which is dangerous for a 4S LiFePO4 pack.
- **Wrong output voltage.** The battery converter is set by software and can produce more than 20 V. That can destroy a 15 V device. The UPS also has separate 12 V and 15 V outputs, and swapping their plugs can damage a device.
- **Modified modules** no longer match the manufacturer's design, and any warranty on them may be void.
- **Mains voltage.** Use only a certified external adapter, and do not open it.

## Your responsibility

You are responsible for checking every value and connection, for using properly rated parts, for following local laws and regulations, and for keeping backups of your data. If you are not experienced with lithium batteries and power electronics, get help from someone who is.

Product names and trademarks belong to their owners. This project is not affiliated with or endorsed by them.
