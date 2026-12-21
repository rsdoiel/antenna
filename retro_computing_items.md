---
title: "Retro"
description: "Computer history and vintage systems."
pubDate: Mon, 21 Dec 2026 13:48:46 GMT
aggregateOf: "retro_computing.md"
dateModified: Mon, 21 Dec 2026 14:53:45 GMT
itemCount: 57
generator: antenna/0.2.3
---

# Retro

## [Prophet puts customers and suppliers in their place in version 4.16](https://www.riscository.com/2026/prophet-4-16/)

via RiscOS Story · 2026-12-21

A new version of professional accounting software Prophet is now available from Elesar. Version 4.16 is available as a free update to anyone who has version 3.93 or later from the company – you should have received an updated installer by email – and these are amongst the changes: The customer and supplier databases have gained a new ‘show on map’ button, which can be used to look up their location using Sine Nomine’s Nominatim application. If you sort the ledger, there has been a simple user interface improvement whereby…

## [Price reduction for older AMCOG titles](https://www.riscository.com/2026/amcog-price-reductions/)

via RiscOS Story · 2026-12-21

If there are any older titles from AMCOG Games that you haven’t yet added to your games collection, it’s worth taking a look at them now because, as of November 2026, some have been reduced in price. The announcement from Tony Bartram mentioned these titles specifically: CyborgReduced from £9.99 to £4.99, in this game you play a cyborg treasure hunter who has arrived at Castle Cyberdroid in search of ancient treasures. XeroidReduced from £6.99 to £4.99, this game sees you travelling along a perilous hyperspace highway, where any deviation or…

## [RISC OS 'Advent' Calendar 2026 - Elesar gives Prophet users an early Christmas present](http://www.iconbar.com/comments/rss/news2449.html)

via Icon Bar, RISC OS News · 2026-12-21, updated 2026-12-08

Many thanks to Rob for the scoop on new Prophet release and reminder of the excellent RiscOSM integration. (It's not too late to send us yours).

## [b.log 2026/12/20 - TeaCompress, Gimp weirdness.](https://heyrick.eu/blog/entry/20261220)

via Richard Murray's blog · 2026-12-20

TeaCompress, Gimp weirdness.

## [Tomy Tutor Transfer: a bitbanged serial port in TMS9995 assembly (plus: the Tomy Tutor schematic!)](https://oldvcr.blogspot.com/2026/12/tomy-tutor-transfer-bitbanged-serial.html)

via Old Ventage Computing Research · 2026-12-20

(No AI was used in this article or this project's development.)

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiJ3r8zEWMFpyycq3pSdl6BzImiu9s5MNdBZY_YZbrzNRt_P4rPhUlLjLlWUIHsoNcmf4EKYKM9fRTLnLoukTrS7m8ZspWuGFPS-mveAZWSsqkdEFbeMPDYl7RXTgamboTWwbwFH1ycwLa3Fu_CfFuL36NfcJUAq0DUSEeKy7LOHO3n7hctr8WPYiuqtzk/s320/PXL_20260420_210858621~2.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiJ3r8zEWMFpyycq3pSdl6BzImiu9s5MNdBZY_YZbrzNRt_P4rPhUlLjLlWUIHsoNcmf4EKYKM9fRTLnLoukTrS7m8ZspWuGFPS-mveAZWSsqkdEFbeMPDYl7RXTgamboTWwbwFH1ycwLa3Fu_CfFuL36NfcJUAq0DUSEeKy7LOHO3n7hctr8WPYiuqtzk/s4080/PXL_20260420_210858621~2.jpg)

We didn't have much money to buy our first family computer, so my parents picked on price, meaning this one — the Tomy Tutor — would become [my first computer ever](https://oldvcr.blogspot.com/2024/03/after-41-years-my-first-assembly.html). This is, in fact, that exact machine, and it still works. It was proudly 16-bit (whatever that meant), designed especially for children and available for cheap from Federated, and we got it for Christmas.

Unfortunately, it all went downhill from there. To us American users Tomy promised many peripherals and options, just like [every other 1983 crap home computer](https://oldvcr.blogspot.com/2026/05/the-tomy-tutor-and-state-of-1983-home.html) did, but in the end there were just cartridges, joysticks and joy controllers (better than the Intellivision's, though not by much), and a tape recorder. We didn't get a printer, though Tomy BASIC was perfectly capable of supporting one and users figured out printer interfaces to do so. Japanese users were even promised a modem, but they never got one either and we never even got one on offer, and the voice synthesizer was utter vapourware on either side of the Pacific. The next year our family got a Commodore 64 instead, and the rest is history.

But I still have it, and it's still in good shape, and ... wait a second, did I say a cassette recorder? You know, something that sends bits to tape and receives bits from tape, at a fixed defined rate? Subtract "to/from tape" from that sentence and you have ... a serial port. What if we hijack the cassette interface with a few wires, bitbang the signals in TMS 9995 assembly (now that we [know how](https://oldvcr.blogspot.com/2024/03/after-41-years-my-first-assembly.html)), and make _that_ into our promised serial link? It turns out that only solves part of the problem, but with a minimum of extra hardware — and an assist from hoodwinking the Tomy BIOS and the actual Tomy Tutor schematic, which I managed to find in my archive — we can easily solve the rest. That takes us from cutting up some veroboard ...


[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjMoX_jcv4cDSeh2QzwJBPdQFo6PEheEHN5Ux72dovEgda_v2qtz75wNhR-woYyIk7gHhRIPltkIjKnPnT05_gwOZEX77W5iM6kPxJAVmbmlgN9A92lEiAXYiz1XTE12RAV_radOjRGsMC1ZppRQNlCSSh65xvXX29BQEsfTOFEm49YOqoInP-Xql6YPnw/s320/PXL_20261113_230903096~2.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjMoX_jcv4cDSeh2QzwJBPdQFo6PEheEHN5Ux72dovEgda_v2qtz75wNhR-woYyIk7gHhRIPltkIjKnPnT05_gwOZEX77W5iM6kPxJAVmbmlgN9A92lEiAXYiz1XTE12RAV_radOjRGsMC1ZppRQNlCSSh65xvXX29BQEsfTOFEm49YOqoInP-Xql6YPnw/s4080/PXL_20261113_230903096~2.jpg)

... to cutting up a case ...


[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjjy8zb-SQJz7g1ncVtk39QhMQBO4KAR_cqhaGc5yQ4FOXBml_YPvkQHWWQTqhovOsnGkDfh3ZbsFIF5Ww8mynkaVYcZu0CTVaFd46XWcts5IyYKa9ngQhBDV5oL5pw3g4jf5-S80vLO7izdNp7TcVzc8u_uRBPQA4SViQQphyrivRQ6tfmKjYKd44aC08/s320/PXL_20261211_231017485.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjjy8zb-SQJz7g1ncVtk39QhMQBO4KAR_cqhaGc5yQ4FOXBml_YPvkQHWWQTqhovOsnGkDfh3ZbsFIF5Ww8mynkaVYcZu0CTVaFd46XWcts5IyYKa9ngQhBDV5oL5pw3g4jf5-S80vLO7izdNp7TcVzc8u_uRBPQA4SViQQphyrivRQ6tfmKjYKd44aC08/s4080/PXL_20261211_231017485.jpg)

... and this real composite video grab from a real Tomy Tutor, showing it really works (using Telnet forwarded over the serial connection):

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEh4YYxNmst4vRp06lKQnOrJzreEl0jV0nPu_z8cVBG5uTimFIII2ZEWGnHJ2RDzsg-bwPtfSlayZgp37C3iEATTxtdzoDAPcPBAuih7MOR0ESS8fhQALja0gbOeYdFY0W3fUJ0f_mj3HnptssOEyVd7KZ0F18iqs2FF1wPRbr5L-wKZsFnYqgpd1UDI3eU/s320/ss-3.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEh4YYxNmst4vRp06lKQnOrJzreEl0jV0nPu_z8cVBG5uTimFIII2ZEWGnHJ2RDzsg-bwPtfSlayZgp37C3iEATTxtdzoDAPcPBAuih7MOR0ESS8fhQALja0gbOeYdFY0W3fUJ0f_mj3HnptssOEyVd7KZ0F18iqs2FF1wPRbr5L-wKZsFnYqgpd1UDI3eU/s2560/ss-3.jpg)


Sound crazy? Well, we bought it from Fred R. Rated, so [he started it](https://www.youtube.com/watch?v=RTg9-Pz7BmU).

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgj0Sli6mIBFBTMCspf6a-h-7g9hpP2QFOn_QBLUlnV6LSzHmBaxxMlDVXbEhyphenhyphen7VJxmJDPwd7hG_4TYGqwSQ2b6l9MzSFMu7RBasJXFShO3MRP478ahwMRxcmLCoP1iLKJY-IjGrpB1hJqvezlmSPIGLjKTwThUnm6mUBfEl6stgGnCLwL_I0W0cyZFV-w/s320/japeriph.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgj0Sli6mIBFBTMCspf6a-h-7g9hpP2QFOn_QBLUlnV6LSzHmBaxxMlDVXbEhyphenhyphen7VJxmJDPwd7hG_4TYGqwSQ2b6l9MzSFMu7RBasJXFShO3MRP478ahwMRxcmLCoP1iLKJY-IjGrpB1hJqvezlmSPIGLjKTwThUnm6mUBfEl6stgGnCLwL_I0W0cyZFV-w/s2160/japeriph.jpg)

Like similar low-end home computers, the Tomy Tutor's ancestor, the Japanese-only [Tomy Pyuuta](https://oldvcr.blogspot.com/2026/05/the-tomy-tutor-and-state-of-1983-home.html) (ぴゅう太(た)), made many promises to its users in 1982 that it didn't end up keeping. As originally shown in [its own store demonstration cartridge](https://oldvcr.blogspot.com/2020/06/tfw-you-find-last-cartridge.html) (this is its システム展開図(てんかいず) "system deployment diagram" rendered as システムテンカイズ _shistemu tenkaizu_ because the Pyuuta character set is limited to katakana), besides the set of joy controllers it shipped with and software on cartridges, peripheral options were to include — from top to bottom — a voice synthesizer ( _boisu shinsesaiza_) and a cassette tape data recorder ( _deeta rekooda_) that both connected directly to the computer, and then to a interposing orange "motherboard" ( _mazaaboodo_) a line printer ( _rain purinta_), a floppy disk drive ( _furopii disuku_), and an 音響(おんきょう)カプラ (rendered in katakana as オンキョウカプラ _onkyou kapura_) — an acoustic coupler (i.e., for those of you unfamiliar, a primitive sort of modem providing serial data communication through a telephone handset for sound only).

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjrReOaamLTaideOJb8O58lfWNrnJeBfxlsIZGocM2BYK8VAW36M9rV7IWb3bpVkjmS0uVKZ7UxBWo4czbJKmxKeXJxxXIhELsQyxQKQAh2kHlgYOp1mahjPwK8uPSelBrO6Tb-aQ1ZJKtXD9GpFIJpHqS95Tdps5J197_t1hiRZWl8nyCx-kPsUcfl_Zo/s320/usperiph.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjrReOaamLTaideOJb8O58lfWNrnJeBfxlsIZGocM2BYK8VAW36M9rV7IWb3bpVkjmS0uVKZ7UxBWo4czbJKmxKeXJxxXIhELsQyxQKQAh2kHlgYOp1mahjPwK8uPSelBrO6Tb-aQ1ZJKtXD9GpFIJpHqS95Tdps5J197_t1hiRZWl8nyCx-kPsUcfl_Zo/s2160/usperiph.jpg)

When the Tomy Tutor came to American shores at Summer CES '83, the domestic American demonstration cartridge made some notable changes (besides the language). The major difference was no more interpolating "motherboard" — devices all connected directly, somehow, to the Tutor. Besides cartridges, joy controllers and the new joystick, three of the other devices (the voice synthesizer, tape recorder and line printer) remained, but the acoustic coupler did not. Tomy did plan to rebadge a modified TI Peripheral Expansion Box as the "TI Adapter," and some sort of modem or serial port might have been available for it. However, I'm only speculating since the exact features of the TI Adapter never appeared in Tomy advertising, despite the fact that [various mockups of it and the other devices](http://www.floodgap.com/retrobits/tomy/purcell.html) did. Of these devices, only the joystick, joy controllers and data recorder shipped, and Tomy lost so much money on the Tutor that the computer and subsequent peripherals under development were hastily cancelled in early 1984. Even in Japan where the Pyuuta itself was reasonably successful, its two English-only successors were not, causing its own peripheral set to be likewise abandoned before Tomy gave up completely there as well in 1985.

While there's obviously no way to know exactly how the acoustic coupler was implemented, we're taking a much more economical approach in this project by shunting much of the work to software which will manually "bang bits" back and forth over the serial link — the single extra chip we'll end up using just routes signals. (Though do keep the voice synthesizer in mind, because even though it was unreleased, it turns out to have a critical role in this project.) For this article we're even going to do the most difficult type of bitbanging, a full-duplex asynchronous terminal with simultaneous send and receive. If you have the luxury of waiting on your bits with a half-duplex connection, or merely handling one side of the transaction like a send-only or receive-only routine, bitbanging becomes considerably easier because you don't have to walk and chew gum at the same time. In fact, we've already written several examples before on this blog, such as this [9600bps transmit routine for the KIM-1 and a DECtalk](https://oldvcr.blogspot.com/2023/05/the-kim-1-that-sounds-like-stephen.html), or this [19200bps receive routine for the Scriptovision Super Micro Script](https://oldvcr.blogspot.com/2026/02/the-scriptovision-super-micro-script.html). But when you're handling _both_ sides at once, timing becomes substantially more critical because your send and receive phases are rarely in sync, and timing can be tricky to fine-tune because naïvely adjusting one side could affect the other.

The reason it's worth us doing this hard part first is because if we can get this to work, or at least work most of the time, we've simultaneously proven a more limited application like a fast file receiver is totally feasible — if we can do full-duplex, then we can definitely do half-duplex. What we want from this project is to prove this simple means of connection works and with the right software can do something useful.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiDm3OdXZ8Y4dfIwS52TDjvFbiUQP4ryzPSIFqu3KjdpVgDLefCX_rOhA3pJ2F4Ef59tu23gzpyX9usAwVjjG6px7UczAr10puepdctaOkJz7J0PpecwYRcHTF2laR02hBRlt8_fAltmmCyBCkmV_DK5cK6o-F0bfCq15Wr1WjjPBo5q6oPjWiihxeP/s320/serial.png)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiDm3OdXZ8Y4dfIwS52TDjvFbiUQP4ryzPSIFqu3KjdpVgDLefCX_rOhA3pJ2F4Ef59tu23gzpyX9usAwVjjG6px7UczAr10puepdctaOkJz7J0PpecwYRcHTF2laR02hBRlt8_fAltmmCyBCkmV_DK5cK6o-F0bfCq15Wr1WjjPBo5q6oPjWiihxeP/s1800/serial.png)

First a brief review of serial communications. This diagram is an idealized representation of how a byte is sent under the most common "8N1" scheme, i.e., eight data bits, no parity bit and one stop bit. (Note that the grey mark, space and clock lines are aligned on the black lines; I just offset them slightly for visibility.)

The normal state of the serial line between bytes is high ( _mark_). The receiver runs at some multiple of the selected baud rate, often eight or sixteen times on modern UART chips, watching for the line to go low ( _space_) to indicate the start of a new byte ( _start bit_). Eight bits follow clocked out at the agreed rate, from least significant to most significant; the receiver samples the line at intervals of the baud rate starting from when it first saw the start bit. Transmission terminates with the line returning to high for at least one bit's time ( _stop bit_), though it can remain high for an arbitrarily long period after that. Fortunately the protocol is generally self-synchronizing as long as your stop bits are long enough.

Typically this process is handled for you by a UART or ACIA chip, where you just program the rate and parameters, but the Tutor has absolutely _no_ hardware to support anything like this. We can do it in software, though it goes without saying that serial bitbanging requires fairly precise timing. We need to be accurate about the interval to send or receive any single bit _and_ when within that bit time we do our work. And, of course, the Tomy Tutor has its own specific attributes that make this already tricky task a bit more complicated.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEh8H-ew_hDQKIhHRpFWEvVB1CAii9mxv-L9-g3V_yG85pL0Cd49qW7YJKvArJxGrEIwOGe8BpbMNm3XwKnxa-GyEsRX1yW4AVReuGxPoI33-oeqYh3k0jnqJG3h5VCA6tpeUBFp_v7FCoxlie9yki70XVEdWeZTrX4l0mfN77FEJg0ZxQPZyEM_r4X2gsY/s320/ss-0.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEh8H-ew_hDQKIhHRpFWEvVB1CAii9mxv-L9-g3V_yG85pL0Cd49qW7YJKvArJxGrEIwOGe8BpbMNm3XwKnxa-GyEsRX1yW4AVReuGxPoI33-oeqYh3k0jnqJG3h5VCA6tpeUBFp_v7FCoxlie9yki70XVEdWeZTrX4l0mfN77FEJg0ZxQPZyEM_r4X2gsY/s2560/ss-0.jpg)

The first is the complexity in counting CPU cycles. The Tomy Tutor has a TMS9995 CPU, a refinement of the Texas Instruments 99/4A's TMS9900 CPU, ultimately derived from the TI 990 minicomputer. Both CPUs are fairly complex pieces of silicon for the era with a substantial amount of microprogramming. Although counting machine cycles per instruction on the 9995 is not impossible, it's much harder than simpler ones like, say, the 6502 or 6800, or even the Z80: cycle count depends not only on the instruction itself and its addressing mode(s), but also where the pieces of the instruction are (external memory or the CPU's internal RAM), where its operands are, and any wait states that got inserted. On top of that, we must account for execution changes due to its prefetch, where the CPU can be writing out the previous instruction's results at the same time it starts decoding the next one (a hazard for self-modifying code).

The second is the Tutor's small amount of directly addressible RAM — just 256 bytes. This RAM is entirely internal to the TMS 9995 and we don't even get all of it because four bytes are allocated to the non-maskable interrupt (NMI) vector. Like its cousin Texas Instruments home computers (the Tutor is in fact closest to the TI 99/8), its advertised "16K" of memory actually refers to the _video_ memory completely controlled by the TMS9918A VDP, which is only accessible to the CPU in a serial fashion through two memory-mapped ports. That means screen updates are rather slower than systems like Commodores or Ataris where screen memory is directly manipulable by both the processor and the video chip, nor do we have enough CPU-addressable memory to do any meaningful sort of buffering. (Note from the future: in fact, merely clearing the screen will take more than one bit time, so we'll have to do some fancy footwork to not miss our marks, and things like scrolling up the display are even slower because you have to read it out first.) Regardless, we obviously need to show text and do basic screen updates, and we'll end up consuming a substantial part of our available time slice doing so, which reduces available time for reading and writing the actual bits.

The third is the poorly documented Tomy BIOS, though in fairness Tomy didn't intend for users to run machine code directly, so officially the internal operating system was never supposed to offer any programmer conveniences. There's no periodic keyscan, for example, so we have to do that ourselves to get a key — even more work per bit time — and Tomy's ROM routines for reading the keyboard suck anyway (bad debounce and no n-key rollover even though the hardware is absolutely capable of it). Our program will end up relying on only a small portion of the Tomy BIOS for a very specific purpose, to be discussed in just a moment.

The fourth is its inconvenient 10.7386363MHz (i.e., 945/88) master crystal, from which all other clocks are derived: the 3.5795454 NTSC colourburst subcarrier frequency by dividing it by three (315/88), and the 2.684659090 CPU clock by dividing it by four (945/352). This crystal can't be turned into any standard bit rate with an integer divisor, which is why crystals like 1.8432MHz, 3.6864MHz or 4.9152MHz are preferred in serial applications. For example, the bit time for a 19.2kbps serial link can be generated exactly by dividing a 4.9152MHz oscillator by 256, or using a smaller factor to sample more often (UARTs commonly sample 16 times per bit time, so for this speed we need only divide the frequency by 16). In this case, given our video-specific clock rate, we _know_ our bit times will never be exact even with a perfect cycle count, and we _must_ sample the line regularly since we will inevitably go in and out of sync.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEi9nhOAOyzKIPbDAXxM-KVgxphkLh6FomLFpkbrnKeq3saRcWx1eaKtH6QXsD52kYvvoCtPA6GulgKoYQa4uWgnpY_wQNPaCSqLB33B5Q_JxR7P_aj1vmJ3yXQc82Wt2PwXevj8W7HW8CQND5yS71KjB1KM3iZLAQn95yhhDXrAKqVwGTvpanYigV4MDFc/s320/9995.png)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEi9nhOAOyzKIPbDAXxM-KVgxphkLh6FomLFpkbrnKeq3saRcWx1eaKtH6QXsD52kYvvoCtPA6GulgKoYQa4uWgnpY_wQNPaCSqLB33B5Q_JxR7P_aj1vmJ3yXQc82Wt2PwXevj8W7HW8CQND5yS71KjB1KM3iZLAQn95yhhDXrAKqVwGTvpanYigV4MDFc/s3934/9995.png)

When your own clock speed is unhelpful, an alternative way to ensure proper bit timing might be a periodic interrupt from a more precise source. On the Commodore 64, for example, the Kernal's "mock 6551 ACIA" implementation is driven by regular NMIs generated by one of the on-board CIA I/O chips. Unfortunately, even if we _could_ trigger such an IRQ on the Tomy, we don't control any of its interrupt vectors — with the exception of the NMI vector, the vectors themselves and all their service routines are in low memory in the Tomy BIOS ROM — nor do they call out through a modifiable RAM vector like, say, the C64. Although the NMI vector _is_ in the 9995's internal RAM, a quick probe with your multimeter will show the Tutor CPU's NMI pin is disabled by wiring it straight to +5V, so on an unmodified machine there's no way to generate one anyway. (At least we get those four bytes back!)

Parenthetically, doing this project the "right way" (i.e., in hardware) is no picnic either. The Tutor has an I/O expansion connector you could hook up a board to and with some handwavy glue logic map an ACIA or UART into the CPU's addressing space. There's even a free IRQ line for this on the connector, namely INT1 (INT4 is for the tape recorder), which the Tomy BIOS doesn't otherwise use. However, we don't control this interrupt's service routine either which by default ... resets the computer, so to make this at all functional, you'd _also_ have to map out the Tomy BIOS and replace it with your own. That's absolutely possible and such devices exist, like the BASIC-1 upgrade for the original Tomy Pyuuta, but it turns what was supposed to be a simple project into a bigger undertaking. Potentially you could run a line to the NMI pin of the 9995 instead, but this will require internal modifications to a soldered-in CPU, something we'd like to avoid.

An software alternative might be to busy-wait on a clock source and synchronize to that, but the Tutor has no discrete clock or I/O chips that might contain one. However, there is a feature of the 9995 _itself_ that might work: its internal decrementer, an on-board peripheral which can be programmed to act as a timer or event counter. Although the decrementer generates an internal IRQ of its own, and as we mentioned before its vector and service routine are likewise immutable in ROM, it turns out the ROM routine it triggers can be manipulated — and _that_ is what makes this hack possible.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEj42HwDOgX04dy5ZuBU7STtdn87n0JblkWsYKalyDaEMz2j4o2Qj1vrbre77OgHXy0lTUp9TDk6Svnj0Ow7FXrMT5c8NO1lnBXDqjyJEYo7PXj93Dhk3rW2qgX-dJUc_RXpvA9fltoK-LBSuiNCxCj65AMDVfXgGGWIR5ubosODqN1O0OfAghIaiDtlb28/s320/9995mmap.png)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEj42HwDOgX04dy5ZuBU7STtdn87n0JblkWsYKalyDaEMz2j4o2Qj1vrbre77OgHXy0lTUp9TDk6Svnj0Ow7FXrMT5c8NO1lnBXDqjyJEYo7PXj93Dhk3rW2qgX-dJUc_RXpvA9fltoK-LBSuiNCxCj65AMDVfXgGGWIR5ubosODqN1O0OfAghIaiDtlb28/s3145/9995mmap.png)

Recall from our previous discussion on 9900/9995 assembly language that the 9900 family keeps almost all of its so-called "registers" (i.e., R0-R15) in RAM. Only the program counter, status word and workspace pointer (PC, ST and WP) are true registers, with the workspace pointer being the memory address where the "R" registers are presently located. The WP may be changed at will, allowing for things like fast context switches and subroutine calls, and in a fashion not unlike the later concept of register windows. The TI 99/4A has a small scratchpad RAM at $8300 for this purpose, but the Tutor just uses the 9995's own internal RAM, which is mapped to $f000-$f0fb (and $fffc-$ffff).

The decrementer word lives at $fffa and is internal to the 9995. We'll get to how the OS sets it up shortly, but in timer mode the word is counted down by one every four clock cycles, after which an IRQ is fired when it gets to zero and the counter word resets anew. 9900 family CPUs have multiple interrupt levels. When an interrupt other than an NMI occurs — the reset vector is considered a "level zero" interrupt and is handled the same way — the 9995 fetches that vector from its location in low memory, which on the Tutor is ROM from $0000 all the way to $c000. (The topmost 16K from $8000 to $c000 is bank-switched with the cartridge ROM, if present.) 9900/9995 interrupt vectors are four-byte, providing a new PC but also a new WP so that the current registers are not overwritten by the interrupt service routine. The full set of vectors in the Tomy BIOS show these service routines only store registers from $f07a up, though some higher locations are used explicitly.

In this case, the decrementer is considered a level three interrupt with its vector at $0008, which in the standard Tomy BIOS has a PC of $1814 and a WP of $f0c0. Here's that routine with my annotations.

```
1814: 0300 0000          LIMI @>0000           ; IRQs off
1818: 058C               INC R12               ; tick up R12
181A: 028C 2EE0          CI R12, >2EE0         ; if over >2EE0, tick up R11
181E: 1A02               JL >1824
1820: 04CC               CLR R12
1822: 058B               INC R11
1824: D220 F0F3          MOVB @>F0F3, R8       ; check "something"
1828: 0A78               SLA R8, 7
182A: 1703               JNC >1832             ; branch out of routine
182C: 0300 0004          LIMI @>0004           ; otherwise IRQs on
1830: 0380               RTWP                  ; and exit

```

The Tomy BIOS needs a free-running timer just as much as we do, so it uses this decrementer interrupt service routine for pretty much any asynchronously timed task, e.g., flashing the cursor, key repeat, background system sounds in the menu and GBASIC, etc. It starts by turning off further interrupts using the "mask" (actually an upper bound on the interrupt levels allowed to fire, not a bitmask), ticks up a register, checks if it exceeds a maximum value, ticks up another register if it does, then checks "something" in the upper range of internal RAM that the Tomy OS uses for non-register storage (likely a flag or accumulated time, depending on the situation). If that condition is satisfied, it branches out of the routine for new code. If not, it turns interrupts back on and exits the service routine, with the `RTWP` instruction restoring PC, ST and WP from their temporary storage places in R13-R15.

Since we know where this routine will be depositing its registers (from its vector), and we know how to keep it from branching away, this can now be our clock source to busywait upon. We put $ffff at $f0f3 so that the shift at $1824/8 will always set carry and short out the test at $182a, then zero $f0d8 to short out the test at $181a/e, which in this routine is referenced by R12 ($f0c0 plus 12 16-bit words is $f0d8). When the decrementer fires, this routine will increment R12 from zero to one, fail the test at $181e, then set carry with the shift and fail the next test at $182a, and then consequently exit. Meanwhile, in our code we busy-watch R12's memory location until it ticks up, at which point we set it back to zero, and continue on knowing we're at the beginning of the next time slice.

The decrementer mode is set through its internal flag register, but instead of conventional memory-mapped I/O this register is in fact mapped into the 9995's _CRU_ space. The Communications Register Unit, which is also present on the 9900, generates what is in effect a parallel "address space" for bit-serial communications. In practise the CRU is used for GPIO, multiplexing the I/O address over the address lines which serve as 32,768 "wires" to single-bit external devices. A single pin (CRUOUT) shared with the address bus is used for output, a single pin (CRUIN) is used for input, and one more (CRUCLK) for clocking signals. We'll have a lot more to say about the CRU, but like the 9995's memory address space, the 9995 CRU's addressing space also has reserved locations and the flag register is one of them. Its location in CRU-space is $1ee0, which means we can use a disassembly to find the ROM routine that configures the decrementer by looking for this specific address. The CRU address is always specified in R12.

```
% grep -i 'LI R12, >1EE0' tutor_disassembly.txt
15BC: 020C 1EE0          LI R12, >1EE0
26DA: 020C 1EE0          LI R12, >1EE0
2982: 020C 1EE0          LI R12, >1EE0
29D0: 020C 1EE0          LI R12, >1EE0
8DD0: 020C 1EE0          LI R12, >1EE0
8E70: 020C 1EE0          LI R12, >1EE0
8FC2: 020C 1EE0          LI R12, >1EE0

```

The first result turns out to be entirely suitable for our purposes, so we'll just use that. Here's that complete subroutine, with my annotations.

```
15B8: 0300 0000          LIMI @>0000           ; IRQs off
15BC: 020C 1EE0          LI R12, >1EE0         ; change FLAG registers
                                               ; (CRU >1EE0)
15C0: 1E00               SBZ >00               ; decrementer to timer mode
15C2: 1E01               SBZ >01               ; disable decrementer
15C4: C803 FFFA          MOV R3, @>FFFA        ; store to decrementer from r3
15C8: 1D01               SBO >01               ; enable decrementer
15CA: 0300 0004          LIMI @>0004           ; decrementer IRQ on
15CE: 04E0 F0D8          CLR @>F0D8            ; clear image of r12
15D2: 045B               B *R11

```

When called, it turns off interrupts, sets the decrementer to timer mode and turns it off, loads the new countdown value into the decrementer word, then turns the decrementer and its IRQ back on. Notice it also clears the future R12's location for us, and then exits (R11 is the link register). In fact, this routine is used so often that it has an entry in the BIOS' jump table (

```
026C: 0460 15B8          B @>15B8

```

), with a number of call sites:

```
% grep -i 'BL @>026C' tutor_disassembly.txt
02B8: 06A0 026C          BL @>026C
2964: 06A0 026C          BL @>026C
29AA: 06A0 026C          BL @>026C
2A26: 06A0 026C          BL @>026C
8E64: 06A0 026C          BL @>026C
8F54: 06A0 026C          BL @>026C
8F9C: 06A0 026C          BL @>026C

```

... so we'll call through the same vector too.

Do note the decrementer doesn't solve _all_ our problems. Since it counts an integer multiple (i.e., four) of discrete clock cycles, we have to be mindful that we'll go constantly in and out of synchronization because, as above, our clock speed can't be divided by any integer to generate a standard bit rate. On the other hand, we'll no longer need to worry about counting a precise number of clock cycles as the CPU can now do that for us.

Using our divided clock crystal frequency, the decrementer value is calculated by (945'000'000/(352\*4\*speed)), or 945M/(1408\*speed). This computation will inevitably yield a non-integral number for all standard bit rates, but if we take the integer portion we end up sampling only a little bit faster, which is generally okay as long as we never do it slower. The largest value that can be stored in the 16-bit decrementer word is of course 65,535, which solving for bitrate at the Tutor's clock speed would be about 10.24 baud, or a maximum time interval of 97.64 milliseconds. Similarly, the smallest value of 1, solving again for bitrate, would be 671,164.77272 bps, though of course we could never clock in a bit in just four machine cycles.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjJLHCpAnFDl-GWIe-yk7s3Lks6AVrkVyRYe_o7CCa80_RXpqCFC_3zBvscnVAAT3M4EK0dCjl07ZF1sEL-40b3f3tMcnuCenlY5GAQGju8RnO8iY34lepVq8dfVkELzZi9Z5_Hi3Bb_jMznkam-eu94boLgPP1sbiucse95eHt5P6M1at7gBJSZGFwJBs/s320/PXL_20261113_172034370~2.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjJLHCpAnFDl-GWIe-yk7s3Lks6AVrkVyRYe_o7CCa80_RXpqCFC_3zBvscnVAAT3M4EK0dCjl07ZF1sEL-40b3f3tMcnuCenlY5GAQGju8RnO8iY34lepVq8dfVkELzZi9Z5_Hi3Bb_jMznkam-eu94boLgPP1sbiucse95eHt5P6M1at7gBJSZGFwJBs/s4080/PXL_20261113_172034370~2.jpg)

This was enough for me to build a simple breakout interface on perfboard. The Tomy cassette cable is a 5-pin DIN terminating in two 1/8" TRS jacks, one for tape output and one for tape input. This breakout board just routes signals from the 1/8" jacks to pin headers for transmit, receive and ground, and I also added an Adafruit FT232H (hi guys!) in case I wanted to do any analysis of the signals. The pin headers then attach to something like an HW-597 or similar USB-to-TTL dongle for the serial link, since the Tutor uses TTL voltages both internally and on the cassette port.

