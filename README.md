<!--
Copyright (c) 2026 ABOV Semiconductor Co., Ltd.

SPDX-License-Identifier: BSD-3-Clause
-->

# hal_abov32

Hardware abstraction layer for the ABOV Semiconductor 32-bit Arm Cortex-M
microcontrollers, packaged as a [Zephyr](https://www.zephyrproject.org/)
module.

The code comes from ABOV's AUDK32 platform library.

## Supported devices

Zephyr currently supports the following series. Support will be extended to
further series over time, together with the corresponding Zephyr SoC and board
definitions.

| Product line | Series  |
|--------------|---------|
| A31xxxx      | A31C15x |

## Included device support

The repository already carries the HAL sources and device headers for the
following series, so that further Zephyr SoC support can be added without
changes to the HAL. These series are not yet supported in Zephyr.

| Product line | Series                                                                                                                                                      |
|--------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| A31xxxx      | A31C11x, A31C12x, A31C14x, A31G11x, A31G12x, A31G21x, A31G22x, A31G31x, A31G32x, A31G33x, A31G34x, A31L12x, A31L21x, A31L22x, A31S13x, A31T21x, A31T41x, A31T51x |
| A33xxxx      | A33G52x, A33G53x, A33M11x                                                                                                                                   |
| A34xxxx      | A34G43x, A34L71x, A34M41x, A34M42x                                                                                                                          |

## Repository layout

```
audk32/
  Framework/CMSIS/
    Core/Include/        CMSIS Core headers (Arm, unmodified)
    Device/ABOV/         ABOV device system code (system_a31xxxx.[ch])
  Platform/HAL/          Peripheral drivers (ADC, I2C, SPI, UART, timers, ...)
    Include/             Public headers (hal_*.h, hll_*.h)
    HPL/                 DMA and NMI peripheral code
    <peripheral>/        hal_<peripheral>.c, hll_<peripheral>.c, versioned
                         register-level code (Fx/, Vx/)
  ProductConfig/         Per product line and per series configuration
    A31xxxx/ A33xxxx/ A34xxxx/
      Config/            Product line configuration (abov_config.h, ...)
      <series>/Config/   Device header, startup code, board and debug setup
      <series>/SVD/      CMSIS-SVD description of the device
                         (*.sfr: SFR description for Keil uVision, not used
                         by Zephyr)
Document/                License texts
zephyr/
  module.yml             Zephyr module description
```

## Using the module with Zephyr

The module is listed in the Zephyr `west.yml` manifest as `hal_abov32` and is
checked out to `modules/hal/abov32`:

```
west update hal_abov32
```

The Zephyr build integration (include paths, source list and device
selection) lives in Zephyr itself, in `modules/abov32/CMakeLists.txt`, and
selects the device from the Zephyr SoC Kconfig symbols. This repository
contains no Zephyr-specific build code.

## License

The ABOV code in this repository is licensed under the BSD-3-Clause license.
Each file carries an `SPDX-License-Identifier` tag, and the license texts are
in [Document](Document) and in [LICENSE](LICENSE).

Exceptions:

* The CMSIS Core headers in `audk32/Framework/CMSIS/Core/Include` are
  licensed under Apache-2.0 and are included unmodified.
