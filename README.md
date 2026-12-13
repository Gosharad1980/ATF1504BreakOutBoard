# ATF1504BreakOutBoard

Break out board for CPLD ATF1504 with an MCP23017 for I2C interfacing and remote control



# Board details
![Board PLCC44](./img/PLCC44.JPG)
![Board PLCC84](./img/PLCC84.JPG)
![Board Stack up](./img/StackUp.JPG)

# Programing procedure

See my other project [PrgmCPLD](https://github.com/Gosharad1980/PrgmCPLD.git)

# MCP23017 and ATF1504 interfacing

| Inner bus | MCP23017 | ATF1504 | Pin PLCC44 | Pin PLCC84 |
| :-: | :-: | :-: | :-: | :-: |
| $$SCL$$ | $$SCL$$ | - | - | - |
| $$SDA$$ | $$SDA$$ | - | - | - |
| $$\frac{}{Reset}$$ | $$\frac{}{Reset}$$ | $$\frac{}{GCLR}$$ | $$1$$ | $$1$$ |
| $$CLKO$$ | - | $$GCLK1$$ | $$43$$ | $$83$$ |
| $$OSC1$$ | - | $$GCLK2$$ | $$2$$ | $$2$$ |
| $$OSC2$$ | - | $$GCLK3$$ | $$41$$ | $$81$$ |
| - | $$GPA0$$ | $$MC24$$ | $$17$$ | $$33$$ |
| - | $$GPA1$$ | $$MC25$$ | $$16$$ | $$31$$ |
| - | $$GPA2$$ | $$MC30$$ | $$14$$ | $$25$$ |
| - | $$GPA3$$ | $$MC33$$ | $$24$$ | $$44$$ |
| - | $$GPA4$$ | $$MC1$$ | $$12$$ | $$22$$ |
| - | $$GPA5$$ | $$MC3$$ | $$11$$ | $$20$$ |
| - | $$GPA6$$ | $$MC4$$ | $$9$$ | $$18$$ |
| - | $$GPA7$$ | $$MC5$$ | $$8$$ | $$17$$ |
| - | $$GPB0$$ | $$MC62$$ | $$40$$ | $$79$$ |
| - | $$GPB1$$ | $$MC11$$ | $$6$$ | $$10$$ |
| - | $$GPB2$$ | $$MC14$$ | $$5$$ | $$6$$ |
| - | $$GPB3$$ | $$MC16$$ | $$4$$ | $$4$$ |
| - | $$GPB4$$ | $$MC21$$ | $$18$$ | $$36$$ |
| - | $$GPB5$$ | $$MC20$$ | $$19$$ | $$37$$ |
| - | $$GPB6$$ | $$MC19$$ | $$20$$ | $$39$$ |
| - | $$GPB7$$ | $$MC17$$ | $$21$$ | $$41$$ |

# Web sources	
[Lori Holden webpages](https://loriholden.com/posts/2023/programmable-logic-with-cplds/)

[hackup.net website](https://www.hackup.net/2020/01/erasing-and-programming-the-atf1504-cpld/)

[Programer original PCB](https://github.com/hackup/ATF2FT232HQ.git)