After that it was time for a first draft of the software, which I wrote by hacking [our previous Tello World example](https://github.com/classilla/tello) into a simple receive test, using the 40-column version. Superficial disassembly of the Tomy BIOS had long ago been made, which was enough to implement early emulators like TutorEm and subsequently the modern MAME driver, and MAME also has support for an emulated Data Recorder. From this disassembly work it was believed that there are soft switches in the _CPU_ addressing space for setting mark and space on the cassette output line (any memory access to $ee20 and $ee00 — note from the future: read on for which actually does which), and _CRU_ registers for reading the keyboard (CRU $ec00-$ec7e) and reading the tape input level (CRU $ed00). The Tutor uses a strictly digital tape system — it's all pulses, not different frequencies.

Initially I wasn't sure how fast it could run, but 300bps is in my view the slowest practical serial speed on modern systems and I was confident at least that much was achievable. I accordingly hacked the Tomy Tutor MAME driver to redirect the tape output over an emulated RS-232 transmit line at that speed, and likewise to fetch the CRU tape level from the receive line. Recall from [our Scriptovision Super Micro Script driver](https://oldvcr.blogspot.com/2026/02/the-scriptovision-super-micro-script.html) that you can make a single-driver MAME with something like

```
% make SUBTARGET=stutor SOURCES=tomy/tutor.cpp REGENIE=1 -j8

```

which builds a Tomy Tutor-only MAME. We'll next need an emulated serial source. You could run a shell on port 4444 with something like

```
% socat TCP-LISTEN:4444,fork EXEC:"/bin/tcsh -l",pty,ctty,stderr,sigint,sane

```

but I wasn't even sure that I could receive _any_ character, so I decided to test with a repeated "U" character, which is byte 85 in ASCII, or in binary `01010101`.

```
% cat testu.csh
#!/bin/csh -f
top:
echo -n 'U'
sleep 2
goto top
% socat TCP-LISTEN:4444,fork EXEC:"./testu.csh",pty,ctty,stderr,sigint,sane

```

Finally, to start the single-driver MAME using our custom ROM (here `~/src/ttrans/ttrans.rom`) connected to that TCP port,

```
./stutor tutor -cart ~/src/ttrans/ttrans.rom -rs232 null_modem -bitb socket.127.0.0.1:4444

```

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhJ0_zIGyETGH3oHQau-QPpuQkcYfM3WWQ6LU6dbGD5BnBR2aEziSJy8EufHwXQQi-nvB37J6ZFXsCGuLSVFyZLzpi6ms7RnVLR_y47QIX7x7KVMQUHmFqSYvG8gqigYaSo0rluoigCnMu5oxNK4t7KoHQYgptAJ39eOE0nhrn8jL-31CD1SYwoY8Bqzow/s320/mame-0.png)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhJ0_zIGyETGH3oHQau-QPpuQkcYfM3WWQ6LU6dbGD5BnBR2aEziSJy8EufHwXQQi-nvB37J6ZFXsCGuLSVFyZLzpi6ms7RnVLR_y47QIX7x7KVMQUHmFqSYvG8gqigYaSo0rluoigCnMu5oxNK4t7KoHQYgptAJ39eOE0nhrn8jL-31CD1SYwoY8Bqzow/s3360/mame-0.png)

And here we are. For our decrementer value, 945M/(1408\*300) rounded down is 2237 ticks — 0.0097% faster than the proper rate, mind you, but still close enough. Unfortunately, if we simple-mindedly sample only every 2237 ticks, we'll miss transitions occurring in the middle of the bit time, and consequently mangle a lot of characters.

To reduce this risk, I used a value of 1118 (i.e., 600bps), interleaving a skeletal send routine with an independent receive routine so they could be at different phases of a byte, and bouncing back and forth thus puts the send at the beginning of a total 300bps bit time and the receive in the middle of it. I still got a duff character every now and then, but it basically worked. With the skeleton operating, I lastly modified its send routine to also send a U, which also seemed to come through great. It was time to try it on the real thing.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgF21SBC96AWdp1EjBGaZEsnuqJGTi5N6esy-lRMcaSeNW1u_s4YL-D_yC6XjDjzwuaoeTuPNcm5bhAmCxfiIp3JrbCIXzDsuwgWbMAeHKzapkMsUFMfvnb9cxSOozQjffV3zwUlRXgDGyd8qOIAD7THw5HpIH3epEAQh_4jo9r4bS60KFECWRRMiXAxU8/s320/PXL_20260403_162304531.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgF21SBC96AWdp1EjBGaZEsnuqJGTi5N6esy-lRMcaSeNW1u_s4YL-D_yC6XjDjzwuaoeTuPNcm5bhAmCxfiIp3JrbCIXzDsuwgWbMAeHKzapkMsUFMfvnb9cxSOozQjffV3zwUlRXgDGyd8qOIAD7THw5HpIH3epEAQh_4jo9r4bS60KFECWRRMiXAxU8/s4080/PXL_20260403_162304531.jpg)

Jim "Ksarul" Fetzner is another long-time Tutor collector who put together his own cartridge circuit boards. For Tello World I turned it into a "cartridge" by reflashing the flash ROM of one of my multicarts, but subsequently I got a few of his boards printed up for testing at PCBWay before all this tariff nonsense and decided to use one here. I took the EPROM off this one and hooked it up to my ROM simulator, connected a real USB-to-TTL serial dongle at 300bps, and started firing U characters at it.

The cartridge code ran, but nothing appeared. My "U" sender seemed to be working in the other direction, so I was pretty sure the timing was correct, but adding some debugging code showed that the sensed level of the receive line was always high.

CRU bits are accessed with special instructions and I wondered if I had simulated the signal wrong in MAME. What finally broke the log jam was a look at some [partial schematics](https://web.archive.org/web/20130718100308/http://www43.tok2.com/home/cmpslv/Pyuuta/EnrPt.htm) hand-drawn for the Pyuuta and some kind technical advice [from Stuart Connor](http://www.stuartconner.me.uk/), an exceptionally knowledgeable individual about interfacing to the TMS9995.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhN14LpnOD0SLzY8anSKzfxjdijnzRV4N_4VcO3kHg2QB7fxXWMLqIFCcJXInnNa1CYb7PF6DgChvoW27K9DPE4WQ_L_QvjOXeIKOCd_Q1gmLuOyHv7VIQu2eHniUA4QG9mpMMV3AYET2MGtX4mrphti_9Gy1Z1jl8w3WTkgYo3bPXu9XYZT3AYLUKxApE/s320/pyuutaschem.png)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhN14LpnOD0SLzY8anSKzfxjdijnzRV4N_4VcO3kHg2QB7fxXWMLqIFCcJXInnNa1CYb7PF6DgChvoW27K9DPE4WQ_L_QvjOXeIKOCd_Q1gmLuOyHv7VIQu2eHniUA4QG9mpMMV3AYET2MGtX4mrphti_9Gy1Z1jl8w3WTkgYo3bPXu9XYZT3AYLUKxApE/s2550/pyuutaschem.png)

On that schematic, Stuart noticed that the 74LS138 at position B6 on the Pyuuta mainboard, one of the address decoders, had a latch set up between two gates of a 74LS00 on pins 10 and 11. This 74LS138 decodes the $ee00 range in _CPU_ space based on the input address lines, and indeed the tape output softswitches at $ee00 and $ee20 are implemented with a two-gate 74LS00 latch of their own. (Another set at $ee40/$ee60 uses an explicit flipflop to control whether interrupt 4, which the BIOS uses for tape read timing, is enabled or not.) The pin 10/11 latch, counting the pins, maps to $ee80 and $eea0. Remember that although there is only one CRU input pin, both the keyboard _and_ the cassette are read through the CRU. Tracing it out, he suspected this latch effectively selects whether the keyboard or the cassette output is connected to the processor CRUIN line. And he was right! Accessing this newly discovered softswitch at $ee80 turned on the cassette input and finally the bit data was visible. $eea0 then re-enabled the keyboard.

I could now receive characters, but I then noticed that "U" was the _only_ character I could actually _send_. It turns out that the MAME driver is wrong: $ee00 is mark and $ee20 is space. Or, rather, it's wrong as to what actually comes out on the port, because $ee00 gives you a TTL high value and $ee20 gives you a TTL low. But since U is `01010101`, sending a couple sequences of `10101010` could get framed that way if we paused between them (since we would get multiple spaces instead of marks).

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgdVruhLTp-3UW303v7fbS-DPfRK7efk7dC_iR9SAF68hG7vrj8bPm-I3H57t3spBh8yt2qYpCV-LQNfzmDZW72AvkDUnjtraSf6euDDuJgxtWZiwQuhLxCQj0W-S22yh1O6PzGFvpkENraftOfR3x0i42gClHVOOCoq2uGqYxTdzRxsBC2XHt7arMxqxA/s320/PXL_20250809_230700173.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgdVruhLTp-3UW303v7fbS-DPfRK7efk7dC_iR9SAF68hG7vrj8bPm-I3H57t3spBh8yt2qYpCV-LQNfzmDZW72AvkDUnjtraSf6euDDuJgxtWZiwQuhLxCQj0W-S22yh1O6PzGFvpkENraftOfR3x0i42gClHVOOCoq2uGqYxTdzRxsBC2XHt7arMxqxA/s4080/PXL_20250809_230700173.jpg)

With those corrections I could get characters going back and forth, though I had to modify Tello World further: the linear search used to turn a 64-bit keyscan into an ASCII value sometimes took too much of the timeslice, so given that only one key bit must eventually be set (because there's one bit per key), I reworked the keyboard read routine to count leading zeroes on the 64-bit keyscan instead and used that leading zero count as an index into an ASCII table. That eliminated the linear search completely and could now read the keyboard in near-constant time.

The new arrangement worked on the real machine as well, at least part of the time. However, although we'd expect to get a bad character now and then from our known synchronization issues (something I did indeed observe in emulation), on the real machine it would also intermittently read random spurts of multiple garbage characters between normal ones. Initially I thought the timing had been fouled by unexpected tape interrupts on INT4, but flipping the softswitch addresses around for INT4 like I did for mark/space didn't make any difference. Similarly, I also pondered if I was hitting a timing edge case somewhere, but introducing increasing amounts of intercharacter delay didn't correct it either.


To see if it was a hardware fault, I tried the build on all three American Tomy Tutors I have here, including my original one. Although my original had the least amount of noise (the "beater" test units had more), it still spewed garbage characters on receive now and then as well.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiTRMFFzYEM4no638OdaBE10qZTE4Wvct5YzeAd5SDQaXBWySueIiKUmh-CE6o8I6jqKqblU9Vx4p_eXBSWm2aBVPqYUZ5SPBjeJ-sIUzeTPwcXyl2oEyO7p0KwJ-CQ-BawGaNG9jO3G_KKNSdZC-GgsnTW41rUNi1Dm3-UffR3rtA9EXN1q1sJ8DztEOk/s320/PXL_20251229_060651449.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiTRMFFzYEM4no638OdaBE10qZTE4Wvct5YzeAd5SDQaXBWySueIiKUmh-CE6o8I6jqKqblU9Vx4p_eXBSWm2aBVPqYUZ5SPBjeJ-sIUzeTPwcXyl2oEyO7p0KwJ-CQ-BawGaNG9jO3G_KKNSdZC-GgsnTW41rUNi1Dm3-UffR3rtA9EXN1q1sJ8DztEOk/s4080/PXL_20251229_060651449.jpg)

I even cracked the case open on one of the beaters, traced things back from the cassette port with a continuity tester and ran probes closer to the chips to see if there was some bad component in between that was causing a noisy read. It didn't break anything, but it didn't make any noticeable difference either and I couldn't find anything wrong with my code.

My current working theory is that the unavoidable constant switching back and forth of CRUIN between keyboard and cassette seems to introduce transients in the system which get picked up as data. After all, the Tutor was a very cheaply made computer, and the existing design was probably just good enough for loading from the Data Recorder, which doesn't need to constantly poll the keyboard as we do. That's something emulation just doesn't easily model. Eventually I decided I'd have to use the I/O port after all, and put the project away for several months while I considered how I could build something small to connect to it yet still use the decrementer trick to avoid having to swap out the BIOS.

And then I found something in the closet.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiDYdlYUx3Bh7FghprsQFJcL0WciD-hji1AbZ43Ta8p9j_RCVFYuV5n6sQt9uDYZNsB_NdsOjOekaAYUcQS0woy6pk7NtEb1pIPrunmrspd-RdgFN4VSP3OwPFQ-wt1-BvePPbZH7m771SSW9pOQLCZ3RWoGAYrUqCe-p_GheMbmMx29_3Ch5lOus_wvds/s320/PXL_20250831_032028012.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiDYdlYUx3Bh7FghprsQFJcL0WciD-hji1AbZ43Ta8p9j_RCVFYuV5n6sQt9uDYZNsB_NdsOjOekaAYUcQS0woy6pk7NtEb1pIPrunmrspd-RdgFN4VSP3OwPFQ-wt1-BvePPbZH7m771SSW9pOQLCZ3RWoGAYrUqCe-p_GheMbmMx29_3Ch5lOus_wvds/s4080/PXL_20250831_032028012.jpg)

Here's why I need to do inventory more often — this is nothing less than a real handwritten "whiteprint" schematic of the Tomy Tutor (i.e., reproduced by the diazotype process, as opposed to a classic blueprint done on the cyanotype process), on real diazonium-coated paper, and without a doubt originating from Tomy themselves. It was in an envelope with some copies of the Tomy Tutor User Club newsletter I'd been sent in 2013, but I don't remember having it or seeing it when I looked at the newsletters back then. Diazo whiteprints are prone to fading with prolonged exposure to UV light, but this one had only seen the inside of a manila envelope for over a decade, so it was absolutely still legible.

In with the schematic was a letter from Eugene Dinovo, who ran the TTUC users' group until it wound down around 1985. TTUC's mailing address was in Sepulveda, in the Los Angeles west San Fernando Valley. Gene and I have corresponded intermittently over the years and I reached out to him to see if he recalled where it came from. Although Gene doesn't have any Tomy documents anymore himself (he upgraded shortly thereafter to an IBM PCjr), he does recall contacts among some of Tomy's representatives, then based at their 1980's headquarters at 901 E. 223rd St, Carson, also in the L.A. area. The letter makes reference to these contacts, who told him unequivocally (there is no date but other references place it from late 1984) that Tomy was exiting the computer business completely. Most likely the schematics were given to him by one of those same contacts, and then got to the person I received it from. Tomy [no longer has an office](https://us.tomy.com/locations/) in California.


[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhkBJJ6Bzn2JUP48K-_lVTMvZTWe520uooQmKTZ2nVWH-MKg-PsdYa2ODnDVHsu5qMbg28klkYCsUaFgzPmI7HHSOULRoxZnrL2BXZ5QQIstEq6aAwDj3wwcBs_7P-mATsHyNKf8XPLj1HDX8eIdwrGdaYWqOLkidbSd6F-Y99GLrIzRfc7rNraSS4qGaM/s320/PXL_20250831_035107099.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhkBJJ6Bzn2JUP48K-_lVTMvZTWe520uooQmKTZ2nVWH-MKg-PsdYa2ODnDVHsu5qMbg28klkYCsUaFgzPmI7HHSOULRoxZnrL2BXZ5QQIstEq6aAwDj3wwcBs_7P-mATsHyNKf8XPLj1HDX8eIdwrGdaYWqOLkidbSd6F-Y99GLrIzRfc7rNraSS4qGaM/s4080/PXL_20250831_035107099.jpg)

Since the paper schematic was fragile and difficult to work with without causing wrinkles or tears, and I wanted to minimize its exposure to light as much as possible, I carefully scanned the sheet segment by segment with my Canon flatbed scanner, put the schematic back in a double envelope, and then labouriously lined the slices up and stitched them all together in Krita.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgii-Mh0nwxz1YfZobwNticd24OlYk2O40CNQ89AO35OGx7F02QMjbCxvzfg8c7pNo15ml1XHXrlhvkmB-x4ACNJWfe7-uX7Ahs7gYy8VnrUsSjsYcjnc_0yGLB_HwnQXgNCRwMKAeh-n01ox3XSm0ZZ_BpHBiBceEyoxfOe_ATccunnKGSXJo-nxI451Y/s320/schem-oldvcr.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgii-Mh0nwxz1YfZobwNticd24OlYk2O40CNQ89AO35OGx7F02QMjbCxvzfg8c7pNo15ml1XHXrlhvkmB-x4ACNJWfe7-uX7Ahs7gYy8VnrUsSjsYcjnc_0yGLB_HwnQXgNCRwMKAeh-n01ox3XSm0ZZ_BpHBiBceEyoxfOe_ATccunnKGSXJo-nxI451Y/s2500/schem-oldvcr.jpg)

