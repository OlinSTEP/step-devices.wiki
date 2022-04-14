## STM32

### STM32 Clock Tree

For a great resource explaining how all of these acronyms are related to each other, checkout [this awesome article!](https://www.codeinsideout.com/blog/stm32/clock/)

- **RCC:** Reset and Clock Controller

From the [STM32F7 RCC Product Training Material](https://www.st.com/content/ccc/resource/training/technical/product_training/group0/c8/9e/ff/ac/7a/75/42/d1/STM32F7_System_RCC/files/STM32F7_System_RCC.pdf/jcr:content/translations/en.STM32F7_System_RCC.pdf),

> The RCC controller integrated inside STM32 product manages system and peripheral clocks. STM32F7 devices embed two internal oscillators, 2 oscillators for an external crystal or resonator, and three phase-locked loops (PLL). Many peripherals have their own clock, independent of the system clock. The RCC also manages the various resets present in the device. The STM32F7 RCC provides high flexibility in the choice of clock sources, which allows the system designer to meet both power consumption and accuracy requirements. The independent peripheral clocks allow a designer to adjust the system power consumption without impacting the communication baud rates. Finally, the RCC provides safe and flexible reset management.

- **PLL:** Phase-Locked Loop

A circuit used in an IC to synchronize the phase of its onboard clock with an external clock source.

- **MSI:** Multi-Speed Internal clock

An internal clock that can operate at multiple speeds.

- **HSI:** High Speed Internal clock

An internal clock that operates at high speeds.

- **LSE:** Low Speed External clock

An external clock that operates a low speeds.

- **DMA:** Direct Memory Access

Allows you to directly edit register/memory values.