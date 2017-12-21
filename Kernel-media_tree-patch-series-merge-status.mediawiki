==Current Status==
===Completed / Merged===
====STV0367-based: CineCTv6 and DuoFlex CTv2 bridges/modules====

Full support for Cine CTv6 and DuoFlex C/T V2 (STV0367-based) cards has been merged into the linux-media kernel tree. This was achieved by adding neccessary bits (picked from DD's stv0367dd driver) to the existing stv0367 driver. An additional codepath was added for this, mainly used to handle the multi-frontend scenario which requires switching the demodulator between OFDM and QAM operation. As much as possible of the code already in the driver has been reused for this, but some refactoring (to keep things clean) has been applied. For the TDA18212 tuner on these cards, the existing tda18212 i2c client driver was utilised. See http://www.spinics.net/lists/linux-media/msg113565.html for the mailing list posting (version 3 of the patch series).

Additionally, DVBv5 signal statistics reporting for these cards and addon modules has been merged. The Digital Devices related codepaths provide CNR, UCBlocks and (DVB-C only) Signal Strength statistics. See http://www.spinics.net/lists/linux-media/msg117392.html and http://www.spinics.net/lists/linux-media/msg117516.html for the related mailing list postings (support is merged as a mix of both series, plus two additional patches to comply with standards).

The card support itself will be part of the Linux kernel version 4.13, while (for reasons not clear) signal statistics will land in 4.14 (unless they get shoved in to 4.13 as fix).

====Sony CXD28xx-based: CineCT2/C2T2 V7 and DuoFlex CT2/C2T2 bridges/modules====

Full support for Cine CT2/C2T2C2T2I V7, DuoFlex CT2/C2T2/C2T2I cards and addon modules, aswell as the full range of MaxA8 CT2/C2T2/C2T2I boards (all Sony CXD2837/43/54 based) has been merged. Done by adding additional functionality to the existing cxd2841er driver, which does the IC programming exactly like DD's cxd2843 driver, while doing some things slightly different (e.g. if a userspace application signals that the demod isn't in use anymore, it'll be shut down fully, instead of being put to sleep, but this does work perfectly fine). Additional functionality for example is the addition of serial TS support, all done using configuration flags so existing consumers of the drivers won't break. Also, some small bugs were fixed in the driver which got triggered by the dual demodulator setup on DD hardware. See http://www.spinics.net/lists/linux-media/msg114234.html for details.

This will be part of the Linux kernel version 4.13.

====STV0910/STV6111/LNBH25-based: CineS2 V7 and DuoFlex S2 V4 support====
Full support for all CineS2 V7(A) and DuoFlex S2 V4 bridges/addon modules has been merged into the linux-media kernel tree. For this, cleaned up versions of DD's stv0910 and stv6111 drivers were added, with some fixes and improvements compared to the upstream drivers. See http://www.spinics.net/lists/linux-media/msg117946.html for details. Also, both drivers already start to receive fixes from other developers.

This will be part of the Linux kernel version 4.14.

====ddbridge: Code bump====
The ddbridge code bump to version 0.9.31 has been merged into linux-media. Besides refactoring and code updates, this (besides all other previously existing card/flexmodule support) brings full CI PCIe Bridge support into mainline. Compared to the upstream driver, this won't support the Digital Devices DVB-C modulator line of cards aswell as the OctoNET SAT>IP boxes, both because of required DVB core API additions which need to be properly aligned and documented, which I personally lack technical knowledge and manpower for. In addition, the IOCTL handling had to be stripped "last minute", however, this currently is used only to update card FPGAs (in practise no one probably will ever need to do this) so this won't break actual DVB tuner functionality. Getting that functionality back in is currently being worked on.

For the ddbridge patches, mainly see http://www.spinics.net/lists/linux-media/msg119911.html and http://www.spinics.net/lists/linux-media/msg120257.html (there are more patches which fix and improve some things).

The IOCTL proposal can be found at http://www.spinics.net/lists/linux-media/msg120265.html which currently is being discussed.

This will be part of the Linux kernel version 4.14.

====mxl5xx-based: MaxS4/8 support====
The support for the Digital Devices Max S4/8 cards in form of the mxl5xx demod tuner driver and some glue code for ddbridge has been merged into linux-media. Large cleanup work has taken place on this one, resulting nearly in a "-all+all" patch. Works without the need of the DTV_INPUT DVB-Core API changes. http://www.spinics.net/lists/linux-media/msg118206.html is the series that was merged.

This will be part of the Linux kernel version 4.14, which really comes as a huge surprise!