This is a reduced version (I have posted a larger composite to the [Floodgap Little Orphan](http://www.floodgap.com/retrobits/tomy/) site, please don't rip off my hard work putting this together) but I'll show important pieces at higher resolution. Although the small amount of companion text on it is written in Japanese, which I'll translate, the chips and wiring are fortunately labeled in English.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjy5KcplEHUrgcPsIc-LMiA6fw3OO-x-60jH25zXBkaPwrlf0fITNrVXTvIKAAVbkQwSfaXYzcTXt939E8-6rv9mPtWtkMJ0AMwZRIs3OdNwaUqZkd9KXHImqjeZqw_YbGm153Pvblr7BUas5HY1FSu7iVMjlf0Igt1cN-ciO6g6YXC8L1PRm38gIKM5oo/s320/schem-legend.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjy5KcplEHUrgcPsIc-LMiA6fw3OO-x-60jH25zXBkaPwrlf0fITNrVXTvIKAAVbkQwSfaXYzcTXt939E8-6rv9mPtWtkMJ0AMwZRIs3OdNwaUqZkd9KXHImqjeZqw_YbGm153Pvblr7BUas5HY1FSu7iVMjlf0Igt1cN-ciO6g6YXC8L1PRm38gIKM5oo/s1308/schem-legend.jpg)

As we will see, the schematic's consistency in pen strokes and letter forms suggests it was draughted by a single person. In the title block at its lower right, interestingly "Pyuta" seems to have been crossed out and "Tutor U.S.A" \[sic\] written in black ink as a manual post-duplication correction, the only portion of the whiteprint so inscribed. Tomy is listed as _Tomy Industries Co. Ltd._, トミー工業(こうぎょう)株式会社(かぶしきかいしゃ). The fields, which are not otherwise filled in, read left to right and top to bottom, product number, product name, material, shape/dimensions, number of pieces and summary; then fields for the name of the approver, inspector, draughter and diagrammer, then the title; and on the bottom, Tomy's corporate name, scale, and figure number.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgnwMagpw7zVIZDqdEmh9tlkrCdUdk7codeONYge3thEoYHB4DYDjALCKnjx-SxVt3Votz014WC6oyvu3uObgmCBo_Ttl64c5QJ8zNXa6kSE9O0hmt7OLKEzcBIRlTYs0IxRZmnHojqInL6l_LCicKvolpDp17fIgyX9wosGHsLhZD0GfW5hxEJrQXMRvg/s320/schem-changes.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgnwMagpw7zVIZDqdEmh9tlkrCdUdk7codeONYge3thEoYHB4DYDjALCKnjx-SxVt3Votz014WC6oyvu3uObgmCBo_Ttl64c5QJ8zNXa6kSE9O0hmt7OLKEzcBIRlTYs0IxRZmnHojqInL6l_LCicKvolpDp17fIgyX9wosGHsLhZD0GfW5hxEJrQXMRvg/s1200/schem-changes.jpg)

In the top right corner of the schematic is written _third-angle projection_ 第(だい)三角(さんかく)図法(ずほう) and to the left of that _reference diagram_ 参考(さんこう)図(ず). Below that are three fields for _revisions_ 訂(てい(正(せい), but none are populated.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEianZI3_NIhWUKiP_QsFu4flOZwqR6zEfNXXvoV79F27UsB8KMwqGMSV3OEdO0AqffKzi1i5Had_3HMwQiQ_wSZHQWgRh-IBWmK59hFzd-CDpK1NBGRWKP_PXtRKn7glGhr9D1bx4CgigHV0UbbhUVUrJqOWXdnIuWvC75dIr277idKUWZ8Oe47uYr3jsQ/s320/schem-dates.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEianZI3_NIhWUKiP_QsFu4flOZwqR6zEfNXXvoV79F27UsB8KMwqGMSV3OEdO0AqffKzi1i5Had_3HMwQiQ_wSZHQWgRh-IBWmK59hFzd-CDpK1NBGRWKP_PXtRKn7glGhr9D1bx4CgigHV0UbbhUVUrJqOWXdnIuWvC75dIr277idKUWZ8Oe47uYr3jsQ/s1200/schem-dates.jpg)

Despite that, there are at least two documented changes, both handwritten next to the title block. Both notations have the characters _Yamaguchi_ 山(やま)口(ぐち), which is almost certainly a name, and is the only name anywhere on the sheet. (Unfortunately, this is also a very common family name in Japan.) These dates are from the [Shōwa era](https://en.wikipedia.org/wiki/Sh%C5%8Dwa_era), so revision "G" from "6/17/58" indicates 17 June 1983 (with the opaque remark "D17"), and revision "H" from "7/25/58" indicates 25 July 1983. These revisions therefore took place after the Tomy Tutor was [officially announced at Summer CES 1983](https://oldvcr.blogspot.com/2026/05/the-tomy-tutor-and-state-of-1983-home.html), which was in Chicago from June 5 to June 8 of the same year.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhpbsxA5CUndEoCIC1KH5JJSvu1sBz7XZZ7bA93C2K8xIF1lL2wip2eWEbPbc8V_a4rmWtIRloiaTCYjmeXc0sxBGmv1Dda5Fi_gg0O8349T3i9c3hkWn6ByXKIKt4ofZEZpf0Dyl6Emmz3ENhFg4BYVikkPr12l0rT0wkVjCZ5XUy5E4sh-mpOxMjFLBs/s320/PXL_20251214_055327688~2.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhpbsxA5CUndEoCIC1KH5JJSvu1sBz7XZZ7bA93C2K8xIF1lL2wip2eWEbPbc8V_a4rmWtIRloiaTCYjmeXc0sxBGmv1Dda5Fi_gg0O8349T3i9c3hkWn6ByXKIKt4ofZEZpf0Dyl6Emmz3ENhFg4BYVikkPr12l0rT0wkVjCZ5XUy5E4sh-mpOxMjFLBs/s4080/PXL_20251214_055327688~2.jpg)

The revisions are marked with "G" or "H" in various places throughout the schematic. "H" deals with banking signals from the cartridge port and "G" with the cassette and CRU logic, and near as I can tell they both correlate with these hand-placed bodge wires present in every known American Tutor. Most likely the bodges were necessary because production had already commenced and it would be cheaper to fix the defects by reworking the boards instead of taking them back. Production examples of the Pyuuta, Pyuuta Jr. and Pyuuta mk II don't have any of these wires, and the poor sales of the Tutor in the United States suggest there may have only been a single production run. Thus, if you have an American Tutor without them (or a Grandstand Tutor of any sort), I suspect you probably have a pre-production unit, and I'd love to have a look — ckaiser at floodgap dawt com.

In this logic board photo also note the silkscreened coordinate system for the chips, labeled (top to bottom/north to south) A-E and (left to right/west to east) 1-8. For example, the cartridge port is at A8, the SN76489AN Programmable Sound Generator is at B3 and the Tutor-1 ROM is at D8. (Socketed, too! Perhaps we mess with this later.) This coordinate system is used on the schematic to mark which chip provides which gate(s). In the middle from columns 3 to 8 is a whole bunch of discrete 74LSxx logic chips that years ago I termed the "Custom Logic Array," since the entirety of the Tutor banking and system logic (plus the SN76489AN sound chip) lives there. There are no PALs and the only custom chips present are the two mask ROMs; everything else is off-the-shelf.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgWEFTrix9Mqch0pzxWHzOF2wedNTWS3Wbt3d5-I3DWFayOkjoyS927ZZPgw2fGkbnhTQGkryoBtIWi7ydD_MLJctftkOMC-SP1dJpHpMC2u00214L4LUgd4EWDpJP-uOyVDX2PydoBDTIwznBB7JmBoe9khEdllVEVa2c6fhPy41LChbpCDFlNVnItluI/s320/schem-mmio.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgWEFTrix9Mqch0pzxWHzOF2wedNTWS3Wbt3d5-I3DWFayOkjoyS927ZZPgw2fGkbnhTQGkryoBtIWi7ydD_MLJctftkOMC-SP1dJpHpMC2u00214L4LUgd4EWDpJP-uOyVDX2PydoBDTIwznBB7JmBoe9khEdllVEVa2c6fhPy41LChbpCDFlNVnItluI/s1510/schem-mmio.jpg)

Armed with our freshly scanned schematic, let's now have a look at how the CLA decodes addresses in CPU-space. This is mediated by three 74LS138 3-to-8-line decoders at C3, C7 and B7. 74LS138s have three enable gates, G1 (active high), G2A (active low) and G2B (active low), all of which must be active to enable the chip. When active, the chip then looks at lines A, B and C (active high), which are enough to represent 0-7 in binary, and based on that value enables (active low) the corresponding line on D0-D7.

We'll start with the unlabeled one on the left/west side, which is in fact B7, and you can verify that by checking continuity between the "test pad" next to it and pin 12. G1 is pulled high, so it is always active. G2A and G2B are both connected to MEMEN, which is active (low) when the CPU is performing an external memory access but _not_ a _CRU_ access. Thus, B7 is active when external memory, i.e., external to the CPU, not its internal RAM, is being directly addressed. A is connected to address line A1 (the 9995 is big-endian, so this is $4xxx), B is connected to A0 ($8xxx) and C is either connected to the EXMEM line on the I/O port or pulled low by the resistor at R9. This is one potential way to do a RAM expansion, but that's a topic for [a future article](https://oldvcr.blogspot.com/search/label/tomy%20tutor).

Based on that, B7 selects which of the four 16K address ranges is active ($0000, $4000, $8000, $C000) and pulls D0, D1, D2 or D3 low (or, if EXMEM is high, D4, D5, D6 and D7, all of which also go to pins on the I/O port). For the purposes of this article we'll concentrate just on the $C000 range. This is the "test pad," its exact purpose undocumented with a partially-erased notation above the title block referencing it. I can make out "TEST PADは" but none of the other characters are legible. My guess is the "test pad" is used for checking when the I/O range is being accessed (active low), because that goes to the G2A enable line (active low) on C7; C7's G1 (active high) goes to address line A2 ($2xxx) and its G2B (active low) goes to A3 ($1xxx).

C7 thus is the first stage decoder for the memory-mapped I/O range at $e000: we can only be enabled for $c000 to $ffff and we must have the $2000 line set (so $e000), but _not_ $1000 (so _not_ $f000). A, B and C are on A6 ($x2xx), A5 ($x4xx) and A4 ($x8xx) respectively, which select D0 for $e0xx/$e1xx (both to the I/O port and selecting either the internal VDP or an external one on the I/O port), D1 for $e2xx/$e3xx (selecting either the internal PSG or an external one on the I/O port), D2 for $e4xx/$e5xx going to another I/O port line (labeled "GROM SEL" even though the Tutor doesn't use TI GROMs), D3 to $e6xx/$e7xx which I'll come back to, no connection at all for D4-D6 and then D7 to $eexx/$efxx, which goes to the G2A enable line of the 74LS138 at C3. This is what handles the cassette output, CRU and interrupt latches. (Parenthetically, $e1xx is also simultaneously decoded by D5, D6 and a flipflop at D4. This logic is part of the "H" revision, and is used to select between the cartridge ROM and the BASIC ROM. The process is a bit complicated and we don't need to discuss it for the purposes of this article.)

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiIUWwAjj_FW5tnuDQNw3Sdd3FAvMXhlllSUwdHklm5avcyPmm9IAAQ5AizBCuYBGiRNr8tmtGR1_6EMNuZDvvJ2HED4nWNDv-3Yxz9ZiPPUF3khY2NmffpBAF9eggqZS8Z9k4d5vd18JfXYVldLvWqQMomNjIUMb7xGyl5HLXFSOuKt0uBty0z6zXxOyM/s320/schem-cartio.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiIUWwAjj_FW5tnuDQNw3Sdd3FAvMXhlllSUwdHklm5avcyPmm9IAAQ5AizBCuYBGiRNr8tmtGR1_6EMNuZDvvJ2HED4nWNDv-3Yxz9ZiPPUF3khY2NmffpBAF9eggqZS8Z9k4d5vd18JfXYVldLvWqQMomNjIUMb7xGyl5HLXFSOuKt0uBty0z6zXxOyM/s1200/schem-cartio.jpg)

So where does that mystery $e6xx/$e7xx line go? It goes to pin 6 on the cartridge port, which is labeled ... VOICE SEL. Yes, you guessed it — it's the unreleased speech synthesizer! There is a voice input on cartridge port pin 33 which goes back to pin 9 of the PSG, clearly modeled on the [the 99/4A's speech synthesizer](https://www.unige.ch/medecine/nouspikel/ti99/speech.htm), which uses a TMS5220 speech chip and sends its audio output to pin 9 of the 99/4A's TMS9919. Don't get too excited, though, because TI nerds will have already noticed the problem: the SN76489AN doesn't have an audio input. It was probably cheaper than an SN76496 or a real TMS9919, which do.

But the voice synthesizer's enable line still persists on the cartridge port, no doubt because it was also cheaper just to leave it there. I thought this was too good to be true, so I got out the continuity tester and checked all three units, and on all three units continuity indeed exists between pin 6 on the cartridge port and pin 12 of the 74LS138 at C7. It's real, and it's spectacular.

(An unusual thing I noticed is that the schematic labels the data and address lines reversed with respect to how they're connected to the CPU — i.e., what the schematic calls A0 is actually A15/CRUOUT, what it calls D0 is actually D7, and so on. This doesn't affect this project since Jim's boards are wired correctly, but it's something you should keep in mind when using Tomy's schematic to design your own hardware upgrades.)

The plan was to use the USB-to-TTL converter again (as we did for the [VTech/Dick Smith VZ200](https://oldvcr.blogspot.com/2026/09/a-dick-smith-vz200-without-dick-smith.html)), the output of which should hook straight up to one of the CPU's data lines, sharing the cartridge port with the EPROM at $8000 containing our asynchronous terminal program. What I needed was some sort of solid state switch, preferably a single chip, where either the EPROM or the receive line of the USB-TTL converter was on the data bus depending on whether $e6xx was selected. My first draft used a 74LS157 multiplexer to switch D0 between the USB-TTL converter or the EPROM, but smarter people than me proposed a simpler solution with a 74LS125 bus buffer. With the 74LS125, if the select line is enabled then the EPROM must not be — because their address ranges don't overlap — so the USB-TTL converter receive line can safely go on D0 and be readable by the CPU anywhere between $e600 and $e7ff. Otherwise the 74LS125 tristates its bus lines and electrically removes itself (and the USB-TTL converter) from the bus when the select line is disabled, the EPROM's D0 never needs to be switched, and the CRU keyboard-cassette latch never needs to be moved from the keyboard.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgKK6GjvoONtcbHR1oUEexonIr4FrUwmMkvbDQsff5PQ3emG8Jcpor6o_oWOCFjzvO8dg34B0g5_j_mqhiWJnb76s3hIiRBXg9GmvIlNwrYJp7aWx-9RGi4u6j6JOdnlj7F2_xAksjPNyl3Cvx-4_YwKf2pJsCotuFEziXxSKirayffXvjlD4IIP6LBcSM/s320/PXL_20261114_164748298~2.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgKK6GjvoONtcbHR1oUEexonIr4FrUwmMkvbDQsff5PQ3emG8Jcpor6o_oWOCFjzvO8dg34B0g5_j_mqhiWJnb76s3hIiRBXg9GmvIlNwrYJp7aWx-9RGi4u6j6JOdnlj7F2_xAksjPNyl3Cvx-4_YwKf2pJsCotuFEziXxSKirayffXvjlD4IIP6LBcSM/s4080/PXL_20261114_164748298~2.jpg)

Rather than me trying vainly to do a whole new board in KiCad (perhaps this can be a later refinement), Jim Fetzner had meanwhile evolved his cartridge designs into bigger 16K and 32K boards, and these were of a size physically large enough that I could simply mount a "piggyback" on one for prototyping. His 16K board uses two 8K 2764 EPROMs switched by a 74LS00 quad-NAND gate, but I only needed one 8K ROM, so I didn't mount the 74LS00 and based on his suggestion instead ran a bodge between the through-holes for pin 1 and pin 8 (in this design continuous with U1 ROM's chip enable line on its pin 20) to bring the Tutor's CS/CROM0 line directly to U1.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhAMZn6pyJCVRQfTZZAeN7W-fF2katiPZ8jK_o5vUzC5tKJIH7aENXUzxCN1zr-9ENMrJIt6nt5ruZ5p9OZpDx7jpbJ3srZzWiDVhGRZ6Xx89Kalr21VOG6eOv9SJA2ll16c_LmGlKDUhZ64UTKO7sQW4ImYOC_cQ7M3ptvADzu90Za4dtJKcuTdQVvkr0/s320/PXL_20261113_172415084.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhAMZn6pyJCVRQfTZZAeN7W-fF2katiPZ8jK_o5vUzC5tKJIH7aENXUzxCN1zr-9ENMrJIt6nt5ruZ5p9OZpDx7jpbJ3srZzWiDVhGRZ6Xx89Kalr21VOG6eOv9SJA2ll16c_LmGlKDUhZ64UTKO7sQW4ImYOC_cQ7M3ptvADzu90Za4dtJKcuTdQVvkr0/s4080/PXL_20261113_172415084.jpg)

I did the piggyback board on veroboard (stripboard), which reduced the amount of soldering and screaming I had to do and probably improved my marriage as a result. This board went through a couple rework cycles and I'll show you a more refined process in a little bit when we construct a second one, but the major features are a socketed 74LS125, a 1/8" TR(R)S headphone jack for the cassette output plug, pinheaders for the USB-to-TTL's jumper connections, and connector wires to Jim's board. The wire colours are red for +5V, black for ground, white for bodges, yellow for control lines, and blue for D0 (first from the pinheader to the 74LS125's first input, then from the 74LS125's first output to D0 on the cartridge board). I put control lines on both the $e6xx line on pin 6 and write-enable on pin 32, though I ended up not using it (but it's nice to know it's there). The $e6xx line goes to the 74LS125's first gate.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgpRi2sqmC9crNFlsRZYVIgEbFiRIaESIsSg4PAu_R4CB_nT0y66ClpxLJih8K9xO-KwIs3CNR-eAoeUYsRuru9kJhZKThCr2LlPSVFzZcScJ6cHh6gpxt8jWlt0t5jDHhxMSrAEYj8BHvWEPJcjf-FIYiM5vapZTlb58ircNaNovltFkIaEuA2gTxa_R0/s320/PXL_20261113_172532558.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgpRi2sqmC9crNFlsRZYVIgEbFiRIaESIsSg4PAu_R4CB_nT0y66ClpxLJih8K9xO-KwIs3CNR-eAoeUYsRuru9kJhZKThCr2LlPSVFzZcScJ6cHh6gpxt8jWlt0t5jDHhxMSrAEYj8BHvWEPJcjf-FIYiM5vapZTlb58ircNaNovltFkIaEuA2gTxa_R0/s4080/PXL_20261113_172532558.jpg)

The piggyback board then mounts using Velcro. It doesn't interfere with the EPROM in its own socket because the EPROM is on the other side. I made the wires a bit long for this first try and routed some through the cuts I made in the metal layer to segregate sections on the piggyback. Both the Velcro and a small rubber bumper standoff keeps the veroboard's conductive layer from contacting the cartridge board. I then tested everything for correct continuity and made sure +5V hadn't gotten shorted to ground somewhere.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgDw04NzDetiIQHbFusGbLpMrQQEscvbtI2fMrJ2Lx47SuIXHbuaXt1fcdAvgXgHZd74GFhd0AfftSTWYWiMy-22ZIClVHCDPLSZsIN_e5alFThSqTcPvgSceVmUhfdQtt1V2MH5hk8-IQ6GU3cVOvWDTnjuVqWP-R5fl9vme43Eq6KnfJwb3gjY-anNqY/s320/PXL_20261031_215954944.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgDw04NzDetiIQHbFusGbLpMrQQEscvbtI2fMrJ2Lx47SuIXHbuaXt1fcdAvgXgHZd74GFhd0AfftSTWYWiMy-22ZIClVHCDPLSZsIN_e5alFThSqTcPvgSceVmUhfdQtt1V2MH5hk8-IQ6GU3cVOvWDTnjuVqWP-R5fl9vme43Eq6KnfJwb3gjY-anNqY/s4080/PXL_20261031_215954944.jpg)

And here's how it looked installed in the Tutor. The back is going to [the ROM simulator](https://www.tindie.com/products/mygeekyhobby/eprom-emulator-diy-arduino/) (no affiliation, just a satisfied customer). The piggyback is in the front, with the cassette output plug in the 1/8" jack and the USB-to-TTL converter plugged into the piggyback board's pin headers.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiTW8o3VckhQx937h3H8E3sGbd10qtzuMmBs8fAsGqnUNA5zCU7Zk7epB0sp5O_L_SQokJg0Q6DwBhsNbBur_D0RIfh-SP12yhjsqO4II0-RWF-CI3M3jqCrmJgu_O0KDmR4-BDZd5eZjulh89_lW956QQSDx5567WsZSzYY8oWhpt6rAxoA9ySr-hppI8/s320/PXL_20260920_012625896.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiTW8o3VckhQx937h3H8E3sGbd10qtzuMmBs8fAsGqnUNA5zCU7Zk7epB0sp5O_L_SQokJg0Q6DwBhsNbBur_D0RIfh-SP12yhjsqO4II0-RWF-CI3M3jqCrmJgu_O0KDmR4-BDZd5eZjulh89_lW956QQSDx5567WsZSzYY8oWhpt6rAxoA9ySr-hppI8/s4080/PXL_20260920_012625896.jpg)

The first test was a short program to flash the border based on the current value of $e600. The receive line is wired to D0, which is the high bit (remember, we are big-endian, as G-d intended), and everything else on reading that address would be open bus. I isolated that bit and we should see a pattern flash — but more importantly, we shouldn't see random flashes when we _aren't_ tapping on our keyboard. Happily, we were able to read the bit — and no spurious noise! It works!

Of course, the real challenge when you build one is ... to build another. It's no good if it's not reproducible! Now that I had a good idea of how I wanted the board laid out, let's demonstrate a more streamlined process.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjQM06dm70rEZU9JBsyU4H2G_rUzlwoZi-dtt1GeBfRBjzPjk4yVlXkt9kwAJ88Ij9oC8WeAc4E_HGt1EDgyhAfyW8kLnKmz2-VFof4M0j5gR8qA1AXbgv7WO-doXFPMYJwYEoFWkwM_6N3Ztrf-f3iZyFZlHOG-ak1xweA-5KFUXOj13k5J3X632_oLac/s320/PXL_20261113_231258656~2.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjQM06dm70rEZU9JBsyU4H2G_rUzlwoZi-dtt1GeBfRBjzPjk4yVlXkt9kwAJ88Ij9oC8WeAc4E_HGt1EDgyhAfyW8kLnKmz2-VFof4M0j5gR8qA1AXbgv7WO-doXFPMYJwYEoFWkwM_6N3Ztrf-f3iZyFZlHOG-ak1xweA-5KFUXOj13k5J3X632_oLac/s4080/PXL_20261113_231258656~2.jpg)

From the prototype we know where the Velcro pad would go, so I marked that off (10 holes by 7). We need to split the strip under where our socket for the 74LS125 will be, so I used the Dremel to cut the copper there, and then cut another shorter section where the 1/8" jack and pinheaders will go.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgNZcj3hRAyF_ao8Bn1VsAhfZY6U0Y8TAkcjFncgjG5QTzuEMdfDtaRkq3wyl7TLQ4eV4-gif2ClQYQwNng07PZob7qkZD7Z0rtaOf_YsjqmHt9mPdmKiH2htzAD8Y-yjJQ5JEX9IwSJ-yk8QYV2TxwYY0nPWAWU0f7_hl5GZe1W29v2iaExpZkc4VHQjs/s320/PXL_20261113_235534795.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgNZcj3hRAyF_ao8Bn1VsAhfZY6U0Y8TAkcjFncgjG5QTzuEMdfDtaRkq3wyl7TLQ4eV4-gif2ClQYQwNng07PZob7qkZD7Z0rtaOf_YsjqmHt9mPdmKiH2htzAD8Y-yjJQ5JEX9IwSJ-yk8QYV2TxwYY0nPWAWU0f7_hl5GZe1W29v2iaExpZkc4VHQjs/s4080/PXL_20261113_235534795.jpg)

Next, after soldering on the socket, I pushed the TRS jack's pins into the holes with a set of pliers and soldered it and the pinheaders in place.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiaotgzegqejhsHtK26pApRWVwlfH7_nHFH818ZABqwnO4RAn6cvNcfKi3c617mcsG3qZ7pVjT1Y7RHdyiFKIRch373zMxjwFWUdnXutxRvaZacbIk2xRjNvNEjWnAnkHitrIFjgx1WqyFyLQyzVmXnthtgtg2dus_w8nbI5TOekYRRD0_VOiJ4TyxIPlI/s320/PXL_20261114_020327314.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiaotgzegqejhsHtK26pApRWVwlfH7_nHFH818ZABqwnO4RAn6cvNcfKi3c617mcsG3qZ7pVjT1Y7RHdyiFKIRch373zMxjwFWUdnXutxRvaZacbIk2xRjNvNEjWnAnkHitrIFjgx1WqyFyLQyzVmXnthtgtg2dus_w8nbI5TOekYRRD0_VOiJ4TyxIPlI/s4080/PXL_20261114_020327314.jpg)

Next was the EPROM socket on Jim's board. I added the bodge wire to the 74LS00 footprint and marked off where the Velcro pad would go.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEj5qeUoP_wWLGd4-k26WEG4MT83FXm3USIrz8HNfUJ_mHjwCrc6cH8UnQbDI1mp48beLTzc2SFBjWBv-R7f2pDY1b1tqDjrjX6gxDfjsFv-DZpmnvlbEeD_hi2X7jKOGWkPtLasf0BDNhRZVd2wltlgNf-op2FDGe8FOL-W0d6-2VD5LMvcERxGUwsUnos/s320/PXL_20261114_034615674.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEj5qeUoP_wWLGd4-k26WEG4MT83FXm3USIrz8HNfUJ_mHjwCrc6cH8UnQbDI1mp48beLTzc2SFBjWBv-R7f2pDY1b1tqDjrjX6gxDfjsFv-DZpmnvlbEeD_hi2X7jKOGWkPtLasf0BDNhRZVd2wltlgNf-op2FDGe8FOL-W0d6-2VD5LMvcERxGUwsUnos/s4080/PXL_20261114_034615674.jpg)

On the back of the piggyback I then ran a blue "D0" wire from pin 2 of the 74LS125 to the input pin, and placed a black ground wire and a couple solder bridges to both ground on the pinheaders and to the single strip for ground running also to the 74LS125. With these solder bridges in place, we now have the cassette output, the input from the dongle and the common ground on the pinheaders so you can just use straight-thru female-female Dupont jumpers to connect the dongle. I next attached the yellow control wire to the $e6xx line on pin 6 of the cartridge port, added another blue "D0" wire to the D0 line of Jim's board, and then ground and +5V wires.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhlbaLpn0UDK9yoK-_-sH7JZ4-8PrGiaRf-5hfXio8KalMMFnTC-Sav3qbXRy6ekjTbbw3JibRGkE6SqkpcS7LZYLCbEmPPLXr-X0sXxXGzWgWZD15a96uA5bfeRC2DlcJp7bmzdQdLDBNQN4Qk6oHXEWYlPJDQNimB__lF9DxgNAY77ScVqnd6vElyA4Y/s320/PXL_20261114_092727726.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhlbaLpn0UDK9yoK-_-sH7JZ4-8PrGiaRf-5hfXio8KalMMFnTC-Sav3qbXRy6ekjTbbw3JibRGkE6SqkpcS7LZYLCbEmPPLXr-X0sXxXGzWgWZD15a96uA5bfeRC2DlcJp7bmzdQdLDBNQN4Qk6oHXEWYlPJDQNimB__lF9DxgNAY77ScVqnd6vElyA4Y/s4080/PXL_20261114_092727726.jpg)

Finally, the yellow control wire goes to pin 1, the blue "D0" wire from the cartridge board goes to pin 3, and ground and +5V to the usual places. I mounted the piggyback on the cartridge board with its own Velcro pad and its own bumper, and now we're ready to go. Everything checks out and functioned the same on this board.

To finish the software, I next needed to know how much CPU budget I had for each time slice, and that meant implementing more of the screen handler. As I mentioned earlier, real UARTs sample the line multiple times during the start bit period. While we were sampling during the most likely part of the bit, our effective tick count of 1118 is 0.054% faster than the precise tick value required. In any long-running system, "rare" is a synonym for "inevitable." If we happen to have gone out of phase during a bit transition, we'll unavoidably clock in at least one bogus character before we resynchronize. Indeed, this was still happening intermittently, and enough to be obnoxious. Did we have enough overhead to sample more often?

I added a very simpleminded handler for ANSI terminal sequences (screen clear and home), true tabs, and support for delete/backspace. However, it turned out that even clearing the screen took more than one timeslice, and scrolling required multiple cycles which was completely unworkable. I dealt with the screen clearing problem by only clearing a single screen line each timeslice, but scrolling was double the work (read _and_ write back), consumed 40 bytes (we're in the 9918A's 40-column mode) of our precious 256 to buffer each line in CPU-addressable memory, and spreading the scroll over multiple time slices in the same way introduced periodic tearing.

After making a big mess of the code with various failed experiments, I decided the best way to win was not to play: we just don't scroll at all. Instead, we go to the top of the screen, clearing new lines as we encounter them (which essentially got ANSI clear-line for free). I might think of a better way to do this later but I got used to it pretty quickly, and it looked better than the deferred scroll approach anyway.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEj87rishHVnLGWnfj12VdRxIgBrdJFnM5hn11JXcJO9d3otmvwwgaS1aNFeggQU34BPL02lt-Zwjbagiv_kpAwvdFVwaYM-bKIwvUokmlcEdIyBtDyI0AtwQcQZ06-Y7pwqvK2_GyfCHj2e622leE0S5CTWDx4EIe2WCTjnDSS1cwMpQIuXNfaq9GYmmz0/s320/PXL_20261031_215924618.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEj87rishHVnLGWnfj12VdRxIgBrdJFnM5hn11JXcJO9d3otmvwwgaS1aNFeggQU34BPL02lt-Zwjbagiv_kpAwvdFVwaYM-bKIwvUokmlcEdIyBtDyI0AtwQcQZ06-Y7pwqvK2_GyfCHj2e622leE0S5CTWDx4EIe2WCTjnDSS1cwMpQIuXNfaq9GYmmz0/s4080/PXL_20261031_215924618.jpg)

With that, I tried reducing the timeslice to 559 ticks (the equivalent of 1200bps), thus letting us sample at least twice during the start bit time for 300bps. I was pleased to note that while I still got a bad bit once in awhile, it was much less frequent.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEg_dWJ1LSUo0YNaPVtlm3PIsjX8Vco3S_OGmgHJ_mBrjzl3HEPa6IZPV0EdLQKT2-HL-AuFBAPr_wBX03NqrL7D1c-2SH3tATkY2BHmKIO5W97aI-cyEMiEsv2W3UwIq-VV7JwhpJO8NJP4geHuFetSOfJZvvJJLhWH7zpoZ3susfbUacASwTXQrKApuzw/s320/PXL_20261113_175310482~2.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEg_dWJ1LSUo0YNaPVtlm3PIsjX8Vco3S_OGmgHJ_mBrjzl3HEPa6IZPV0EdLQKT2-HL-AuFBAPr_wBX03NqrL7D1c-2SH3tATkY2BHmKIO5W97aI-cyEMiEsv2W3UwIq-VV7JwhpJO8NJP4geHuFetSOfJZvvJJLhWH7zpoZ3susfbUacASwTXQrKApuzw/s4080/PXL_20261113_175310482~2.jpg)

Since that was an obvious improvement, I tried going down again again to 279 ticks (the equivalent of 2400bps) to make receiving characters even more reliable. Instead, it started dropping them. Running the decrementer at 559 ticks appears to be as fast as we can do with the code as written.

I did notice that the most common error was to have the high bit of the character set. I'm not sure why that would be since oversampling the start bit should be more likely to get zero bits back to back, but since we can only display 7-bit ASCII anyway using the Tello World character set, I just strip the top bit off _every_ character. This now made spurious characters appear very rarely.

Finally, I reworked the character set and key combinations to support pipe, backslash, backtick and tilde characters, which aren't present on the Tutor keyboard.

The last step was to build it a case.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEid99U-F7gZthvv-lzJLS7kWEc8jF7X_PY89AKof-pVh5YbPFubJtti4MWxP7-5my7dHO7ho7qLW81f_5_DQcX68ewpKK0KvGyTbfKZYyUaPdXLivco9O5jlyoQeytyOVqmBCIhfrD12Ak4uk_oDkXfFmKheg1FU0Y1PKCh4pSDyecXR7UlN0ERjOFmBO0/s320/PXL_20261114_004730142~2.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEid99U-F7gZthvv-lzJLS7kWEc8jF7X_PY89AKof-pVh5YbPFubJtti4MWxP7-5my7dHO7ho7qLW81f_5_DQcX68ewpKK0KvGyTbfKZYyUaPdXLivco9O5jlyoQeytyOVqmBCIhfrD12Ak4uk_oDkXfFmKheg1FU0Y1PKCh4pSDyecXR7UlN0ERjOFmBO0/s4080/PXL_20261114_004730142~2.jpg)

Jim's recommendation to me was [these cartridge shells from Hoskbrew](https://hoskinson-industries.myshopify.com/collections/tomy-tutor-game-cartridges) (not affiliated, just satisfied). Although these shells are intended for the TI 99/4A, they fit the Tutor's cartridge slot just fine, and because they're injection-moulded they look very sharp. Spring, closing screw and cartridge edge protector are included.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEifVSiczgphrdywFBGWYAWY4zkiNjs6JbsEf8LjA4lnNom4jpucD8SgHWueIR1lTDJvZk3IuZT89_rm4pJQrOERpeVWSVf5_lOlSrqswYFyGrYDM17sTkEkM8lUTAH7MDzJeoKL2xfEBuSU2Bx4heB8v6hEtwv0KRo2GShoubxYE96JX3Xwoapun4OVcPg/s320/PXL_20261114_010432256~2.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEifVSiczgphrdywFBGWYAWY4zkiNjs6JbsEf8LjA4lnNom4jpucD8SgHWueIR1lTDJvZk3IuZT89_rm4pJQrOERpeVWSVf5_lOlSrqswYFyGrYDM17sTkEkM8lUTAH7MDzJeoKL2xfEBuSU2Bx4heB8v6hEtwv0KRo2GShoubxYE96JX3Xwoapun4OVcPg/s4080/PXL_20261114_010432256~2.jpg)

I eyeballed where the 1/8" jack and pin headers stick out and cut an opening on the side with the rotary tool.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjcgQYxtZZojAB03bx-xZD3ey7GlhTc5FkqbSsRM_hKVzk57-fRg3_epPv5UDZpCfHYvmXtKpppu7oa7gOwHiS08p7qz9jnIJRRUn62u_5RE1CaKOWZiLXJ6jAH26YlETl4p4Sii_W7CpDduLw9JOwTMyye6jrdJlLOXT7RLH5LRdvtirwraTYsnysi_pQ/s320/PXL_20261211_224316637.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjcgQYxtZZojAB03bx-xZD3ey7GlhTc5FkqbSsRM_hKVzk57-fRg3_epPv5UDZpCfHYvmXtKpppu7oa7gOwHiS08p7qz9jnIJRRUn62u_5RE1CaKOWZiLXJ6jAH26YlETl4p4Sii_W7CpDduLw9JOwTMyye6jrdJlLOXT7RLH5LRdvtirwraTYsnysi_pQ/s4080/PXL_20261211_224316637.jpg)

Jim's cartridge PCB mounts in such a way that the ROM chips face the back. This is fine if the ROM is directly soldered to the board (i.e., no socket), but a socket adds too much height, and I still wanted to connect the ROM emulator for testing. For this I got out the straightedge and marked off the corner, and cut that off as well.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEihfyuqfFJv_ChHuOzpTjmpnYNJk1SZMFo3tKtMEybIS3T7I7N1cVDZsCo5Xirqubfb7_no_6izUHS0nEWaRpyxW1SdHERzGQuAxECewNxOhWOZkYTDrMp6pH56xuWvvLgvz5TmjRXgzbjGO81c3y4fTWlVQiMcKIHIaNAXsMqHGGIs9uDGFLmIYK4Mf_w/s320/PXL_20261211_231441793.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEihfyuqfFJv_ChHuOzpTjmpnYNJk1SZMFo3tKtMEybIS3T7I7N1cVDZsCo5Xirqubfb7_no_6izUHS0nEWaRpyxW1SdHERzGQuAxECewNxOhWOZkYTDrMp6pH56xuWvvLgvz5TmjRXgzbjGO81c3y4fTWlVQiMcKIHIaNAXsMqHGGIs9uDGFLmIYK4Mf_w/s4080/PXL_20261211_231441793.jpg)

I did end up having to widen the hole for the ports a bit, but in the end the ROM socket is now directly accessible from the rear ...

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhCfbmS9UgyUHuZx7G9cBOmf-8c7zQ9zZBTey5fFaRmcCod90upibl1pjdh6zW_lYs1kigFQKVeLqLZ-SKLyNF-wvGl6iBvE0USIKt8D5Y9j6lKf_KilFFL__-JQ3KIZQsy2CYT-0BhHuy33k1EPBOVM0cdGIaEKaMWmaeZK-QFpivFohCi9Wby-e3ka4g/s320/PXL_20261211_231308985.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhCfbmS9UgyUHuZx7G9cBOmf-8c7zQ9zZBTey5fFaRmcCod90upibl1pjdh6zW_lYs1kigFQKVeLqLZ-SKLyNF-wvGl6iBvE0USIKt8D5Y9j6lKf_KilFFL__-JQ3KIZQsy2CYT-0BhHuy33k1EPBOVM0cdGIaEKaMWmaeZK-QFpivFohCi9Wby-e3ka4g/s4080/PXL_20261211_231308985.jpg)

... and the port and pinheaders are accessible from the side. It all fits perfectly in the cartridge slot, and leaves the I/O port free for other expansions.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjjy8zb-SQJz7g1ncVtk39QhMQBO4KAR_cqhaGc5yQ4FOXBml_YPvkQHWWQTqhovOsnGkDfh3ZbsFIF5Ww8mynkaVYcZu0CTVaFd46XWcts5IyYKa9ngQhBDV5oL5pw3g4jf5-S80vLO7izdNp7TcVzc8u_uRBPQA4SViQQphyrivRQ6tfmKjYKd44aC08/s320/PXL_20261211_231017485.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjjy8zb-SQJz7g1ncVtk39QhMQBO4KAR_cqhaGc5yQ4FOXBml_YPvkQHWWQTqhovOsnGkDfh3ZbsFIF5Ww8mynkaVYcZu0CTVaFd46XWcts5IyYKa9ngQhBDV5oL5pw3g4jf5-S80vLO7izdNp7TcVzc8u_uRBPQA4SViQQphyrivRQ6tfmKjYKd44aC08/s4080/PXL_20261211_231017485.jpg)

The finished product, as shown above with the ROM emulator, the cassette output and the USB-to-TTL dongle connected. Let's take it for a spin. These are all real composite screen captures from a real, unmodified Tomy Tutor.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEh8H-ew_hDQKIhHRpFWEvVB1CAii9mxv-L9-g3V_yG85pL0Cd49qW7YJKvArJxGrEIwOGe8BpbMNm3XwKnxa-GyEsRX1yW4AVReuGxPoI33-oeqYh3k0jnqJG3h5VCA6tpeUBFp_v7FCoxlie9yki70XVEdWeZTrX4l0mfN77FEJg0ZxQPZyEM_r4X2gsY/s320/ss-0.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEh8H-ew_hDQKIhHRpFWEvVB1CAii9mxv-L9-g3V_yG85pL0Cd49qW7YJKvArJxGrEIwOGe8BpbMNm3XwKnxa-GyEsRX1yW4AVReuGxPoI33-oeqYh3k0jnqJG3h5VCA6tpeUBFp_v7FCoxlie9yki70XVEdWeZTrX4l0mfN77FEJg0ZxQPZyEM_r4X2gsY/s2560/ss-0.jpg)

I should note that this software only works with American Tutors with the last v2.3 ROMs. It _might_ work with original Pyuutas with the BASIC-1 upgrade, or the Pyuuta mk II, which uses the same ROMs, but I haven't tested this yet.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiEPctRpDHxhddGqkZVQ7Zm0ka2XJydzbWEmcmPxn4gan-gQrHUdIkRiplHYgZ5DmxLPD_FVwnZT4GluYSX8osSOfc4s_aaIWSdmKGQVvsrYUFeGNQzvCEs2r0Ef6_KuFT5pECRRlugGJrKg54r-N_mYBTVKhl09Bex6Rt7dsm7XfgbC9h22NZN-g48QrM/s320/ss-1.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiEPctRpDHxhddGqkZVQ7Zm0ka2XJydzbWEmcmPxn4gan-gQrHUdIkRiplHYgZ5DmxLPD_FVwnZT4GluYSX8osSOfc4s_aaIWSdmKGQVvsrYUFeGNQzvCEs2r0Ef6_KuFT5pECRRlugGJrKg54r-N_mYBTVKhl09Bex6Rt7dsm7XfgbC9h22NZN-g48QrM/s2560/ss-1.jpg)

The Tutor Transfer ROM appears as a cartridge from the Tutor's main menu.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEj9VxizgQRcwNxJ2M_fxO2li7hZ9capGnLF51cddjzHNbZ9FOz-Bz0Q5B1kQQgQBg7U2IDP3ZHp0GO_Ue2YVOD4N7-kzzL7nOV0XWzPaUqEAXMhg7HB1zg8fCWEVD3nmrgCPjpuC5OrjWSMxmmQpWYW1N-1ZcyYpE3AnA9EQyGEWo1Ob-pvY6RFvOTnaA4/s320/ss-2.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEj9VxizgQRcwNxJ2M_fxO2li7hZ9capGnLF51cddjzHNbZ9FOz-Bz0Q5B1kQQgQBg7U2IDP3ZHp0GO_Ue2YVOD4N7-kzzL7nOV0XWzPaUqEAXMhg7HB1zg8fCWEVD3nmrgCPjpuC5OrjWSMxmmQpWYW1N-1ZcyYpE3AnA9EQyGEWo1Ob-pvY6RFvOTnaA4/s2560/ss-2.jpg)

Our terminal then opens and is immediately online.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEg9ybTj7h45d1pMUKSiYxBrbo-ZKTmWDFKlxoDJRj8ksVPLEhhCHHzqAz-9lFNbwpCacOUlqRT4J2_wpahEoh5dM5z3bLKZBagjqjyV7TGct-dDgvW-zIauHXEXoeYRDf8uFK02ogKrkSrAOuVlfi3MPesAZMRASKrxd3fbTIWz7GSVJBo4lA0zzKt8jyw/s320/ss-4.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEg9ybTj7h45d1pMUKSiYxBrbo-ZKTmWDFKlxoDJRj8ksVPLEhhCHHzqAz-9lFNbwpCacOUlqRT4J2_wpahEoh5dM5z3bLKZBagjqjyV7TGct-dDgvW-zIauHXEXoeYRDf8uFK02ogKrkSrAOuVlfi3MPesAZMRASKrxd3fbTIWz7GSVJBo4lA0zzKt8jyw/s2560/ss-4.jpg)

