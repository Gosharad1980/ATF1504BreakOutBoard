# ATF1504BreakOutBoard

Break out board for CPLD ATF1504 with an MCP23017 for I2C interfacing and remote control



# Board details
![Board PLCC44](./img/PLCC44.JPG)
![Board PLCC84](./img/PLCC84.JPG)

# Programing procedure

See my other project [PrgmCPLD](https://github.com/Gosharad1980/PrgmCPLD.git)

# MCP23017 and ATF1504 interfacing

| Inner bus | MCP23017 | ATF1504 |
| :-: | :-: | :-: |
| $$SCL$$ | $$SCL$$ | - |
| $$SDA$$ | $$SDA$$ | - |
| $$\frac{}{Reset}$$  | $$\frac{}{Reset}$$ | $$\frac{}{GCLR}$$ |
| $$CLKO$$  | - | $$GCLK1$$ |
| $$OSC1$$  | - | $$GCLK2$$ |
| $$OSC2$$  | - | $$GCLK3$$ |
| - |  $$GPA0$$  | $$MC24$$  |
| - |  $$GPA1$$  | $$MC25$$  |
| - |  $$GPA2$$  | $$MC30$$  |
| - |  $$GPA3$$  | $$MC33$$  |
| - |  $$GPA4$$  | $$MC1$$  |
| - |  $$GPA5$$  | $$MC3$$  |
| - |  $$GPA6$$  | $$MC4$$  |
| - |  $$GPA7$$  | $$MC5$$  |
| - |  $$GPB0$$  | $$MC62$$  |
| - |  $$GPB1$$  | $$MC11$$  |
| - |  $$GPB2$$  | $$MC14$$  |
| - |  $$GPB3$$  | $$MC16$$  |
| - |  $$GPB4$$  | $$MC21$$  |
| - |  $$GPB5$$  | $$MC20$$  |
| - |  $$GPB6$$  | $$MC19$$  |
| - |  $$GPB7$$  | $$MC17$$  |

# Web sources	
[Lori Holden webpages](https://loriholden.com/posts/2023/programmable-logic-with-cplds/)

[hackup.net website](https://www.hackup.net/2020/01/erasing-and-programming-the-atf1504-cpld/)

[Programer original PCB](https://github.com/hackup/ATF2FT232HQ.git)
