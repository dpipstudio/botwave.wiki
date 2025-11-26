Welcome to the BotWave wiki!
  
BotWave (often referred to as `bw` or `BW`) is a distributed [FM broadcasting](https://en.wikipedia.org/wiki/FM_broadcasting) system designed for Raspberry Pi devices.

This documentation will often mention:

* a **Server Unit** (`SU`),
* a **Client Unit** (`CU`), and
* a **Standalone Instance** (`SI`).

Originally, BotWave’s primary purpose was to sync multiple Raspberry Pi clients with a centralized server to broadcast audio via FM. Nowadays, it can do much more, including:

* Running a standalone instance (`SI`) to control a single Pi without a parent server.
* Processing and streaming [SSTV](https://en.wikipedia.org/wiki/Slow-scan_television) signals.
* Supporting [RDS](https://en.wikipedia.org/wiki/Radio_Data_System) while broadcasting.
* Providing remote shells to connect to the `SU` or `SI` (e.g., [`BWSC`](https://github.com/douxxtech/bwsc)).

> [!CAUTION]
> Before continuing, note that this software may be illegal to operate in some regions, especially in open areas. Improper use of the `CU` or `SI` may also damage your hardware. For more details, please read the header of this [file](https://github.com/dpipstudio/bw_custom/blob/main/src/bw_custom.c).

> [!NOTE]
> Please note that only Raspberry Pis 0 to 4 (zero 2 included) are supported.  
> Raspberry pi pico and 5 (all of them) are unsupported since they don't share the same hardware used to generate a FM signal.

BotWave has many more features to explore. If you’re new, we recommend starting with the [Base/Setup Guide](https://github.com/dpipstudio/botwave/wiki/Setup). Other wiki pages are available in the sidebar.