I redirected Telnet over the serial port [using `usb2ppp`](https://github.com/classilla/burlap/blob/main/usb2ppp.c) from [the BURLAP project](https://github.com/classilla/burlap) for the [Brother GeoBook](https://oldvcr.blogspot.com/2023/06/o-brother-geobook-lets-get-thou-back-on.html). Here we're using our hardworking Sawtooth Power Macintosh G4 server as the remote host, running Mac OS X Tiger 10.4.11; something like `./usb2ppp /dev/ttyUSB0 300 telnet remotehost` will do the trick. No problem with basic tasks, including screen clearing.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgkdk1-JsFF-aLEYAhIiUJzaRcIrXnbataKMDKpIjALjYU-jIxlT5FxaBWpR3sY2cuGbU_B2JP95p-_-AcP2fs_FQphTTZdOKMibaNOUwmfWgP-tod8WfLxDQX9OEnK_tSMc1oxiFCLuhZ8VTNWOQlqehyphenhyphen7-kcwR04AKTxoTsQzuxkCuJj3vNYsLaccbEo/s320/ss-5.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgkdk1-JsFF-aLEYAhIiUJzaRcIrXnbataKMDKpIjALjYU-jIxlT5FxaBWpR3sY2cuGbU_B2JP95p-_-AcP2fs_FQphTTZdOKMibaNOUwmfWgP-tod8WfLxDQX9OEnK_tSMc1oxiFCLuhZ8VTNWOQlqehyphenhyphen7-kcwR04AKTxoTsQzuxkCuJj3vNYsLaccbEo/s2560/ss-5.jpg)

This is how the "no-scroll scrolling" works: when we run out of space on screen, we just jump to the top, clearing lines as we go. You get used to it pretty quickly.

Keyboard notes: MOD+keys allows you to send control characters, MON is mapped to ESC (i.e., 0x1b), RT is mapped to LF 0x0a (or use DOWN for CR 0x0d), LEFT is mapped to DELETE 0x7f (SHIFT-LEFT sends BS 0x08), and RIGHT is mapped to TAB 0x09. Backslash replaces degree (handaku) and pipe replaces musical flat; tilde is entered as SHIFT-DOWN and backtick is entered as SHIFT-UP. LOCK is not implemented in this version. To exit back to the main menu, leaving the connection live, hold down MOD and press MON. Be advised that returning to an already-open connection may send a spurious character when resetting the cassette output line to a known state.

For a proof-of-concept, I'm pretty happy with the final result: it works and it doesn't even look too bad. There are improvements to be made to the terminal code and I would like to support line-drawing characters and some greater subset of ISO-8859-1, but as a basic terminal it's fine. I intend to add support to my simple Tutti II emulator for Tutor Transfer applications once I patch the emulator core up for 64-bit platforms.

I also hope the schematic will lead to more great Tutor hardware projects. In particular, this newly uncovered $e600 line should make simple Tomy Tutor upgrades much more tractable since $e600-$e7ff is decoded for you for free, and there is a write enable line you can use as well. An obvious sort of upgrade might be a paged RAM expander with control registers at $e600 and the current 256-byte page at $e700. This approach might sound limited on first blush, but actually that's almost _exactly_ how the geoRAM and its widely available clones work on the Commodore 64, just at $de00 and $df00. With a simple switch of the workspace pointer you could point the 9995 into the current expansion RAM page, or add some extra RAM into the remainder of $e600 for that purpose. The only wrinkle here is that the Tomy BIOS actually _does_ have support for the voice synthesizer and seems to test for its existence by sending an apparent command sequence and checking the reply. Our simple device here is too stupid to provide anything resembling an expected response, but a more complicated device should be specifically tested to make sure it doesn't do so inadvertently.

The next frontier for the Tutor Transfer system is to move binary data. The transfer part is easier: if we implemented something like XMODEM we could do it half-duplex and consequently do so a lot faster and more reliably. [We did this already for the VZ200](https://oldvcr.blogspot.com/2026/09/a-dick-smith-vz200-without-dick-smith.html), which runs its own CPU at the serial-odd speed of 3.58MHz, and I would template off its basic notion. Instead, the trickier part is figuring out _what_ we should transfer — should it be BASIC programs? GBASIC? in what format? — and then how to set up the 9995's scratchpad RAM and call into the ROMs to actually run it while using that very same scratchpad to read in data. More to come on that [in the near future](https://oldvcr.blogspot.com/search/label/tomy%20tutor).

The source code for the Tutor Transfer Terminal (and future upgrades to the Tutor Transfer ROM) and the MAME patch I used to implement it is [on Github](https://github.com/classilla/ttrans). The source code is under a BSD license. The hardware design is "request-a-unit-ware": if you design your own product implementing a Tutor Transfer-compatible serial port, I would like a fully assembled working copy for compatibility testing. See the repo for more details.

## [FTP for DOS](https://sourceforge.net/p/freedos/news/2026/12/ftp-for-dos/)

via FreeDOS News · 2026-12-19

FTP2P is a dual-pane fullscreen FTP client for MS-DOS systems. It is developed as a separate utility on top of an mTCP-based source tree, based in part on the original mTCP FTP client by Michael B. Brutman. FTP2P intentionally follows classic DOS filesystem constraints, long filename (LFN) support is not planned. Get the latest version from [FTP2P at GitHub](https://github.com/radozd/ftp2p)

## [DOS SSH](https://sourceforge.net/p/freedos/news/2026/12/dos-ssh/)

via FreeDOS News · 2026-12-19

DOSSSH is an SSH terminal for MS-DOS. It runs in 16-bit real mode on a 386 or newer PC, using mTCP and a packet driver. DOSSSH has a narrow purpose. It is an interactive SSH terminal, not a file transfer client, a DOS Unix shell or a general-purpose network suite. No DOS extender is needed. If you use networking on FreeDOS, check out this project. Binaries and source code at the [DOSSSH GitHub](https://github.com/radozd/dosssh)

## [Free Pascal v3.2.4](https://sourceforge.net/p/freedos/news/2026/12/free-pascal-v324/)

via FreeDOS News · 2026-12-19

If you're a Pascal programmer, you may be interested in the latest Free Pascal version! Free Pascal 3.2.4 is a minor release of the 3.2.x fixes branch, and contains mostly bug fixes, plus some updates. The main highlights of this version include: \* large number of issue and bug fixes \* fixes to avoid year 2038 problem \* updated translations of compiler messages. Find the DOS binary in the ["Intel x86/i386"](https://www.freepascal.org/docs/download/binary/i386/go32v2/) folder on the [FreePascal website](https://www.freepascal.org/docs/download/)

## [uMD mouse driver](https://sourceforge.net/p/freedos/news/2026/12/umd-mouse-driver/)

via FreeDOS News · 2026-12-19

"uMD" is a "micro" Mouse Driver: a small PS/2 mouse driver for DOS systems. Works with PS/2 and serial mice: `UMD` uses the PS/2 mouse port with BIOS support (INT 15h, AH=C2h), and `UMDCOM` uses a serial mouse on COM1 to COM4 that speaks the Microsoft, Logitech, or Mouse Systems protocol. Get the latest version from [uMD on GitHub](https://github.com/vorvek/uMD)

## [uCDD virtual CD driver](https://sourceforge.net/p/freedos/news/2026/12/ucdd-virtual-cd-driver/)

via FreeDOS News · 2026-12-19

"uCDD" is a "micro" CD Drive: a virtual CD drive driver for MS-DOS and FreeDOS, with Red Book CD-Audio emulation. It mounts disc images from a local hard disk and plays their CD-Audio through the sound card, mixed with the game's own sound. The developer notes that they "did get help from ChatGPT on various parts of the driver," for those who prefer to avoid AI-generated code. You can find it at [uCDD on GitHub](https://github.com/vorvek/uCDD)

## [b.log 2026/12/19 - Seeing stars, Cheap game console - review and teardown, House of Lords.](https://heyrick.eu/blog/entry/20261219)

via Richard Murray's blog · 2026-12-19, updated 2026-12-20

Seeing stars, Cheap game console - review and teardown, House of Lords.

## [Java für RISC OS](http://riscosblog.huber-net.de/2026/12/java-fuer-risc-os/)

via Hubersn RISC OS blog · 2026-12-18

Bei diesem Blog-Post-Titel werden die Älteren denken: ah ja, damals „Levelling the playing field“ (Titel eines Java-Artikels im Clan Acorn-Magazin um 1996/1997), als Java 1.0.2 für RISC OS rauskam, dann Chockchino, das Java 1.1 versprach (was damals für viele Home-Banking-Systeme im Browser notwendig war – ich sag‘ mal „Applets“) und nie erschien, und final die nie erfüllte Hoffnung auf Java 1.2, bei Acorn in Entwicklung, aber bei Beta 4 in unfertigem Zustand stecken geblieben. Schade …[Read More →](http://riscosblog.huber-net.de/2026/12/java-fuer-risc-os/)

## [Baldur’s Gate II](https://www.filfre.net/2026/12/baldurs-gate-ii/)

via Digital Antiquarian · 2026-12-18, updated 2026-12-19

This article tells part of the story of the Infinity Engine games. Baldur’s Gate II was a classic case of scoping just running out of control. It got content packed in and packed in and packed in, because we were always adding stuff. If you had this area, it was, like, “Well, fill it up \[…\]

## [RISC OS 'Advent' Calendar 2026 - RISCOSbits introduces AndroLink](http://www.iconbar.com/comments/rss/news2448.html)

via Icon Bar, RISC OS News · 2026-12-18, updated 2026-12-08

Many thanks to Andy for introducing us to AndroLink. (It's not too late to send us yours).

## [b.log 2026/12/17 - What does this look like to you?, A wild ride, The dumbest soup pack I have ever seen.](https://heyrick.eu/blog/entry/20261217)

via Richard Murray's blog · 2026-12-17, updated 2026-12-20

What does this look like to you?, A wild ride, The dumbest soup pack I have ever seen.

## [Is It the End for VirtualBox?](http://www.linux-magazine.com/Online/News/Is-It-the-End-for-VirtualBox)

via Linux Magazine · 2026-12-17, updated 2026-12-21

The long-time virtualization tool used by Linux users everywhere may have seen its last days of development under Oracle's umbrella.

## [RISC OS 'Advent' Calendar 2026 - Sprow gets up to speed with Desk library](http://www.iconbar.com/comments/rss/news2447.html)

via Icon Bar, RISC OS News · 2026-12-17, updated 2026-12-08

Many thanks to Sprow for flagging up the latest Desk library release.(It's not too late to send us yours).

## [b.log 2026/12/16 - Serendipity, The threat of AI.](https://heyrick.eu/blog/entry/20261216)

via Richard Murray's blog · 2026-12-16, updated 2026-12-20

Serendipity, The threat of AI.

## [Gravity Linux Now has Alpha Support for M4 Mac](http://www.linux-magazine.com/Online/News/Gravity-Linux-Now-has-Alpha-Support-for-M4-Mac)

via Linux Magazine · 2026-12-16, updated 2026-12-21

With a fully rewritten GPU kernel driver, this Linux distro delivers 2X previous performance with Vulkan 1.4.

## [RISC OS 'Advent' Calendar 2026 - R-Comp updated MPro](http://www.iconbar.com/comments/rss/news2445.html)

via Icon Bar, RISC OS News · 2026-12-16, updated 2026-12-08

One of my personal highlights from 2026 has been MPro 10 (with support for Office365 which allows me to do email on RISC OS again). Here's some more of its features. (It's not too late to send us yours).

## [Owl OS 1.0 Officially Released](http://www.linux-magazine.com/Online/News/Owl-OS-1.0-Officially-Released)

via Linux Magazine · 2026-12-14, updated 2026-12-21

Owl OS "Athena" is officially available as a security-focused, pen-testing Linux distribution, three years in the making.

## [RISC OS 'Advent' Calendar 2026 - Anton Reiser gets rRaw](http://www.iconbar.com/comments/rss/news2444.html)

via Icon Bar, RISC OS News · 2026-12-14, updated 2026-12-08

Many thanks to Anton Reiser for taking time out from working on a new version of rRAW for RISC OS. Keep an eye on his page. (It's not too late to send us yours).

## [b.log 2026/12/12 - Playmobil messed up!, Lefties, Cards, Telescope, What has Russia ever done for us?, Lunch.](https://heyrick.eu/blog/entry/20261212)

via Richard Murray's blog · 2026-12-12, updated 2026-12-20

Playmobil messed up!, Lefties, Cards, Telescope, What has Russia ever done for us?, Lunch.

## [b.log 2026/12/11 - TeaBASIC v0.11.](https://heyrick.eu/blog/entry/20261211)

via Richard Murray's blog · 2026-12-11, updated 2026-12-20

TeaBASIC v0.11.

## [This Week on The Analog Antiquarian](https://www.filfre.net/2026/12/this-week-on-the-analog-antiquarian/)

via Digital Antiquarian · 2026-12-11, updated 2026-12-19

Opus 8: The Two Gentlemen of Verona

## [Fireside developer chat on saturday night](http://www.iconbar.com/comments/rss/news2427.html)

via Icon Bar, RISC OS News · 2026-12-11, updated 2026-12-08

The next developer fireside chat is saturday night (12th December). It is for anyone interested in a very informal event online aimed at RISC OS developers of all levels.

## [DosView 1.9](https://sourceforge.net/p/freedos/news/2026/12/dosview-19/)

via FreeDOS News · 2026-12-10, updated 2026-12-19

DosView is an image viewer/converter for DOS systems, by SuperIlu. DosView can read and write lots of common image formats, including BMP, PCX, JPG, JPG 2000, JPG XL, PNG, WEBP, TIFF, GIF, and others. Version 1.9 added support to load JPG XL files. You can find it at the [DosView 1.9](https://github.com/SuperIlu/DosView/releases/tag/v1.9) release page on the DosView GitHub. Thanks, SuperIlu!

## [RISC OS 'Advent' Calendar 2026 - Richard Windley introduces Velarcet](http://www.iconbar.com/comments/rss/news2440.html)

via Icon Bar, RISC OS News · 2026-12-10, updated 2026-12-08

Many thanks to Richard Windley (the really small software company) for giving us the scope on this exciting new application for RISC OS(It's not too late to send us yours).

## [Linus Torvalds Informs Kernel Devs to Stop Coding Over Christmas](http://www.linux-magazine.com/Online/News/Linus-Torvalds-Informs-Kernel-Devs-to-Stop-Coding-Over-Christmas)

via Linux Magazine · 2026-12-09, updated 2026-12-21

Santa Torvalds has given the gift of rest to the Linux kernel developers by telling them to send in their pull requests and close up shop.

## [RISC OS 'Advent' Calendar 2026 - Martin Eastwood runs RISC OS 10 on his Titanium](http://www.iconbar.com/comments/rss/news2443.html)

via Icon Bar, RISC OS News · 2026-12-09, updated 2026-12-08

Many thanks to Martin Eastwood for his contribution running RISC OS 10 on his trusty Titanium (It's not too late to send us yours).

## [RISC OS 'Advent' Calendar 2026 - Raik has some 3D fun](http://www.iconbar.com/comments/rss/news2441.html)

via Icon Bar, RISC OS News · 2026-12-09, updated 2026-12-08

Many thanks to Raik for something three dimensional. (It's not too late to send us yours).

## [NES to C64 Controller, Part 3](https://www.c64os.com/post/nescontrollermodpart3)

via C64 OS Blog · 2026-12-09

![](https://s3.amazonaws.com/com.c64os.resources/weblog/nescontrollermodpart3/icon-nesmod.jpg) You guys must think I'm obsessed with Nintendo-style game controllers. Well, I kind of am. Maybe it's the fact that I grew up with a C64 and a NES, and the NES controllers were so much better than the C64 joysticks; that could be it. Or it could be that my feeble 45-year-old hands can't use a joystick for more than about 5 minutes before they cramp up like I've got early onset arthritis. This is indeed my third weblog post about NES to C64 Controller mods and conversions. The other two, if you're interested are: NES to C64 Controller Mod NES to C64 Controller, Part 2 They're both fun posts that go into different details. The first is for conversion of an original NES controller with the addition of a switch for the A button function. The second is about conversion of some cheap knock-off NES controllers. These also got a switch, though, in a different place, and also some special wiring to make the START and SELECT buttons programmably readable. Pretty cool. The NES game controller dri. . .

## [RISC OS 'Advent' Calendar 2026 - RISCOSbits brings some 'gadgets' to your Pi](http://www.iconbar.com/comments/rss/news2439.html)

via Icon Bar, RISC OS News · 2026-12-08

Many thanks to Andy for some really useful additions to your Raspberry Pi. (It's not too late to send us yours).

## [Developers’ fireside chat – 12th December](https://www.riscository.com/2026/developers-fireside-chat-12th-december/)

via RiscOS Story · 2026-12-07, updated 2026-12-21

If you are involved in software development in any way on or for RISC OS, your next opportunity to chat with a group of other like-minded people will be on Saturday, 12th December, when the next ‘fireside chat’ will take place. The meeting will take place over the Zoom video conferencing system, and will kick off at around 7:30pm. These online gatherings take place on a fairly regular basis, and the provide a way for anyone who programs on or for RISC OS – or anyone who is thinking about…

## [b.log 2026/12/07 - Last night did not go as planned, You couldn't make this up.](https://heyrick.eu/blog/entry/20261207)

via Richard Murray's blog · 2026-12-07, updated 2026-12-20

Last night did not go as planned, You couldn't make this up.

## [RISC OS 'Advent' Calendar 2026 - David Pitt has some RISC OS Festive Fun on Linux](http://www.iconbar.com/comments/rss/news2436.html)

via Icon Bar, RISC OS News · 2026-12-07

Many thanks to David Pitt for some festive fun with RISC OS on Linux for a cryptic (and AI free) 64 bit puzzle for you (It's not too late to send us yours).

## [mTCP NetCD](https://sourceforge.net/p/freedos/news/2026/12/mtcp-netcd/)

via FreeDOS News · 2026-12-06, updated 2026-12-19

Mike has released mTCP NetCD, which lets you mount ISO images over the Internet. Mike writes: "The CD-ROM code has been folded into the existing NetDrive device driver. One device driver handles both drive images (FAT) and ISO images (ISO 9660). Up to 8 CD-ROM units are supported. The memory footprint is still under 9KB with both device types active. Images larger than 4GB are supported." Mike also adds it's been "tested against FreeDOS, of course. (Except for the problem with SHUCDX which I'm working on ... sorry, you have to use MSCDEX until SHUCDX is fixed.)" Details and downloads at the [mTCP NetCD](http://www.brutman.com/mTCP/NetCD) website.

## [b.log 2026/12/06 - TeaBASIC v0.10, Winter cold.](https://heyrick.eu/blog/entry/20261206)

via Richard Murray's blog · 2026-12-06, updated 2026-12-20

TeaBASIC v0.10, Winter cold.

## [b.log 2026/12/05 - More bugs quashed, Church of England appointments, Big Town.](https://heyrick.eu/blog/entry/20261205)

via Richard Murray's blog · 2026-12-05, updated 2026-12-20

More bugs quashed, Church of England appointments, Big Town.

## [RISC OS open source developments weekly update (5th December 2026)](http://www.iconbar.com/comments/rss/news2442.html)

via Icon Bar, RISC OS News · 2026-12-05

Here are some of the things that I spotted which happened in the RISC OS Open source world this week...

## [LaunchBox Launches for Linux](http://www.linux-magazine.com/Online/News/LaunchBox-Launches-for-Linux)

via Linux Magazine · 2026-12-04, updated 2026-12-21

The console-like game launcher is finally coming to Linux to make running games on the open source OS even easier.

## [Icewind Dale](https://www.filfre.net/2026/12/icewind-dale/)

via Digital Antiquarian · 2026-12-04, updated 2026-12-19

This article tells part of the story of the Infinity Engine games. Sometimes games become a little overwhelming. I remember when I turned on Baldur’s Gate II, I went, “Oh, my gosh.” There was so much to choose from right out of the chute. Perhaps because I’m involved in so many different things, my attention \[…\]

## [RISC OS 'Advent' Calendar 2026 - 12 days of Christmas from RISCOSbits](http://www.iconbar.com/comments/rss/news2437.html)

via Icon Bar, RISC OS News · 2026-12-04

Christmas starts early for RISCOSbits customers with 12 days of special festive offers.

## [Linux Mint 27 Beta Available for Testing](http://www.linux-magazine.com/Online/News/Linux-Mint-27-Beta-Available-for-Testing)

via Linux Magazine · 2026-12-03, updated 2026-12-21

The latest Linux Mint iteration is ready for testing, with a potential future surprise for those who'd prefer an alternative desktop.

## [WROCC December 2026 meeting - Andrew Youll](http://www.iconbar.com/comments/rss/news2438.html)

via Icon Bar, RISC OS News · 2026-12-03

WROCC's December speaker was Andrew Youll making his debut.

## [RISC OS 'Advent' Calendar 2026 - Michael Grunditz goes 64bit](http://www.iconbar.com/comments/rss/news2430.html)

via Icon Bar, RISC OS News · 2026-12-03

Many thanks to Michael Grunditz for a cryptic (and AI free) 64 bit puzzle for you (It's not too late to send us yours).

## [Messenger Pro updated again](https://www.riscository.com/2026/messenger-pro-10-1/)

via RiscOS Story · 2026-12-02, updated 2026-12-21

A little over a month after the significant version number change for Messenger Pro, which saw it reach the ripe old version of 10, another update has been released by R-Comp – and anyone who has purchased v10 is able to update to the new version free of charge. The software can be found on !Store. The update to version 10.1 builds on the new functionality that came with the v10 release, with improved HTML rendering for emails (including now being an option for RISC OS 4.xx users), and better…

## [RISCOSbits engages in some festive counting](https://www.riscository.com/2026/riscosbits-twelve-days-of-deals/)

via RiscOS Story · 2026-12-02, updated 2026-12-21

It’s that time of year when people throw up decorations and become all festive, and RISCOSbits is getting in on the act with a dose a special offers to celebrate the ‘Twelve Days of Christmas’. The offers – which don’t include an unnecessarily large collection of birds for you to find a home for – will begin on 5th December and run through to 19th December1, with the closing date chosen to allow any goodies you order that day to arrive in time for Christmas. Between those dates, “RISCOSbits will…

## [CachyOS Solves the Anti-Cheat Problem](http://www.linux-magazine.com/Online/News/CachyOS-Solves-the-Anti-Cheat-Problem)

via Linux Magazine · 2026-12-02, updated 2026-12-21

If you're a fan of CachyOS and a gamer, you've got more to be thankful for this year.

## [What Does the "K" Stand for in KaOS Linux Now?](http://www.linux-magazine.com/Online/News/What-Does-the-K-Stand-for-in-KaOS-Linux-Now)

via Linux Magazine · 2026-12-02, updated 2026-12-21

KaOS Linux has dropped KDE Plasma, but the name remains the same.

## [RISC OS 'Advent' Calendar 2026 - Techwriter goes 64 bit](http://www.iconbar.com/comments/rss/news2435.html)

via Icon Bar, RISC OS News · 2026-12-02

What you're seeing is a legacy 32bit version of Techwriter showing the original equations, and the document saved into LibreOffice.

## [WROCC Newsletter Volume 43:08 reviewed](http://www.iconbar.com/comments/rss/news2434.html)

via Icon Bar, RISC OS News · 2026-12-02

If you are a WROCC subscriber, you should have received the December edition of WROCC's mini magazine (bit of an early Christmas present for you).

## [b.log 2026/12/01 - Another bug splattered on the wall.](https://heyrick.eu/blog/entry/20261201)

via Richard Murray's blog · 2026-12-01, updated 2026-12-20

Another bug splattered on the wall.

## [RISC OS 'Advent' Calendar 2026 - Mark Stephens vibe codes !Claude](http://www.iconbar.com/comments/rss/news2433.html)

via Icon Bar, RISC OS News · 2026-12-01, updated 2026-11-28

I wanted an experiment to explore the pros and cons of vibe coding and and I wanted to be able to use AI on RISC OS - the solution was obviously....

## [FreeDOS development in "DOScember"](https://sourceforge.net/p/freedos/news/2026/12/freedos-development-in-doscember/)

via FreeDOS News · 2026-12-01, updated 2026-12-19

For "DOScember," I want to celebrate _real people_ writing programs for DOS! This month, share a DOS program you're working on -- ideally, something written with the tools we provide with the FreeDOS distribution, but "classic" tools are also fine. I don't have a "prize" for this, but I'll make a new page on the FreeDOS website to highlight any "DOScember" entries. Maybe it's a small DOS tool (like this) or maybe it's a larger app or game. Big or small! Useful or just for fun! There are only few "rules" to get highlighted on the "DOScember" page: 1. Must run on FreeDOS (I'd be surprised if it doesn't) 2. Must be open source 3. Must be 100% written by a human (let's make this "DOScember" about real people writing for DOS, not bots writing code for you)

## [WROCC December 2026 talk on Wednesday with Andrew Youll](http://www.iconbar.com/comments/rss/news2423.html)

via Icon Bar, RISC OS News · 2026-11-30, updated 2026-11-28

The December 2026 WROCC talk is on Wednesday 2nd December and starts at 7.45pm on Zoom. This month the speaker is Andrew Youll.

## [Refurb weekend: Silicon Graphics Fuel ... times two](https://oldvcr.blogspot.com/2026/11/refurb-weekend-silicon-graphics-fuel.html)

via Old Ventage Computing Research · 2026-11-30

We refurbished [a big purple Silicon Graphics machine](https://oldvcr.blogspot.com/2025/09/refurb-weekend-silicon-graphics-indigo.html) recently. Now it's time for a red minitower one that won't turn on.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhKwRBtd7ynuBquK3wBFF6SL2dhqQ6AASEmI2d4qY0FWiJSVijSufStITOzpuPnzQSWRbLnVBWHgzfakzz6uk6KBcSI7RgI6qy1R8Akees06CHzzN6XDXPNewA30mX5MnV4meygfhoG0h51T8fSMG2mxV46GL5d-vZtOxwVu0HV-pbiTs-8z1kQOTxkJU4/s320/PXL_20261115_043511372.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhKwRBtd7ynuBquK3wBFF6SL2dhqQ6AASEmI2d4qY0FWiJSVijSufStITOzpuPnzQSWRbLnVBWHgzfakzz6uk6KBcSI7RgI6qy1R8Akees06CHzzN6XDXPNewA30mX5MnV4meygfhoG0h51T8fSMG2mxV46GL5d-vZtOxwVu0HV-pbiTs-8z1kQOTxkJU4/s4080/PXL_20261115_043511372.jpg)

Even though SGI was then on the brink of boarding the Itanic with the McKinley Itanium 2-based Altix (released in 2003), the company was still making _some_ effort to wring more out of its legacy MIPS line, and in 2002 introduced a new fire-engine red workstation with the MIPS R14000A: the Fuel. Nothing less than a single-node version of the big beefy Origin 3000 crammed into a PC-style tower, it was more than it needed to be yet less than it ought to have been, providing solid computing power but with some curious compromises due to its form factor, aging technology and SGI's intended market placement.

As a result the Fuel elicits sometimes polarized opinion from SGI enthusiasts, and its tendency to blow chips and gobble power supplies and timekeeper batteries endears it even less to its detractors, particularly those who favour the later Tezro. However, I've already got enough hot and noisy machines in my office without one of those, and the fact that the Fuel _is_ more like a PC than any other MIPS SGI means certain kinds of replacements and upgrades are more feasible — and I really like the colour too.

So, when my top-spec 4GB 900MHz V12 DCD chewed through yet another NOS power supply, I took the opportunity to convert it to a standard ATX. This will require a few steps and a custom interposer board, but at the end we should be able to quell its hunger for power (supplies). While we're at it, let's also look at the similarly inert spare 800MHz system and see what's going on there too. It's time for a Refurb Weekend.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiqG121__nMATcqSstJ4bvVj3pdNPHlKDUl0tSJEOg2TxMdq21w9yrT0uoc7Hn6tpbcqBUk9rWhMQ3imMqg_FqTfswwqM_0o5uu4u3jP_O557HGJTXWK_R43o8FFSlXn50BH1lTtLS8iWu2Tymv7bGszE82EfU2Zf6_lHVAbGqEb8fun7qKQkX8yw1-nHw/s320/19960520-cw-sgi-cray.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiqG121__nMATcqSstJ4bvVj3pdNPHlKDUl0tSJEOg2TxMdq21w9yrT0uoc7Hn6tpbcqBUk9rWhMQ3imMqg_FqTfswwqM_0o5uu4u3jP_O557HGJTXWK_R43o8FFSlXn50BH1lTtLS8iWu2Tymv7bGszE82EfU2Zf6_lHVAbGqEb8fun7qKQkX8yw1-nHw/s2472/19960520-cw-sgi-cray.jpg)

For how the Fuel came to be, we need to rewind back a few years to Silicon Graphics' misfortunes in the mid-1990s. Under Ed McCracken, CEO since 1984 (and also chairman in 1994), the company had swelled to a billion-dollar enterprise. Like many major RISC vendors it competed against, SGI built their systems from the ground up, even the CPUs with their acquisition of MIPS Computer Systems (becoming subsidiary MIPS Technologies) in 1992 for $333 million \[about $800 million in 2026 dollars\]. This buyout was not without controversy as existing MIPS customers saw the purchase as SGI's attempt to corner the market, and many — notably DEC — bolted to other architectures. Later, attempting to expand to the high-tier HPC world, SGI bought iconic supercomputer designer Cray in 1996 for $740 million \[$1.6 billion\], unloading Cray's existing SPARC line to Sun shortly afterwards. Investors were dismayed because Cray was still in recovery from its 1995 Chapter 11 bankruptcy and substantial management resources would be needed to rehabilitate it. The 50,000-foot roadmap for the integration proposed a common architecture between Cray supercomputers and SGI workstations and servers, also based on MIPS, as well as source code and eventually binary compatibility in a process industry observers expected to take half a decade or more.

As it happened, McCracken's timing turned out to be even worse because of the rising spectre of Windows NT and falling prices for proprietary RISC hardware. In January 1997 SGI introduced the Octane as the successor to the popular [Indigo² family](https://oldvcr.blogspot.com/2025/09/refurb-weekend-silicon-graphics-indigo.html), cutting prices from ten to twenty percent on the older models and the low-end O2 previously introduced in October 1996. Octane's design strongly derived from the multinode Origin 2000 server and appropriately became SGI's new midrange workstation. However, earlier that same January Digital had already slashed prices on AlphaStations by thirty to forty percent, Hewlett-Packard did the same with their PA-RISC Visualize systems, and IBM and Sun announced similar reductions to come on POWER and SPARC hardware later that quarter. Meanwhile, sales of less-expensive Windows NT machines on commodity PC hardware tripled over the past year. Although such systems had made notable inroads into visual effects houses, contrary to popular belief that industry had never been one of SGI's most profitable market segments, but the upstarts were also becoming just as popular in defense, CAD and manufacturing — which were.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgqLJjP2zyBIWmTQEEX6tfYY-u4ZMh0KEEdvi7r7MccbTApbfoB9GdRZOQxHJqoZhmmbqDjLGHFtLbZtQ50vv4EvZcl0gr0e0_S-9OAperA-U4fhktmrFaHS2CZYd9ZCERpDPF-7Tis5aWOR1EhWkBAs-Qluddpnb1LilA-CH6rwtBK80Epi0xbETwdBhE/s320/r12kmap.png)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgqLJjP2zyBIWmTQEEX6tfYY-u4ZMh0KEEdvi7r7MccbTApbfoB9GdRZOQxHJqoZhmmbqDjLGHFtLbZtQ50vv4EvZcl0gr0e0_S-9OAperA-U4fhktmrFaHS2CZYd9ZCERpDPF-7Tis5aWOR1EhWkBAs-Qluddpnb1LilA-CH6rwtBK80Epi0xbETwdBhE/s1146/r12kmap.png)

The engineering and cashflow needed to keep SGI competitive was sizable, requiring years of development time for the R8000 and R10000 processors, and SGI's board was increasingly unhappy with how slowly products got to market and how poorly demand was forecasted. In May McCracken tried to mollify them by merging engineering and manufacturing into a single division, and announced a new processor roadmap (here reproduced from _Microprocessor Report_ May 12, 1997). This roadmap started with an enhancement of the R10K called the R12000, expected to hit at least 300MHz with just ten percent more die space; it would be built on a 250nm process size, enlarge the number of instructions in-flight, add a new pipeline stage, implement a new branch target address cache a la contemporary PowerPC, and expand the branch history table to compensate for the longer pipeline's larger mispredict penalty. Further into the future, the previously-announced "Beast" H1 core was scheduled for 1999 at 250nm and 2000 at 180nm, to be followed by a NUMA high-bandwidth "H2" core codenamed "Alien" (likely for the next Cray systems) somewhere around 2001. However, in September McCracken abruptly cancelled Beast and announced SGI would play for both teams, planning to introduce a parallel line of Intel-based NT systems in 1998, and set up a disastrous October in which SGI warned first-quarter results would be well below Wall Street expectations. SGI's stock price duly plunged over forty percent and McCracken was summarily ejected, with the company posting a $31 million \[$65.1 million\] loss at the end of the calendar year.

McCracken's successor in January 1998 was Rick Belluzzo, lured from a near-sure thing at HP where as exec VP and general manager of computer systems he was on the short list of successors for then-CEO Lewis Pratt. Few industry figures would become more reviled among SGI dweebs when Belluzzo announced the company's new strategy in April, and its name was Intel. At least initially, his plan envisioned a line of x86 workstations on the "low" end running Windows NT, with high-end hardware running IRIX, Silicon Graphics' proprietary Unix, ported to Itanium. Internally the company would turn its 25 business units into just six, namely NT workstations, Unix workstations, high-end graphics hardware development, Origin servers, Cray servers and supercomputers, and service operations, spinning MIPS back off as MIPS Technologies to concentrate on the embedded market. Alien was officially cancelled as a result, though the company reassured buyers it would still ship the R12K, and possibly others to follow.

SGI had no ready Intel hardware in the wings, however, and the Cray merger was stuck in neutral for want of a roadmap. As such Belluzzo's announcement was premature at best and reckless at worst, resulting in the company experiencing its own Osborne effect when legacy MIPS customers reduced further investment and potential new customers had little to buy. In July Silicon Graphics, facing a whopping $460 million \[$938 million\] loss for FY 1997-8, slashed prices up to 35 percent on the Octane and 45 percent on the Onyx2 visualization system, bringing the price down to "just" $75,000 \[$153,000\] for a deskside dual 250MHz R10000.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhEwkjn-vzhTrwxSv5R-CUThnICACg6oxDawMbRxOytZGGvo3bkw9uNudgNyQTsC3UE-yY61NZZWW_RoQl8aTaD4nhjNlb6UbUZed-ytY4YbPNSFgANcKxLMCEky8w__pLuCRdbTgjwrz5zZczu9_md9BdKLqtZs6Pdg6yqv1TZJ2TH0EI5HMe3jq6F21I/s320/1999-vw-ad-jan-orig-feb-1pg.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhEwkjn-vzhTrwxSv5R-CUThnICACg6oxDawMbRxOytZGGvo3bkw9uNudgNyQTsC3UE-yY61NZZWW_RoQl8aTaD4nhjNlb6UbUZed-ytY4YbPNSFgANcKxLMCEky8w__pLuCRdbTgjwrz5zZczu9_md9BdKLqtZs6Pdg6yqv1TZJ2TH0EI5HMe3jq6F21I/s2481/1999-vw-ad-jan-orig-feb-1pg.jpg)

In January 1999 SGI finally announced the first of the promised Intel workstations, the Visual Workstation family. Based on one or two Pentium IIs (the VW 320) or up to four Pentium II Xeons (the VW 540), it maintained the SGI's unique PROM GUI (we'll show the Fuel's spin of it when we get this working), and had custom hardware in the form of the Cobalt graphics architecture (a descendant of the O2's unified system and video memory scheme), Arsenic video chip and Lithium bus crossbar. SGI provided Windows NT 4.0 and the necessary Windows HAL components as it could not run IRIX, but it did start at just $3395 \[$6930\] for the base VW 320 and $5995 \[$12230\] for the base VW 540. Ars Technica was [fascinated by the unit](https://archive.arstechnica.com/reviews/1q99/sgivw.html) in their early preview, calling it "hard-core." "Sure, a normal PC can do these things \[Windows applications and games\]," the reviewers concluded, "but by the time you have completed your task, a Vis PC user will be your new boss." Reality was less rosy when units officially started shipping in February: the PCI slots were only 3.3V, limiting expansion options; its custom RAM was pricey; and while it came with integrated USB, composite/S-video and FireWire ports, FireWire never worked on the 320 and SGI ended up shipping them with an Orange Micro card instead. And that was assuming you could actually _get_ one, which due to manufacturing delays was nearly impossible for months.

Belluzzo's questionable judgment continued with his resolution, of sorts, to SGI's Nvidia lawsuit. In April 1998 SGI sued the young company, alleging their GPUs infringed on SGI's texture mapping patents. (It should be noted that SGI didn't sue ATI over similar infringement until 2006.) SGI was a bigger company with meaner lawyers and a plausible case, and under ordinary circumstances could have extracted significant terms from Nvidia, but no doubt to his legal department's profound outrage Belluzzo had other ideas. In July 1999, he unexpectedly unveiled a strategic alliance between the companies where, via a surreal announcement in which Jensen Huang publicly admitted Nvidia relied on SGI's innovations, Belluzzo unironically fountained effusive praise for Nvidia's "industry-leading technology" and the two companies' new and thoroughly asymmetric arrangement. In return for licensing SGI's patents, SGI would license Nvidia's, purchase GPUs from them, _and_ give Nvidia fifty of SGI's graphics engineers as a technology staff transfer. The upshot was SGI's practical withdrawal from the growing modern GPU market, all but ending the Graphics part of Silicon Graphics in one swooping stroke.

But what really roiled the market was the announcement he made in August: both the NT division and the ailing Cray were to be spun off as well, the company would cut 1500 jobs and narrow its focus to Linux hardware (like the new SGI 1400, a Pentium III Xeon server), and most controversially, even IRIX itself would be completely phased out. Only high-end Origins, still the company's primary bread and butter to Belluzzo's obvious chagrin, would still be MIPS, and MIPS would only be offered to those markets where, in his words, "we have competitive advantage." At this the board of directors had finally had enough and Belluzzo decamped for Microsoft within weeks, but the damage was done.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjYr69asU1dXcj2ATW_ix3qIC-stp90TFMzVp49y-BL7e7Ssz2LJfm52-ry1A3wt-7P9MIKm5dddXkcrFBZL0uoLgIGgnU53NkzZ8_8SZYsDCURzyy0MEQ9K2n0hBnwgb9ZXuIiWobO9_299XFB5NMP8hu6Vb-woodMZTniPXf5MOpOSR9YMkV8K25ZmEU/s320/19990830-cw-belluzzo-out.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjYr69asU1dXcj2ATW_ix3qIC-stp90TFMzVp49y-BL7e7Ssz2LJfm52-ry1A3wt-7P9MIKm5dddXkcrFBZL0uoLgIGgnU53NkzZ8_8SZYsDCURzyy0MEQ9K2n0hBnwgb9ZXuIiWobO9_299XFB5NMP8hu6Vb-woodMZTniPXf5MOpOSR9YMkV8K25ZmEU/s2472/19990830-cw-belluzzo-out.jpg)

Upon Belluzzo's precipitous exit Robert Bishop was quickly installed as CEO, an SGI veteran since 1986 who had built their international sales apparatus and later joined the board of directors in 1993. Bishop's long history with the company made him more understanding of legacy MIPS in the product line, though Belluzzo's strategic mismanagement unavoidably hung heavy: the depletion of the graphics team to Nvidia left SGI's once-storied 3D hardware cursed to never again lead the industry, and Belluzzo's all-in bet on IA-64 stalled out the company when the first-generation Merced was badly delayed, making the CPU designers tread water by iterating on merely incremental improvements to the R12000 core. Nevertheless, in June 2000 Bishop reversed Belluzzo's mic drop with the Octane2 and the new "Odyssey" VPro graphics architecture, succeeding the upgraded IMPACT series introduced in the Indigo² and enhanced for the original Octane, and in July came the new R12000 Origin 3000 server and Onyx 3000 visualization systems, multinode rackmounts based on "bricks" wired by an improved NUMAlink interconnect descended from the Origin 200/2000 and Onyx2. "We are committed more than one hundred percent to the future of MIPS/IRIX and to development on that platform," Bishop declared to _Computerworld_, adding, "We'll be putting Linux only on the Intel platform, not on MIPS."

Although the O3Ks notched immediate sales wins, already sending eighteen Origin 3000s and 27 Onyx 3000s to the U.S. Air Force by November, Bishop was still forced to hedge his bets on the low end. In May 2000 came the next generation of PC Visual Workstations; the first generation with its unusual crossbar bus and O2-derived graphics had not sold well and was aging worse, and required yet another custom HAL for Windows 2000. For the second try with the VW 230, 330 and 530, there would be _no_ custom hardware: these were off-the-rack Pentium III PCs running regular Windows NT/2K or Linux, and as part of the lawsuit "settlement," came equipped with Nvidia GeForce and Quadro GPUs that were confusingly sold as part of the VPro line despite having nothing to do with the Odyssey chips (other than what Nvidia ripped off, of course). When new interest failed to quickly materialize, just one month later SGI cut the starting list price on the VW 230 eleven percent from $2725 \[$5340\] to $2420 \[$4745\], largely to no avail.

Meanwhile, true to Bishop's word, the first 500MHz R14000s were announced in July 2001 for the O3Ks, fabricated by NEC on a smaller 130nm process and modestly boosted with support for DDR SDRAM and a 200MHz bus. On the MIPS workstation side, the second generation O2+ was itself announced in August 2001 with its own 400MHz R12000A option, plus CPU and graphic upgrades (including the new VPro V10 and V12) for the Octane2. However, management saw little payoff in a future low-end successor to the O2+ when the ailing PC VW line had been intended to assume that market role, and didn't. Rather than amp the Octane's older architecture up further or develop new glue silicon for a completely different design, it would be both more feasible yet more economical to instead produce a new midrange workstation the same way Octane was, only this time based on the Origin 3000. And that system, codenamed "Asterix", was the Fuel.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjr1vYOPxvfkP9lmESOC7OwaebA3szz0ZozpO1lzyInDA6jIpasZNMZ1P8cpGhZCK2P7BbCk_086wA4W_7qX93sBaHpDD_IigX1QHduLnTCD9O4M5Jxx3WnwlgUQg7DrZ0AT0jA9NgSvR2jBatHqSD5RJVqcIQ39oNBIqK4rndMQ9ohiX1os0rhrg6vcXg/s320/3215o.png)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjr1vYOPxvfkP9lmESOC7OwaebA3szz0ZozpO1lzyInDA6jIpasZNMZ1P8cpGhZCK2P7BbCk_086wA4W_7qX93sBaHpDD_IigX1QHduLnTCD9O4M5Jxx3WnwlgUQg7DrZ0AT0jA9NgSvR2jBatHqSD5RJVqcIQ39oNBIqK4rndMQ9ohiX1os0rhrg6vcXg/s2847/3215o.png)

The Fuel, introduced January 2002, was a conscious attempt to build a new family of PC-like IRIX workstations around a PC-style case and logic board, with proper 5.25" bays in front, PCI slots and even a physically similar power supply, but MIPS guts inside merging the market philosophy of the doomed PC Visual Workstations with technology from the latest Origin systems. Initial prototypes were blue before settling on an arresting shade of scarlet, the first red Silicon Graphics system since the Crimson. SGI's marketing called it "the first in a powerful new line of next-generation workstation products ... designed to maximize the performance of desktop applications while offering unprecedented price/performance value."

Even so, although Fuel was deliberately designed to be less expensive to build, it was never intended as a low-end system, and upon Fuel's introduction the O2+ and PC Visual Workstations were in fact removed from the market (which were). Indeed, its initial price of $11,495 \[$21,380\] for the basic 500MHz R14000A and VPro V10 graphics cemented its midrange position despite being 35 percent cheaper than the original base Octane2. On the other hand, Octane2 _was_ still on the market, so to avoid cannibalizing sales Fuel was artificially limited to a single processor and "just" 4GB of RAM — even though being effectively a single-node Origin 3000 it was absolutely capable of more. If you wanted 8GB of RAM or dual CPUs, you bought an Octane2 instead, and just put up with the fact that its oversized case had nowhere to put an optical drive.

Although customers groused about its limits, the Fuel was a tractable workstation design that fit well in offices, and while it failed to attract much new business from those who didn't have existing SGI-MIPS hardware it did sell in some numbers to those who did. It also received upgrades; the R16000 (codenamed "N0") appeared in January 2003, primarily a die shrink to 110nm with larger caches, and was offered for the Fuel initially as a 700MHz part. The Octane2 notably didn't get this chip, which hinted at its imminent replacement later in July not by a new Fuel-derived system but rather by a _different_ Origin 3000-based machine, the Tezro. Tezros started at $20,500 \[$37,100\], comparable to the Octane2 they replaced, and came both as NUMAlink-able rackmount nodes — an option never offered for the Fuel and blurring the line between a Tez and a basic Origin/Onyx system — or in its own symmetrically warty case as a standalone workstation (but hey, hypercube). Each node or workstation could have four CPUs and up to 8GB of RAM, configurations never available for the Fuel either, which subsequently came to bring up the moderately expensive rear.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjNG_BkepKfgZnoK2oANOhCD8Ix9dW9BSmQkVI_7Z8HncnNQHRf724g5oqbEZPg0EvouUN2kWZNs-1lt71Pb5ph6KIncVhWZp8HIxcrkY1Xb9_l4A6JBZ0hDSJVuIivm0zZvIuAT9WzXMu1RJLiT3GcBn8P1GhNeZXWFIzzlxC6HVpT9PnMNI4tXtH-198/s320/PXL_20260612_201018223.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjNG_BkepKfgZnoK2oANOhCD8Ix9dW9BSmQkVI_7Z8HncnNQHRf724g5oqbEZPg0EvouUN2kWZNs-1lt71Pb5ph6KIncVhWZp8HIxcrkY1Xb9_l4A6JBZ0hDSJVuIivm0zZvIuAT9WzXMu1RJLiT3GcBn8P1GhNeZXWFIzzlxC6HVpT9PnMNI4tXtH-198/s4080/PXL_20260612_201018223.jpg)

Silicon Graphics systems _mog_, uh, fellow kids, and even the Fuel's cheaper visage is unmistakable. This is my regular Fuel and the fastest SGI system I personally own. Near the end of Fuel's sales lifetime R16000A systems and upgrades appeared, basically SGI's term for R16K chips faster than the base 700MHz. Of those configurations, the Fuel topped out at 900MHz and never got the fastest 1GHz R16000A, which was only available for Tez and Origin/Onyx systems and then only to selected customers. I cobbled this one together from a 900MHz card and multiple other upgrades I collected over time. When it failed to power on recently, I was pretty sure that the PSU had blown once again, and now it's time to deal with that once and for all.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEi8nO4oD8knZ-Yss2N6VxBFVlI6j1bpKMR1Yd2E3JJLnkrKy19M-MwOx3PMcuNamiIdH-b_CSt7a_DiNsPMRTvDPhl5mF_yilC4d5A5eOOcZhAPXWbvixkCMn01oshjlKMJtNQkjt7JJbNtauj4815UyFYU1M6jacZ0TXoBaD67gbGALNibcNMz5FIeLfk/s320/PXL_20260612_201043972.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEi8nO4oD8knZ-Yss2N6VxBFVlI6j1bpKMR1Yd2E3JJLnkrKy19M-MwOx3PMcuNamiIdH-b_CSt7a_DiNsPMRTvDPhl5mF_yilC4d5A5eOOcZhAPXWbvixkCMn01oshjlKMJtNQkjt7JJbNtauj4815UyFYU1M6jacZ0TXoBaD67gbGALNibcNMz5FIeLfk/s4080/PXL_20260612_201043972.jpg)

Octane and Octane2 have certain advantages over Fuel, notably multiple processors, built-in audio and a higher RAM ceiling — though also note that Fuel has faster CPUs, faster SCSI, faster RAM and faster bus speeds overall — but in my view their case, which is bulky, heavy and awkward, is definitely not one of them. Besides the size and weight, Octanes have no conventional 5.25" bays, while the Fuel has two. Here they are occupied by a DVD-ROM drive which I used to replace the original CD-ROM, and a rebadged Sony SDT-11000 4mm DAT/DDS tape drive which was factory-installed but isn't currently working. The bays are accessed by a hinged door which is often broken off or won't stay shut in secondhand units, and I put in some time and a bit of bread a while back to find a couple spare NOS front fascias in good condition (nerd looksmaxxing, um, fellow kids). This door also exposes the power, reset and (accessible by pin) NMI buttons, while the general status of the system is communicated by the clear LED bar next to the door which shows either red or white, flashing or solid.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEilBITDvTaWkoInD8oPmE440E0aonNHxBwwRhuht04AsIzQBKMyoluWwPWYYeW4pyq_JEvqbSRcMvwy6vL3RQ-_eA4KMHM_hranCBS3iwkAL2UC_-gusSQZrFa3EZ0O1i_aBA96WrMMr5LZ85rcK58ZTcFvHv3WQRenGH2rT3a2xF67hKsDE3SjivHkFyA/s320/PXL_20260612_201110383.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEilBITDvTaWkoInD8oPmE440E0aonNHxBwwRhuht04AsIzQBKMyoluWwPWYYeW4pyq_JEvqbSRcMvwy6vL3RQ-_eA4KMHM_hranCBS3iwkAL2UC_-gusSQZrFa3EZ0O1i_aBA96WrMMr5LZ85rcK58ZTcFvHv3WQRenGH2rT3a2xF67hKsDE3SjivHkFyA/s4080/PXL_20260612_201110383.jpg)

Other than the plastic front fascia, the case is steel, with the red applied as a coating which is not particularly durable. The rear clearly shows the PC Visual Workstation influence; a casual glance would not distinguish Fuel much from the era's typical minitower PC, though there are a few unusual features.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEi8Xf4fWYmdDH-FTWBPLi2VIeKdny6BWEjwuNgW9N3XLJpXO-QOEOrXLmcw1-xf8vEfZDy8sZND9PipVhs43fH5znv25D9Xg_h1S1oZbnBTs8VLbxQwkJC1dJXeFAGxGABAK5d6SyWDpRvnb3ALGT6mzzAqd8WLUpbi9l2sCnDapvF_Q0T8oQCcEZJFMTU/s320/PXL_20260612_201156505.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEi8Xf4fWYmdDH-FTWBPLi2VIeKdny6BWEjwuNgW9N3XLJpXO-QOEOrXLmcw1-xf8vEfZDy8sZND9PipVhs43fH5znv25D9Xg_h1S1oZbnBTs8VLbxQwkJC1dJXeFAGxGABAK5d6SyWDpRvnb3ALGT6mzzAqd8WLUpbi9l2sCnDapvF_Q0T8oQCcEZJFMTU/s4080/PXL_20260612_201156505.jpg)

The first is the PCI card door. Instead of the usual screw-in-the-frame arrangement for individual cards, the door secures all of them at once. The only card installed here is an audio card, a M-Audio Revolution 7.1 and the OEM version of the SGI DM8, as Fuel notoriously lacks onboard audio. Specific Audigy cards and 3.3V-modified RAD digital audio cards will also work and are a common upgrade. Certain FireWire cards can substitute for the SGI DM10, the Adaptec AFW4300B _in the red PCB form_ being popular, and of course [various SCSI, Ethernet and USB cards can be used](https://wiki.preterhuman.net/SGI_Fuel), but IRIX only supports a very small number of USB devices. The bottommost two slots are 64-bit 66MHz slots, though any 33MHz card installed there will drop both slots to 33MHz. The top two accept 32 or 64-bit cards at 33MHz, and the topmost one can only be half-height due to internal space limits, so I put the audio card there. The Post-It on the door is a reminder to me about connecting to the L1 service processor. More about that later.

The second is the VPro video module at the bottom, using standard DVI ports. These were officially BTO options and SGI never supported Fuel users upgrading their own video cards, though of course many did so. Although Fuel internally uses the XIO bus like Octane, the Fuel VPro module is not a "regular" XIO card and doesn't use Octane's obnoxiously delicate compression connectors. VPro (specifically the "Odyssey" architecture) was the last of the SGI in-house "OpenGL on a chip" lines and is better considered a geometry accelerator than a full GPU, even by the standards of the time. The first generation V6/V8 VPros had 32MB and 128MB of video RAM respectively, of which 8MB and 104MB were available for textures, and had a curious flaw that prevented using many common desktop resolutions. The second generation V10/V12 corrected this flaw and can be coerced to run at 1920x1080 or 1920x1200, but it has only the same amount of VRAM and was basically the same chipset with a die shrink and a faster clock. VPro supports 48-bit RGBA and had some then-advanced features like hardware specular shading with per-pixel normal interpolation, and combined with relatively powerful geometry and raster engines it was adept at the solid-model rendering tasks it was primarily intended for. Unfortunately, it was also seriously limited by memory bandwidth and poorly performing texture mapping, features that were to soon become more relevant, and it was quickly surpassed in the market. None of this applies to the odd-numbered VPro chips, which are Nvidia designs and never supported on any SGI MIPS hardware.

This particular video module is a V12 DCD ("Dual-Channel Display"), shipped as a special configuration of the video module, though a standalone DCD upgrade card was also available for Octane. The DCD is not a second video card, which is not possible with Fuel, but it does enable one video card to drive and span two displays. Although a DCD is not required for stereoscopic 3D shutter glasses support, it substantially facilitates it, something (being a 3D enthusiast) I'd like to set up one of these days. The DCD does have some limitations: it is only supported on the V12, and the video memory is essentially divided between the displays, meaning a single display connected to a DCD when a dual channel mode is active ("2@" configurations) gets only half the VRAM (and TRAM). On the other hand, certain display resolutions are easier to configure on a DCD than on a single-channel V12.


[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjnYGLMBcqERW8lDVgEqQnG8PH0s_C_0QAQZPJc3p-uiFnvEaL9ZYQv2yc6KGKYsvFkACD1_HYHHiWsX7AQjA34x50DCz7Vf5csGLMEntSXfM9AHza_kEpgeAry16fK_H0chyphenhyphencm6EsNYLexMOJKnL6CwUj-PENtakfjoILNNqJ5DayJ_bmdb4TStG8J480/s320/PXL_20261129_011829125~2.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjnYGLMBcqERW8lDVgEqQnG8PH0s_C_0QAQZPJc3p-uiFnvEaL9ZYQv2yc6KGKYsvFkACD1_HYHHiWsX7AQjA34x50DCz7Vf5csGLMEntSXfM9AHza_kEpgeAry16fK_H0chyphenhyphencm6EsNYLexMOJKnL6CwUj-PENtakfjoILNNqJ5DayJ_bmdb4TStG8J480/s4080/PXL_20261129_011829125~2.jpg)

I only have one V12 DCD and we won't need to dig it out for this task, but here is my spare V12 card. There isn't much to see; the board is dominated by just two ASICs, the Buzz ASIC (big heat sink) and the PB&J "pixel blaster and jammer" ASIC (little heatsink), with scattered SDRAM chips and other logic. Buzz is a single-chip graphics pipeline running at 266MHz that SGI describes as "very similar to a RISC architecture." It is compliant to OpenGL 1.2 and provides hardware accelerated geometry, transformation, lighting, clipping and texture mapping. The SDRAM is directly accessible to it on a 133MHz bus. After rendering a frame, Buzz uses PB&J to output it to the display device, which is only accessible through Buzz (only Buzz appears on the system bus, and all operations must pass through it).

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEizuqI_Y4udOLzDc8GaWTAGBdkbaiJ1nK91aPF3EbEhyphenhyphen0NnYnbVMvDXECFFQyTKi3f3NXZFIgGDXr7ZBoJSsWTXuJW9aIPjjoJqhynvl6EHqrYuTKIp1QbDbMpdyBaCWVt_yQM0FjOpH6ZBAhNTXckx3S-1TFbZzyGN7uiIF_XppujE07PbgQ0i3-vFM_4/s320/PXL_20261129_011931353~2.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEizuqI_Y4udOLzDc8GaWTAGBdkbaiJ1nK91aPF3EbEhyphenhyphen0NnYnbVMvDXECFFQyTKi3f3NXZFIgGDXr7ZBoJSsWTXuJW9aIPjjoJqhynvl6EHqrYuTKIp1QbDbMpdyBaCWVt_yQM0FjOpH6ZBAhNTXckx3S-1TFbZzyGN7uiIF_XppujE07PbgQ0i3-vFM_4/s4080/PXL_20261129_011931353~2.jpg)

The V12's case anchor is on the underside along with the attachment point for the DCD option. Some of the SDRAM is scattered here too (Samsung K4S643232F, a 2 megaword x 32-bit SDRAM).

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjjxhYCLepjA_arnrlS5tpLF-ttkq2nJTGx9x6GVnF3SZ5-YgAh_og6icePccugquf2thTwnG_4BHJXul242RyTW7EazmUUu7LUSfVglI0UdEngfa-3vgmbNOo4BlMI-BusgzWm9UgiOrXhEUhPCuOXk-09_K4NhGrcrPnRmgTfJJmOhCEvSb99SW7EGRE/s320/PXL_20260612_201252862.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjjxhYCLepjA_arnrlS5tpLF-ttkq2nJTGx9x6GVnF3SZ5-YgAh_og6icePccugquf2thTwnG_4BHJXul242RyTW7EazmUUu7LUSfVglI0UdEngfa-3vgmbNOo4BlMI-BusgzWm9UgiOrXhEUhPCuOXk-09_K4NhGrcrPnRmgTfJJmOhCEvSb99SW7EGRE/s4080/PXL_20260612_201252862.jpg)

The top half of the Fuel's rear is even more PC-like, with a regular-looking I/O plate for the ports. There are two USB ports and two PS/2 ports for keyboards and mice, two RS-232 serial ports, one IEEE-1284 parallel port and 10/100 Ethernet. The only unusual port is a USB-B port for the L1, but this requires special software, and we have an easier way to connect (again, read on). The large case fan and top-mounted power supply would look familiar to any PC builder in the early 2000s. This unit is serial #0800691073D5. All Fuels are model ("compliance model number") CMN017.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjysupiwGfr9Jbf5JDw7Rw3Vq0lvvMk1A8S1D5tG2o3Kcj_Hu8Iphzh-Niekwh-xAkPpNW_lUPqtABNe_yqibywVPtNCGqZroEf5anNC7CNcthccRBh3v72HXOBTyCglbUmBIbYh_D5uYOT0tu-4_FTtoSe_hXQ8TWC606o5SIgLMaNIhgMgSsG-SQWqA4/s320/PXL_20260612_201327460.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjysupiwGfr9Jbf5JDw7Rw3Vq0lvvMk1A8S1D5tG2o3Kcj_Hu8Iphzh-Niekwh-xAkPpNW_lUPqtABNe_yqibywVPtNCGqZroEf5anNC7CNcthccRBh3v72HXOBTyCglbUmBIbYh_D5uYOT0tu-4_FTtoSe_hXQ8TWC606o5SIgLMaNIhgMgSsG-SQWqA4/s4080/PXL_20260612_201327460.jpg)

We have two tasks for this refurb: overhaul the power supply, and then replace the snaphat lithium NVRAM battery, since it is also almost certainly dead. Fuel uses a modified WTX power supply, a short-lived attempt by Intel at a unified workstation supply standard, with an [Intel 860](https://en.wikipedia.org/wiki/List_of_Intel_chipsets#Pentium_4_chipsets) ( _not_ i860) [compatible P1 connector](https://pinoutguide.com/Power/wtxmain_pinout.shtml) and an 6-pin P3 in an 8-pin shell. They were produced by several OEMs but all were of uniformly low quality and with this one's death every single one I have ever had in stock has perished. They have also been heavily implicated as the cause of "ENV disease" where the Fuel's DS1780 environmental monitoring chips get blown out and prevent the system from starting, which can be tedious to repair.

The machine will refuse to stay powered on if expected fan signals from the power supply are not present, but it's possible to get around this by disabling the Fuel's internal environmental monitoring. However, doing so is inherently risky since _all_ fan speeds will no longer adjust to temperature and a few unlucky people have wrecked their VPro boards this way when the chips overheated. In 2010 Kuba Tyszko developed an adapter set for ATX supplies that routes the proper power pins and synthesizes acceptable fan signals, and later offered a revised draft of this design for purchase (in the Ziploc bag) which I nabbed with the intent of doing the conversion when I ran out of spare power supplies. I didn't get around to it at the time, and he later refined it further into a one-board design with some additional features which [he offers for sale](https://kubatyszko.com/) (I don't get a cut, I just know he does good work), so I bought one of those. That unified board is what we'll install.

From my discussions with him it's worth noting that the OEM supplies provided more amps on +3.3V and +5V than many modern power supplies which tend to emphasize +12V for GPU power, and in that regard higher watt modern supplies are not necessarily better. Looking at the three known power supplies for Fuel, which ranged from 430W (NMB) to 460W (Sparkle and HIPRO) and assuming the manufacturer specs are at all accurate, the lowest rated current bounds are +3.3V 27A, +5V 27A, +12V I/O 15A, +12V CPU 15A, standby +5V 2A and -12V 0.6A. Notice that they have independent +12V rails. The Rosewill 650W I'm using here is rated to +3.3V 18A, +5V 18A, +12V (total) 54.1A, standby +5V 3A and -12V 0.3A, with a common +12V rail. For comparison, I also have a Rosewill 1000W on the shelf, and the only difference is the +12V rail, which now goes up to 83.3A — the additional 350W went entirely to that and _none_ to any of the other rails. Note from the future: So far in practise it seems fine, but my config may not be your config, so your mileage may vary.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEh4KMVe0gSaaDDokpAMccXa8_4uow1ReYhEoAcPFk78zckN9LO-NLz5Hmvhf4Bs-f1bWHLUOARFwfTj91YudrLFWm4kcbEpTYDz5AnNoiAT-LQF27EMk3GC0ksKMUBZz_pCx_ZO4tqrRMzaghZq1sr88Bq3sWRRfrVMh43A968SAzwQ_mt8mEO3qi5Dee4/s320/PXL_20260612_201353107.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEh4KMVe0gSaaDDokpAMccXa8_4uow1ReYhEoAcPFk78zckN9LO-NLz5Hmvhf4Bs-f1bWHLUOARFwfTj91YudrLFWm4kcbEpTYDz5AnNoiAT-LQF27EMk3GC0ksKMUBZz_pCx_ZO4tqrRMzaghZq1sr88Bq3sWRRfrVMh43A968SAzwQ_mt8mEO3qi5Dee4/s4080/PXL_20260612_201353107.jpg)

Access to the interior is easily furnished by removing the side panel. This is attached by thumbscrews.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiVgEr21yTKRuKMRCJz7U4uRW2W2nlYmV5CxZUyU9IxZdwo2aDa1abS2Qj5PEOSbZUIHN_2YFTp_0w19nRt_OhfAbFZmZQ2DsRUG8xVt4L30PHvH8pnRVlQb3rqBMifLO5-a8Mhyphenhyphena0HvNNQgNgL2B-4YEMaAn7D82RS_FdoNcYxfHsTV0PwmLGSZWpEThg/s320/PXL_20260612_201843776.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiVgEr21yTKRuKMRCJz7U4uRW2W2nlYmV5CxZUyU9IxZdwo2aDa1abS2Qj5PEOSbZUIHN_2YFTp_0w19nRt_OhfAbFZmZQ2DsRUG8xVt4L30PHvH8pnRVlQb3rqBMifLO5-a8Mhyphenhyphena0HvNNQgNgL2B-4YEMaAn7D82RS_FdoNcYxfHsTV0PwmLGSZWpEThg/s4080/PXL_20260612_201843776.jpg)

The inside of the Fuel is pretty cramped and another complaint of its detractors is the heavy use of cabling, again like a PC, but not like other SGI MIPS workstations (compare with [the interior of the Indigo2](https://oldvcr.blogspot.com/2025/09/refurb-weekend-silicon-graphics-indigo.html), where there is relatively little cabling). However, you can also visually parse where everything is immediately: the logic board in the back, the power supply up at the top left/northwest, the 5.25", internal drive bays and spare mounting rails at the top and mid right/northeast, and the PCI card slots and video module at the bottom. The (HIPRO 460W, in this case) power supply sits on a little shelf with a lip that holds it from the top. The video module is covered by a sheet metal shell ostensibly to reduce electrical interference and facilitate airflow, and the entire graphics module assembly is secured in place with a hidden anchor on the case bottom.

Cooling is an obvious problem in this design, so there are six fans in total for which SGI helpfully used a bright blue plastic to mark much of the airflow path. Airflow goes front to back, pulling cool air in through the grating in the front fascia and exhausting hot air out the rear _Blazing Saddles_-style. The primary cooling mechanism is the large case fan we saw at the back serving as exhaust; a big plastic baffle directs air past the logic board, the RAM and the CPU. The PSU has its own monitored fan, the VPro module has _two_, and then one fan each for the PCI slots and the hard disk bays. Surprisingly, in normal operation the Fuel is not a very noisy system, compared to, say, my Power Mac G5 Quad or MDD G4.

On top of the VPro module is a coiled DE-9 ("DB-9") cable. This is the null modem connection for the L1 service processor, which is an RS-232 port directly on the logic board, and I just leave it connected so I don't have to go mucking around with the inside as much. Again, more on that shortly.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEi234GjNLVKMGi2EJgqAajO1Mj-8rAV2t4WD-Bumw7j2eF8R7CYHG_K7Jexp6R7J6Ci0mg870nOa1IyRlo0jd57dNSXbJBnkrgGYDX5lXnIbX9uL8NPfStWj4oUVBT40RlqBAzzstPuoTByuiFrwZX0WDIsf6JDvCLH0yNCi5R_qM4_fMvWQ9Zu3j_2hS0/s320/PXL_20260612_202309798.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEi234GjNLVKMGi2EJgqAajO1Mj-8rAV2t4WD-Bumw7j2eF8R7CYHG_K7Jexp6R7J6Ci0mg870nOa1IyRlo0jd57dNSXbJBnkrgGYDX5lXnIbX9uL8NPfStWj4oUVBT40RlqBAzzstPuoTByuiFrwZX0WDIsf6JDvCLH0yNCi5R_qM4_fMvWQ9Zu3j_2hS0/s4080/PXL_20260612_202309798.jpg)

The first step to removing the power supply is to swing out the lower hard disk bay. The single drive here is a 10Krpm Fujitsu MAW3073NP, a 73GB Ultra320 LVD and a fast hard disk for the era. After removing the hard disk(s)'s SCSI and power connectors, a single screw ...

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjivkTtye44MGl0CeX3S_vXnssVMGcFNDcigKS1_A_8OWu6UinFNqOYG2ZgSEY1NYlWgEGiTJJeZNIzKJzfr3MuRh_ZMfHICZiP0NtIo4zsRQAW9O7U91u223usuu4TIBIrI0hhMMRKtAYnIwGjYerLn8KEfu4CWxq38lz-YALgFFGDv4w2hXU2pWh7QS8/s320/PXL_20260612_202333458.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjivkTtye44MGl0CeX3S_vXnssVMGcFNDcigKS1_A_8OWu6UinFNqOYG2ZgSEY1NYlWgEGiTJJeZNIzKJzfr3MuRh_ZMfHICZiP0NtIo4zsRQAW9O7U91u223usuu4TIBIrI0hhMMRKtAYnIwGjYerLn8KEfu4CWxq38lz-YALgFFGDv4w2hXU2pWh7QS8/s4080/PXL_20260612_202333458.jpg)

... frees the bay to come out (a little lock tab under it is pulled to allow it to rotate).

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhc5oJQySo_o6WQRgWNDr8tdFYRkjFoScZVMLKdd2WlcSgrQm-oH5kXcjYWopIq5YK6T_j43qf9jVCCrs90yxXE3NKWmHlYtpcCx0YXbjHum92TxaE7KM5cC0n82wqJwfI0FOwo02EWeBZ_RcJfD7TgAHOHmr9dmHwYGxJqk-xDJOdSbasLU-5q-bUFGHQ/s320/PXL_20260612_202354158.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhc5oJQySo_o6WQRgWNDr8tdFYRkjFoScZVMLKdd2WlcSgrQm-oH5kXcjYWopIq5YK6T_j43qf9jVCCrs90yxXE3NKWmHlYtpcCx0YXbjHum92TxaE7KM5cC0n82wqJwfI0FOwo02EWeBZ_RcJfD7TgAHOHmr9dmHwYGxJqk-xDJOdSbasLU-5q-bUFGHQ/s4080/PXL_20260612_202354158.jpg)

Next, we reach in and pull out the baffle straight out from its securing clips and tabs. This exposes much of the upper logic board. If we wanted to access the full logic board, the next step would be to remove the stiffener bar the hard disk bay attaches to, but we don't need to do that to work on the power supply.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhrPS6wvWJMl9JqdhvQcKQaB8aEh902okMSwp-AEWve0onlm5akjN3f7sTFgTU-EqJJYHbZ94yhKxG9_yXpycrI8vYvUdQhq5M9WbpvWrrfcIj6pDNuwu0ByoDgIFQnkBgluBaBeNqqm5uHGASpLkw4rZB-wODm7GFvbWmK8EUXooE5khOSa02Xm0oBK80/s320/PXL_20260612_202417630.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhrPS6wvWJMl9JqdhvQcKQaB8aEh902okMSwp-AEWve0onlm5akjN3f7sTFgTU-EqJJYHbZ94yhKxG9_yXpycrI8vYvUdQhq5M9WbpvWrrfcIj6pDNuwu0ByoDgIFQnkBgluBaBeNqqm5uHGASpLkw4rZB-wODm7GFvbWmK8EUXooE5khOSa02Xm0oBK80/s4080/PXL_20260612_202417630.jpg)

Fuel is officially an IP34 ("Inhouse Processor") system, though to software it appears as an IP35 — the same as the O3Ks — making it in practice a single-node Origin 3000/Onyx 3000. The O3Ks are organized around various sorts of _bricks_, for which an exact and exhaustive list would be beyond the scope of this article, but in the Fuel's case is effectively presented as a single _C-brick_ where the CPU, Bedrock interface ASIC and RAM live. Tezro rackmount nodes and workstations (IP53 and IP59) are also logically single C-bricks, and also look like an IP35 to IRIX, but Tezro supports additional CPUs and RAM in each brick.

In this view, below/south of the four RAM DIMM slots, are Xbridge (left/west) and Bedrock (right/east). Xbridge in Fuel contains both the southbridge to PCI and Super I/O devices and the Xbow crossbar for XIO, the Fuel's internal bus, which is also used in the Octanes, later Origin/Onyx servers and Tezro. XIO is 16-bit and runs at 400MHz. It is implemented as a set of two unidirectional packet-switched channels over which high-speed microtransactions are conducted between up to eight fully symmetrical devices. These devices are typically arranged in a star topology, and in Fuels the embedded Xbow's XIO endpoints ("widgets") are the Buzz chip on the VPro module, Bedrock, and the Xbridge's embedded southbridge. (The Fuel Diagnostic Reference Manual refers to the Fuel DCD as another embedded brick, an _X2-brick_.) Bedrock is the memory controller for the C-brick, making it more or less analogous to a PC northbridge, but in multinode Tez and O3K systems Bedrock also handles NUMAlink connections either directly to another C-brick or to a router. This functionality doesn't exist in Fuel, so here it serves as "just" a northbridge and the CPU's gateway to XIO.

A few other landmarks are also worth pointing out. Between Xbridge and Bedrock is the other end of the SCSI LVD connector going to one of the two onboard SCSI channels provided by an QLogic ISP12160A (hidden behind the cable). This controller is attached as a PCI device and has its own proprietary 16-bit RISC CPU that runs from external ROM and RAM. Its second SCSI channel is used for the slower 50-pin single-ended narrow SCSI bus to the DAT and optical drive so that LVD devices on the other channel can run full speed. Also visible between Xbridge and the first PCI slot is a Dallas DS1742W timekeeper. Like all Dallas timekeeper chips, it has an embedded lithium battery and many have or will die. We'll come back to this. It augments system ID information stored in the 8-pin Atmel EPROM next to it. The bright yellow "chip" next to the DIMM slots is the snaphat battery for system settings and we'll come back to that too when we fire all this up.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhejnYVgUv113EZv4lKTh-EPerT8_vcUqGUtBruNrzYkIXXEkTjFMKONgPh-umVgkPCkOqMJNHzfLEn85RciE-2UPVVnbBW6FDqkiTZuO5BAUzZt5-Qd1RqG6BfLu7YYwulBETgwll3HHblXdfz88WJvhOFoUsOHr2Q4A8sC17y8YvHjhLnByNncLNUems/s320/PXL_20261114_184259111~2.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhejnYVgUv113EZv4lKTh-EPerT8_vcUqGUtBruNrzYkIXXEkTjFMKONgPh-umVgkPCkOqMJNHzfLEn85RciE-2UPVVnbBW6FDqkiTZuO5BAUzZt5-Qd1RqG6BfLu7YYwulBETgwll3HHblXdfz88WJvhOFoUsOHr2Q4A8sC17y8YvHjhLnByNncLNUems/s4080/PXL_20261114_184259111~2.jpg)

Fuel uses the same exceptionally bulky and expensive DDR RAM DIMMs as the O3Ks and subsequently the Tezro. These monstrous RAM sticks fit into two banks of two large slots with outer restraining clips. At least one bank must be filled, all DIMMs in a bank must match, and the only produced DIMMs came in 256MB, 512MB and 1GB sizes, so from this we get the minimum supported RAM of 512MB and maximum supported RAM of 4GB. (Counting from the top, sockets 0 and 2 form one bank, and sockets 1 and 3 form the other.) This pair was the two 256MB sticks my Fuel originally came with (which is why I wrote "512MB" on them). O3K DIMMs include not only system RAM but also _directory memory_, used to manage cache coherence between local and remote memory. However, these lowest-tier DIMMs have only the _standard directory_ complement and are not recommended for systems with more than 128 processors, though of course no Fuel ever supported more than one.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhdPnnHCNkFIiulSdrAwRLpWvAshK37Er4SdmCthj4k853-K2MVt8dZe5sZo60yHu7wFoWpjHkehQAVC6CrLxGjp2CMdI9PVclwTuKaY6g0p4PolZumQOO_7hfSpDgjX54GQhstsdP7qQ4jlJ92QC31RuYJNuyfF6ygAbuhs4QnSrfbHqjnLSPd6jrnbA0/s320/PXL_20261129_002556523~2.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhdPnnHCNkFIiulSdrAwRLpWvAshK37Er4SdmCthj4k853-K2MVt8dZe5sZo60yHu7wFoWpjHkehQAVC6CrLxGjp2CMdI9PVclwTuKaY6g0p4PolZumQOO_7hfSpDgjX54GQhstsdP7qQ4jlJ92QC31RuYJNuyfF6ygAbuhs4QnSrfbHqjnLSPd6jrnbA0/s4080/PXL_20261129_002556523~2.jpg)

The sticks (sticks! more like plates) in the system now are all 1GB DIMMs like these, and all 1GB DIMMs came with _premium directory_ memory (512MB DIMMs swung both ways). With four installed our RAM is maxed out.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgFqlEzSc79CnOWv0RUYK42MfRdNvvkfWSXZvy2fjA4dWo63Hxp1YoSwqEeKF1r-7mOi0WPGHkDruUrO7kmrVQCLwbTTcFA2TiFbI-xLk1RXtx0XYi3m-s6wB-DMghYXXc6dB5bIYojF3No9GIzNOLRYOllOrHGXci89BGOYxYVNQyl65yLAMOwR1AkLkQ/s320/PXL_20260612_202509007.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgFqlEzSc79CnOWv0RUYK42MfRdNvvkfWSXZvy2fjA4dWo63Hxp1YoSwqEeKF1r-7mOi0WPGHkDruUrO7kmrVQCLwbTTcFA2TiFbI-xLk1RXtx0XYi3m-s6wB-DMghYXXc6dB5bIYojF3No9GIzNOLRYOllOrHGXci89BGOYxYVNQyl65yLAMOwR1AkLkQ/s4080/PXL_20260612_202509007.jpg)

The CPU is here on a PIMM ("processor integrated multi-module") board that connects to the main logic board via a screw-down compression connector next to Bedrock. This PIMM is the top-spec 030-2023-001, a 900MHz R16000A with 8MB of L2 cache, to which the CPU has its own direct interface at half the clock speed (thus 450MHz). The 900MHz is the only PIMM to have 8MB of L2; all other PIMMs have 4MB, or 2MB in the very weakest 500MHz R14K. Rather few of the 900MHz PIMMs were ever made and it took me awhile to arrange getting this one. If these speeds seem slow, well, they are, but that appears to have been deliberate on SGI's part to reduce heat and power usage. Notice that the PIMM's heatsink is intentionally rotated 90 degrees compared to Xbridge and Bedrock to aid in airflow.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiRE44HnDGULdfHRs99dw65LcdalqzvQ18CtSbIjdrWWCm8wSwPYVknFDlsvkhIoZqk4o8lJVFx1t9p_a6oWtXT7cB8FxnrU3XbFI5wzacYNZqSBYbvxATm2o8MWbgMbEUEKtV2uV73c-VBgYbBvgQo8OGMWMvSkS7XoJy_J0gnz48he-OnPU1EKo5wRy8/s320/PXL_20261114_184102583.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiRE44HnDGULdfHRs99dw65LcdalqzvQ18CtSbIjdrWWCm8wSwPYVknFDlsvkhIoZqk4o8lJVFx1t9p_a6oWtXT7cB8FxnrU3XbFI5wzacYNZqSBYbvxATm2o8MWbgMbEUEKtV2uV73c-VBgYbBvgQo8OGMWMvSkS7XoJy_J0gnz48he-OnPU1EKo5wRy8/s4080/PXL_20261114_184102583.jpg)

For a better view, here is the original PIMM my Fuel came with, a 600MHz R14000A with 4MB of L2. The cache is provided by the four IBM 09K0767 (0436A8CBLBB) 8Mbit (1MB) SRAMs surrounding the CPU heatsink, with tags stored in the 4Mbit (512K) 06K3517 (0436A4CBLBB) located slightly further out.

I have no idea if this PIMM still works and I will probably never be able to find out with the systems I have here, because one other big flaw with Fuel is that the logic board runs at a fixed speed. Installing a PIMM faster than what the board is flashed to will work, but the system won't run it at the faster speed until the logic board is reflashed. This can be done in IRIX (the magic command is `flash -o`), and once the board is flashed up, it will run the new PIMM at the proper speed — but _then_ it won't be able to use the original PIMM anymore, or any PIMM slower than the speed it's now configured for. You can _down_ flash the board from IRIX too, but that process is not nearly so simple and if my 900MHz PIMM dies, the only way I can do so is ... to find another 900MHz PIMM. Since my other system board and other spare PIMMs are 800MHz, this 600MHz PIMM is pretty much just a display piece now. Oh well, we ride the bleeding edge here at Floodgap.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEj6edPDraAsTR1OEgJQCb6G2uB9cGBlSvrIc8XYfVpsU5FrYP2plkKel4bD8PplaQKHnrg7x1ZGS5zoi0ZTVhwHJXeez0nZBiYcHpWYCi_zlAKbeUWI2VMOIb9KdxW61UYA-VWMVwo9iSCdqlYjEDcMlAQYa75Z02TS74HY1puuLaR0-nIa4PWLbXaSuN4/s320/PXL_20260612_202606549.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEj6edPDraAsTR1OEgJQCb6G2uB9cGBlSvrIc8XYfVpsU5FrYP2plkKel4bD8PplaQKHnrg7x1ZGS5zoi0ZTVhwHJXeez0nZBiYcHpWYCi_zlAKbeUWI2VMOIb9KdxW61UYA-VWMVwo9iSCdqlYjEDcMlAQYa75Z02TS74HY1puuLaR0-nIa4PWLbXaSuN4/s4080/PXL_20260612_202606549.jpg)

Finally, the PCI slots. The M-Audio card is in the top slot and you can also see the QLogic ISP12160A dual-channel SCSI controller. What you can't see is a QFP hidden under the VPro's metal shroud at the bottom. This is a Motorola XCF5206EFT54, a 54MHz MCF5206e second-generation ColdFire CPU serving as the L1 service processor. This chip implements an onboard DUART to provide serial port access and has its own external ROM and ROM. We'll be talking to it soon.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgNwqNhheJOvOcPCTUnO2P1l_UxuXF9cUoXY4Xf4Bsl6qOHbygzLJ0M5mcKEe-aTuifUHcwcw_hOwIWOzu8nQz7suJ0xgvoCZlgL0_0nSBLZ6WST9_UEs1PECB5SEG8yHrlJrVthWs2kKilvymIqMmirXTrSb8HQL9u8jWcENI1pScIVAkmseXIFucOKrc/s320/PXL_20260612_230222287.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgNwqNhheJOvOcPCTUnO2P1l_UxuXF9cUoXY4Xf4Bsl6qOHbygzLJ0M5mcKEe-aTuifUHcwcw_hOwIWOzu8nQz7suJ0xgvoCZlgL0_0nSBLZ6WST9_UEs1PECB5SEG8yHrlJrVthWs2kKilvymIqMmirXTrSb8HQL9u8jWcENI1pScIVAkmseXIFucOKrc/s4080/PXL_20260612_230222287.jpg)

So, that power supply. We'll install the Rosewill 650W ATX supply here (black unit), which is smaller than the modified WTX HIPRO 460W PSU it will be replacing (plain metal unit, previously deceased power supply for comparison purposes). We can't transplant the stabilizer lip to it but since it's smaller and lighter it should sit just fine on the shelf.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgMb4ES4-dUYv4TP9ZV6mJe05ggmNUEonBKovaDML1sFgLnns5W8m7ZarR4HSwjMYjuvG991aOyc1brz0yJ3ICVHOCkUvV8UbR_2Z_QqS-LwZy6rReM9PMDt2IYblUSIHIGYLIGVmgGFGjPDR03WJ6yD2Kl97t8ymmjQw6txUbsWvWs2OCRCyA3_q3lJ-s/s320/PXL_20260612_225549325.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgMb4ES4-dUYv4TP9ZV6mJe05ggmNUEonBKovaDML1sFgLnns5W8m7ZarR4HSwjMYjuvG991aOyc1brz0yJ3ICVHOCkUvV8UbR_2Z_QqS-LwZy6rReM9PMDt2IYblUSIHIGYLIGVmgGFGjPDR03WJ6yD2Kl97t8ymmjQw6txUbsWvWs2OCRCyA3_q3lJ-s/s4080/PXL_20260612_225549325.jpg)

Here is the 24-pin P1 main power connector. The Fuel OEM supply is the white plastic shell. Both connectors will mate, but an ATX supply is decidedly not electrically compatible, as the pinout on the Fuel supply corresponds to [the WTX variant used with Intel 860 PC chipsets](https://oldvcr.blogspot.com/2026/11/pinoutguide.com/Power/wtxmain_pinout.shtml). Kuba's board puts the right ATX rails in the right WTX places and provides the necessary phony fan signal to satisfy the service processor, or if you actually _do_ have a power supply that generates and responds to fan control signals, you can jumper it in instead.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgo4Tw77dAUmzIXCG7Ihh36Wd7vlQViVf4iiO3WoABx7a0Qfb2Y06n3Bw3_K9bOy-XA6IDpc3TjYE-Ghfnhn7dkwxsmq4rmVUcsTGum5-aCKGjm_xa-dRLWBNYwN9WaEFrIi3bXYf6j5u4Vf1SzCCZiXtYhsSdi0oNnyuTGG_cgTeeBO3s_xAgbPPwLV6Y/s320/PXL_20260612_225632585.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgo4Tw77dAUmzIXCG7Ihh36Wd7vlQViVf4iiO3WoABx7a0Qfb2Y06n3Bw3_K9bOy-XA6IDpc3TjYE-Ghfnhn7dkwxsmq4rmVUcsTGum5-aCKGjm_xa-dRLWBNYwN9WaEFrIi3bXYf6j5u4Vf1SzCCZiXtYhsSdi0oNnyuTGG_cgTeeBO3s_xAgbPPwLV6Y/s4080/PXL_20260612_225632585.jpg)

A further divergence is the 8-pin plug, which superficially resembles an ATX 2x4 processor power connector (e.g., two P4s lashed together), but notice that two of the pins are missing on the Fuel OEM supply's. That's because, as mentioned, it's actually an [Intel 860-compatible WTX P3](https://web.archive.org/web/20160328040540/http://www.pcguide.com/ref/power/sup/parts_Motherboard.htm). It only carries +12V and ground, and only on six of the eight lines.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjRc7YHwU2AwAKmRM8rndUSY8xzm9G91VdtXK40LA19mD9pvfFifCHmzPyPpSHI6JNHDxktWz8oMhWDpvPiO4YE8MvRDqj4FKPeW2w-BYs89TKo8EfqKvMAAfa9Ci1pV6llLGE4m2UecVwUd6q18W9BrQLNvDHHowchm5DV6bqa6rpJ7CbmIudKtsaFMCg/s320/PXL_20260612_214445432.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjRc7YHwU2AwAKmRM8rndUSY8xzm9G91VdtXK40LA19mD9pvfFifCHmzPyPpSHI6JNHDxktWz8oMhWDpvPiO4YE8MvRDqj4FKPeW2w-BYs89TKo8EfqKvMAAfa9Ci1pV6llLGE4m2UecVwUd6q18W9BrQLNvDHHowchm5DV6bqa6rpJ7CbmIudKtsaFMCg/s4080/PXL_20260612_214445432.jpg)

To avoid any damage to the DIMM slots, which aren't all that sturdy, we'll take those out first.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEguYmHyqXC9qlmb6W5Yt7y2HMJRUVyzqB-kBmtviPTXMvPYLq0vD9SF-B7TMzUjBMTcKGh_57vkeynihyX6P8PYej4iJ_4wvsIjLrukQx6NOchL34u7fJouNHlNYAOopccPTKfH1XjpNmbC5HfGv6LKpNaOE0Y9j3M2bLkQY4FAAwYCUfb_4HNmYSfms78/s320/PXL_20260612_214543812.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEguYmHyqXC9qlmb6W5Yt7y2HMJRUVyzqB-kBmtviPTXMvPYLq0vD9SF-B7TMzUjBMTcKGh_57vkeynihyX6P8PYej4iJ_4wvsIjLrukQx6NOchL34u7fJouNHlNYAOopccPTKfH1XjpNmbC5HfGv6LKpNaOE0Y9j3M2bLkQY4FAAwYCUfb_4HNmYSfms78/s4080/PXL_20260612_214543812.jpg)

Next the P1 ...

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiMyWMQgliBYsEfgDPJ6XOJsByJRazlN7OhIX-qlb4RbRVCTNw6IY5e8czQyQ41qPpK2IvZ8cEMZ_CtOVx0ImkDbJMpYRyn5tv-PHZWMGoU6jYfYl23izEels-nmD380J36np0225Y3Vk2QKuzDb5MssQOmifLMQHSagmECWe8zODjQ4C89l6r2e2XDQVo/s320/PXL_20260612_215053817.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiMyWMQgliBYsEfgDPJ6XOJsByJRazlN7OhIX-qlb4RbRVCTNw6IY5e8czQyQ41qPpK2IvZ8cEMZ_CtOVx0ImkDbJMpYRyn5tv-PHZWMGoU6jYfYl23izEels-nmD380J36np0225Y3Vk2QKuzDb5MssQOmifLMQHSagmECWe8zODjQ4C89l6r2e2XDQVo/s4080/PXL_20260612_215053817.jpg)

... and P3, itself next to the connector for the front panel, which we'll pull off here also because it will make things a little easier later on.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEg753RX9aTGPVNdUqeneIn8WM6OfHtgyAXJ-slVsByZjJnPxgNTMGTXh6cEXED4RqOydf7rT8mZdIyIOrJjI-fyiBlgi6kfptCrSHh5S4fjV5OlVahPM7tValeROTM8nXWGRUKu1Rykdk4de5zagd9oO5MSblwXyFPvUVTrQfaCk4OUoNi32fhWPxcHO7k/s320/PXL_20260612_214011939.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEg753RX9aTGPVNdUqeneIn8WM6OfHtgyAXJ-slVsByZjJnPxgNTMGTXh6cEXED4RqOydf7rT8mZdIyIOrJjI-fyiBlgi6kfptCrSHh5S4fjV5OlVahPM7tValeROTM8nXWGRUKu1Rykdk4de5zagd9oO5MSblwXyFPvUVTrQfaCk4OUoNi32fhWPxcHO7k/s4080/PXL_20260612_214011939.jpg)

Then we'll remove the mounting screws ...

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEildXvDyZEGWM5zrKGtKWu-6_sgb4souDK57t6O3-kmd7AsQTN1Mr_363YA1IddwJUqpKWaJRQYi3RRimVlmMVaH3F5CkxPuuyNszhnTnAve9Hoosp7P3nasbbV53aGv5M60WfFzzAAsXQfhGFbECa7vUz4UGKcnftlxCus7C8wNb1kXX39-DrsQgt3Xe0/s320/PXL_20260612_214935779.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEildXvDyZEGWM5zrKGtKWu-6_sgb4souDK57t6O3-kmd7AsQTN1Mr_363YA1IddwJUqpKWaJRQYi3RRimVlmMVaH3F5CkxPuuyNszhnTnAve9Hoosp7P3nasbbV53aGv5M60WfFzzAAsXQfhGFbECa7vUz4UGKcnftlxCus7C8wNb1kXX39-DrsQgt3Xe0/s4080/PXL_20260612_214935779.jpg)

