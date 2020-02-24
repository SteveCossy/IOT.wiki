From: Andrew Hornblow <picaxe@gmail.com>

Date: Mon, 24 Feb 2020 at 12:43

Subject: Re: Interesting looking at irregularities

To: Steve Cosgrove <steve@rata.co.nz>


Might be worth comparing with a non serial project and then with a
'serial via andrew' Cicadacom system ?
Could be that the serial port is having some non conforming serial bits
pre loaded into it ?

Note you have the Ch3- Inc Qos counter that you could use to detect:
 - How many packets make it to the Pi
 - How many packets are fully processed and end up on Cayenne

OR

A system that is some kind of a loop back test ?
A bit like traceroute command but covering all the bits in the system
end to end ?

I am about to implement Bi Di cicadacom communications so that the
dashboard can change, control, configure some things remotely.
I could set up something / set data / inc counter is fed all the way to
Cayenne where it generates a signal all the way back to the picaxe.

~ A