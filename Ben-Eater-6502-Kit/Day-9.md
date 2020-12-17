# Ben Eater 6502 Kit — Day 9 – Start CPU

![1.jpeg](https://files.steempeak.com/file/steempeak/krischik/UDo2a2vC-1.jpeg)

Good news. The CPU wasn't damaged after all. The RES (Reset) pin was bent inwards. To bad I didn't make a photo to show how that looked like.

Anyway, with the RES not connected to either ground or +5V the CPU would act entirely random and unpredictable. It would even change behaviour it I brought a finger close to side of the chip where the RES pin is located. Which was very weird.

With the RES pin connected the CPU started to act predictable. Only the address bus was still acting strange. Looking closer I noted that I have all the Arduino lines connected the wrong way around. After I fixed that the reset sequence went trough just as shown in the video.

<center>![Screenshot at Nov 09 175424.png](https://files.steempeak.com/file/steempeak/krischik/A2aTUXUd-Screenshot20at20Nov20092017-54-24.png)
Monitor output of the reset sequence</center>

The next thing to do is replace the 1kΩ resistors encoding hex EA on the data bus with an actual ROM so we can execute some real programs.

<center>![2.jpeg](https://files.steempeak.com/file/steempeak/krischik/Af0qjX6a-2.jpeg)
6502 `NOP` operation hard coded with 1kΩ resistors</center>

I'm also tempted to add an simple disassembler to the monitor program to get some easier to understand output.

https://www.youtube.com/watch?v=LnzuMJLZRdU

<!-- vintage-computing palnet stem programming computing computer-hardware computer-science vintagecomputing computerhardware computerscience -->
<!-- #VintageComputing #Programming #ComputerHardware #ComputerScience #Computing -->

<!-- vim: set wrap tabstop=8 shiftwidth=4 softtabstop=4 expandtab : -->
<!-- vim: set textwidth=0 filetype=markdown foldmethod=marker spell : -->
<!-- vim: set spell spelllang=en_gb : -->