... and extract the old and busted.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEidZkWVKr_ZTUu7SQr_L9MDzf4EkjMXfcCAH2oWK3Ejp2FNWYOzwJNayFusDawwLMDAn2b-i0OvHCagbWA-rtrnmIoKN5ObStBO7jSvoxGAxw6tIRkI6KmNoZer5mL6T43MSM1U2frqkMSIgo_fehI0hx7UCIWVTPvfktECdeGAcaF4j2OVtS1WsdzOar8/s320/PXL_20260612_215603587.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEidZkWVKr_ZTUu7SQr_L9MDzf4EkjMXfcCAH2oWK3Ejp2FNWYOzwJNayFusDawwLMDAn2b-i0OvHCagbWA-rtrnmIoKN5ObStBO7jSvoxGAxw6tIRkI6KmNoZer5mL6T43MSM1U2frqkMSIgo_fehI0hx7UCIWVTPvfktECdeGAcaF4j2OVtS1WsdzOar8/s4080/PXL_20260612_215603587.jpg)

The 650W new hotness is smaller than the old supply, so it fits easily.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEg2ICTrsCIUEQBwvgqFYAj4iBgPFj8mSYBsfs_8ZHZneruprrHn7O6AaUh-1bzpNknDbRBlTeff-50sy-Zoor0jxSm48SWe8LRjkXeK5VSMhvBmRJY3tOMe3kao_VI6cADEGxmiGyHWMlKAIqYFIiinen-XepEm_rjTz_02hSTBEiafeVc1CliT7coenbo/s320/PXL_20260612_233542646.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEg2ICTrsCIUEQBwvgqFYAj4iBgPFj8mSYBsfs_8ZHZneruprrHn7O6AaUh-1bzpNknDbRBlTeff-50sy-Zoor0jxSm48SWe8LRjkXeK5VSMhvBmRJY3tOMe3kao_VI6cADEGxmiGyHWMlKAIqYFIiinen-XepEm_rjTz_02hSTBEiafeVc1CliT7coenbo/s4080/PXL_20260612_233542646.jpg)

