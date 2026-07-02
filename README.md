# HEYCLIPPA! fallout pcb-sprint
heyclippa is a alien themed hair clipper, it is asteroid shaped and has a display, let's say it is alien display! they're invading us and put their UFO screen on a hair clipper! it also has two SMD LEDs that will blink or just shine as the alien code.
![pcb looks](PCB/IMAGE/3d.png)

## features
it uses 3 main component, the MCU, led and oled here is what it does:
> the oled will display anything you wish! (actually it is based on alien invasion of the day)

> the led will blink as alien wish! it will bip bop!

## components
| No. | Quantity | Comment                              | Designator                         | Footprint                           | Value         | Manufacturer Part | Manufacturer | Supplier Part | Supplier |
|-----|----------|--------------------------------------|------------------------------------|-------------------------------------|---------------|-------------------|--------------|---------------|----------|
| 1   | 1        | KH-CR2032-2-1_CR 2032_Horloge        | BAT1                               | BAT-TH_KH-CR2032-2-1                | KH-CR2032-2-1 | kinghelm(金航标)     | C5365915     | LCSC          |          |
| 2   | 11       | 100nF                                | C1,C2,C3,C4,C5,C6,C7,C8,C9,C10,C11 | C0603                               | 100nF         |                   |              |               |          |
| 3   | 2        | LED-LEDCHIP-LED0805_LED_CHIP-LED0805 | LED1,LED2                          | LED-SMD_L2.0-W1.3_660-940NM-0805LED |               |                   |              |               |          |
| 4   | 3        | 10K                                  | R1,R2,R3                           | R0603                               | 10K           |                   |              |               |          |
| 5   | 1        | STM32C011F6P6                        | U1                                 | TSSOP-20_L6.5-W4.4-P0.65-LS6.4-BL   | STM32C011F6P6 | ST(意法半导体)         | C5456198     | LCSC          |          |
| 6   | 1        | 0.42\" OLED Display                  | U2                                 | 0.42-OLED                           |               |                   |              |               |          |

