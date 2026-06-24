Bluetooth operates at frequencies between 2.402 and 2.480 GHz, or 2.400 and 2.4835 GHz, including [guard bands](https://en.wikipedia.org/wiki/Guard_band "Guard band") 2 MHz wide at the bottom end and 3.5 MHz wide at the top.[[25]](https://en.wikipedia.org/wiki/Bluetooth#cite_note-Radio-Electronics.com-25) This is in the globally unlicensed (but not unregulated) industrial, scientific and medical ([ISM](https://en.wikipedia.org/wiki/ISM_band "ISM band")) 2.4 GHz short-range radio frequency band. Bluetooth uses a radio technology called [frequency-hopping spread spectrum](https://en.wikipedia.org/wiki/Frequency-hopping_spread_spectrum "Frequency-hopping spread spectrum"). Bluetooth divides transmitted data into packets, and transmits each packet on one of 79 designated Bluetooth channels. Each channel has a bandwidth of 1 MHz. It usually performs 1600 hops per second, with [adaptive frequency-hopping](https://en.wikipedia.org/wiki/Adaptive_frequency-hopping_spread_spectrum "Adaptive frequency-hopping spread spectrum") (AFH) enabled.[[25]](https://en.wikipedia.org/wiki/Bluetooth#cite_note-Radio-Electronics.com-25) [Bluetooth Low Energy](https://en.wikipedia.org/wiki/Bluetooth_Low_Energy "Bluetooth Low Energy") uses 2 MHz spacing, which accommodates 40 channels.[[26]](https://en.wikipedia.org/wiki/Bluetooth#cite_note-26)

Originally, [Gaussian frequency-shift keying](https://en.wikipedia.org/wiki/Gaussian_frequency-shift_keying "Gaussian frequency-shift keying") (GFSK) modulation was the only modulation scheme available. Since the introduction of Bluetooth 2.0+EDR, π/4-[DQPSK](https://en.wikipedia.org/wiki/DQPSK "DQPSK") (differential quadrature phase-shift keying) and 8-DPSK modulation may also be used between compatible devices. Devices functioning with GFSK are said to be operating in basic rate (BR) mode, where an instantaneous [bit rate](https://en.wikipedia.org/wiki/Bit_rate "Bit rate") of 1 [Mbit/s](https://en.wikipedia.org/wiki/Mbit/s "Mbit/s") is possible. The term _Enhanced Data Rate_ (_EDR_) is used to describe π/4-DPSK (EDR2) and 8-DPSK (EDR3) schemes, transferring 2 and 3 Mbit/s respectively.

In 2019, Apple published an extension called HDR which supports data rates of 4 (HDR4) and 8 (HDR8) Mbit/s using π/4-[DQPSK](https://en.wikipedia.org/wiki/DQPSK "DQPSK") modulation on 4 MHz channels with forward error correction (FEC).[[27]](https://en.wikipedia.org/wiki/Bluetooth#cite_note-27)

Bluetooth is a [packet-based protocol](https://en.wikipedia.org/wiki/Packet_switching "Packet switching") with a [master/slave architecture](https://en.wikipedia.org/wiki/Master/slave_\(technology\) "Master/slave (technology)"). One master may communicate with up to seven slaves in a [piconet](https://en.wikipedia.org/wiki/Piconet "Piconet"). All devices within a given piconet use the clock provided by the master as the base for packet exchange. The master clock ticks with a period of 312.5 [μs](https://en.wikipedia.org/wiki/%CE%9Cs "Μs"), two clock ticks then make up a slot of 625 μs, and two slots make up a slot pair of 1250 μs. In the simple case of single-slot packets, the master transmits in even slots and receives in odd slots. The slave, conversely, receives in even slots and transmits in odd slots. Packets may be 1, 3, or 5 slots long, but in all cases, the master's transmission begins in even slots and the slave's in odd slots.

The above excludes Bluetooth Low Energy, introduced in the 4.0 specification,[[28]](https://en.wikipedia.org/wiki/Bluetooth#cite_note-28) which [uses the same spectrum but somewhat differently](https://en.wikipedia.org/wiki/Bluetooth_Low_Energy#Radio_interface "Bluetooth Low Energy").

(tldr :

| **Feature**                   | **Bluetooth Classic (BR/EDR)**                                                                                            | **Bluetooth Low Energy (BLE)**                                  |     |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- | --- |
| **Frequency Band**            | 2.402 – 2.480 GHz (or 2.400 – 2.4835 GHz including guard bands)                                                           | Same 2.4 GHz ISM band                                           |     |
| **Guard Bands**               | 2 MHz (bottom), 3.5 MHz (top)                                                                                             | Same                                                            |     |
| **Channelization**            | 79 channels, 1 MHz each                                                                                                   | 40 channels, 2 MHz each                                         |     |
| **Multiple Access Technique** | Frequency-Hopping Spread Spectrum (FHSS)                                                                                  | Adaptive Frequency-Hopping (AFH) FHSS                           |     |
| **Hopping Rate**              | 1600 hops per second                                                                                                      | Adaptive (AFH enabled)                                          |     |
| **Modulation Schemes**        | GFSK (Basic Rate, 1 Mbit/s), π/4-DQPSK (EDR2, 2 Mbit/s), 8-DPSK (EDR3, 3 Mbit/s), HDR4/8 (π/4-DQPSK with FEC, 4–8 Mbit/s) | GFSK (1 M PHY), GFSK (2 M PHY), and Coded PHY (S=2, S=8)        |     |
| **Channel Bandwidth**         | 1 MHz                                                                                                                     | 2 MHz                                                           |     |
| **Packet-Based?**             | Yes                                                                                                                       | Yes                                                             |     |
| **Architecture**              | Master/Slave (now Central/Peripheral)                                                                                     | Same concept (Central/Peripheral)                               |     |
| **Clock & Slots**             | Master clock period = 312.5 µs; 2 ticks = 1 slot (625 µs); 2 slots = 1 slot pair (1250 µs)                                | Different timing; uses connection events rather than slot pairs |     |
| **Packet Lengths**            | 1, 3, or 5 slots                                                                                                          | Variable                                                        |     |
| **Master/Slave Slot Use**     | Master transmits in even slots, slave in odd slots                                                                        | N/A (uses different event timing)                               |     |
| **Data Rate Range**           | 1 – 8 Mbit/s (depending on mode)                                                                                          | 125 kbps – 2 Mbps (depending on PHY)                            | )   |
|                               |                                                                                                                           |                                                                 |     |
|                               |                                                                                                                           |                                                                 |     |
|                               |                                                                                                                           |                                                                 |     |

|Property|BLE|Why it helps classification|
|---|---|---|
|**Channel bandwidth**|2 MHz|Double that of classic Bluetooth (1 MHz) — different spectral width|
|**Number of channels**|40 (vs 79)|Different hopping pattern; distinct temporal spectrum|
|**Modulation**|GFSK, 1 Mbps (optionally 2 Mbps)|Narrowband, continuous, frequency-shaped|
|**Power level**|~10 mW (≤ 100 mW in BLE 5)|Different transmit power dynamics vs Wi-Fi|
|**Hopping behavior**|Slower, deterministic AFH pattern|Leads to different burst durations & frequency occupancy|
|**Packet duration**|Short bursts, small payloads|Distinct temporal energy pattern|





**Zigbee uses IEEE 802.15.4 standard** : https://en.wikipedia.org/wiki/IEEE_802.15.4
- 2400–2483.5 MHz: worldwide use, up to sixteen channels (2003, 2006)


![[Pasted image 20251102220916.png]]

https://software-dl.ti.com/simplelink/esd/simplelink_cc13x2_26x2_sdk/4.10.00.78/exports/docs/ble5stack/ble_user_guide/html/ble-stack-5.x/phy.html