Fortunately the mounting holes are the same, since the original wasn't a true WTX form factor. I just used the same mounting screws the old supply was using. Make sure the power supply's cutoff switch (if any) _is off_ before proceeding.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjMIsexphD4D_A7uySiM6yfJE3WmN3WVeWmftJK-ziPC2DK2-pU-Ml6bDRa_hiTxAGBkuaqL6gWcREIzlPpazOF-rtlLAcA9d_wXpwLPkjk0cgEd_QXxRinrC0GEJhovF-YxcbfCkmhsZmjh14-zjua4N8C4N4wchkpp2JTnoI1Ck_-BZ91AHWStGEjnVg/s320/PXL_20260612_232755177.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjMIsexphD4D_A7uySiM6yfJE3WmN3WVeWmftJK-ziPC2DK2-pU-Ml6bDRa_hiTxAGBkuaqL6gWcREIzlPpazOF-rtlLAcA9d_wXpwLPkjk0cgEd_QXxRinrC0GEJhovF-YxcbfCkmhsZmjh14-zjua4N8C4N4wchkpp2JTnoI1Ck_-BZ91AHWStGEjnVg/s4080/PXL_20260612_232755177.jpg)

The logic board side of Kuba's adaptor board has the six populated elements of the 8-pin P3, so it aligns with the top, and the 24-pin P1 beneath.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiH4LDUQgqiJCEs9AzIcdRkXVW3E85a-1OeJ9j2hllXpU1YmML3WgO3ve5b4aYB4afYTBM72PTf7czS7X1i_kcUpxdjrHiSLKJRgk0o0VjCCKrM-i06ZJBqZHYiWj8yq8WcnYkMkbDEFl9Ybpc4rR9ezxWOMi8lV0Tps7T7PpFB8CnYI7lzpU-hezDLVDg/s320/PXL_20260612_233054385.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiH4LDUQgqiJCEs9AzIcdRkXVW3E85a-1OeJ9j2hllXpU1YmML3WgO3ve5b4aYB4afYTBM72PTf7czS7X1i_kcUpxdjrHiSLKJRgk0o0VjCCKrM-i06ZJBqZHYiWj8yq8WcnYkMkbDEFl9Ybpc4rR9ezxWOMi8lV0Tps7T7PpFB8CnYI7lzpU-hezDLVDg/s4080/PXL_20260612_233054385.jpg)

Installed, or at least I thought it was (big heaping bowl of foreshadowing).

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgGcvnW0uE5f6hLFt88WLPqPchKUxnhQHEnZIH68gG4NeiC3IM1ObZ6-JsbzmOsybyo7aKG0HPNtS_pxxllyvaEHxE7Mqswig0VAQz6uHVd3BqaUtNXNXMGPBAIC4LPekTL7_AZY8D-Dq7w-oyRXulLZc8SpDsH4BvYhEhfblZnp9ED0qoLqzY363uwZmg/s320/PXL_20260612_233846438.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgGcvnW0uE5f6hLFt88WLPqPchKUxnhQHEnZIH68gG4NeiC3IM1ObZ6-JsbzmOsybyo7aKG0HPNtS_pxxllyvaEHxE7Mqswig0VAQz6uHVd3BqaUtNXNXMGPBAIC4LPekTL7_AZY8D-Dq7w-oyRXulLZc8SpDsH4BvYhEhfblZnp9ED0qoLqzY363uwZmg/s4080/PXL_20260612_233846438.jpg)

Before we start things up, we'll also pull and replace the snaphat battery. The snaphat is a proprietary lithium battery and crystal combination that clips onto various STMicroelectronics timekeepers (yes, there are two on the Fuel board, the Dallas DS1742W and this one). The Fuel can operate with a dead or missing snaphat, but obviously it will have a preposterous time value and certain other settings will not be retained either.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiFRfWrIB7WfpWfSRb1GU7u83zESBlrXg4X2E6VvuCUb1VcYzqYsCLC6n_2wkusH2YbRFtwxhy6usfz6jK1w105wPiX1jxI8Mrc1LJ9C-tW7CNmc8idROlrCnXPm30JzNEsEvAFsUPsluQLA9yW6Zx3FwXUo5BxNw5MwCjuodL6RMJ2Fz38xYY4EKBsCX4/s320/PXL_20260612_234205243.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiFRfWrIB7WfpWfSRb1GU7u83zESBlrXg4X2E6VvuCUb1VcYzqYsCLC6n_2wkusH2YbRFtwxhy6usfz6jK1w105wPiX1jxI8Mrc1LJ9C-tW7CNmc8idROlrCnXPm30JzNEsEvAFsUPsluQLA9yW6Zx3FwXUo5BxNw5MwCjuodL6RMJ2Fz38xYY4EKBsCX4/s4080/PXL_20260612_234205243.jpg)

A little spudger action — nylon only! — was required to loosen the old one up by freeing its clips from the top and bottom edges of the chip. This bent the pins a bit but it's going to the recycler anyway. Note the holes on the chip where the pins go.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgkOWVjki7IWpKkVKdYDGYWb8DifiGPwm6Ga3shcYUR-idkBOv5jKB2XnAhAr-Bql_TexlUoAcIKjumcVZrhRBEE1ArcKTL7-CmoL1oyXJ6EPeFOz7UR49UVuIWpVV-JgqAs3ELKyIeCL6jgVYFYLIRhnaBt1TyZ__X8S5cMg1L2OB2rJ5zlPpBko2sDfc/s320/PXL_20261129_020751956.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgkOWVjki7IWpKkVKdYDGYWb8DifiGPwm6Ga3shcYUR-idkBOv5jKB2XnAhAr-Bql_TexlUoAcIKjumcVZrhRBEE1ArcKTL7-CmoL1oyXJ6EPeFOz7UR49UVuIWpVV-JgqAs3ELKyIeCL6jgVYFYLIRhnaBt1TyZ__X8S5cMg1L2OB2rJ5zlPpBko2sDfc/s4080/PXL_20261129_020751956.jpg)

The idea is that the battery and crystal need not be exposed to high temperatures during surface mounting and can be attached at final assembly, which is done by lining up the bottom pins with the bottom holes on the SOIC chip, then snapping the top clip on the top of the chip and rotating it down to insert the contacts in both holes and snap the bottom chip onto the bottom edge. Nominal voltage for the snaphat's embedded battery is 2.8V, so this replacement checks out good. The Fuel shipped with a 48mAh M4T28-BR12SH1, but I am using a 120mAh M4T32-BR12SH1, which is compatible and lasts substantially longer, though being bigger it's a little more fiddly to position on the SOIC. Fortunately there are third-party replacements for these now. When installing it, make sure the corner with the dot on it points towards the power supply (and away from the capacitors it sits next to).

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgjSLjNiUQRXtpli7-ZUR8GhE8Dgk7zqSYUu3V1xXA1DRIHMOKV3tqCp0l6CQSKg8r_pSICLHMcak7DJNK1BRWh_7XgwUSvtzo67-p1SEgWY-lOBo1YDaa3IVB_O2hL9z0yvtAIOjAcZetM-sND0BPMkU1GpVnlWqXYI05iRrgj1sDdJsyN_8qPxUuWRRM/s320/PXL_20260612_235509094.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgjSLjNiUQRXtpli7-ZUR8GhE8Dgk7zqSYUu3V1xXA1DRIHMOKV3tqCp0l6CQSKg8r_pSICLHMcak7DJNK1BRWh_7XgwUSvtzo67-p1SEgWY-lOBo1YDaa3IVB_O2hL9z0yvtAIOjAcZetM-sND0BPMkU1GpVnlWqXYI05iRrgj1sDdJsyN_8qPxUuWRRM/s4080/PXL_20260612_235509094.jpg)

Putting the RAM back.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhYhLU4ORh-Sx9TXIcSVNNjbHDI53W5Jd1dGzM6Axa8-3D2jkUcXo2iCBwZy6EDsD8yn82gAdN4aP2zzk4hyphenhyphenm7Kqfq4DzTm-Z92AWUeWqdCQKR-Qpm2Ys6U1cmwJiKgbKpftHl625hN8LuQZAPbgOAEB7us2InkBpSsIzqeh3xau3Ny0ZaB09UPcqUsyeg/s320/PXL_20260613_000856037.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhYhLU4ORh-Sx9TXIcSVNNjbHDI53W5Jd1dGzM6Axa8-3D2jkUcXo2iCBwZy6EDsD8yn82gAdN4aP2zzk4hyphenhyphenm7Kqfq4DzTm-Z92AWUeWqdCQKR-Qpm2Ys6U1cmwJiKgbKpftHl625hN8LuQZAPbgOAEB7us2InkBpSsIzqeh3xau3Ny0ZaB09UPcqUsyeg/s4080/PXL_20260613_000856037.jpg)

Finally, we put back on the front panel connector and plug the ATX supply's P1 connector into the interposer board. From there, we'll connect a null modem to the L1 service processor's internal serial port, start `picocom` at 38400bps 8N1, and fire up the new power supply. Immediately a bright orange light illuminates on the interposer and the L1 prompt appears. We are now talking to the little ColdFire chip.

```
ALERT: Unknown PSC: 2

SGI SN1 L1 Controller
Firmware Image B: Rev. 1.18.3, Built 11/22/2002 10:24:40

001a01-L1>help
Commands are:
*                  autopower|apwr     junkbus|jb|bedrock brick
partdb             cpu                nia|ni|ctc         nib
iia|ii|cti         iib                iic                iid
config|cfg         debug              display|dsp        env
fan                help|hlp           history|hist       l1dbg
link               log                ioport|ioprt       istat
l1                 leds               margin|mgn         network
pimm               port|prt           power|pwr          reset|rst
nmi                softreset|softrst  select|sel         serial
eeprom             uart               usb                verbose
router|rtr         date               nvram              security
nextgen            flash              reboot_l1          version|ver
pbay               test|tst           scan               pci

enter 'hlp <cmd>' for more help on a single command.

```

The prompt `001a01-L1>` is invariant on the Fuel. On multinode systems there are multiple L1s chosen with the `select` command, and the identifier in the prompt would break down as the rack number, brick type and slot position within the rack so you know which one you're talking to. Since the Fuel only has its single integrated C-brick ("A") and it is always in "rack" one "slot" one, the prompt is the same on any Fuel system. Some commands are self-explanatory, some commands aren't obviously relevant, and some commands shouldn't be touched by mortal man (SGI engineers are not mortal men). We're mostly interested in the current state of the power and environment sensors, so let's see how standby is looking.

```
001a01-L1>env
Environmental monitoring is enabled and running.

Description    State       Warning Limits     Fault Limits       Current
-------------- ----------  -----------------  -----------------  -------
           12V   Wait Pwr  10%  10.80/ 13.20  20%   9.60/ 14.40    0.00
        12V IO   Wait Pwr  10%  10.80/ 13.20  20%   9.60/ 14.40    3.25
            5V   Wait Pwr  10%   4.50/  5.50  20%   4.00/  6.00    0.00
          3.3V   Wait Pwr  10%   2.97/  3.63  20%   2.64/  3.96    0.58
          2.5V   Wait Pwr  10%   2.25/  2.75  20%   2.00/  3.00    0.00
          1.5V   Wait Pwr  10%   1.35/  1.65  20%   1.20/  1.80    0.00
        5V aux   Wait Pwr  10%   4.50/  5.50  20%   4.00/  6.00    5.07
      3.3V aux   Wait Pwr  10%   2.97/  3.63  20%   2.64/  3.96    3.29
PIMM0 12V bias   Wait Pwr  10%  10.80/ 13.20  20%   9.60/ 14.40    3.25
  Asterix SRAM   Wait Pwr  10%   2.25/  2.75  20%   2.00/  3.00    0.04
   Asterix CPU   Disabled  10%   0.00/  0.00  20%   0.00/  0.00    0.00
    PIMM0 1.5V   Wait Pwr  10%   1.35/  1.65  20%   1.20/  1.80    0.04
PIMM0 3.3V aux   Wait Pwr  10%   2.97/  3.63  20%   2.64/  3.96    3.29
  PIMM0 5V aux   Wait Pwr  10%   4.50/  5.50  20%   4.00/  6.00    5.07
  XIO 12V bias   Wait Pwr  10%  10.80/ 13.20  20%   9.60/ 14.40    0.00
        XIO 5V   Wait Pwr  10%   4.50/  5.50  20%   4.00/  6.00    0.03
      XIO 2.5V   Wait Pwr  10%   2.25/  2.75  20%   2.00/  3.00    0.00
  XIO 3.3V aux   Wait Pwr  10%   2.97/  3.63  20%   2.64/  3.96    3.29

Description    State       Warning RPM  Current RPM
-------------- ----------  -----------  -----------
FAN 0  EXHAUST   Wait Pwr          920            0
FAN 1       HD   Wait Pwr         1560            0
FAN 2      PCI   Wait Pwr         1120            0
FAN 3    XIO 1   Wait Pwr         1600            0
FAN 4    XIO 2   Wait Pwr         1600            0
FAN 5       PS   Wait Pwr         1600            0

                           Advisory   Critical   Fault      Current
Description    State       Temp       Temp       Temp       Temp
-------------- ----------  ---------  ---------  ---------  ---------
NODE 0           Wait Pwr   60C/140F   65C/149F   70C/158F   27C/ 80F
NODE 1           Wait Pwr   60C/140F   65C/149F   70C/158F   27C/ 80F
NODE 2           Wait Pwr   60C/140F   65C/149F   70C/158F   27C/ 80F
PIMM             Wait Pwr   60C/140F   65C/149F   70C/158F   26C/ 78F
ODYSSEY          Wait Pwr   60C/140F   65C/149F   70C/158F   25C/ 77F
BEDROCK          Wait Pwr  Not currently available

```

Most of these are self-explanatory, though some are hangovers no longer relevant to current systems like "Asterix CPU." We see all six fans and multiple voltages, plus the six temperature sensors ("NODE" in this case does not refer to a processor node). The L1 runs anytime there is standby power ("5V aux" and "3.3V aux") so that much must be up, and those voltages in particular look okay. However, as the system is not powered on there are no active fans and the machine is at room temperature (I was doing this inside the home server room where it's a bit warmer), and because we have not connected the ATX's P4 lines (used to generate the WTX P3), we don't have +12V everywhere yet. Let's power it off at the rear switch and plug that in now.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgS_1LHrdDCf640TAExUCvF8pEJsuOrsgjfdoJFEPjbiwFh_PUXotjipaKhK1n_213_vPe4l8N2fm5xMEQX2AAwyV0yLwP89QcqnMVG4EFkBZ0GbugNtJOqq7TE1gUVynPCabJTEhs0-i-Ke_rgtEIQk_jqiW8t6an3YhlZRVXyp-2Z5H2HVFZKyGJNFQw/s320/PXL_20260613_001551676.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgS_1LHrdDCf640TAExUCvF8pEJsuOrsgjfdoJFEPjbiwFh_PUXotjipaKhK1n_213_vPe4l8N2fm5xMEQX2AAwyV0yLwP89QcqnMVG4EFkBZ0GbugNtJOqq7TE1gUVynPCabJTEhs0-i-Ke_rgtEIQk_jqiW8t6an3YhlZRVXyp-2Z5H2HVFZKyGJNFQw/s4080/PXL_20260613_001551676.jpg)

Up we go:

```
ALERT: Unknown PSC: 2

SGI SN1 L1 Controller
Firmware Image B: Rev. 1.18.3, Built 11/22/2002 10:24:40

001a01-L1>env
Environmental monitoring is enabled and running.

Description    State       Warning Limits     Fault Limits       Current
-------------- ----------  -----------------  -----------------  -------
           12V   Wait Pwr  10%  10.80/ 13.20  20%   9.60/ 14.40    3.06
        12V IO   Wait Pwr  10%  10.80/ 13.20  20%   9.60/ 14.40    3.06
            5V   Wait Pwr  10%   4.50/  5.50  20%   4.00/  6.00    0.03
          3.3V   Wait Pwr  10%   2.97/  3.63  20%   2.64/  3.96    0.55
          2.5V   Wait Pwr  10%   2.25/  2.75  20%   2.00/  3.00    0.00
          1.5V   Wait Pwr  10%   1.35/  1.65  20%   1.20/  1.80    0.00
        5V aux   Wait Pwr  10%   4.50/  5.50  20%   4.00/  6.00    5.07
      3.3V aux   Wait Pwr  10%   2.97/  3.63  20%   2.64/  3.96    3.29
PIMM0 12V bias   Wait Pwr  10%  10.80/ 13.20  20%   9.60/ 14.40    3.06
  Asterix SRAM   Wait Pwr  10%   2.25/  2.75  20%   2.00/  3.00    0.04
   Asterix CPU   Disabled  10%   0.00/  0.00  20%   0.00/  0.00    0.00
    PIMM0 1.5V   Wait Pwr  10%   1.35/  1.65  20%   1.20/  1.80    0.03
PIMM0 3.3V aux   Wait Pwr  10%   2.97/  3.63  20%   2.64/  3.96    3.29
  PIMM0 5V aux   Wait Pwr  10%   4.50/  5.50  20%   4.00/  6.00    5.07
  XIO 12V bias   Wait Pwr  10%  10.80/ 13.20  20%   9.60/ 14.40    3.06
        XIO 5V   Wait Pwr  10%   4.50/  5.50  20%   4.00/  6.00    0.03
      XIO 2.5V   Wait Pwr  10%   2.25/  2.75  20%   2.00/  3.00    0.00
  XIO 3.3V aux   Wait Pwr  10%   2.97/  3.63  20%   2.64/  3.96    3.29

Description    State       Warning RPM  Current RPM
-------------- ----------  -----------  -----------
FAN 0  EXHAUST   Wait Pwr          920            0
FAN 1       HD   Wait Pwr         1560            0
FAN 2      PCI   Wait Pwr         1120            0
FAN 3    XIO 1   Wait Pwr         1600            0
FAN 4    XIO 2   Wait Pwr         1600            0
FAN 5       PS   Wait Pwr         1600            0

                           Advisory   Critical   Fault      Current
Description    State       Temp       Temp       Temp       Temp
-------------- ----------  ---------  ---------  ---------  ---------
NODE 0           Wait Pwr   60C/140F   65C/149F   70C/158F   27C/ 80F
NODE 1           Wait Pwr   60C/140F   65C/149F   70C/158F   27C/ 80F
NODE 2           Wait Pwr   60C/140F   65C/149F   70C/158F   27C/ 80F
PIMM             Wait Pwr   60C/140F   65C/149F   70C/158F   26C/ 78F
ODYSSEY          Wait Pwr   60C/140F   65C/149F   70C/158F   26C/ 78F
BEDROCK          Wait Pwr  Not currently available

```

