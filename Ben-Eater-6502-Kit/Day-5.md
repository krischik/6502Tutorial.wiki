# Ben Eater 6502 Kit — Day 5 – Finishing the clock module

![9.jpeg](https://files.steempeak.com/file/steempeak/krischik/j5jsKlxX-9.jpeg)

Day 5 and we are still building a clock. But today I finished the clock module. It was fun subproject. Tomorrow I start with the actual computer.

<center>![1.jpeg](https://files.steempeak.com/file/steempeak/krischik/kUZ8ssLl-1.jpeg)
The parts needed</center>

<center>![2.jpeg](https://files.steempeak.com/file/steempeak/krischik/TcWs0Dhl-2.jpeg)
Placing the integrated circuits.</center>

God that I compacted the placement of the 555 circuits yesterday. There is not much space left in the board.

<center>![3.jpeg](https://files.steempeak.com/file/steempeak/krischik/SIOofy22-3.jpeg)
Wiring the clocks and switches</center>

Yellow are the two clocks, white is the switch and orange is the inverted switch.

<center>![1 1.jpeg](https://files.steempeak.com/file/steempeak/krischik/Js18VU2C-1201.jpeg)
Wiring the rest and testing</center>

Everything seems to work. As in the original video I attached the LED without a limiting resistor. You can do this because the SN74LS08N has an internal resistor limiting the current. However that's a fairly low resistor of only  ≈100Ω making the LED far to bright.

<center>![4.jpeg](https://files.steempeak.com/file/steempeak/krischik/3m2cmYCX-4.jpeg)
Now with a resistor for the blue LED</center>

I decided to add a 220Ω resistor to the blue LED like the yellow LED. Even with about ≈300Ω the blue LED is brighter than the yellow LED.

<center>![5.jpeg](https://files.steempeak.com/file/steempeak/krischik/1si9nnGZ-5.jpeg)
Testing manual clock off</center>

<center>![6.jpeg](https://files.steempeak.com/file/steempeak/krischik/JE8Ja8pw-6.jpeg)
Testing manual clock on</center>

After the test I added the suggested decoupling capacitors. I left the yellow LEDs in place since the clock is will be used for the 65C02 project and not the 8 bit breadboard CPU project. After I added the  capacitors i redid all the tests.

<center>![10.jpeg](https://files.steempeak.com/file/steempeak/krischik/y07awZzR-10.jpeg)
![11.jpeg](https://files.steempeak.com/file/steempeak/krischik/7swk1kbo-11.jpeg)
![12.jpeg](https://files.steempeak.com/file/steempeak/krischik/kfTPtObW-12.jpeg)
![13.jpeg](https://files.steempeak.com/file/steempeak/krischik/KyUMw56G-13.jpeg)
![14.jpeg](https://files.steempeak.com/file/steempeak/krischik/2VUMlEXA-14.jpeg)
![15.jpeg](https://files.steempeak.com/file/steempeak/krischik/IEgDyjGH-15.jpeg)</center>

The LEDs from left to right:

1. Adjustable clock
2. Manual clock
3. Switch, on = adjustable clock used, off manual clock used
4. Blue LED final clock output.

https://www.youtube.com/watch?v=SmQ5K7UQPMM

<!-- vintage-computing palnet stem programming computing computer-hardware computer-science vintagecomputing computerhardware computerscience -->
<!-- vintage-computing  computer-science computer-hardware programming  computing vintagecomputing computerhardware computerscience -->
<!-- #VintageComputing #Programming #ComputerHardware #ComputerScience #Computing -->

<!-- vim: set wrap tabstop=8 shiftwidth=4 softtabstop=4 expandtab : -->
<!-- vim: set textwidth=0 filetype=markdown foldmethod=marker spell : -->
<!-- vim: set spell spelllang=en_gb : -->
