SparkFun GNSS Flex System
========================================

![SparkFun GNSS Flex System](./banner-repo.png)

Our GNSS Flex system is designed to be modular with two board types:

- *Plug-in Modules*

    Each SparkPNT GNSS Flex module features a different GNSS receiver. These boards breakout the various interfaces of a GNSS receiver to the standardized pin configuration for the female headers of the GNSS Flex system. This allows users to easily repair and upgrade their system's GNSS receiver.

- *Carrier Boards*

    These boards host GNSS Flex modules on the standardized male headers of the GNSS Flex system. Their designs usually have a specific intention; such as a breakout board, Raspberry Pi pHAT, SparkPNT product line, etc.

The entire ecosystem is centered around two 2x10-pin, 2mm pitch headers that mate the two types of boards. A standardized pin layout, keeps the ecosystem pin-compatible for upgrades and allows board to be easily swapped for repairs. Depending on the capabilities of the GNSS receiver, these pins will breakout the USB, UART (x4), I<sup>2</sup>C, and SD card interfaces along with any PPS or event signals of the GNSS receiver.

![Pin Layout for the GNSS Flex System](./docs/assets/img/hookup_guide/pinout.png)

> [!IMPORTANT]
> Depending on the SparkPNT GNSS Flex module, these product will likely require an external antenna:
>
> - Be sure to check out the hookup guide for more information on the GNSS Flex module.
> - Users can also find [GNSS Antennas](https://www.sparkfun.com/gnss/gnss-antennas.html) in our catalog.
>
> Users will have two options for connecting an external GNSS antenna to their GNSS receiver.
>
> - The GNSS Flex modules will usually come with a U.FL connector for an external antenna.
> - For a sturdier connection, a SMA connector on a *carrier board* can utilized. Users can simply jumper the U.FL connectors between the SparkPNT GNSS Flex module and the *carrier board* with a short U.FL cable.



Documentation
--------------

- **[Hookup Guide (mkdocs)](http://docs.sparkfun.com/SparkFun_GNSS_Flex_System/)** - A hookup guide for the entire ecosystem of SparkFun GNSS Flex carrier boards and SparkPNT GNSS Flex modules, hosted by GitHub pages.<br>
  [![Built with Material for MkDocs](https://img.shields.io/badge/Material_for_MkDocs-526CFE?logo=MaterialForMkDocs&logoColor=white)](https://squidfunk.github.io/mkdocs-material/) [![GitHub Pages Deploy](https://github.com/sparkfun/SparkFun_GNSS_Flex_System/actions/workflows/build_documentation.yml/badge.svg)](https://github.com/sparkfun/SparkFun_GNSS_Flex_System/actions/workflows/build_documentation.yml)



Repository Contents
-------------------

- **[/docs](/docs/)** - Online documentation files
  - [/assets](/docs/assets/) - Assets files
    - [/component_documentation](/docs/assets/component_documentation/) - Datasheets for GNSS Flex system's standards
    - [/img/hookup_guide](/docs/assets/img/hookup_guide/) - Images for hookup guide documentation
- [/flex_boards](/flex_boards/)
  - /`<name>` - GNSS Flex board *(or associated GitHub submodule)*
    - /docs - Documentation files for the board
      - /assets - Assets files for the board
        - /3d_model - 3D models for the board
        - /board_files - Design files for the board
          - `kicad_files.zip` - KiCad files for the board
          - `schematic.pdf` - Schematic for the board
          - `dimensions.pdf` - Dimensions for the board
        - /component_documentation - Datasheets for the board
        - /img/hookup_guide - Hookup guide images for the board
    - /hardware - Hardware design files (.brd, .sch)
      - /production - Production files



Product Variants
----------------

- GNSS Modules:
  - GNSS Module *(only)*:
    - [GPS-28138](https://www.sparkfun.com/sparkpnt-gnss-flex-module-mosaic-x5.html) - Septentrio mosaic-X5 GNSS Flex module
    - [GPS-28139](https://www.sparkfun.com/sparkpnt-gnss-flex-module-lg290p.html) - Quectel LG290P GNSS Flex module
    - [GPS-29061](https://www.sparkfun.com/sparkpnt-gnss-flex-module-dan-f10n.html) - u-blox DAN-F10N GNSS Flex module
    - [GPS-29362](https://www.sparkfun.com/sparkpnt-gnss-flex-module-zed-x20p.html) - u-blox ZED-X20P GNSS Flex module
    - [GPS-28870](https://www.sparkfun.com/sparkpnt-gnss-flex-module-lg580p.html) - Quectel LG580P GNSS Flex module
	- [GPS-29209](https://www.sparkfun.com/sparkpnt-gnss-flex-module-mosaic-g5-p3.html) - Septentrio mosaic-G5 P3 GNSS Flex module
  - GNSS Module & IMU:
    - [GPS-29469](https://www.sparkfun.com/sparkpnt-gnss-flex-module-lg290p-im19-imu.html) - Quectel LG290P + IM19 IMU GNSS Flex module
    - [GPS-28997](https://www.sparkfun.com/sparkpnt-gnss-flex-module-zed-x20p-im19-imu.html) - u-blox ZED-X20P + IM19 IMU GNSS Flex module
    - [GPS-29457](https://www.sparkfun.com/sparkpnt-gnss-flex-module-mosaic-x5-im19-imu.html) - Septentrio mosaic-X5 + IM19 IMU GNSS Flex module
	- [GPS-29363](https://www.sparkfun.com/sparkpnt-gnss-flex-module-mosaic-g5-p3-im19-imu.html) - Septentrio mosaic-G5 P3 + IM19 IMU GNSS Flex module
- Carrier Boards:
  - [GPS-28137](https://www.sparkfun.com/sparkfun-gnss-flex-phat.html) - GNSS Flex pHAT
  - [GPS-28962](https://www.sparkfun.com/sparkfun-gnss-flex-breakout.html) - GNSS Flex Breakout Board
- Kits:
  - pHAT + GNSS Module *(only)*:
    - [GPS-28766](https://www.sparkfun.com/sparkfun-gnss-flex-phat-mosaic-x5.html) - GNSS Flex pHAT w/ the Septentrio mosaic-X5 GNSS Flex module
    - [GPS-28929](https://www.sparkfun.com/sparkfun-gnss-flex-phat-lg290p.html) - GNSS Flex pHAT w/ the Quectel LG290P GNSS Flex module
    - [GPS-29491](https://www.sparkfun.com/sparkfun-gnss-flex-phat-dan-f10n.html) - GNSS Flex pHAT w/ the u-blox DAN-F10N GNSS Flex module
    - [GPS-29887](https://www.sparkfun.com/sparkfun-gnss-flex-phat-zed-x20p.html) - GNSS Flex pHAT w/ the u-blox ZED-X20P GNSS Flex module
    - [GPS-29890](https://www.sparkfun.com/sparkfun-gnss-flex-phat-lg580p.html) - GNSS Flex pHAT w/ the Quectel LG580P GNSS Flex module
	- [GPS-30384](https://www.sparkfun.com/sparkfun-gnss-flex-phat-mosaic-g5-p3.html) - GNSS Flex pHAT w/ the Septentrio mosaic-G5 P3 GNSS Flex module
  - pHAT + GNSS Module & IMU:
    - [GPS-29891](https://www.sparkfun.com/sparkfun-gnss-flex-phat-lg290p-im19-imu.html) - GNSS Flex pHAT w/ the Quectel LG290P + IM19 IMU GNSS Flex module
    - [GPS-29888](https://www.sparkfun.com/sparkfun-gnss-flex-phat-zed-x20p-im19-imu.html) - GNSS Flex pHAT w/ the u-blox ZED-X20P + IM19 IMU GNSS Flex module
    - [GPS-29889](https://www.sparkfun.com/sparkpnt-gnss-flex-phat-mosaic-x5-im19-imu.html) - GNSS Flex pHAT w/ the Septentrio mosaic-X5 + IM19 IMU GNSS Flex module
	- [GPS-30546](https://www.sparkfun.com/sparkfun-gnss-flex-phat-mosaic-g5-p3-im19-imu.html) - GNSS Flex pHAT w/ the Septentrio mosaic-G5 P3 + IM19 IMU GNSS Flex module



Release History
---------------

- [r2025-08](https://github.com/sparkfun/SparkFun_GNSS_Flex_System/releases/tag/r2025-08) - Initial Release; includes mosaic-X5 and LG290P GNSS Flex modules
- [r2025-08a](https://github.com/sparkfun/SparkFun_GNSS_Flex_System/releases/tag/r2025-08a) - Docs Update
- [r2025-09](https://github.com/sparkfun/SparkFun_GNSS_Flex_System/releases/tag/r2025-09) - Adds DAN-F10N, ZED-X20P (w/ IM19), and LG290P & IM19 GNSS Flex modules
- [r2025-09a](https://github.com/sparkfun/SparkFun_GNSS_Flex_System/releases/tag/r2025-09a) - Adds GNSS Flex Breakout board and Docs Updates
- [r2025-10](https://github.com/sparkfun/SparkFun_GNSS_Flex_System/releases/tag/r2025-10) - Adds LG580P GNSS Flex module and Docs Updates
- [r2025-10a](https://github.com/sparkfun/SparkFun_GNSS_Flex_System/releases/tag/r2025-10a) - Adds mosaic-X5 & IM19 GNSS Flex module
- [r2025-10b](https://github.com/sparkfun/SparkFun_GNSS_Flex_System/releases/tag/r2025-10b) - Docs Updates and ZED-X20P Firmware Update
- [r2026-03](https://github.com/sparkfun/SparkFun_GNSS_Flex_System/releases/tag/r2026-03) - Docs Updates and adds mosaic-G5 P3 (w/ IM19) Flex module
- [r2027-01](https://github.com/sparkfun/SparkFun_GNSS_Flex_System/releases/tag/r2027-01) - Adds P23M (w/ IM19) Flex module


> [!NOTE]
>
> The format of the release tag  `r[year]-[month][iteration]`
>
> - **year:** `YYYY` Format
> - **month:** `MM` Format
> - **iteration:** Revisions for that month *(i.e. `none`, `a`, `b`, etc.)*



License Information
-------------------

This product is ***open source***!

Please review the [`LICENSE.md`](./LICENSE.md) file for license information.

If you have any questions or concerns about licensing, please contact technical support on our [SparkFun forums](https://community.sparkfun.com/c/community/general-chit-chat/37).

Distributed as-is; no warranty is given.

- Your friends at SparkFun.