A couple more power lines are now alive and everything else looks stable. It's time for the moment of truth. I put back on the main blue air baffle and started power manually from the L1.

```
001a01-L1>power up
001a01-L1>env
Environmental monitoring is enabled and running.

Description    State       Warning Limits     Fault Limits       Current
-------------- ----------  -----------------  -----------------  -------
           12V    Enabled  10%  10.80/ 13.20  20%   9.60/ 14.40   12.06
        12V IO    Enabled  10%  10.80/ 13.20  20%   9.60/ 14.40   12.12
            5V    Enabled  10%   4.50/  5.50  20%   4.00/  6.00    5.04
          3.3V    Enabled  10%   2.97/  3.63  20%   2.64/  3.96    3.35
          2.5V    Enabled  10%   2.25/  2.75  20%   2.00/  3.00    2.46
          1.5V    Enabled  10%   1.35/  1.65  20%   1.20/  1.80    1.47
        5V aux    Enabled  10%   4.50/  5.50  20%   4.00/  6.00    5.04
      3.3V aux    Enabled  10%   2.97/  3.63  20%   2.64/  3.96    3.29
PIMM0 12V bias    Enabled  10%  10.80/ 13.20  20%   9.60/ 14.40   12.12
  Asterix SRAM    Enabled  10%   2.25/  2.75  20%   2.00/  3.00    2.51
   Asterix CPU   Disabled  10%   0.00/  0.00  20%   0.00/  0.00    0.00
    PIMM0 1.5V    Enabled  10%   1.35/  1.65  20%   1.20/  1.80    1.49
PIMM0 3.3V aux    Enabled  10%   2.97/  3.63  20%   2.64/  3.96    3.29
  PIMM0 5V aux    Enabled  10%   4.50/  5.50  20%   4.00/  6.00    5.04
  XIO 12V bias    Enabled  10%  10.80/ 13.20  20%   9.60/ 14.40   11.94
        XIO 5V    Enabled  10%   4.50/  5.50  20%   4.00/  6.00    5.04
      XIO 2.5V    Enabled  10%   2.25/  2.75  20%   2.00/  3.00    2.46
  XIO 3.3V aux    Enabled  10%   2.97/  3.63  20%   2.64/  3.96    3.29

Description    State       Warning RPM  Current RPM
-------------- ----------  -----------  -----------
FAN 0  EXHAUST    Enabled          920         1237
FAN 1       HD    Enabled         1560         2337
FAN 2      PCI    Enabled         1120         1618
FAN 3    XIO 1    Enabled         1600         2337
FAN 4    XIO 2    Enabled         1600         2259
FAN 5       PS    Enabled         1600         2457

                           Advisory   Critical   Fault      Current
Description    State       Temp       Temp       Temp       Temp
-------------- ----------  ---------  ---------  ---------  ---------
NODE 0            Enabled   60C/140F   65C/149F   70C/158F   27C/ 80F
NODE 1            Enabled   60C/140F   65C/149F   70C/158F   27C/ 80F
NODE 2            Enabled   60C/140F   65C/149F   70C/158F   27C/ 80F
PIMM              Enabled   60C/140F   65C/149F   70C/158F   27C/ 80F
ODYSSEY           Enabled   60C/140F   65C/149F   70C/158F   26C/ 78F
BEDROCK           Enabled   70C/158F   75C/167F   80C/176F   26C/ 78F

```

Our fans are on and the power is up, and everything looks like it's in range.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjHDZvfEwBVpdPzpVJtRuOwfztW-GJ2R7LoAZV0Cj_nWFlkGtSVSyxhDrlIEqOaR1-4BI8mZcnenIYqsb9wNw6w9639oAp5dCf96eVAocN2CWQ5p14PhPeWwhuGsDobHfzt1wpKIqI5HyU-ncyPChCQEPeclFVTHL1xbCf7Su1yuSs43C5h3tymhHPn4Gc/s320/PXL_20260613_004343499.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjHDZvfEwBVpdPzpVJtRuOwfztW-GJ2R7LoAZV0Cj_nWFlkGtSVSyxhDrlIEqOaR1-4BI8mZcnenIYqsb9wNw6w9639oAp5dCf96eVAocN2CWQ5p14PhPeWwhuGsDobHfzt1wpKIqI5HyU-ncyPChCQEPeclFVTHL1xbCf7Su1yuSs43C5h3tymhHPn4Gc/s4080/PXL_20260613_004343499.jpg)

The front LED properly showed red as it would initially, and a little green LED was now lit on the interposer. I gave it about 30 seconds and checked the status again.

```
001a01-L1>env
Environmental monitoring is enabled and running.

Description    State       Warning Limits     Fault Limits       Current
-------------- ----------  -----------------  -----------------  -------
           12V    Enabled  10%  10.80/ 13.20  20%   9.60/ 14.40   12.00
        12V IO    Enabled  10%  10.80/ 13.20  20%   9.60/ 14.40   12.12
            5V    Enabled  10%   4.50/  5.50  20%   4.00/  6.00    5.07
          3.3V    Enabled  10%   2.97/  3.63  20%   2.64/  3.96    3.35
          2.5V    Enabled  10%   2.25/  2.75  20%   2.00/  3.00    2.46
          1.5V    Enabled  10%   1.35/  1.65  20%   1.20/  1.80    1.47
        5V aux    Enabled  10%   4.50/  5.50  20%   4.00/  6.00    5.04
      3.3V aux    Enabled  10%   2.97/  3.63  20%   2.64/  3.96    3.29
PIMM0 12V bias    Enabled  10%  10.80/ 13.20  20%   9.60/ 14.40   12.06
  Asterix SRAM    Enabled  10%   2.25/  2.75  20%   2.00/  3.00    2.51
   Asterix CPU   Disabled  10%   0.00/  0.00  20%   0.00/  0.00    0.00
    PIMM0 1.5V    Enabled  10%   1.35/  1.65  20%   1.20/  1.80    1.49
PIMM0 3.3V aux    Enabled  10%   2.97/  3.63  20%   2.64/  3.96    3.29
  PIMM0 5V aux    Enabled  10%   4.50/  5.50  20%   4.00/  6.00    5.04
  XIO 12V bias    Enabled  10%  10.80/ 13.20  20%   9.60/ 14.40   11.94
        XIO 5V    Enabled  10%   4.50/  5.50  20%   4.00/  6.00    5.07
      XIO 2.5V    Enabled  10%   2.25/  2.75  20%   2.00/  3.00    2.46
  XIO 3.3V aux    Enabled  10%   2.97/  3.63  20%   2.64/  3.96    3.29

Description    State       Warning RPM  Current RPM
-------------- ----------  -----------  -----------
FAN 0  EXHAUST    Enabled          920         1246
FAN 1       HD    Enabled         1560         2354
FAN 2      PCI    Enabled         1120         1618
FAN 3    XIO 1    Enabled         1600         2354
FAN 4    XIO 2    Enabled         1600         2290
FAN 5       PS    Enabled         1600         2475

                           Advisory   Critical   Fault      Current
Description    State       Temp       Temp       Temp       Temp
-------------- ----------  ---------  ---------  ---------  ---------
NODE 0            Enabled   60C/140F   65C/149F   70C/158F   35C/ 95F
NODE 1            Enabled   60C/140F   65C/149F   70C/158F   31C/ 87F
NODE 2            Enabled   60C/140F   65C/149F   70C/158F   28C/ 82F
PIMM              Enabled   60C/140F   65C/149F   70C/158F   39C/102F
ODYSSEY           Enabled   60C/140F   65C/149F   70C/158F   27C/ 80F
BEDROCK           Enabled   70C/158F   75C/167F   80C/176F   34C/ 93F

```

That all looked good, so let's see if we can do it again before we close everything up and do a full power on.

```
001a01-L1>power down
001a01-L1>

```

And ... uh oh:

```
001a01-L1>power up
001a01 ATTN: XIO 2.5V low fault limit reached  0.585V.

001a01 ATTN: brick auto power down in 30 seconds

001a01-L1>
001a01 ATTN: brick auto power down in 25 seconds

001a01 ATTN: brick auto power down in 20 seconds

001a01 ATTN: brick auto power down in 15 seconds

001a01 ATTN: brick auto power down in 10 seconds

001a01 ATTN: FAN 0 warning limit reached @ 0 RPM.

001a01 ATTN: FAN 0 fault limit reached @ 0 RPM.

001a01 ATTN: brick auto power down in 5 seconds

001a01 ATTN: brick is powering down now!

```

Not only did one of the voltage lines suddenly take a dump, but fan 0 is the main exhaust and it had abruptly stopped turning. Following its programming, the L1 immediately (and appropriately) interpreted this as a critical failure and took the system back down.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEj5xKRVUVlcVmcUssjxGDA6XMYdyLx9uPBMm_25BhyphVb5qz-cac60be5-EPHC98-Nqmz6yhcr-vtjRW8ZnW4jsOVn4XyBvgehocNvz78-uIAXwFFrEjsYvsxhXlW68phbDaGKw7_gRnzWd9URpx1xw5KRN6y_6z9oGQ8fGpVFLhaZkacCjnCSjS4kWyY/s320/PXL_20260613_004954459.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEj5xKRVUVlcVmcUssjxGDA6XMYdyLx9uPBMm_25BhyphVb5qz-cac60be5-EPHC98-Nqmz6yhcr-vtjRW8ZnW4jsOVn4XyBvgehocNvz78-uIAXwFFrEjsYvsxhXlW68phbDaGKw7_gRnzWd9URpx1xw5KRN6y_6z9oGQ8fGpVFLhaZkacCjnCSjS4kWyY/s4080/PXL_20260613_004954459.jpg)

Kuba's board has a kickstart button you can use to force power through the system for debugging purposes when the L1 won't cooperate. With the kickstart button on the power board held in, the voltages no longer looked nice:

```
001a01-L1>env
Environmental monitoring is enabled and running.

Description    State       Warning Limits     Fault Limits       Current
-------------- ----------  -----------------  -----------------  -------
           12V   Wait Pwr  10%  10.80/ 13.20  20%   9.60/ 14.40    3.31
        12V IO   Wait Pwr  10%  10.80/ 13.20  20%   9.60/ 14.40   12.12
            5V   Wait Pwr  10%   4.50/  5.50  20%   4.00/  6.00    5.07
          3.3V   Wait Pwr  10%   2.97/  3.63  20%   2.64/  3.96    3.35
          2.5V   Wait Pwr  10%   2.25/  2.75  20%   2.00/  3.00    0.01
          1.5V   Wait Pwr  10%   1.35/  1.65  20%   1.20/  1.80    0.00
        5V aux   Wait Pwr  10%   4.50/  5.50  20%   4.00/  6.00    5.07
      3.3V aux   Wait Pwr  10%   2.97/  3.63  20%   2.64/  3.96    3.29
PIMM0 12V bias   Wait Pwr  10%  10.80/ 13.20  20%   9.60/ 14.40   12.12
  Asterix SRAM   Wait Pwr  10%   2.25/  2.75  20%   2.00/  3.00    0.40
   Asterix CPU   Disabled  10%   0.00/  0.00  20%   0.00/  0.00    0.00
    PIMM0 1.5V   Wait Pwr  10%   1.35/  1.65  20%   1.20/  1.80    0.00
PIMM0 3.3V aux   Wait Pwr  10%   2.97/  3.63  20%   2.64/  3.96    3.29
  PIMM0 5V aux   Wait Pwr  10%   4.50/  5.50  20%   4.00/  6.00    5.07
  XIO 12V bias   Wait Pwr  10%  10.80/ 13.20  20%   9.60/ 14.40    3.31
        XIO 5V   Wait Pwr  10%   4.50/  5.50  20%   4.00/  6.00    5.07
      XIO 2.5V   Wait Pwr  10%   2.25/  2.75  20%   2.00/  3.00    0.59
  XIO 3.3V aux   Wait Pwr  10%   2.97/  3.63  20%   2.64/  3.96    3.29

Description    State       Warning RPM  Current RPM
-------------- ----------  -----------  -----------
FAN 0  EXHAUST   Wait Pwr          920            0
FAN 1       HD   Wait Pwr         1560         2244
FAN 2      PCI   Wait Pwr         1120         1587
FAN 3    XIO 1   Wait Pwr         1600         2244
FAN 4    XIO 2   Wait Pwr         1600         2185
FAN 5       PS   Wait Pwr         1600         2493

                           Advisory   Critical   Fault      Current
Description    State       Temp       Temp       Temp       Temp
-------------- ----------  ---------  ---------  ---------  ---------
NODE 0           Wait Pwr   60C/140F   65C/149F   70C/158F   32C/ 89F
NODE 1           Wait Pwr   60C/140F   65C/149F   70C/158F   32C/ 89F
NODE 2           Wait Pwr   60C/140F   65C/149F   70C/158F   29C/ 84F
PIMM             Wait Pwr   60C/140F   65C/149F   70C/158F   32C/ 89F
ODYSSEY          Wait Pwr   60C/140F   65C/149F   70C/158F   29C/ 84F
BEDROCK          Wait Pwr  Not currently available

```

More of the +12V lines looked bad, and as that readout would indicate, the exhaust fan had just plain quit: there was no rear fan activity at all. I turned off the system and checked the PSU with an ATX tester, and all the measurements looked good, so I asked Kuba what he thought about the voltages and the symptoms. His worry was that somehow in the process of bringing it up I had blown one of the DS1780s, like, _right then_, and directed me to Josh Kravitz for a second opinion, who is familiar with their repair. (This is sounding like my actual office profession.)

Just to determine my fallback position, I got the 800MHz spare out. Unsurprisingly its power supply was also dead, so I put the interposer and another tested-good ATX supply into it. The orange light came on, but there was no answer from its L1 on the serial port, and no response to any presses on the front panel buttons.

Since that wasn't very encouraging, I removed the interposer and went back to work on the 900MHz. Josh hadn't seen this exact pattern before, but pointed out that none of the +12V or +12V-derived lines on the main logic board were correct. It seemed very unlikely to him that the DS1780s were bad, because they monitor different sections of the board yet seemed to be reporting consistently low values in agreement with each other, suggesting that the voltages really _were_ low. On top of that, the fans are also powered by the main board's +12V, and the exhaust fan, the largest in the system, almost certainly needs more than three volts to turn. The +12V lines that _were_ good, such as the PIMM's, come in through the P3 — not the P1. And where are these +12V lines on P1? On the 860 variant of WTX, they're all on one side of the connector.

So Josh's proposed next step? Pound that sucker in harder. I don't remember it being loose or getting caught on the front panel wires under it before, but I duly reseated the interposer board and this time practically mashed it into the logic board connectors. That got me an audible thunk when it settled in that I didn't get the first time.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhc971_1PqxJN0qI7PfC7wXMFnke6jw4hY3vzFj1y9VvAZ8PAB0POIGOyPy9Oh4226T8uLwkBxt4_G7PjvPzFVTgN9X-QxgTEDJwSn5g_ESRcy0P-9dV3ofQEj4Qpq92fZhsol6GTU5X8JKQ5uCsVgHkeydhkL6vQxVxOWHHxF-JbE5Z0CFnLs9fRpxTaM/s320/PXL_20261101_044757077.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhc971_1PqxJN0qI7PfC7wXMFnke6jw4hY3vzFj1y9VvAZ8PAB0POIGOyPy9Oh4226T8uLwkBxt4_G7PjvPzFVTgN9X-QxgTEDJwSn5g_ESRcy0P-9dV3ofQEj4Qpq92fZhsol6GTU5X8JKQ5uCsVgHkeydhkL6vQxVxOWHHxF-JbE5Z0CFnLs9fRpxTaM/s4080/PXL_20261101_044757077.jpg)

A white front LED — that's looking better already! It must have wormed itself out of the connector during the bring-up. When this LED appears, the L1 has successfully started the C-brick.

```
001a01-L1>env
Environmental monitoring is enabled and running.

Description    State       Warning Limits     Fault Limits       Current
-------------- ----------  -----------------  -----------------  -------
           12V    Enabled  10%  10.80/ 13.20  20%   9.60/ 14.40   12.06
        12V IO    Enabled  10%  10.80/ 13.20  20%   9.60/ 14.40   12.12
            5V    Enabled  10%   4.50/  5.50  20%   4.00/  6.00    5.04
          3.3V    Enabled  10%   2.97/  3.63  20%   2.64/  3.96    3.35
          2.5V    Enabled  10%   2.25/  2.75  20%   2.00/  3.00    2.46
          1.5V    Enabled  10%   1.35/  1.65  20%   1.20/  1.80    1.47
        5V aux    Enabled  10%   4.50/  5.50  20%   4.00/  6.00    5.04
      3.3V aux    Enabled  10%   2.97/  3.63  20%   2.64/  3.96    3.29
PIMM0 12V bias    Enabled  10%  10.80/ 13.20  20%   9.60/ 14.40   12.12
  Asterix SRAM    Enabled  10%   2.25/  2.75  20%   2.00/  3.00    2.51
   Asterix CPU   Disabled  10%   0.00/  0.00  20%   0.00/  0.00    0.00
    PIMM0 1.5V    Enabled  10%   1.35/  1.65  20%   1.20/  1.80    1.49
PIMM0 3.3V aux    Enabled  10%   2.97/  3.63  20%   2.64/  3.96    3.29
  PIMM0 5V aux    Enabled  10%   4.50/  5.50  20%   4.00/  6.00    5.04
  XIO 12V bias    Enabled  10%  10.80/ 13.20  20%   9.60/ 14.40   12.00
        XIO 5V    Enabled  10%   4.50/  5.50  20%   4.00/  6.00    5.04
      XIO 2.5V    Enabled  10%   2.25/  2.75  20%   2.00/  3.00    2.46
  XIO 3.3V aux    Enabled  10%   2.97/  3.63  20%   2.64/  3.96    3.29

Description    State       Warning RPM  Current RPM
-------------- ----------  -----------  -----------
FAN 0  EXHAUST    Enabled          920         1237
FAN 1       HD    Enabled         1560         2337
FAN 2      PCI    Enabled         1120         1618
FAN 3    XIO 1    Enabled         1600         2337
FAN 4    XIO 2    Enabled         1600         2274
FAN 5       PS    Enabled         1600         2457

                           Advisory   Critical   Fault      Current
Description    State       Temp       Temp       Temp       Temp
-------------- ----------  ---------  ---------  ---------  ---------
NODE 0            Enabled   60C/140F   65C/149F   70C/158F   28C/ 82F
NODE 1            Enabled   60C/140F   65C/149F   70C/158F   27C/ 80F
NODE 2            Enabled   60C/140F   65C/149F   70C/158F   26C/ 78F
PIMM              Enabled   60C/140F   65C/149F   70C/158F   29C/ 84F
ODYSSEY           Enabled   60C/140F   65C/149F   70C/158F   25C/ 77F
BEDROCK           Enabled   70C/158F   75C/167F   80C/176F   26C/ 78F

```

I switched the serial connection to port 1 on the rear at 9600bps 8-N-1, connected an LCD to DVI port 1 of the V12 DCD and plugged in a USB keyboard-mouse combo.

```
IP35 PROM SGI Version 6.210  built 02:33:51 PM Aug 26, 2004
Running in DDR mode
Testing/Initializing memory ...............		DONE
Copying PROM code to memory ...............		DONE
Discovering local IO ......................		DONE
Discovering NUMAlink connectivity .........
Local hub NUMAlink is down.
*** Local network link down
DONE
Found 1 objects (1 hubs, 0 routers) in 30361 usec
Waiting for peers to complete discovery....		DONE
No other nodes present; becoming global master
Global master is /hw/rack/001/bay/01
Intializing any CPUless nodes..............		DONE
Checking partitioning information .........		DONE
No other nodes present; becoming partition master
Loading BASEIO prom .......................		DONE

BASEIO PROM Monitor SGI Version 6.210  built 02:30:38 PM Aug 26, 2004 (BE64)
1 CPUs on 1 nodes found.
NVRAM checksum is incorrect: reinitializing.
Automatic update of PROM environment disabled

PS/2 Keyboard & Mouse diagnostics
    No keyboard found, skipping keyboard test
    No mouse found, skipping mouse test

    Missing PS/2 device(s) AND console set to "g"
PS/2 Keyboard & Mouse diagnostics passed with a possible problem

Graphics diagnostics

Odyssey board #0 found on nasid 0
Running Odyssey xtalk sanity diag...
        Board version 1 - Buzz revision 3B
        On board sdram size: 128 Mb
        Cas latency: CAS 3
        4 banks by sdram module
Running Odyssey Buzz registers diag...
Device passed diagnostics

Installing PROM Device drivers ............
Base I/O Ethernet set to /dev/ethernet/ef0
Installing Graphics Console...
graphics install: searching for pipe 0

Walking SCSI Adapter 0, (pci id 1)
1- 2- 3- 4- 5- 6- 7- 8- 9- 10- 11- 12- 13- 14- 15- = 0 device(s)

Walking SCSI Adapter 1, (pci id 1)
1- 2- 3- 4- 5- 6- 7- 8- 9- 10- 11- 12- 13- 14- 15- = 0 device(s)

Initializing PROM Device drivers ..........             DONE

```

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiCPGP6eww5rzVjao_4HQ2bfjz_rawo7b8lTZvSVvMJErkiseby63iavKpzLIm3KkrUjAXwtNJSgd4sfphmtpwvpXSgvUbaAFBh0ORZ4q7274GxeoBGixk2udlj_lAspLT-t6Ja-6rM-pQLyVfUdEdI5tigQeEX4q3L-OtFoSoaF9qaOl4Ohbv9nr-mnPc/s320/PXL_20261101_045955289.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiCPGP6eww5rzVjao_4HQ2bfjz_rawo7b8lTZvSVvMJErkiseby63iavKpzLIm3KkrUjAXwtNJSgd4sfphmtpwvpXSgvUbaAFBh0ORZ4q7274GxeoBGixk2udlj_lAspLT-t6Ja-6rM-pQLyVfUdEdI5tigQeEX4q3L-OtFoSoaF9qaOl4Ohbv9nr-mnPc/s4080/PXL_20261101_045955289.jpg)

None of the SCSI devices were connected, so I expected it not to boot, but it did get into the PROM monitor just fine. Let's plug in everything on the SCSI buses and hook it up to the capture rig for some victory shots. These are direct grabs from the V12 DCD's DVI port. Compare them to [the corresponding screenshots from the Indigo2](https://oldvcr.blogspot.com/2025/09/refurb-weekend-silicon-graphics-indigo.html).

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhbNlzq4jdyAiDYC2sUNZ8oMV8RtLamt-QahEUo1eIfF8dZ55yw3ys3ywQow2_DfdVCmEfiytNntUNSIm25nzj_X0AmN6GwMlc2yYzuQLYCBuutNPzGOg0Zk-WLCCi6ad893eofQONe9kA84q0v8i8tFqgSj_oX0ahBgik2TgFH40YR5GMXVZ1GuJUa9Sg/s320/prom-0.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhbNlzq4jdyAiDYC2sUNZ8oMV8RtLamt-QahEUo1eIfF8dZ55yw3ys3ywQow2_DfdVCmEfiytNntUNSIm25nzj_X0AmN6GwMlc2yYzuQLYCBuutNPzGOg0Zk-WLCCi6ad893eofQONe9kA84q0v8i8tFqgSj_oX0ahBgik2TgFH40YR5GMXVZ1GuJUa9Sg/s2359/prom-0.jpg)

Again, one of the unique features of SGI MIPS systems (and the first-gen VWs) is the PROM monitor, designed to be graphically congruent with IRIX, and descended from the Advanced RISC Computing (ARC) specification modified for SGI's usage ("ARCS"). It provides a simple diagnostic menu on bootup and can also be run over a serial port when the graphics aren't present or working. ARC was developed by the Advanced Computing Environment consortium, an attempt at developing x86 and RISC reference platforms for Unix and Windows NT, though it was never a harmonious industry union and several notable absences, IBM, Sun, HP and Intel being the most significant, meant it lacked big-enough names to hold it together. ACE consequently splintered within a year, but while no computer, not even SGI MIPS systems, was ever fully compliant with the specification, ARC remained the boot device specification in Windows NT until Windows Vista.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEg2j_TFpaX6pNFVadr__e1Q3SoXxJ3UHJi4_tt0F4rget3dSKHzxax3gLiL6lA8UFyIOFMdbdMbeG__PjFbSSGWw8Z7gBND7JYxXWDo4PwGINWSR5niiOyGVYGwWa4T3E6mgrKi97VIPgYngqC7vrJtZBDzaXH2XyJWcphyphenhyphenYPHHYsueqZrFDmfni5mPZDI/s320/prom-1.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEg2j_TFpaX6pNFVadr__e1Q3SoXxJ3UHJi4_tt0F4rget3dSKHzxax3gLiL6lA8UFyIOFMdbdMbeG__PjFbSSGWw8Z7gBND7JYxXWDo4PwGINWSR5niiOyGVYGwWa4T3E6mgrKi97VIPgYngqC7vrJtZBDzaXH2XyJWcphyphenhyphenYPHHYsueqZrFDmfni5mPZDI/s2359/prom-1.jpg)

The main menu is basically the same as the Indigo2's. Unlike that system, however, we have a fully bootable install of IRIX ready to go and we're just using the PROM monitor to verify the system is working as expected.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjqkZBg3gKHhNCrj1l_SL2w_yrhgrKzPhI1wptJtwOdEVbw-sQ-xeBe8D0Gbf9J287HF-Pj6wyJygc8Iyv1oEjkCAL5i3cBvGeqwvWC6yOGmC7B8WQAryDM-AvYPzrcgc_L7MCjX8YQ-KTY4jO7Sh5p_7RU0vM8tRW4BAgipqRy5f03JmBWP7tF7AVT0os/s320/prom-2.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjqkZBg3gKHhNCrj1l_SL2w_yrhgrKzPhI1wptJtwOdEVbw-sQ-xeBe8D0Gbf9J287HF-Pj6wyJygc8Iyv1oEjkCAL5i3cBvGeqwvWC6yOGmC7B8WQAryDM-AvYPzrcgc_L7MCjX8YQ-KTY4jO7Sh5p_7RU0vM8tRW4BAgipqRy5f03JmBWP7tF7AVT0os/s2359/prom-2.jpg)

From the PROM monitor's simple shell we query the system with the embedded `hinv -v` command to make sure everything is back up, and it is. Note that while the L1 called it an A-brick, it's still functionally an IP35 C-brick, and the module is now identified as `001c01`, i.e., a C-brick in "rack" one "slot" one. We see our 900MHz R16000A, 450MHz 8MB L2 cache and integrated FPU, and all 4GB of "premium" (directory) RAM. The single Bedrock is enumerated, running at 200MHz. The two other XIO widgets are an apparent phantom one (this is actually Buzz on the V12 DCD) and then the southbridge, with the PCI-attached SCSI controller (and the optical drive and hard disk, but not the dopey DAT), a PCI device identified as `1412:1724` (the audio chip on the M-Audio card), the SuperIO and Ethernet controllers, and the USB OHCI controller. Finally, XBow and the presence of Odyssey graphics are noted.

Everything we expect has shown up and the system appears to be ready to go, so let's return our attention to the 800MHz spare and figure out why I can't get an L1 prompt. I bought a second ATX board from Kuba and cracked the spare back open.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhDO0Gm1j1UACw_vB1VtGDCFCPozPamAq-bWC_Oz34hKLYE8BqtxgNOxkMvbcc0PBvg8SiNCbch7C3R9u7NpFwfneSMYNoOdZ8LoZhU-tf78Qu6kRJCJH0oZvffMFcxzeHLVaTpI85LeRPjU0lIYnREiPXWp0WNxmvyAjMhxR4ggQp73kjd3FDu-V1LkQA/s320/PXL_20261128_235753271.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhDO0Gm1j1UACw_vB1VtGDCFCPozPamAq-bWC_Oz34hKLYE8BqtxgNOxkMvbcc0PBvg8SiNCbch7C3R9u7NpFwfneSMYNoOdZ8LoZhU-tf78Qu6kRJCJH0oZvffMFcxzeHLVaTpI85LeRPjU0lIYnREiPXWp0WNxmvyAjMhxR4ggQp73kjd3FDu-V1LkQA/s4080/PXL_20261128_235753271.jpg)

My immediate suspect was the _other_ timekeeper, a Dallas DS1742W next to the Xbridge, which like most Dallas chips has its own embedded lithium battery. In other SGI systems, the death of the Dallas can corrupt or blank critical system settings (e.g., the Indy will forget its Ethernet MAC address), so that put it at the top of my list to check. I found varying reports on what a dead Dallas would do to a Fuel and the small EEPROM nearby is supposed to hold some of these critical settings, but there are third-party replacements available (don't bother trying to find an NOS chip, the Chinese counterfeiter scum have made finding a real one impossible) that expose a replaceable external battery, so I bought one to try out from an unaffiliated eBay seller.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjToczZPil5ypfEHW_M5NhfHcyLO-TFUlgIauLW7mUvzKoBVVdIxcrt-BXgkuwVbB2Fc9y41Ac10RgxUo42trM_Tp99Y0hd2dCfmcpyMhvQnRFIjz4yptDN8xzEmYyE_g5blKP6xHiPFERR-Z_O7ZOjKFa97USd5sRd25MPt2JA48ScADOT-NNUkPv9pYs/s320/PXL_20261128_235846921.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjToczZPil5ypfEHW_M5NhfHcyLO-TFUlgIauLW7mUvzKoBVVdIxcrt-BXgkuwVbB2Fc9y41Ac10RgxUo42trM_Tp99Y0hd2dCfmcpyMhvQnRFIjz4yptDN8xzEmYyE_g5blKP6xHiPFERR-Z_O7ZOjKFa97USd5sRd25MPt2JA48ScADOT-NNUkPv9pYs/s4080/PXL_20261128_235846921.jpg)

Mercifully, this timekeeper chip is socketed, and can be extracted very easily without a chip puller. Just pull straight up.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhMPwnEgKnt2DmXqZsLzjYYl3u6HtCNpfcUekn8RKeNdMdYCeWxteBNcjhzH2ywCI4BAO4EqAJ8Yi9NSZBszREwDfdsHytRvu2oem_lYg3ziEv1Az2QOTx-GijphBl4_hZF7qmPihmjzxiiw3LU1kKWK3gC1rTkrliLyBTOQfTKBssJrBPoTMpJMrKNLQo/s320/PXL_20261128_235919770.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhMPwnEgKnt2DmXqZsLzjYYl3u6HtCNpfcUekn8RKeNdMdYCeWxteBNcjhzH2ywCI4BAO4EqAJ8Yi9NSZBszREwDfdsHytRvu2oem_lYg3ziEv1Az2QOTx-GijphBl4_hZF7qmPihmjzxiiw3LU1kKWK3gC1rTkrliLyBTOQfTKBssJrBPoTMpJMrKNLQo/s4080/PXL_20261128_235919770.jpg)

This seller provides their homegrown substitute with a 3V Panasonic BR2477A, a much bigger battery than the Dallas' original (1000mAh), and externally replaceable. Now that I had a chance to look at it, I was worried it wouldn't clear the Xbridge's heatsink, but at worst we could clip off the battery and run wires from its terminals to an external holder if necessary. A second socket is included which I figured I could also try to gain it extra height.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjmHcs7guCocMpR9Rjr55uDk5G_dXsRlRbzxzPdGXOdkfL7ATSmJHDwzeJ3ODPzJIVAnBiAmx_bOTCmZdC1nAn59PcOT7bcfw3vK9yfAYOJtXMwMCSLUm_HOu7D_A2m-aV9xA5QjaF7Jh9lv6gO2JwnvooC1jhVdN1I1ge6YDYRZqm2c37kdPiIsTCE11o/s320/PXL_20261129_000051988.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjmHcs7guCocMpR9Rjr55uDk5G_dXsRlRbzxzPdGXOdkfL7ATSmJHDwzeJ3ODPzJIVAnBiAmx_bOTCmZdC1nAn59PcOT7bcfw3vK9yfAYOJtXMwMCSLUm_HOu7D_A2m-aV9xA5QjaF7Jh9lv6gO2JwnvooC1jhVdN1I1ge6YDYRZqm2c37kdPiIsTCE11o/s4080/PXL_20261129_000051988.jpg)

The replacement chip on this substitute is a Maxim DS1558D, functionally equivalent in every respect that matters.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgaS8rfYyNokT1f5xNE0zCutdixEnmqukmK1LrbZmkLY763ZzQwKGUa_yGdrNhsZGkzZzns5iJc-TsAK19iakktfaCaEdSiuXClyuvgSenNQKwwEjE1lePWN0yNWgPT7VH3txocxVnuKFYeNyq1_CcYrRty41k2Fd2Joi22oLO6hf0KVFkek4m4tm6zlDI/s320/PXL_20261129_000159373.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgaS8rfYyNokT1f5xNE0zCutdixEnmqukmK1LrbZmkLY763ZzQwKGUa_yGdrNhsZGkzZzns5iJc-TsAK19iakktfaCaEdSiuXClyuvgSenNQKwwEjE1lePWN0yNWgPT7VH3txocxVnuKFYeNyq1_CcYrRty41k2Fd2Joi22oLO6hf0KVFkek4m4tm6zlDI/s4080/PXL_20261129_000159373.jpg)

Although it's possible to do the installation "deep," it's easier to take off the stiffener bar (rotate out the lower drive bay, then remove one screw) ...

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhHmQNBQg0gWpYbB3ARFMzYLBWWdGFHSZk3PQ8K4pDQtDT_o2DzCV4l_WKLNtATSyDJF3hMhBmecSuo3_418FLoeAaSW_Z-WQKfd5hu89lSsnCUUQDZc80KVY1w57LvDer0acQtv9DqRod2E7m_2HEDRIg2wZClBLGhmWMtagDfQgLOY3A0KvK3eNP0FvU/s320/PXL_20261129_000308858.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhHmQNBQg0gWpYbB3ARFMzYLBWWdGFHSZk3PQ8K4pDQtDT_o2DzCV4l_WKLNtATSyDJF3hMhBmecSuo3_418FLoeAaSW_Z-WQKfd5hu89lSsnCUUQDZc80KVY1w57LvDer0acQtv9DqRod2E7m_2HEDRIg2wZClBLGhmWMtagDfQgLOY3A0KvK3eNP0FvU/s4080/PXL_20261129_000308858.jpg)

... and free up and remove the rear exhaust fan. When reconnecting it to the logic board, orient the black wire on its connector towards the rear ports.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgIFLRo47e0XFRsaeR70k1IETYPADrt8uNON091yfeqgxhWZKjs3_5yG9wkiuhxDvTfel4BX7YnuRxVGwbXW8lqlkRa_SoEzDQNs64_7s5o_M6JUEbsnkHqa4TqGlA9NipCAXDadf4AdGk_DU450Qm2NRRAK4iiM33lueF2s0xe3ITDI2a7Ol8-4YGX-JA/s320/PXL_20261129_000535794.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgIFLRo47e0XFRsaeR70k1IETYPADrt8uNON091yfeqgxhWZKjs3_5yG9wkiuhxDvTfel4BX7YnuRxVGwbXW8lqlkRa_SoEzDQNs64_7s5o_M6JUEbsnkHqa4TqGlA9NipCAXDadf4AdGk_DU450Qm2NRRAK4iiM33lueF2s0xe3ITDI2a7Ol8-4YGX-JA/s4080/PXL_20261129_000535794.jpg)

Pin 1 goes next to the Xbridge (not next to the 8-pin EEPROM). To my delight it _just_ fit, and I didn't need to use the spare socket after all.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiRkBJn90ECJUzwGmBA50TZ5GZvIvDrX5yqe9R8R0J3tZfze-DTxhNre6vsIneE-7cYNP8Cz9l2v_KnQvE8vx5bkdmB0MaGap_uFBDDHLkdqhiISWrdBColzyx0hjY3jzcsdgVCkjpTBRN6W2Ywa_tWJH-Hm1em1IMLK3kC0v3dSjm8h_i5bHz1am56rQo/s320/PXL_20261129_010435758.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiRkBJn90ECJUzwGmBA50TZ5GZvIvDrX5yqe9R8R0J3tZfze-DTxhNre6vsIneE-7cYNP8Cz9l2v_KnQvE8vx5bkdmB0MaGap_uFBDDHLkdqhiISWrdBColzyx0hjY3jzcsdgVCkjpTBRN6W2Ywa_tWJH-Hm1em1IMLK3kC0v3dSjm8h_i5bHz1am56rQo/s4080/PXL_20261129_010435758.jpg)

I confirmed the fit was still good with the blue shroud installed, and it was: the battery does not prevent the air intake from contacting the heatsink. This is also good reassurance that the heatsink won't get hot enough to ignite the battery's rim — that would certainly be enough to melt the shroud's plastic as well, and the L1 should shut us down long before that happens.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhiw9ec8rgKjW8VVupxN8tmmpezH4ercMeFX0VVVZYbRrCgmrsKagC4nln9gXRa3TkANU7umB9TAzfOcl3BtW1ZjSJ2aWDCm8hfE9XjCWZ8C_GBZYcHNeP_4jh5l08Vgod1gs5G996M8wtkF9cjfNRCnvQN93u0NKJbNjj1wZ-5yiG3qb4mb1u5Pstay-A/s320/PXL_20261129_001756363.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhiw9ec8rgKjW8VVupxN8tmmpezH4ercMeFX0VVVZYbRrCgmrsKagC4nln9gXRa3TkANU7umB9TAzfOcl3BtW1ZjSJ2aWDCm8hfE9XjCWZ8C_GBZYcHNeP_4jh5l08Vgod1gs5G996M8wtkF9cjfNRCnvQN93u0NKJbNjj1wZ-5yiG3qb4mb1u5Pstay-A/s4080/PXL_20261129_001756363.jpg)

I installed the second ATX interposer and got another Rosewill supply off the shelf in the stock room, plugged in the P1 connector and ...

```

SGI SN1 L1 Controller
Firmware Image B: Rev. 1.38.11, Built 09/14/2005 14:20:35

001a01-L1>

```

Yay! It lives! ... except _then_ it decided to try to auto-power itself up unbidden.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhxw0DlG54R0Q_yI-1idks-7WY4Tou__Yve2f0sJRe50ZWQSa89L1nxqzQsn9F41mFMDThtns610EM6KA40IF6Re-9_hdmKtOO4uPD9lHvlxO5ydSm13dfhlOJaHwwrbqn9lfx8af3nLM1moTH_J8cZKUWxBWgq8NTPgsHLk9Ds4KwzDbhyYz9rTtHfNqk/s320/PXL_20261129_001921267.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhxw0DlG54R0Q_yI-1idks-7WY4Tou__Yve2f0sJRe50ZWQSa89L1nxqzQsn9F41mFMDThtns610EM6KA40IF6Re-9_hdmKtOO4uPD9lHvlxO5ydSm13dfhlOJaHwwrbqn9lfx8af3nLM1moTH_J8cZKUWxBWgq8NTPgsHLk9Ds4KwzDbhyYz9rTtHfNqk/s4080/PXL_20261129_001921267.jpg)

I knew this would fail since there is no rear fan and no RAM, and I haven't even plugged in the P3 connector, but I decided to see how far it would get. Notice that the L1 firmware image on this machine is rather newer than the one in the 900MHz.

```
INFO: 001a01 will power up system in  5 seconds...
INFO: 001a01 powering up the system.

001a01 ATTN: 12V low fault limit reached @  0.750V.

001a01 ATTN: brick auto power down in 30 seconds

001a01 ATTN: brick auto power down in 25 seconds

001a01 ATTN: brick auto power down in 20 seconds

001a01 ATTN: brick auto power down in 15 seconds

001a01 ATTN: FAN 0 warning limit reached @ 0 RPM.

001a01 ATTN: FAN 0 fault limit reached @ 0 RPM.

001a01 ATTN: brick auto power down in 10 seconds

001a01 ATTN: brick auto power down in 5 seconds

001a01 ATTN: brick is powering down now!

```

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgcJHfxMKsH_iZkAd9JcQQWxKHsYxez091UYaWqTMRiyh0fQ0E1ojSkZbvmypQgN0fkWbwxU9CvabeY8sG6inFleBDmMjqqLmX_Q9aQgmt0IdPX2npPT4BZGsrBwouSGN_-DZ9zS6WIz8FTh-W_12vv2Vbg6U7occjSGgDhe3Dlh_RcNTWFTFiH3pAWwjE/s320/PXL_20261129_003645367.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgcJHfxMKsH_iZkAd9JcQQWxKHsYxez091UYaWqTMRiyh0fQ0E1ojSkZbvmypQgN0fkWbwxU9CvabeY8sG6inFleBDmMjqqLmX_Q9aQgmt0IdPX2npPT4BZGsrBwouSGN_-DZ9zS6WIz8FTh-W_12vv2Vbg6U7occjSGgDhe3Dlh_RcNTWFTFiH3pAWwjE/s4080/PXL_20261129_003645367.jpg)

Okay, so let's add RAM, reconnect the fan and plug in P3. I pulled out two 1GB sticks from the parts box and put them in sockets 1 and 3.

```
001a01-L1>env
Environmental monitoring is enabled and running.

Description    State       Warning Limits     Fault Limits       Current
-------------- ----------  -----------------  -----------------  -------
           12V   Wait Pwr  10%  10.80/ 13.20  20%   9.60/ 14.40    2.688
        12V IO   Wait Pwr  10%  10.80/ 13.20  20%   9.60/ 14.40    2.688
            5V   Wait Pwr  10%   4.50/  5.50  20%   4.00/  6.00    0.000
          3.3V   Wait Pwr  10%   2.97/  3.63  20%   2.64/  3.96    0.602
          2.5V   Wait Pwr  10%   2.25/  2.75  20%   2.00/  3.00    0.000
          1.5V   Wait Pwr  10%   1.35/  1.65  20%   1.20/  1.80    0.000
        5V AUX   Wait Pwr  10%   4.50/  5.50  20%   4.00/  6.00    5.148
      3.3V AUX   Wait Pwr  10%   2.97/  3.63  20%   2.64/  3.96    3.285
 PIMM 12V BIAS   Wait Pwr  10%  10.80/ 13.20  20%   9.60/ 14.40    2.688
          SRAM   Wait Pwr  10%   2.25/  2.75  20%   2.00/  3.00    0.130
          VCPU   Wait Pwr  10%   1.13/  1.38  20%   1.00/  1.50    0.071
     PIMM 1.5V   Wait Pwr  10%   1.35/  1.65  20%   1.20/  1.80    0.000
 PIMM 3.3V AUX   Wait Pwr  10%   2.97/  3.63  20%   2.64/  3.96    3.268
   PIMM 5V AUX   Wait Pwr  10%   4.50/  5.50  20%   4.00/  6.00    5.122
  XIO 12V BIAS   Wait Pwr  10%  10.80/ 13.20  20%   9.60/ 14.40    2.688
        XIO 5V   Wait Pwr  10%   4.50/  5.50  20%   4.00/  6.00    0.000
      XIO 2.5V   Wait Pwr  10%   2.25/  2.75  20%   2.00/  3.00    0.000
  XIO 3.3V AUX   Wait Pwr  10%   2.97/  3.63  20%   2.64/  3.96    3.302

Description     State       Warning RPM  Current RPM
--------------- ----------  -----------  -----------
FAN  0  EXHAUST   Wait Pwr          920            0
FAN  1       HD   Wait Pwr         1560            0
FAN  2      PCI   Wait Pwr         1120            0
FAN  3    XIO 1   Wait Pwr         1600            0
FAN  4    XIO 2   Wait Pwr         1600            0
FAN  5       PS   Wait Pwr         1349            0

                              Advisory   Critical   Fault      Current
Description       State       Temp       Temp       Temp       Temp
----------------- ----------  ---------  ---------  ---------  ---------
 0 NODE 0           Wait Pwr    [Autofan Control]    80C/176F   22C/ 71F
 1 NODE 1           Wait Pwr    [Autofan Control]    80C/176F   23C/ 73F
 2 NODE 2           Wait Pwr    [Autofan Control]    80C/176F   22C/ 71F
 3 PIMM             Wait Pwr    [Autofan Control]    80C/176F   23C/ 73F
 4 ODYSSEY          Wait Pwr    [Autofan Control]    80C/176F   22C/ 71F
 5 BEDROCK          Wait Pwr  Not currently available

```

Looks good, let's try it!

```
001a01-L1>power up
001a01-L1>env
Environmental monitoring is enabled and running.

Description    State       Warning Limits     Fault Limits       Current
-------------- ----------  -----------------  -----------------  -------
           12V    Enabled  10%  10.80/ 13.20  20%   9.60/ 14.40   12.125
        12V IO    Enabled  10%  10.80/ 13.20  20%   9.60/ 14.40   12.188
            5V    Enabled  10%   4.50/  5.50  20%   4.00/  6.00    5.018
          3.3V    Enabled  10%   2.97/  3.63  20%   2.64/  3.96    3.388
          2.5V    Enabled  10%   2.25/  2.75  20%   2.00/  3.00    2.470
          1.5V    Enabled  10%   1.35/  1.65  20%   1.20/  1.80    1.466
        5V AUX    Enabled  10%   4.50/  5.50  20%   4.00/  6.00    5.122
      3.3V AUX    Enabled  10%   2.97/  3.63  20%   2.64/  3.96    3.285
 PIMM 12V BIAS    Enabled  10%  10.80/ 13.20  20%   9.60/ 14.40   12.125
          SRAM    Enabled  10%   2.25/  2.75  20%   2.00/  3.00    2.496
          VCPU    Enabled  10%   1.13/  1.38  20%   1.00/  1.50    1.241
     PIMM 1.5V    Enabled  10%   1.35/  1.65  20%   1.20/  1.80    1.480
 PIMM 3.3V AUX    Enabled  10%   2.97/  3.63  20%   2.64/  3.96    3.268
   PIMM 5V AUX    Enabled  10%   4.50/  5.50  20%   4.00/  6.00    5.096
  XIO 12V BIAS    Enabled  10%  10.80/ 13.20  20%   9.60/ 14.40   12.063
        XIO 5V    Enabled  10%   4.50/  5.50  20%   4.00/  6.00    5.018
      XIO 2.5V    Enabled  10%   2.25/  2.75  20%   2.00/  3.00    2.470
  XIO 3.3V AUX    Enabled  10%   2.97/  3.63  20%   2.64/  3.96    3.302

Description     State       Warning RPM  Current RPM
--------------- ----------  -----------  -----------
FAN  0  EXHAUST    Enabled          920         1214
FAN  1       HD    Enabled         1560         2250
FAN  2      PCI    Enabled         1120         1577
FAN  3    XIO 1    Enabled         1600         2327
FAN  4    XIO 2    Enabled         1600         2265
FAN  5       PS    Enabled         1349         2518

                              Advisory   Critical   Fault      Current
Description       State       Temp       Temp       Temp       Temp
----------------- ----------  ---------  ---------  ---------  ---------
 0 NODE 0            Enabled    [Autofan Control]    80C/176F   22C/ 71F
 1 NODE 1            Enabled    [Autofan Control]    80C/176F   23C/ 73F
 2 NODE 2            Enabled    [Autofan Control]    80C/176F   22C/ 71F
 3 PIMM              Enabled    [Autofan Control]    80C/176F   23C/ 73F
 4 ODYSSEY           Enabled    [Autofan Control]    80C/176F   22C/ 71F
 5 BEDROCK           Enabled    [Autofan Control]    85C/185F   22C/ 71F

```

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiZcA7xbl8zAyUQFbSGN4eHizM09DHb7-I5t10EfCiVXbB4_VIjuKrtg7jP1KZPLMX3sqjGwQLW0J2LIZAvg3x2UBkz8p6-1QvpFPgR2hqs8G4Hh8M6tFT0JINA0ErTNmyQ9l_CbYlSmtxNvYwYdDkDNLVs-ZcZFEOYz2wUHbgYtDjf2vRDJ4BuiksUMX0/s320/PXL_20261129_004215417.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiZcA7xbl8zAyUQFbSGN4eHizM09DHb7-I5t10EfCiVXbB4_VIjuKrtg7jP1KZPLMX3sqjGwQLW0J2LIZAvg3x2UBkz8p6-1QvpFPgR2hqs8G4Hh8M6tFT0JINA0ErTNmyQ9l_CbYlSmtxNvYwYdDkDNLVs-ZcZFEOYz2wUHbgYtDjf2vRDJ4BuiksUMX0/s4080/PXL_20261129_004215417.jpg)

We have a white LED, so we have liftoff. There is no bootable device in this system but we should get to the PROM monitor, at least. I switched to port 1 on the rear at 9600bps.

```
IP35 PROM SGI Version 6.210  built 02:33:51 PM Aug 26, 2004
Running in DDR mode
Testing/Initializing memory ...............	*** Swapping bank 0 with bank 2 on module 001c01 (nasid 0)
*** All other banks on the node are remapped as well.
	DONE
Copying PROM code to memory ...............		DONE
Discovering local IO ......................		DONE
Discovering NUMAlink connectivity .........
Local hub NUMAlink is down.
*** Local network link down
DONE
Found 1 objects (1 hubs, 0 routers) in 30357 usec
Waiting for peers to complete discovery....		DONE
No other nodes present; becoming global master
Global master is /hw/rack/001/bay/01
Intializing any CPUless nodes..............		DONE
Checking partitioning information .........		DONE
No other nodes present; becoming partition master
Loading BASEIO prom .......................		DONE

BASEIO PROM Monitor SGI Version 6.210  built 02:30:38 PM Aug 26, 2004 (BE64)
1 CPUs on 1 nodes found.

NVRAM checksum is incorrect: reinitializing.
Automatic update of PROM environment disabled

PS/2 Keyboard & Mouse diagnostics
    No keyboard found, skipping keyboard test
    No mouse found, skipping mouse test

    Missing PS/2 device(s) AND console set to "g"
PS/2 Keyboard & Mouse diagnostics passed with a possible problem

Graphics diagnostics

Odyssey board #0 found on nasid 0
Running Odyssey xtalk sanity diag...
        Board version 1 - Buzz revision 3B
        On board sdram size: 128 Mb
        Cas latency: CAS 3
        4 banks by sdram module
Running Odyssey Buzz registers diag...
Device passed diagnostics

Installing PROM Device drivers ............
Base I/O Ethernet set to /dev/ethernet/ef0
Installing Graphics Console...
graphics install: searching for pipe 0

Walking SCSI Adapter 0, (pci id 1)
1- 2- 3- 4- 5- 6- 7- 8- 9- 10- 11- 12- 13- 14- 15- = 0 device(s)

Walking SCSI Adapter 1, (pci id 1)
1- 2- 3- 4- 5- 6- 7- 8- 9- 10- 11- 12- 13- 14- 15- = 0 device(s)

Initializing PROM Device drivers ..........             DONE
Cannot connect to keyboard -- check the cable.
Cannot open /dev/input/ioc3pckm0 for input
Cannot connect to keyboard -- check the cable.
Cannot open /dev/input/ioc3pckm0 for input
Checking hardware inventory ...............
WARNING: hardware inventory is invalid.  Reinitializing...
Writing 3 records... DONE
Updated new configuration. Wrote 3 records.

**** System Configuration and Diagnostics Summary ****
CONFIG:
         No. of NODEs enabled    = 1
         No. of NODEs disabled   = 0
         No. of CPUs enabled     = 1
         No. of CPUs disabled    = 0
         Mem enabled             = 2048 MB
         Mem disabled            = 0 MB
         No. of RTRs enabled     = 0
         No. of RTRs disabled    = 0

DIAG RESULTS:
         ALL DIAGS PASSED.
**** End System Configuration and Diagnostics Summary ****

```

That all sounded good ... until it added this:

```

*** Module 001c01 CPU configuration values mismatch.

The CPU configuration values from board EEPROM/PSC did not match
on 1 module(s). Please reflash the PROM image on the above listed module(s).

```

This ominous-sounding message is actually fine. What it means is ... I must have never flashed the board to 800MHz, so it's still at its original slower speed. This is a _good_ thing, because if need be I could put a slower PIMM in it. How slow? Well, let's ask the PROM monitor, which we can do from the serial port.

```

System Maintenance Menu

1) Start System
2) Install System Software
3) Run Diagnostics
4) Recover System
5) Enter Command Monitor

Option? 5
Command Monitor.  Type "exit" to return to the menu.
>> hinv -v
IP35 Node Board, Module 001c01
    ASIC BEDROCK Rev 2, 200 MHz, (nasid 0)
    Processor A: 700 MHz R16000 Rev 2.2
          Secondary Cache 4MB 350MHz Tap 0xa , (cpu 0)
      R16010FPC Rev 2.2
    Memory on board, 2048 MBytes (Standard)
      Bank 2, 1024 MBytes (Premium)  <-- (Software Bank 0)
      Bank 3, 1024 MBytes (Premium)  <-- (Software Bank 1)
IBRICK Bridge, Module 001c01
    ASIC BRIDGE Rev 2, (widget 14)
IBRICK Bridge, Module 001c01
    ASIC BRIDGE Rev 2, (widget 15)
    adapter PCI (SCSI interface) Rev 6
          (pci id 1)
    adapter IOC3 Rev 1
          (pci id 4)
        controller multi function SuperIO
        controller Ethernet Rev 1
    adapter USB (OHCI interface)
          (pci id 5)
ASIC XBOW Rev 2, on CBrick, Module 001c01
ODYSSEY Graphics Board, Module 001c01

```

So it's a 700MHz board, and since it's the spare I'm just going to keep it that way (though I still can't use that 600MHz PIMM after all). We now have a working second unit, and I have ordered another one of those replacement timekeepers for when the 900MHz blows through its own. The spare will now go back to the stock room and the dud Dallas went in the recycle bin.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjllYkgfuISCvnvzds7beAXC11ZQZaGrWZ2JfPsu8kWIdmXyFIaos1QMWUAy7_OEWj1gL_fE87Jh4Uq-gCUWJ4z95lPFaUpONMNSRIAabbFRZK0ulTxrJJsbFhIsEVBnbFkJDMYJRrGWxG9Yt5rdu9fr-fsjbXmkV9zatEheMWnMIVpYJMdYcjaCaxzUyU/s320/PXL_20261115_044021554~3.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjllYkgfuISCvnvzds7beAXC11ZQZaGrWZ2JfPsu8kWIdmXyFIaos1QMWUAy7_OEWj1gL_fE87Jh4Uq-gCUWJ4z95lPFaUpONMNSRIAabbFRZK0ulTxrJJsbFhIsEVBnbFkJDMYJRrGWxG9Yt5rdu9fr-fsjbXmkV9zatEheMWnMIVpYJMdYcjaCaxzUyU/s4080/PXL_20261115_044021554~3.jpg)

Let's finish up with the 900MHz and give it a good dusting and scrub of the outside before it goes back in service. I also made a bitwise image of the disk for backup purposes.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiL5ROvcYiDBle08Ri5OsurSb2VWemw7avqXMu6o7B99mbwM4xFEwXB0RSzqTMH_yuvuj24cGD8qstJgSMVqLgRvLsUmtBCl_2cqlL0Itozp_LkobCiRdLS8oEoOi2yE4y-VLVBycRLZ6XFaQPT3An11RI__MFHxO_q-TvZ-a3itVb8drb0fLWc06PZqXw/s320/login.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiL5ROvcYiDBle08Ri5OsurSb2VWemw7avqXMu6o7B99mbwM4xFEwXB0RSzqTMH_yuvuj24cGD8qstJgSMVqLgRvLsUmtBCl_2cqlL0Itozp_LkobCiRdLS8oEoOi2yE4y-VLVBycRLZ6XFaQPT3An11RI__MFHxO_q-TvZ-a3itVb8drb0fLWc06PZqXw/s3360/login.jpg)

This machine's name is `bigred`, as shown here booted up to the IRIX login screen. It's no dual-CPU Tez, but it's quiet and does what I need it to, which is test MIPS binaries I build on the Indy and play a few games. I removed the other default logins previously; we'll log in now and switch to direct framebuffer grabs with `scrsave`.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhzcdRP0Y24valLwGFHk87Eno7-gXfFSUqqaCkzIXR333f7sjpyt8Q4MCNWTTvUJQ-3e8zdwB9htyDcqXcDDRLd2Q1YndnpKfVGabriwgHLpG5lUfA71F9TXhSXYMnvJIPU_2pq91yL5m8Y_mNqx1NkEZi_J7zm2EMeGI_5erXdUBYYt1njIJ9QDqTuVj8/s320/l1.png)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhzcdRP0Y24valLwGFHk87Eno7-gXfFSUqqaCkzIXR333f7sjpyt8Q4MCNWTTvUJQ-3e8zdwB9htyDcqXcDDRLd2Q1YndnpKfVGabriwgHLpG5lUfA71F9TXhSXYMnvJIPU_2pq91yL5m8Y_mNqx1NkEZi_J7zm2EMeGI_5erXdUBYYt1njIJ9QDqTuVj8/s3840/l1.png)

The IRIX 4Dwm desktop at 6.5.30, the last version available (I'll explain this when we finish the history). IRIX is a true Unix originally descended from UNIX System V, though it wasn't actually badged as IRIX until 1998 with 3.0, which corresponded to SVR3 with components from 4.3BSD. IRIX 4.0 introduced the Motif-based 4Dwm window manager shown here, designed to be an X11R4-based continuation of its earlier NeWS-based 4Sight. When people talk about using IRIX, most of the time they really mean this interface, a notable contrast with other proprietary Unices which largely used the [HP VUE-derived](https://oldvcr.blogspot.com/2023/01/saic-galaxy-1100-pre-cde-vue-of-pa-risc.html) CDE. IRIX 6.0 made the jump to 64-bit, and 6.5 was the last major version, based on SVR4 and released in 1998. Versions after 6.5.22, which we have on the Indigo2, were technically only available with a service contract and don't support earlier hardware.

In the side window, I'm checking that the temperatures are still good with `l1cmd env` (as `root`; other L1 commands also work). After working it hard I did get an overtemp warning on the PIMM, but it stabilized at 61 C, just over the advisory threshold. It's in a relatively stuffy part of the room so I might work on improving the ventilation.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhnB1hnTOyAxUNBepf1a68Uxh0K0PUnR107zX-u-faNpq16xLkoKF6ua_PPITBZT5oToRt9_MCUWXibDct_fdTqeYKDT76LCC1oXdL38HMO2wW4gnCRKlhiKkZg7nrqWHmbDUuTSYtt41horG6sJGRLgyElBW17YHd1CXjU5GbgLFZ6cX0OXtzCsL8gHhs/s320/q3.png)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhnB1hnTOyAxUNBepf1a68Uxh0K0PUnR107zX-u-faNpq16xLkoKF6ua_PPITBZT5oToRt9_MCUWXibDct_fdTqeYKDT76LCC1oXdL38HMO2wW4gnCRKlhiKkZg7nrqWHmbDUuTSYtt41horG6sJGRLgyElBW17YHd1CXjU5GbgLFZ6cX0OXtzCsL8gHhs/s3840/q3.png)

And, of course, we'd like to make sure the VPro V12 is fully operational, so let's run the old Nekoware build of ioquake3. Frame rate is pretty good, considering.

This machine is mostly maximally upgraded. I'd like to fix the DAT and I've thought about adding some sort of RAID, but I'd rather convert this to solid state, assuming that I can find a solution as performant as the 10K hard disk and the SCSI controller it's got. Otherwise it's the Rodney Dangerfield of SGI workstations: it's a good performer that gets no respect from its peers, and I still dig the colour. Let's finish the story before we conclude.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEizU8PMDUs1hHlh0RMEFydjBMU-tqHUnX2x9lCcnmFMDm9JKkerfIdYbpY0KYsXHbqv19-R_lzjVHHbZBdRDqK5vafapGB49NzMZWmnzoeDtnU4dnXWL-tlJG-Q8kDXvId7rPP3YD5iuKofVFvEcXrPcHeN6C13Tn3g2Zme1LZ5G9vkf1aivd2DYebdsvk/s320/altix-ad-2004.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEizU8PMDUs1hHlh0RMEFydjBMU-tqHUnX2x9lCcnmFMDm9JKkerfIdYbpY0KYsXHbqv19-R_lzjVHHbZBdRDqK5vafapGB49NzMZWmnzoeDtnU4dnXWL-tlJG-Q8kDXvId7rPP3YD5iuKofVFvEcXrPcHeN6C13Tn3g2Zme1LZ5G9vkf1aivd2DYebdsvk/s2400/altix-ad-2004.jpg)

Far from being the foundational model of PC-influenced MIPS workstations originally envisioned, there was only ever one Fuel, and for that matter only one (or, arguably, two) Tezro, which would be the last MIPS workstation SGI would make. Still, even though Merced had finally made it to market in the meantime as our new IA-64 overlord, it was an all but universally disappointing chip, its idiosyncrasies with VLIW rendering it uncompetitive even with SGI's own low-clocked MIPS designs, let alone higher-performance RISC like SPARC or POWER. Not until the second-generation McKinley was Itanium credible in the market, substantially improving on Merced by greatly expanding L2 and L3 cache and relaxing many of Merced's limits on instruction combinations, though a serious critical path erratum in certain chips limited stable clock speeds. In January 2003 SGI introduced the Altix large server line, starting with the 3000 series, using NUMAlink and an upgraded Super-Bedrock but otherwise based on Itanium 2.

Throughout the Itanium rollout Bishop nevertheless took pains not to upset legacy customers too greatly, who still relied on the MIPS line for certain applications and served as an important, albeit shrinking, source of revenue. Altix did not displace the Origin 3000, which remained in the SGI catalogue, and neither did the April 2005 Prism, SGI's one and only Itanium 2 workstation, terminate the Fuel or Tezro. Prism, like Tez, Fuel and Octane before it, was implemented as a workstation form factor of Altix, and like Tezro it came as a desktop system or in rackmounts, supporting anywhere from two to 256 Madison Itanium 2 CPUs starting at 1.3GHz. The only MIPS line to be ended early was the Onyx visualization tier, a sales niche that now either racked Tezros or Prisms could effectively fill, and it was cancelled shortly before the Prism launch. On the other hand, Prism's data sheet revealed Rick Belluzzo's ultimate failure as his flawed arrangement with Nvidia had since unraveled — Prism used ATI FireGL cards.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEi_jRMZwt9WLp-XTrQOr9wKT5an7epn6KeyWMQUn7eo65EiPF6PqMRxIKeTtRJktuVjbVlrX0GtOC24h6oxdjCpm88Ri9aO-KN-5hQpNFxzSjkEk4OeuZ8Tlz6-xvNQuGOXkQBy90NA1EmixPo1u81A92FEOThi3x_s8L31cDzncgERCqKZPkfnJQ8CkGM/s320/nasa-altix.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEi_jRMZwt9WLp-XTrQOr9wKT5an7epn6KeyWMQUn7eo65EiPF6PqMRxIKeTtRJktuVjbVlrX0GtOC24h6oxdjCpm88Ri9aO-KN-5hQpNFxzSjkEk4OeuZ8Tlz6-xvNQuGOXkQBy90NA1EmixPo1u81A92FEOThi3x_s8L31cDzncgERCqKZPkfnJQ8CkGM/s2500/nasa-altix.jpg)

Although there were some wins for Altix, notably NASA's 2004 Columbia supercomputer that maxed out at 10,240 processors, SGI was unable to reinvent itself as a supercomputer vendor and the dot-com crash turned server sales into a buyer's market. Worse, the company was firmly in the red with no significant in-house CPU or GPU work of its own to sustain it when Intel's dual-core Montecito was delayed into 2006. SGI was delisted from the New York Stock Exchange in November 2005 and Robert Bishop was replaced as CEO (though he remained vice chairman of the board) by Dennis McKenna, a company outsider with management experience in semiconductor production, in January 2006.

McKenna's singular brief was to restore positive cashflow at any cost. The company filed for Chapter 11 bankruptcy in May and reorganized, afterwards completely ending development and sales of IRIX and the MIPS line in September — still consisting of Fuel, Tezro and the Origin 3000 — with extended support through December 2013. In October McKenna filed suit against ATI for patent infringement as well, a case not settled until 2011. Altix was converted to Xeon and Virtu, a new conventional Xeon-based workstation, was introduced in April 2008, but it was not enough to reverse the company's descent back into insolvency and a second Chapter 11 filing in April 2009. The graphics patents were spun off into a separate holding company Graphics Properties Holdings, Inc. functioning as a blatant patent troll, not only continuing the action against ATI but also Apple, Sony, HTC, LG and Samsung; the remaining assets were bought by Rackable Systems for $42.5 million \[$66.7 million in 2026 dollars\] in May. Rackable, renaming itself to Silicon Graphics International, was itself purchased by Hewlett Packard Enterprise in 2016.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjLbdGdPO_N74oiS1Zo4xJu-MtGLo2tjT3GsKVvcGRBz3DsI-ADB3ZW1NXni8hHtrRPDZHuMHCaIOmY-NzTTZRg0xRZDz496XY91Rg1eIA_o-sqdy8ogXTBLeBPOW2jZOZxCMNN9Ol0i3s4b255LqP6Dh9jI1d8GYVPEB1PKV_ufuk5uOlppkc0MiRIFQQ/s320/PXL_20261129_035128694.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjLbdGdPO_N74oiS1Zo4xJu-MtGLo2tjT3GsKVvcGRBz3DsI-ADB3ZW1NXni8hHtrRPDZHuMHCaIOmY-NzTTZRg0xRZDz496XY91Rg1eIA_o-sqdy8ogXTBLeBPOW2jZOZxCMNN9Ol0i3s4b255LqP6Dh9jI1d8GYVPEB1PKV_ufuk5uOlppkc0MiRIFQQ/s4080/PXL_20261129_035128694.jpg)

