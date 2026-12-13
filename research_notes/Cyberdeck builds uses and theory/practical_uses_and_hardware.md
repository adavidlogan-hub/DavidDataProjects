# Cyberdecks: Practical Purposes, Real-World Uses, and Supporting Hardware/Software (as of December 2026)

Research date: 2026-12-13. Prices and performance claims are dated inline where the source gives a date. Several key prices (Raspberry Pi boards in particular) changed repeatedly during 2026 because of a DRAM shortage, so any price below should be rechecked before purchase.

---

## 1. Off-grid communications: Meshtastic/LoRa mesh, MeshCore, amateur radio digital modes (JS8Call, FT8, Winlink, APRS), SDR — what does a deck add, and what licensing applies?

### Takeaway
Off-grid comms is the most "purpose-driven" cyberdeck niche: a deck adds a real keyboard, a larger screen, a Linux host for radio software (meshtasticd, Pat/Winlink, WSJT-X, JS8Call, Direwolf, SDR++), and GPS time/position. That combination is hard to get from a phone alone. LoRa mesh (Meshtastic/MeshCore) is licence-free in unlicensed mode, but real-world range is short in cities (blocks, not kilometers) unless the area already has elevated repeaters. Ham digital modes need a US FCC licence (about $50 in fees for an adult). Technicians are limited to data on 10 m for HF, plus everything above 30 MHz. Experienced field operators warn that making a Pi into a reliable field computer can turn into a "money pit."

### Cited Findings

**Meshtastic (LoRa mesh)**
- Meshtastic "can be used by both unlicensed people and licensed ham operators." In licensed (ham) mode, encryption is prohibited ("On amateur radio bands, encryption is illegal," citing FCC Part 97.113(a)(4)), messages must be plain text, and the operator must identify with a call sign at least every 10 minutes (Part 97.119(a)). In exchange, US hams may use up to 10 W (47 CFR 97.313(j)) and higher-gain antennas. Licensed and unlicensed modes cannot talk to each other, and the project does not plan to add interoperability. — [Meshtastic FAQ](https://meshtastic.org/docs/faq/)
- In Europe, the band Meshtastic uses carries a 10% hourly duty-cycle limit. Overriding it is possible in firmware but "violates regulations." — [Meshtastic FAQ](https://meshtastic.org/docs/faq/)
- `meshtasticd` is the Linux-native Meshtastic binary for SPI or USB radios and is "supported on all Raspberry Pi models." It is built for Debian Bookworm, needs SPI/I2C enabled, and needs root or GPIO/SPI permissions. Tested HATs include MeshAdv-Pi v1.1, Adafruit RFM9x and Elecrow LoRa RFM95. The Waveshare SX1262 LoRaWAN HAT is "not recommended for deployment" because of hardware limits on longer messages. — [Meshtastic Linux native hardware docs](https://meshtastic.org/docs/software/linux/hardware/); [Meshtastic Raspberry Pi docs](https://meshtastic.org/docs/linux/hardware/boards/raspberry-pi/)
- A user reported that meshtasticd cannot run under DietPi v9.2 because SPI does not work correctly there. — [GitHub firmware discussion #3796](https://github.com/meshtastic/firmware/discussions/3796)
- The RAKwireless RAK6421 WisMesh Pi HAT (covered May 26, 2026) turns a Pi 4/5 into a modular Meshtastic gateway. It has an onboard EEPROM so meshtasticd identifies the hardware automatically, and RAK ships a ready-made Pi image with meshtasticd preinstalled. — [CNX Software](https://www.cnx-software.com/2026/05/26/rakwireless-wismesh-pi-hat-rak6421-turns-your-raspberry-pi-4-5-into-a-modular-meshtastic-gateway/); [RAK quickstart](https://docs.rakwireless.com/product-categories/meshtastic/wismesh-rak6421-pi-hat/quickstart/)
- The LILYGO T-Deck is a ready-made keyboard and screen Meshtastic handheld. The official Meshtastic UI for the T-Deck can be installed from the Meshtastic Web Flasher. Many builders use it as a pre-built alternative to a DIY deck. — [Jeff Geerling, "Realizing Meshtastic's Promise with the T-Deck" (2024)](https://www.jeffgeerling.com/blog/2024/realizing-meshtastics-promise-t-deck/)
- Example builds:
  - A Meshtastic deck in a repurposed clarinet case, with a custom keyboard that has Morse-code markings. — [Hackster](https://www.hackster.io/news/this-lora-linked-meshtastic-cyberdeck-repurposes-an-old-clarinet-case-as-a-robust-housing-7b65661aa74d)
  - A "MeshDeck" built specifically for Meshtastic remote administration, deployment, maintenance and firmware recovery. — [r/cyberDeck via redlib mirror](https://axebps-redlib.hf.space/r/cyberDeck/comments/1jkxem0/meshdeck_i_made_for_meshtastic_remote)
  - A Pi 4B deck with DSI display, ESP32 and CC1101 radio, reported at "10+ hours of battery life," though the builder admits it is heavy. — [r/cyberDeck via redlib mirror](https://redlib.hbubli.cc/r/cyberDeck/comments/1kpebah/cyberdeck_build_pi_4b_dsi_display_esp32_cc1101/msx9mnk)
  - HackerBox 0128 "Mesh Deck" kit. — [LinuxGizmos](https://linuxgizmos.com/hackerbox-0128-mesh-deck-explores-lora-communication-with-meshtastic/)
- Range reality:
  - Wikipedia gives typical range as 2–5 km, with 100+ km possible via the mesh. — [Wikipedia: Meshtastic](https://en.wikipedia.org/wiki/Meshtastic)
  - Dense urban environments may cut range by 70–90% versus open rural areas. — [SDR Store range guide](https://www.sdrstore.eu/meshtastic-range-guide-how-far-lora-mesh-nodes-reach/) (vendor blog)
  - Devices in pockets, bags and metal enclosures lose significant range. Elevation and better antennas are the biggest levers. — [SDR Store range guide](https://www.sdrstore.eu/meshtastic-range-guide-how-far-lora-mesh-nodes-reach/)
  - The official Meshtastic Site Planner predicts coverage. — [Meshtastic Site Planner](https://meshtastic.org/docs/software/site-planner/)
- One hands-on urban test (Michael Lynch, via Hackaday, Dec 6, 2025) reached a best range of about five city blocks between two devices. — [Hackaday](https://hackaday.com/2025/12/06/lessons-learned-after-trying-meshcore-for-off-grid-text-messaging/)

**MeshCore**
- Michael Lynch tried MeshCore on a Heltec V3 (phone companion over BLE), a SenseCAP T-1000e and a LILYGO T-Deck+ (Hackaday, Dec 6, 2025). His findings:
  - Onboarding was hard and the documentation fragmented.
  - The core is open source, but the official clients (mobile, web, T-Deck firmware) are proprietary.
  - He judged it not ready for practical emergency use unless a dense repeater network already exists. — [Hackaday](https://hackaday.com/2025/12/06/lessons-learned-after-trying-meshcore-for-off-grid-text-messaging/)
- 2026 comparison articles, mostly from hardware vendors or affiliate blogs and so unverified, describe the trade-off this way:
  - Meshtastic is more mature, with the largest device ecosystem, the most polished apps and first-party ATAK integration.
  - MeshCore is optimized for multi-hop routing efficiency and store-and-forward. It floods once to find a route, then reuses that path.
  - Hop limits are cited as Meshtastic default 3 / max 7 versus MeshCore's internal max of 64.
  - MeshCore's community is much smaller.
  - One source claims MeshCore's payload crypto is weaker (AES-128 with a 2-byte MAC vs AES-256).
  - Sources: [Seeed Studio (Mar 23, 2026)](https://www.seeedstudio.com/blog/2026/03/23/meshcore-vs-meshtastic/); [Adrelien (2026)](https://adrelien.com/meshtastic-vs-meshcore-i-run-both-heres-the-honest-truth-2026/); [SimeonOnSecurity](https://simeononsecurity.com/articles/meshcore-vs-meshtastic-comparison-guide/)
- MeshCore release 1.16.0 is dated June 6, 2026, according to the comparison coverage above. — [Adrelien MeshCore guide (2026)](https://adrelien.com/meshcore-the-complete-getting-started-guide-2026/)
- Conflict on interoperability. The Hackaday write-up, as summarized, says MeshCore is "built on Meshtastic and reportedly compatible" ([Hackaday](https://hackaday.com/2025/12/06/lessons-learned-after-trying-meshcore-for-off-grid-text-messaging/)). The comparison sources say both run on the same LoRa boards but there is "no indication of efforts to develop... gateways between Meshtastic and MeshCore" ([Seeed](https://www.seeedstudio.com/blog/2026/03/23/meshcore-vs-meshtastic/); [SimeonOnSecurity](https://simeononsecurity.com/articles/meshcore-vs-meshtastic-comparison-guide/)). The weight of sources says they share hardware but are separate, non-interoperable protocols.

**Amateur (ham) radio digital modes**
- US licensing cost:
  - ARRL VEC exam fee is $15 for 2026 (and will stay $15 for 2027), covering one attempt at each element. Under-18 candidates pay $5. — [ARRL VEC Exam Fees](https://www.arrl.org/arrl-vec-exam-fees)
  - The FCC charges a $35 application fee for a new amateur licence, effective April 19, 2022. — [ARRL news](https://www.arrl.org/news/new-amateur-radio-license-applications-fee-to-become-effective-april-19-2022)
  - ARRL's Youth Licensing Grant Program covers the $35 for applicants under 18. — [ARRL](https://www.arrl.org/youth-licensing-grant-program)
- Technician privileges relevant to decks:
  - On 10 m, RTTY/data (including FT8 at 28.074 MHz) from 28.000–28.300 MHz, and SSB at 28.300–28.500 MHz.
  - Only CW on 80/40/15 m. No FT8/digital privileges on 20 m or 40 m. The ARRL notes that recent monitor-program incidents involved Technicians running FT8 on 20 and 40 m.
  - All amateur privileges above 30 MHz (6 m, 2 m, 70 cm), and 200 W PEP on Technician HF allocations.
  - Sources: [ARRL Volunteer Monitor caution](https://www.arrl.org/news/volunteer-monitor-program-cautions-against-operating-beyond-license-privileges); [ARRL Technician enhancement](https://www.arrl.org/Technicianenhancement); [ARRL getting your Technician license](https://www.arrl.org/getting-your-technician-license)
- Software stack:
  - The HamPi Pi image bundles Pat (Winlink client), JS8Call, WSJT-X (FT8), ARDOP support for Pat and AX.25. — [HamPi GitHub](https://github.com/dslotter/HamPi)
  - "Build-a-Pi"-style scripts do the same job. — [ldocull/pi-build](https://github.com/ldocull/pi-build)
- Time sync is critical. One build note warns that on a Pi 4 the GPS should go in a USB 2.0 port, or the clock "may be off by a couple of seconds" and JS8Call/FT8 "will not work correctly." First GPS lock may take 10–15+ minutes. — [Pi 4 build notes (Simplenote)](https://app.simplenote.com/publish/LR0lxm)
- A Pi 4 running Pat has been used aboard a boat, with GPS feeding time and position to the Pat, WSJT-X and JS8Call configs. — [olewsaa/amateur-radio GitHub](https://github.com/olewsaa/amateur-radio/blob/main/README.md)
- Skeptical field view: OH8STN, a long-running off-grid ham blog, says a Pi is cheap to start with "but quickly becomes a money pit" to turn into a reliable field computer. A Pi is fine as a cheap desktop for FT8/JS8Call, but think harder for truly portable use. — [OH8STN Ham Radio Field Computer](https://oh8stn.org/ham-radio-field-computer/)
- APRS:
  - Direwolf is a software "soundcard" TNC and APRS encoder/decoder that runs on Linux, including the Raspberry Pi. — [Direwolf GitHub](https://github.com/wb2osz/direwolf)
  - A mobile APRS guide says headless operation lets a Pi 3+ suffice, and recommends a USB battery. — [VnutZ](https://www.vnutz.com/articles/direwolf_on_a_raspberry_pi_for_mobile_aprs)
  - A 2026 university club report built an HT APRS station from a Pi, a TNC-X, a Baofeng UV-5RE and a 7" touchscreen. — [Temple University ARC (PDF, 2026)](https://sites.temple.edu/tuarc/files/2026/03/RPi-HT-APRS-Station.pdf)
  - A Pi SDR cyberdeck added APRS support. — [Hackaday.io project 174301](https://hackaday.io/project/174301-raspberry-pi-sdr-cyberdeck/log/185735-enabling-aprs-support)

**SDR**
- The RTL-SDR Blog V4 is a popular, affordable USB receiver for broadcast FM, airband, amateur radio and ADS-B on Linux and the Raspberry Pi. SDR++ supports it. — [SunFounder Pironman 5 docs](https://docs.sunfounder.com/projects/pironman5/en/latest/pironman5/optional_modules/rtl_sdr.html)
- RTL-SDR.com reported that a Pi 5 running an RTL-SDR with SDR++ never throttled when cooled by an enclosure. — [RTL-SDR.com reviews](https://www.rtl-sdr.com/category/reviews/)
- The HackRF One with the PortaPack H2 add-on is "truly portable," usable without a PC. That makes it a competitor to a deck for SDR-on-the-go. — [Elektor review](https://www.elektormagazine.com/review/review-hackrf-one-portapack-h2-a-truly-portable-sdr?view=print)
- Example: a Pi cyberdeck "SDR Edition" build guide. — [Core Electronics](https://core-electronics.com.au/projects/raspberry-pi-cyberdeck-sdr/)
- Example: a dual-screen luggable with an integrated RTL-SDR. — [Hackaday (2020)](https://hackaday.com/2020/06/03/a-dual-screen-luggable-with-integrated-rtl-sdr)

### Inferences
- What a deck genuinely adds here:
  1. A permanent home for interface cables, GPS and radio HATs, so field setup is "open lid, power on" instead of a tangle of laptop dongles.
  2. Headless Linux services (meshtasticd, Direwolf, Pat) that keep running when the screen is off.
  3. A keyboard for long-form messages.
  4. Integrated GPS time.
- Where a phone or laptop is better:
  - For casual Meshtastic texting, a $30–$60 node plus a phone app, or a T-Deck, does the job with less weight.
  - For HF digital modes at home, a used laptop is cheaper and more reliable than a Pi deck, which is OH8STN's point.
- Meshtastic is the better first build for a beginner who wants it to "just work" (larger community, mature apps). MeshCore is better for someone joining an existing planned repeater network.
- Neither guarantees useful range without elevated nodes. A buyer should check local mesh maps before building a deck around LoRa.
- A US hobbyist doing ham digital modes from a deck should expect a Technician licence (~$50 total fees) to cover VHF/UHF packet/APRS, VHF Winlink and 10 m FT8/JS8. HF Winlink and FT8 on 20/40 m require at least General.
- Licensed-mode Meshtastic trades away encryption for 10 W power, which affects privacy expectations.
- The legal line for SDR is generally receive vs transmit. RTL-SDR is receive-only. HackRF can transmit, and transmitting requires appropriate authorization (for example, an amateur licence on amateur bands). This is a general inference; I did not retrieve a primary FCC source specific to HackRF.

### Gaps
- No primary FCC/eCFR page was fetched for Part 97 rule text. The Meshtastic FAQ's citations of 97.113, 97.119 and 97.313 are relayed, not independently verified.
- No measured Winlink/VARA or ARDOP performance on a Pi 5 was found. The Digirig interface's setup with Direwolf was not documented in results.
- Current (Dec 2026) prices for the RTL-SDR Blog V4, HackRF One/PortaPack and LoRa HATs were not retrieved.
- Whether the General-class licence fee structure changed in 2026 was not checked beyond the $15 VEC fee.
- MeshCore primary documentation (repo/website) was not fetched. Its security and hop-limit claims come from vendor/affiliate blogs.

---

## 2. Offline knowledge and resilience: Kiwix offline Wikipedia, offline maps, emergency/prepper "go-bag" decks, Internet-in-a-Box, local file servers

### Takeaway
The "offline library" deck is one of the easiest purposes to justify and build. Kiwix and Internet-in-a-Box run on a Pi 4/5 and serve Wikipedia, maps and educational content over a local Wi-Fi hotspot to any phone or laptop nearby. The main hardware considerations are storage (roughly 46 GB to 200 GB depending on content) and power. The honest limitation is that a single phone with Kiwix and an offline map app covers the one-person case. A deck earns its keep as a shared hotspot or community library, or as a bigger-screen station.

### Cited Findings
- Kiwix Hotspot supports the Raspberry Pi 3B, 3B+, 4B, 400, 5 and 500. The Pi Zero 2 W is not supported ("too limited in memory"). — [Kiwix Hotspot](https://get.kiwix.org/en/solutions/hotspots/kiwix-hotspot/)
- Kiwix's own hotspot product uses a Pi 5 4GB with an NVMe SSD ("40x faster than a microSD card"). Its Wikipedia OS image is listed at 200 GB. — [Kiwix Wikipedia content bundle](https://get.kiwix.org/en/solutions/hotspots/content-bundles/wikipedia/); [Kiwix Hotspots](https://get.kiwix.org/en/solutions/hotspots/)
- Kiwix produces each Wikipedia in three flavours:
  - mini: intro and infobox only, about 95% smaller
  - nopic: full text without images, about 75% smaller
  - maxi: full, with images
  - Source: [Kiwix FAQ](https://www.kiwix.org/faq/)
- Sizes: English Wikipedia nopic was 46 GB in 2022 ([Kiwix blog, Oct 2022](https://hub.kiwix.org/weblog/2022/10/what-is-the-size-of-wikipedia/)). The full English Wikipedia with images is "over 90GB" ([Kiwix browser extension](https://browser-extension.kiwix.org/current/www/index.html)) or "111 or 119 GB depending where you look" ([Kiwix FAQ](https://www.kiwix.org/faq/)). These figures conflict slightly by date and source.
- A Pi 4 Kiwix hotspot kit (128 GB card, ~100 GB content) is now discontinued. — [The Pi Hut](https://thepihut.com/products/kiwix-raspberry-pi-4-hotspot-kit)
- Internet-in-a-Box (IIAB) broadcasts its own Wi-Fi network and serves offline content (Wikipedia via Kiwix, Kolibri educational content, and offline OpenStreetMap). The newer IIAB Maps run "fully interactive, customizable offline OSM-based maps" even on a Pi Zero 2 W. — [Wikipedia: Internet-in-a-Box](https://en.wikipedia.org/wiki/Internet-in-a-Box); [IIAB GitHub wiki](https://github.com/iiab/iiab/wiki)
- Kolibri can run on a Pi as an offline Wi-Fi hotspot, but initial setup needs internet. — [Kolibri docs](https://kolibri-fr.readthedocs.io/fr/stable/install/tutorials/rpi.html)
- IIAB was presented at SCALE 23x (March 7, 2026), "Where in the World is Internet in a Box." — [SCALE 23x](https://www.socallinuxexpo.org/scale/23x/presentations/where-world-internet-box); [slides PDF](https://www.socallinuxexpo.org/sites/default/files/2026-06/Where-in-the-World-is-Internet-in-a-Box.pdf)
- Offline navigation on Linux:
  - Linux Magazine (issue 300, 2025) built a standalone GPS with Navit, gpsd and offline OSM maps converted with maptool on a Pi 3. The author concluded that a small 12–14" laptop was a better fit than a Pi because it avoids power and screen issues. — [Linux Magazine](https://www.linux-magazine.com/Issues/2025/300/Navit)
  - CoMaps (a 2025 fork of Organic Maps with worldwide offline OSM maps) has been available for Linux via Flathub since the end of January 2026. — [OSM Wiki: CoMaps](https://wiki.openstreetmap.org/wiki/CoMaps)
  - Organic Maps itself is listed as Android/iOS only. Pure Maps with OSM Scout Server is another Linux option. — [Wikipedia comparison of offline sat-nav software](https://en.wikipedia.org/wiki/Comparison_of_free_off-line_satellite_navigation_software)
- The official Raspberry Pi cyberdeck guide (Aug 24, 2026) lists "off-grid computing, such as a knowledge store for an emergency situation" as a core use. It recommends an RTC battery to keep time off-grid, which requires a config.txt line to charge. — [Raspberry Pi: Create your own cyberdeck](https://www.raspberrypi.com/news/create-your-own-cyberdeck/)
- Example "recovery/go-bag" deck: Jay Doscher's Raspberry Pi Recovery Kit (Pi 4, official 7" touchscreen, Pelican 1300 case), billed as an "off-grid cyberdeck." A later revision reduced cost by dropping the Pelican case. — [Hackster](https://www.hackster.io/news/jay-doscher-s-raspberry-pi-recovery-kit-is-an-all-in-one-off-grid-cyberdeck-0437d643fea5); [MagPi showcase](https://magazine.raspberrypi.com/articles/raspberry-pi-recovery-kit-project-showcase)
- Self-hosting Wikipedia and the Arch Wiki locally with Kiwix is a documented home use. — [It's FOSS](https://itsfoss.com/self-host-web-archives-kiwix)

### Inferences
- A sensible first "resilience deck":
  - Pi 4/5 (4 GB is enough per Kiwix's own product choice), an NVMe or SSD of 256 GB or more for maxi Wikipedia plus maps, and a 7" screen.
  - Kiwix-serve or IIAB acting as a Wi-Fi hotspot, a USB-C PD power bank, and optionally an RTC battery and GPS.
  - This is cheap relative to other purposes and requires no licences.
- Where the deck beats a phone:
  - It serves many devices at once (family or community).
  - It holds terabytes of local files.
  - It has a keyboard and a larger screen for long reading or reference.
- Where the phone wins: for one person, Kiwix on a phone plus an offline map app (OsmAnd/Organic Maps/CoMaps on mobile) is lighter, has GPS built in, and already has a battery and a sunlight-readable screen.
- The Linux Magazine author's own conclusion (laptop better than Pi for navigation) is an honest data point. Navigation is a weak cyberdeck purpose unless combined with other functions such as mesh or APRS.

### Gaps
- No current (Dec 2026) exact size of the English Wikipedia maxi ZIM was retrieved. The 200 GB Kiwix OS image is the most recent official figure.
- No source confirmed CoMaps performance on ARM64/Raspberry Pi. OsmAnd has no official Linux desktop build (not verified in this round).
- No sources on Linux "local file server" stacks (Samba/Nextcloud) specifically in deck form, or on solar-charging go-bag decks with measured runtimes.

---

## 3. Security research / pentesting decks: Kali Linux, Wi-Fi adapters, Flipper Zero integration — and legal/ethical boundaries

### Takeaway
Pentest decks are popular (Kali in a Pelican case, uConsole or Hackberry Pi with Kali). As of July 2025, Kali's Nexmon packages let the Raspberry Pi 5's own Wi-Fi do monitor mode and (unstable) injection. A dedicated USB adapter with a well-supported chipset is still the dependable choice. Owning the tools is generally legal in the US. Using them against anything you are not authorized to test is not (CFAA and state laws), and operating anything that jams radio, including Wi-Fi, is prohibited by the FCC. A deck adds a self-contained, hands-free platform for authorized assessments, CTFs and home labs. For most real engagements, a laptop is more capable.

### Cited Findings
- Kali (blog, July 22, 2025) says its Nexmon-based packages enable monitor mode and injection on the onboard Wi-Fi of the Raspberry Pi 5, 4, 3B, Zero 2 W (43436s variant) and Zero W. Install with `sudo apt install -y brcmfmac-nexmon-dkms firmware-nexmon` and reboot.
  - Limitations: injection "is not always stable," a spurious "-524" error appears, a 3B 64-bit upgrade may break Wi-Fi (clm_blob), and power management/NetworkManager may need disabling.
  - The post contains no statement about authorized use. It describes the feature as useful for "wireless assessments."
  - Source: [Kali blog: The Raspberry Pi's Wi-Fi Glow-Up](https://www.kali.org/blog/raspberry-pi-wi-fi-glow-up/)
- Monitor-mode support depends on chipset and driver, not brand. The Atheros AR9271 is the long-standing reference chipset, and the Alfa AWUS036ACM is a common first recommendation. — [Kali NetHunter wireless cards](https://www.kali.org/docs/nethunter/wireless-cards/); recommendation from a vendor-adjacent 2026 guide (treat with caution): [Alibaba electronics guide](https://electronics.alibaba.com/question/best-kali-linux-wifi-adapters-for-monitor-mode-(2025))
- ClockworkPi uConsole users report an Alfa AWUS036AC (rtl8812au) working well for monitor mode with Kali tools. Results with onboard Wi-Fi are mixed (wifite failed to enter monitor mode on one fresh install). — [ClockworkPi forum: ALFA adapters](https://forum.clockworkpi.com/t/alfa-usb-wifi-adapters/12805); [ClockworkPi forum: monitoring on uConsole](https://forum.clockworkpi.com/t/monitoring-with-wireless-adapter-on-kali-image-using-uconsole/18441)
- Example builds:
  - Jake Simek's open-source Pelican-Deck: Pi 4 in a Pelican 1150 behind a 7" display, running Kali. — [Hackster](https://www.hackster.io/news/jake-simek-s-pelican-deck-is-an-open-source-3d-printed-framework-for-a-pelican-housed-raspberry-pi-0f820ccddd25); [Tom's Hardware](https://www.tomshardware.com/raspberry-pi/this-raspberry-pi-pelican-cyberdeck-is-ready-for-hack-tion)
  - A Hackberry Pi CM5 running Kali with NVMe and an external antenna was described as a compact, responsive platform. — [Eclypsium](https://eclypsium.com/?p=14016)
- Flipper Zero legal status:
  - Sources agree that owning a Flipper Zero is not a federal crime in the US, and that "authorization determines legality, not hardware capability."
  - Using it to access a computer or network without permission can violate the CFAA.
  - Legitimate uses include testing your own devices, educational labs, CTFs, and authorized pentests with written scope. Keep a written record of scope, dates, systems and personnel. — [Go Leading IT](https://goleadingit.com/blog/is-the-flipper-zero-banned-in-the-us-what-business-owners-need-to-know/); [TechTarget](https://techtarget.com/whatis/feature/Flipper-Zero-explained-What-to-know-about-the-viral-hacker-tool) (secondary sources, not legal authorities)
  - The EFF lists radio hobbyists and hardware/protocol researchers among legitimate users. — [EFF](https://www.eff.org/node/108014)
- Jurisdictions differ: Brazil's telecom agency seized Flipper Zero devices in 2023 ([EFF](https://eff.org/deeplinks/2023/03/flipper-zero-devices-being-seized-brazils-telecom-agency)), and Canada announced and then revisited a ban in 2024 ([Malwarebytes](https://www.malwarebytes.com/pl/blog/news/2024/03/canada-revisits-decision-to-ban-flipper-zero)).
- The FCC states that Section 302(b) of the Communications Act prohibits manufacturing, importing, marketing, selling or operating signal jammers in the US. It specifically names Wi-Fi jammers, says consumers "cannot legally use jammers," and has issued large fines. — [FCC Jammer Enforcement](https://www.fcc.gov/general/jammer-enforcement)
- The Michigan State Police published an explainer on Flipper Zero capabilities for law enforcement awareness. — [Michigan State Police MC3](https://www.michigan.gov/msp/divisions/intel-ops/cyber/mc3/cyber-snapshot---exploring-the-flipper-zero-multi-tool)

### Inferences
- A security deck's authorized, defensive uses include:
  - home-lab practice
  - CTF events
  - auditing your own Wi-Fi/IoT
  - authorized engagements with written scope
  - teaching (a visible, self-contained kit for a class)
- Pairing a Flipper Zero (USB/serial) or an external Wi-Fi adapter with a Pi running Kali is a common configuration. The deck's value is a screen and keyboard plus a stable antenna mount.
- Hard boundaries a hobbyist must respect:
  1. Test only systems you own or have written authorization to test.
  2. Do not transmit in a way that disrupts others' radio communications. The FCC's jammer prohibition covers Wi-Fi, so any technique that intentionally disrupts others' Wi-Fi is legally risky outside a shielded lab or explicit authorization. (This is an inference; get legal advice for specifics.)
  3. Check local law when travelling. Some countries restrict possession of these devices.
- Laptop vs deck: a mid-range x86 laptop with a USB adapter runs the same Kali tools faster, with better battery life and less suspicion in public. A deck mainly wins on hands-free form factor, external antenna integration, and as a learning project.
- For a first build, "Kali on a Pi in a hard case for my home lab" is a reasonable purpose. It doubles as a Linux-learning platform.

### Gaps
- No primary-source legal text (CFAA statute or case law) was retrieved. The legal summaries come from secondary sources. State-by-state rules were not found.
- No source confirmed Kali NetHunter Pro on the uConsole.
- No current (Dec 2026) Flipper Zero firmware or regulatory changes were checked.

---

## 4. Local AI: running LLMs and vision models on the Raspberry Pi 5 (incl. AI HAT+/AI HAT+ 2 with Hailo), NVIDIA Jetson Orin Nano Super, and small x86 boards — realistic performance (2025–2026)

### Takeaway
An offline "AI deck" is feasible but modest. As of January 2026 tests, a Pi 5 CPU runs 1.5B-parameter models at roughly 9–12 tokens/s and a 3B model at about 5 tokens/s. The $130 AI HAT+ 2 (Hailo-10H, 8 GB) is slower than the Pi 5 CPU for LLMs but draws less power and is much faster for vision (YOLO about 30 fps). The Jetson Orin Nano Super ($249 at Dec 2024 launch) is roughly 3–4x faster on small LLMs (Llama 3.2 3B about 43 tokens/s per NVIDIA) but draws 7–25 W. The 2026 DRAM shortage hits this purpose hardest: a 16 GB Pi 5 rose to $385 by November 2026. Vision and object detection is the strongest deck-specific AI use. For chat-style LLMs, a modern phone or laptop is usually better.

### Cited Findings

**Raspberry Pi AI HAT+ 2 (Hailo-10H), launched Jan 15, 2026**
- Specs: $130, Hailo-10H NPU, 8 GB LPDDR4X, max ~3 W draw. — [Jeff Geerling (Jan 15, 2026)](https://jeffgeerling.com/blog/2026/raspberry-pi-ai-hat-2)
- Raspberry Pi advertises 40 TOPS (INT4) and computer-vision performance comparable to the 26 TOPS AI HAT+. — [Raspberry Pi announcement](https://www.raspberrypi.com/news/introducing-the-raspberry-pi-ai-hat-plus-2-generative-ai-on-raspberry-pi-5/); [product page](https://raspberrypi.com/products/ai-hat-plus-2)
- Precision conflict: Geerling's write-up describes the 40 TOPS as INT8. — [Geerling](https://jeffgeerling.com/blog/2026/raspberry-pi-ai-hat-2)
- Geerling's findings:
  - The Pi 5's own CPU "trounces" the Hailo-10H on LLMs. Only Qwen2.5 Coder 1.5B comes close. The Hailo is slightly more power-efficient.
  - YOLO ran at about 30 fps, roughly 10x the Pi CPU.
  - Mixed vision plus LLM mode failed (segfaults / "device not ready").
  - A 16 GB Pi 5 running a compressed Qwen3 30B A3B (~10 GB) on CPU produced a working single-page app.
  - Verdict: 8 GB on the HAT is not enough to beat a 16 GB Pi. Its niche may be power-constrained vision plus inference devices, or serving as a dev kit for the 10H.
  - Source: [Jeff Geerling](https://jeffgeerling.com/blog/2026/raspberry-pi-ai-hat-2)
- CNX Software benchmarks (Jan 20, 2026), tokens/s, Pi 5/CM5 CPU vs Pi 5 + AI HAT+ 2. — [CNX Software](https://www.cnx-software.com/2026/01/20/raspberry-pi-ai-hat-2-review-a-40-tops-ai-accelerator-tested-with-computer-vision-llm-and-vlm-workloads/)

  | Model | Pi 5/CM5 CPU | Pi 5 + AI HAT+ 2 |
  |---|---|---|
  | DeepSeek R1 1.5B | 9.04 | 6.72 |
  | Qwen2 1.5B | 11.29 | 5.89 |
  | Llama 3.2 3B | 4.78 | 2.60 |
  | Qwen 2.5 Instruct 1.5B | 11.73 | 6.74 |
  | Qwen 2.5 Coder 1.5B | 10.26 | 8.06 |

  - Power: CM5 CPU with Ollama drew 10.2–10.6 W, versus 7.2–7.6 W for the Pi 5 2GB plus HAT.
  - Caveats: the HAT figures may include prompt-evaluation time. The reviewer says the HAT "did not quite meet my expectations as an LLM accelerator," and sees VLMs, security cameras and robots as the best fit.
- Tom's Hardware's review lists HAT performance as only "somewhat better" than the Pi CPU. — [Tom's Hardware](https://www.tomshardware.com/uk/raspberry-pi/raspberry-pi-ai-hat-plus-2-review)
- The original AI HAT+ ($110) and the AI Camera ($70) also handle vision tasks. — [Geerling](https://jeffgeerling.com/blog/2026/raspberry-pi-ai-hat-2); [CNX](https://www.cnx-software.com/2026/01/20/raspberry-pi-ai-hat-2-review-a-40-tops-ai-accelerator-tested-with-computer-vision-llm-and-vlm-workloads/)

**NVIDIA Jetson Orin Nano Super**
- Launched Dec 17, 2024 at $249 (down from $499): 67 sparse / 33 dense TOPS, 8 GB 128-bit LPDDR5 at 102 GB/s, power modes 7/15/25 W. Super/MAXN is enabled with `sudo nvpmodel -m 2`. — [NVIDIA Technical Blog](https://developer.nvidia.com/blog/nvidia-jetson-orin-nano-developer-kit-gets-a-super-boost/)
- NVIDIA LLM benchmarks (INT4, MLC), tokens/s original → Super. — [NVIDIA](https://developer.nvidia.com/blog/nvidia-jetson-orin-nano-developer-kit-gets-a-super-boost/); [Jetson AI Lab benchmarks](https://jetson-ai-lab.com/benchmarks.html)

  | Model | Original | Super |
  |---|---|---|
  | Llama 3.1 8B | 14 | 19.14 |
  | Llama 3.2 3B | 27.7 | 43.07 |
  | Qwen2.5 7B | 14.2 | 21.75 |
  | Gemma 2 2B | 21.5 | 34.97 |
  | Gemma 2 9B | 7.2 | 9.21 |
  | Phi 3.5 3B | 24.7 | 38.1 |
  | SmolLM2 | 41 | 64.5 |

- NVIDIA VLM benchmarks, tokens/s: PaliGemma2 3B 21.6, SmolVLM 2B 12.9, Qwen2-VL 2B 4.4, LLaVA 1.6 7B 0.57. — [NVIDIA](https://developer.nvidia.com/blog/nvidia-jetson-orin-nano-developer-kit-gets-a-super-boost/)
- Reproducibility: a forum user measured 19.23 tokens/s on Qwen2.5 7B against the listed 21.75. NVIDIA staff noted the benchmark assumes Super mode plus `jetson_clocks`. — [NVIDIA forums](https://forums.developer.nvidia.com/t/jetson-orin-nano-super-dev-kit-performance/318719); [NVIDIA forums](https://forums.developer.nvidia.com/t/jetson-orin-nano-super-performance-test-issue/331700)
- A June 2026 community guide covers JetPack 7.2 on NVMe plus a native llama.cpp build. It says TensorRT-Edge-LLM on Orin is still experimental and llama.cpp is the more reliable route. — [NVIDIA forums (June 2026)](https://forums.developer.nvidia.com/t/setting-up-the-nvidia-jetson-orin-nano-super-dev-kit-on-jetpack-7-2-a-practical-guide-june-2026/372490)
- StorageReview reports a Nano Super setup drawing ~15 W at light load and ~50 W at peak, and ran a 70B DeepSeek R1 only as a proof of concept. — [StorageReview](https://www.storagereview.com/review/nvidia-jetson-orin-nano-super-powering-deepseek-r1-70b-inference-at-the-edge). The ~50 W figure conflicts with NVIDIA's 25 W maximum module mode. It likely reflects whole-system or peripheral draw, so treat it with caution.
- Closest real portable example: "Sparky," an offline suitcase robot on a Jetson Orin NX Super 16 GB (not the Nano). It runs Gemma 4 E4B with about 200 ms cached time-to-first-token and has no Wi-Fi, BT or cellular. — [Tom's Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/maker-packs-an-opinionated-googly-eyed-ai-chatbot-into-a-mobile-suitcase-powered-by-an-nvidia-jetson-entirely-local-machine-entity-runs-gemma-4-e4b-and-can-respond-in-200ms)

**Rockchip RK3588 boards (Orange Pi 5 / Radxa ROCK 5)**
- RKLLM is Rockchip's toolkit for NPU-accelerated LLMs on the RK3588/RK3576. — [CNX Software (Jul 2024)](https://www.cnx-software.com/2024/07/15/rockchip-rkllm-toolkit-npu-accelerated-large-language-models-rk3588-rk3588s-rk3576/)
- Measured results:
  - TinyLlama 1.1B on an Orange Pi 5 Max NPU ran at about 20 tokens/s. — [tinycomputers.io](https://tinycomputers.io/posts/rockchip-rk3588-npu-benchmarks.html)
  - llama.cpp on the RK3588 CPU ran Qwen2.5-1.5B-Instruct Q4_K_M at 22.57 tokens/s. — [Turing Pi](https://turingpi.com/?p=722203)
  - A Radxa ROCK 5B demo reported 14.93 tokens/s (model unnamed). — [Radxa docs](https://docs.radxa.com/en/rock5/rock5b/app-development/ai/rkllm-usage)
  - These are single-run, non-comparable figures.

**Small x86**
- An April 2026 Hackaday-featured deck used a GMKtec NucBox G5 board (Intel N97, "roughly comparable to a 10-year-old i5," ~12 W) with a ThinkPad TrackPoint keyboard and a USB-C battery. — [Hackaday (Apr 20, 2026)](https://hackaday.com/2026/04/20/cyberdeck-build-gets-closer-to-regular-laptop-than-most/)

**Cost context (DRAM shortage)**
- Raspberry Pi 5 prices as of Dec 5, 2026: 1GB ~$45, 2GB $77.50, 4GB $110, 8GB $175, 16GB $385.
- The 16GB model rose $120 → $145 (Dec 2025) → $205 (Feb 2026) → $305 (Apr 2026) → $385 (Nov 2, 2026).
- Source: [Engadget (Dec 5, 2026)](https://engadget.com/2332116/raspberry-pi-5-price-increase)
- Raspberry Pi called the hikes temporary, but memory makers expect tight supply until 2028–2030. — [Raspberry Pi news](https://raspberrypi.com/news/more-memory-driven-price-rises); [Tom's Hardware](https://www.tomshardware.com/raspberry-pi/component-shortages-drive-raspberry-pi-prices-up-by-up-to-23-percent-escalating-lpddr4-lpddr5-costs-trigger-the-third-price-hike-of-the-year)
- Conflict: Tom's Hardware lists an April 2026 16GB price of $220 versus $305 at Engadget/Phoronix. — [Phoronix](https://phoronix.com/news/Raspberry-Pi-5-16GB-385)

### Inferences
- Realistic AI-deck tiers (as of late 2026):
  1. **Pi 5 8GB ($175 board) on CPU with llama.cpp/Ollama.** 1–4B models at roughly 5–12 tokens/s. That is usable for offline Q&A, summarizing and coding hints, but the models are noticeably weaker than cloud assistants.
  2. **Pi 5 plus AI HAT+ 2 ($130) or the original AI HAT+ ($110) / AI Camera ($70).** Best for battery-friendly object detection or wildlife/security vision at about 30 fps. Not an LLM speed-up.
  3. **Jetson Orin Nano Super.** Roughly 3–4x the Pi's small-LLM speed and real VLM capability. It needs 7–25 W (bigger batteries, more heat) and has a steeper software stack (JetPack).
  4. **x86 mini-PC boards or RK3588 boards** are middle options. I found no N97/N100 LLM benchmarks.
- When to skip the deck: a recent flagship phone or an Apple-silicon or 16 GB+ x86 laptop will usually run the same or larger local models faster, with better batteries and screens. The AI deck makes sense mainly for always-on, camera-attached, no-radio (air-gapped) or privacy-demonstration projects, or as a learning platform.
- Because 16 GB Pi 5 prices have roughly tripled, a 16 GB Pi is now a poor value for local LLMs. A used laptop or a Jetson may beat it per dollar. (This inference is based on Dec 2026 pricing; current Jetson pricing was not re-verified.)

### Gaps
- No Dec 2026 retail price for the Jetson Orin Nano Super was verified. It may have risen with DRAM costs.
- No independent (non-NVIDIA) Jetson LLM benchmarks with power measurements on battery were found.
- No LLM tokens/s data for Intel N100/N97 boards, LattePanda or Radxa X4 was found.
- No measured battery runtime for any AI deck under sustained inference was found.

---

## 5. Field science and data work: sensor logging, environmental monitoring, GPS mapping, field data collection, ruggedized analysis stations

### Takeaway
The building blocks for a field-science deck are well documented: I2C environmental sensors such as the BME280, a GPS on UART/USB, Python logging scripts, and an RTC for timestamps. However, no single end-to-end "field-science cyberdeck" tutorial turned up. The common pattern is to log with a low-power microcontroller (Pico/ESP32/OpenLog) and use the deck as a ruggedized field display, analysis and download station. Laptops and tablets running field-data apps are strong competitors.

### Cited Findings
- A Raspberry Pi plus BME280 logger in Python writes temperature, humidity, pressure and timestamps to a text file. The sensor is wired to the Pi's 3.3 V and default I2C pins. — [Random Nerd Tutorials](https://randomnerdtutorials.com/raspberry-pi-bme280-data-logger/)
- A GitHub project pairs a BME280 logger with a browser dashboard and schedules readings with cron. — [raspi-weather](https://github.com/dventurino/raspi-weather)
- Adafruit's WipperSnapper offline mode builds a no-code data logger, but it targets RP2040/Pico boards, not a full Pi. — [Adafruit Learn](https://learn.adafruit.com/no-code-offline-data-logging-with-wippersnapper/overview)
- An Elektor project uses an ESP32 to log BME280 readings plus u-blox GPS to SD as a portable weather station. — [Elektor Labs](https://www.elektormagazine.com/labs/esp32-portable-gps-data-loggerweather-station)
- The SparkFun OpenLog Artemis logs GPS and environmental sensors without code. — [Pimoroni wholesale listing](https://wholesale.pimoroni.com/products/sparkfun-openlog-artemis-without-imu)
- Public Lab research notes describe GPS plus sensor logging with the Adafruit Ultimate GPS for citizen science. — [Public Lab](https://publiclab.org/n/14020)
- The official Raspberry Pi cyberdeck guide (Aug 2026):
  - Lists "launch monitor or control station for rockets or high-altitude balloons" and "controlling other Raspberry Pi projects" as uses.
  - Suggests adding a Pico as a second processor, sensors or SDRs depending on purpose.
  - Recommends an RTC battery for off-grid timekeeping.
  - Source: [Raspberry Pi](https://www.raspberrypi.com/news/create-your-own-cyberdeck/)
- GPS-derived time is used to keep radio software clocks accurate off-grid. The same principle applies to timestamping sensor data. — [Pi build notes](https://app.simplenote.com/publish/LR0lxm); [olewsaa GitHub](https://github.com/olewsaa/amateur-radio/blob/main/README.md)
- Rugged, watertight hard-case decks are a recurring Hackaday theme. — [Hackaday (2022)](https://hackaday.com/2022/03/12/rugged-cyberdeck-makes-the-case-for-keeping-things-water-tight); [Hackaday (2020)](https://hackaday.com/2020/09/14/this-ruggedized-raspberry-pi-was-built-to-be-copied)

### Inferences
- A good field-science first build:
  - Pi 4/5 in a gasketed hard case with a sunlight-readable or transflective screen (see Section 8).
  - USB GPS (gpsd), an RTC battery, and I2C sensor breakouts on a short cable.
  - Python/pandas or Jupyter for on-site plots.
  - Optionally a Pico/ESP32 sensor node that logs independently and is downloaded by the deck.
- The deck's distinctive value is a keyboard-equipped, weather-resistant analysis station that works without cell coverage. It can also double as a SDR receiver (e.g., weather-satellite or ADS-B), which fits the "science" theme.
- Limitations:
  - Pi decks draw several watts continuously. For multi-day unattended logging, a microcontroller logger is far better.
  - For survey-grade GIS data entry, a rugged Android tablet running a field app is usually the professional choice.

### Gaps
- No sources were retrieved on field GIS apps (QField, ODK Collect, QGIS) running on Pi/ARM Linux decks.
- No documented case studies of researchers using cyberdecks in real fieldwork, as opposed to hobby builds, were found.
- No measured power budgets for sensor-logging decks were found.

---

## 6. Creative uses: distraction-free writing decks, music/synth/tracker decks, photography field stations, retro gaming, terminal-only/minimal computing

### Takeaway
Creative decks are where purpose-built devices most clearly beat a general laptop: they remove distractions or provide hands-on controls. Writing decks (ZeroWriter, Micro Journal, Bee Write Back) are cheap (under $200), low-power and Pi Zero 2 W-based. Music decks build on mature open platforms (Zynthian, norns). Retro gaming on a Pi 5 is solid through roughly the GameCube era, with PS2 still unreliable. A commercial e-ink typewriter, a handheld game console or a phone app often does the same job with less effort.

### Cited Findings

**Writing decks ("writerDecks")**
- ZeroWriter: a Pi Zero 2 W e-ink typewriter with a Waveshare 4.2" e-ink display, a Vortex Core 40% keyboard and a 3D-printed case, buildable for under $200. It is explicitly a cheaper alternative to commercial e-ink typewriters such as Freewrite. The Penkēsu-based software is MIT-licensed. — [Tom's Hardware](https://www.tomshardware.com/raspberry-pi/raspberry-pi-zerowriter-eink-typewriter-lets-you-take-notes-on-the-go); [Liliputing](https://liliputing.com/zerowriter-open-source-diy-e-ink-typewriter-that-costs-about-200-or-less-to-build/); [Hackster](https://www.hackster.io/news/the-zerowriter-is-a-penkesu-based-low-cost-raspberry-pi-zero-2-w-powered-epaper-typewriter-f42b182b49a3)
- ZeroWriter Fold is billed as an "anti-AI laptop" with one job: writing. — [PCWorld](https://www.pcworld.com/article/3141708/the-zerowriter-fold-is-an-anti-ai-laptop-with-one-job-writing.html)
- Micro Journal (Un Kyu Lee): a family of writerDeck iterations. Early versions used a Pi Zero 2 W and a mechanical keyboard with a Linux terminal interface and no GUI, chosen specifically to eliminate distractions. Rev 2.1 has a full-size keyboard and a flip-up display. — [Micro Journal GitHub](https://github.com/unkyulee/micro-journal); [Raspberry Pi news](https://www.raspberrypi.com/news/raspberry-pi-zero-2-w-micro-journal/); [Liliputing](https://liliputing.com/micro-journal-rev-2-1-is-a-distraction-free-writerdeck-with-a-full-sized-keyboard-and-flip-up-display/)
- Bee Write Back (Apr 10, 2026): a Pi Zero 2 W writerDeck with a 5.5" OLED and a mechanical keyboard. — [CNX Software](https://www.cnx-software.com/2026/04/10/bee-write-back-a-raspberry-pi-zero-2-w-based-diy-writerdeck-with-5-5-inch-oled-and-mechanical-keyboard/); [Hackaday tag](https://hackaday.com/tag/writer-deck/)
- writerDeck software project: [brsloan/writerDeck GitHub](https://github.com/brsloan/writerDeck). Hackaday has also covered an e-ink typewriter on an Orange Pi Zero 2W. — [Hackaday tag: writing deck](https://hackaday.com/tag/writing-deck)

**Music / synth / tracker decks**
- Zynthian is an open, Pi-based synth platform that runs multiple synth engines and effects. Zynthian 5 costs €490 + VAT without a Pi and €570 + VAT with one. — [MusicRadar](https://musicradar.com/news/zynthian-5-linux-device); [zynthian.org](https://www.zynthian.org/)
- The monome norns shield is a DIY circuit that turns a Pi 3B/3B+/4B into a norns. Monome no longer makes it, but the hardware is open source. — [monome docs](https://monome.org/docs/norns/shield/)
- A 2020 CDM article covered a norns tracker app runnable on a DIY Pi ("cyberdeck tracker," Pi 3B+ or newer). — [CDM](https://cdm.link/norns-has-a-new-tracker-app-and-a-diy-option/)
- Running norns and Zynthian on the same hardware is possible but awkward. Forum contributors suggest treating them as separate systems. — [Zynthian forum](https://discourse.zynthian.org/t/norns-on-zynthian-hardware/3076?page=2)

**Retro gaming**
- Tom's Hardware (reporting on a YouTuber's tests) found the Pi 5 handles many GameCube ROMs playably with adequate cooling, via Dolphin. — [Tom's Hardware](https://www.tomshardware.com/news/raspberry-pi-5-recalbox-emulation-tested)
- PS2 status conflicts. SlashGear says the Pi 5 can run PS2 "fairly well" with many issues ([SlashGear](https://www.slashgear.com/1577886/raspberry-pi-5-run-playstation-2-emulator-what-know)). raspberry.tips lists PS2 as unsupported and Sega Saturn as "very slow," recommends Batocera 42 or Recalbox 10 (official Pi 5 images) over script-based RetroPie, and suggests at least 4 GB RAM for GameCube/Wii ([raspberry.tips](https://raspberry.tips/en/gaming/raspberry-pi-5-retro-gaming-retropie-recalbox-batocera)).
- The Hackberry Pi CM5 is marketed as both a cyberdeck and a retro handheld. — [Notebookcheck](https://www.notebookcheck.net/HackberryPi_CM5-New-Raspberry-Pi-project-transforms-popular-SBC-into-Cyberdeck-and-retro-handheld.1023353.0.html)

**Minimal / terminal / small-form decks**
- Hackaday-covered builds include:
  - the TN Deck, built in an Altoids tin ([Hackaday cyberdeck tag](https://hackaday.com/tag/cyberdeck/))
  - an M.A.S.K.-inspired lunchbox deck ([Hackaday](https://hackaday.com/blog/page/19/?cat=VCT))
  - a February 2026 clamshell deck with split keyboard and trackpad ([Hackaday cyberdeck tag](https://hackaday.com/tag/cyberdeck/))
  - a compact Pi portable with a handle (July 9, 2026) ([Hackaday](https://hackaday.com/2026/07/09/get-a-handle-on-this-compact-pi-portable/))
- A June 2026 deck uses a "punishingly minimal" 30-key keyboard. — [Boing Boing](https://boingboing.net/2026/06/19/cyberdeck-with-punishingly-minimal-30-keyboard.html/amp)
- The ClockworkPi DevTerm was reviewed as a "sick cyberdeck for your inner phreak." — [Inverse](https://www.inverse.com/input/reviews/clockworkpi-devterm-review-sick-cyberdeck-for-your-inner-phreak)

### Inferences
- **Writing deck:** arguably the best first build for a non-technical creative person. It is cheap (Pi Zero 2 W plus an e-ink or OLED screen plus a 40% or mechanical keyboard), low-power enough for long battery life, and has a clear, testable success criterion. The trade-off is that commercial products (Freewrite, Pomera) or a laptop with a full-screen editor do the job without building.
- **Music:** Zynthian or a norns shield gives a proven software base. Building a custom enclosure around them is a realistic deck project. Expect to need a good USB audio interface and MIDI controllers, and latency tuning on Linux.
- **Retro gaming:** a Pi 5 deck is fine up to about the PS1/N64/Dreamcast/GameCube era. Commercial Android/x86 handhelds outperform it for PS2 and later.
- **Terminal-only/minimal:** these decks overlap heavily with writing decks. The Micro Journal's terminal UI is a concrete example.

### Gaps
- No sources were found on "photography field station" decks (tethered shooting, offloading, culling) or on Linux tools such as darktable/RawTherapee running on a Pi 5 for that purpose.
- No sources were retrieved on tiling WMs (i3/sway) or terminal-tool stacks (tmux, vim, etc.) specific to decks.
- No current pricing for norns shield parts, or for commercial writer devices for comparison, was retrieved.

---

## 7. Education and learning: learning Linux, electronics, soldering, 3D printing/CAD through a build

### Takeaway
Education is the most universally valid reason to build a deck. A deck forces you through power budgeting, battery safety, Linux configuration, case design (3D printing, laser cutting, CAD) and peripheral integration. The official Raspberry Pi guide and many open-source designs (Framework-mainboard decks, Pelican-Deck, Hackberry Pi) provide scaffolding. The community's main critique is that many decks "lack a true purpose" and become worse laptops, so pairing the learning goal with a concrete use is the standard advice.

### Cited Findings
- The official Raspberry Pi cyberdeck guide (Aug 24, 2026):
  - Breaks every deck into computer, peripherals, power system and case.
  - Says 3D printing and laser cutting are well suited to custom cases.
  - Recommends deciding the purpose early, because it shapes peripherals, extras and case.
  - Walks through a power-budget calculation: Pi 5 at 25 W plus display at ~3 W = ~28 W, or ~5.6 A at 5 V.
  - Advises that a power bank is simpler and safer than LiPo. If using LiPo, fuse as close to the battery as possible, charge correctly, avoid over-discharge and monitor cell voltages. A deck "doesn't need to be battery-powered."
  - Its example parts: Pi 5, 128 GB Raspberry Pi Flash Drive, Touch Display 2 (7", 1280×720), Rii RK302 Bluetooth keyboard, Pimoroni Picade Max USB audio, LiPo plus fuse plus 5 V/5 A USB-C PD DC-DC converter, 27 W PSU for mains, RTC battery, and a CASOMAN 11.5" waterproof case.
  - Source: [Raspberry Pi: Create your own cyberdeck](https://www.raspberrypi.com/news/create-your-own-cyberdeck/)
  - TechRadar reported the official build at about $250 in parts. — [TechRadar](https://techradar.com/computing/raspberry-pi/raspberry-pi-shares-how-to-build-your-own-cyberdeck-computer-inside-a-waterproof-briefcase-and-itll-only-cost-you-usd250)
- Framework Laptop mainboard decks are open-source learning projects with published parts lists and CAD. Examples:
  - Framedeck. — [brickbots/framedeck GitHub](https://github.com/brickbots/framedeck); [Liliputing](https://liliputing.com/2022/05/the-framedeck-is-a-diy-cyberdeck-powered-by-a-famework-mainboard.html)
  - Ben Makes Everything's TRS-80-style deck with a tilting screen. — [Hackster](https://www.hackster.io/news/ben-makes-everything-turns-his-hand-to-a-slick-framework-mainboard-powered-trs-80-style-cyberdeck-61e4ca09cf63)
  - penk's MainboardTerminal (5" 1080×1080 round LCD, OLKB Preonic-compatible). — [GitHub](https://github.com/penk/MainboardTerminal)
  - Hackaday (Oct 2023) coverage. — [Hackaday](https://hackaday.com/2023/10/23/framework-motherboard-turned-cyberdeck)
  - Framework publishes pinouts and CAD models for integrators. — [Framework Community mainboard forum](https://community.frame.work/c/developer-program/mainboard/133)
- The Hackberry Pi CM5 is an open-source handheld designed by a German student. It has a 4" 720×720 touch display and an original BlackBerry keyboard, and is sold as a DIY kit or assembled. — [GitHub: Hackberry-Pi-CM5](https://github.com/CarbonComputers/Hackberry-Pi-CM5); [Notebookcheck](https://www.notebookcheck.net/HackberryPi_CM5-New-Raspberry-Pi-project-transforms-popular-SBC-into-Cyberdeck-and-retro-handheld.1023353.0.html)
- Hack Club youth programs (Blueprint/Stardance) host cyberdeck projects. — [Hack Club Blueprint](https://blueprint.hackclub.com/projects/1336); [Hack Club Stardance](https://stardance.hackclub.com/@quakeq)
- A DigiKey Maker.io tutorial walks through a Pi cyberdeck build. — [DigiKey](https://www.digikey.com/es/maker/projects/how-to-build-your-own-raspberry-pi-cyberdeck/f4a94ae192d147b8b6abe9cc4557dbab)
- A builder documented a failed cyberdeck attempt. — [nold360 "My FAILED Cyberdeck Build"](https://nold360.github.io/Cyberfail)
- Criticism and defense:
  - Hackaday commenters argue "functionality too often takes a backseat to aesthetics" and that many decks are "poor laptop substitutes." A Hackaday.io commenter says most "lack a true purpose" and that "a cyberdeck already exists for the billions; it's called a laptop." — [Hackaday.io log](https://hackaday.io/project/186409/log/209624); [Hackaday (2022)](https://hackaday.com/2022/05/31/at-last-a-cyberdeck-you-might-want-to-use)
  - Defenders cite better ergonomics (detachable keyboard, screen at a better height in Pelican builds), battery life beyond laptops, and aesthetics as a valid reason. — [Hackaday (Apr 20, 2026) comments](https://hackaday.com/2026/04/20/cyberdeck-build-gets-closer-to-regular-laptop-than-most/); [EEVblog forum](https://www.eevblog.com/forum/general-computing/cyberdeck-what/msg5992213/)
- Wider coverage of the hobby: [The New Stack](https://thenewstack.io/meet-the-hobbyists-building-their-own-diy-cyberpunk-devices/); [Wikipedia: Cyberdeck](https://en.wikipedia.org/wiki/Cyberdeck)

### Inferences
- Skills a typical first build teaches:
  - Linux install and configuration (SPI/I2C overlays, config.txt, systemd services)
  - power electronics (5 V/5 A budgets, PD negotiation, fusing, cell chemistry)
  - soldering (power wiring, HAT headers, keyboard builds)
  - CAD and 3D printing (mounts, bezels, measuring cases accurately)
  - documentation and debugging
- The community's "lack of purpose" critique implies a decision rule: choose one concrete job first (writer, mesh terminal, offline library, home-lab Kali box), then add extras. This matches the official guide's advice.
- Starting from a kit or a semi-finished device (uConsole, Hackberry Pi, T-Deck, Pi 500+) lowers failure risk for beginners. Full scratch builds teach more but are where builds like nold360's fail.

### Gaps
- No formal studies or curricula measuring learning outcomes from cyberdeck builds were found.
- No hard data on hobbyist completion or failure rates was found.

---

## 8. Hardware decision points: SBC choice, displays, keyboards, power, enclosures, and budget tiers ($100 / $300 / $800+)

### Takeaway
The Raspberry Pi 5 remains the default deck brain because of software support, but its prices rose sharply in 2026 (4GB $110, 8GB $175, 16GB $385 as of Dec 2026). That makes 4–8 GB boards, Pi Zero 2 W builds, or x86/Framework boards more attractive depending on purpose. Power is the most common technical pitfall: the Pi 5 needs a 5 V/5 A USB-C PD source or it limits USB peripherals to 600 mA. Ready-made "deck-like" devices (uConsole ~$249, Hackberry Pi CM5 from ~$449 assembled, Pi 500+ $200 at launch) are now credible alternatives to scratch builds.

### Cited Findings

**SBC / compute**
- Raspberry Pi 5 prices as of Dec 5, 2026: 1GB ~$45 (unchanged), 2GB $77.50 (launch $50), 4GB $110 (launch $60), 8GB $175 (launch $80), 16GB $385 (launch $120). — [Engadget](https://engadget.com/2332116/raspberry-pi-5-price-increase)
- The Feb 2, 2026 round alone added $10/$15/$30/$60 to the 2/4/8/16GB models. — [Raspberry Pi news](https://www.raspberrypi.com/news/more-memory-driven-price-rises/?pubDate=20260202)
- The 16GB Compute Module 5 faced a $40 increase in the November 2026 round. — [Engadget](https://engadget.com/2332116/raspberry-pi-5-price-increase)
- Raspberry Pi 500+ (Sept 2025): Pi 5-class, 16 GB RAM, 256 GB NVMe, Gateron KS-33 low-profile switches with RGB, about 600 g, $200 at launch. Tom's Hardware notes the price approaches a low-spec laptop. Geerling notes the top shell is separate, so it is a potential base for keyboard mods. — [Tom's Hardware](https://www.tomshardware.com/raspberry-pi/raspberry-pi-500-plus-review); [Jeff Geerling](https://www.jeffgeerling.com/blog/2025/testing-raspberry-pi-500s-new-mechanical-keyboard/); [CNX Software (Nov 2025)](https://www.cnx-software.com/2025/11/08/raspberry-pi-500-mechanical-keyboard-pc-review-with-raspberry-pi-os-trixie/)
- ClockworkPi uConsole: a modular handheld with a 5" display and built-in keyboard that accepts CM3/CM4-form-factor modules (Arm or RISC-V). The community has CM5 running, and a Radxa CM5 adaptation exists. Listed at $249 by It's FOSS. — [Tom's Hardware](https://www.tomshardware.com/news/clockwork-pi-uconsole); [LinuxGizmos](https://linuxgizmos.com/radxa-cm5-gets-adapted-for-use-with-uconsole-pocket-terminal/); [Geeky Gadgets](https://www.geeky-gadgets.com/uconsole-from-clockwork-pi-diy-handheld-linux-pc-gets-a-raspberry-pi-compute-module-cm5-upgrade/); [It's FOSS](https://itsfoss.com/raspberry-pi-handhelds.md)
- Hackberry Pi CM5: assembled from $449 up to $1,049 for higher RAM and storage (It's FOSS). — [It's FOSS](https://itsfoss.com/raspberry-pi-handhelds.md); [GitHub](https://github.com/CarbonComputers/Hackberry-Pi-CM5)
- Jetson Orin Nano Super: $249 at Dec 2024 launch, 7–25 W. — [NVIDIA](https://developer.nvidia.com/blog/nvidia-jetson-orin-nano-developer-kit-gets-a-super-boost/)
- An x86 N97 mini-PC board (~12 W) has been used for a laptop-like deck. — [Hackaday (Apr 2026)](https://hackaday.com/2026/04/20/cyberdeck-build-gets-closer-to-regular-laptop-than-most/)
- Framework mainboards are used in multiple open-source decks. — see Section 7 sources
- RK3588 boards (Orange Pi 5, Radxa ROCK 5) have NPUs usable via RKLLM. — see Section 4 sources
- The Pi Zero 2 W is the common brain for writer decks. — [Tom's Hardware ZeroWriter](https://www.tomshardware.com/raspberry-pi/raspberry-pi-zerowriter-eink-typewriter-lets-you-take-notes-on-the-go)
- The Pi Zero 2 W is not supported by Kiwix Hotspot. — [Kiwix](https://get.kiwix.org/en/solutions/hotspots/kiwix-hotspot/)

**Power**
- Without a supply advertising 5 V/5 A over USB-C PD, the Pi 5 limits total USB-port current to a nominal 600 mA. When it detects a 5 A supply it raises this to 1.6 A. The high limit can be forced with `usb_max_current_enable=1` in config.txt. The Pi requests only 5 V PDOs and works "perfectly well" on 3 A if only low-power peripherals are attached. — [Raspberry Pi whitepaper: USB Power Delivery on Raspberry Pi 5 (PDF)](https://pip-assets.raspberrypi.com/categories/685-app-notes-guides-whitepapers/documents/RP-009856-WP-1-USB%20Power%20delivery%20on%20Raspberry%20Pi%205.pdf); [The Pi Hut support](https://support.thepihut.com/hc/en-us/articles/13852538984221-Which-power-supply-do-I-need-for-my-Raspberry-Pi-5)
- Many USB-C power banks do not offer 5 V/5 A. The official guide uses a LiPo plus a DC-DC converter that outputs 5 V/5 A via USB-C PD. — [Raspberry Pi guide](https://www.raspberrypi.com/news/create-your-own-cyberdeck/)
- Geekworm/SupTronics X1200 UPS HAT: two 18650 cells (not included) on an 85×56 mm board under the Pi, 5.1 V 5 A output.
  - Geekworm warns against cells with built-in protection circuits. — [Geekworm wiki X1200](https://wiki.geekworm.com/X1200); [The Pi Hut](https://thepihut.com/collections/raspberry-pi-hats/products/suptronics-x1200-5-1v-5a-ups-for-raspberry-pi-5)
  - Theoretical runtime with 2×3000 mAh cells (~22 Wh) at 4 W is about 5.4 h, an arithmetic ceiling only.
  - In one test, a loaded Pi 5 drained a different UPS board (PiPower 5) from 89% to 37% in about an hour, versus a 3.7 h ceiling. — [ComputingForGeeks](https://computingforgeeks.com/best-raspberry-pi-ups-hat/)
- Example of measured endurance: a Pi 4B, ESP32 and CC1101 deck with a power bank reported 10+ hours. — [r/cyberDeck mirror](https://redlib.hbubli.cc/r/cyberDeck/comments/1kpebah/cyberdeck_build_pi_4b_dsi_display_esp32_cc1101/msx9mnk)

**Displays**
- Ordinary transmissive LCDs "completely wash out in direct sunlight." Transflective panels reflect sunlight and add a backlight for night use. — [Focus LCDs](https://focuslcds.com/?p=13916); [E3 Displays](https://www.e3displays.com/?p=268)
- The Radiant Monitor 2 (Eazeye) is a 15.6" transflective portable monitor at 60 Hz that draws about 3 W, reported at $789. — [Notebookcheck](https://www.notebookcheck.net/Radiant-Monitor-2-is-readable-even-in-direct-sunlight-and-consumes-only-3-watts.1325181.0.html); [Yanko Design (Jun 2026)](https://www.yankodesign.com/2026/06/22/this-789-portable-monitor-still-works-outdoors-with-its-backlight-off/amp/)
- Modos sells a 13.3" e-paper monitor kit at $599. Its own hands-on review found it "not much more readable than my laptop's OLED at max brightness." — [Tom's Hardware](https://www.tomshardware.com/uk/monitors/portable-monitors/hands-on-with-modos-tech-13-3-inch-e-paper-monitors)
- E-ink suits low-refresh text. Transflective and reflective LCDs keep video-rate refresh. — [Digital Trends](https://www.digitaltrends.com/home-theater/radiant-monitor-2-takes-a-sunlit-approach-to-solve-the-glare-and-power-problem/); [CNX Software (Aug 2025)](https://www.cnx-software.com/2025/08/20/eazeye-2-0-24-inch-reflective-lcd-monitor-offers-an-alternative-to-color-e-ink-monitors/?amp=1)
- Common deck screens:
  - Raspberry Pi Touch Display 2 (7", 1280×720). — [Raspberry Pi guide](https://www.raspberrypi.com/news/create-your-own-cyberdeck/)
  - Waveshare 4.2" e-ink (ZeroWriter). — [Tom's Hardware](https://www.tomshardware.com/raspberry-pi/raspberry-pi-zerowriter-eink-typewriter-lets-you-take-notes-on-the-go)
  - 5.5" OLED (Bee Write Back). — [CNX](https://www.cnx-software.com/2026/04/10/bee-write-back-a-raspberry-pi-zero-2-w-based-diy-writerdeck-with-5-5-inch-oled-and-mechanical-keyboard/)
  - 720×720 4" touchscreen (Hackberry). — [GitHub](https://github.com/CarbonComputers/Hackberry-Pi-CM5)
  - 5" round 1080×1080 (MainboardTerminal). — [GitHub](https://github.com/penk/MainboardTerminal)

**Keyboards**
- Examples in real builds:
  - Vortex Core 40% (ZeroWriter). — [Tom's Hardware](https://www.tomshardware.com/raspberry-pi/raspberry-pi-zerowriter-eink-typewriter-lets-you-take-notes-on-the-go)
  - Lenovo ThinkPad TrackPoint keyboard (N97 deck). — [Hackaday](https://hackaday.com/2026/04/20/cyberdeck-build-gets-closer-to-regular-laptop-than-most/)
  - Rii RK302 low-profile Bluetooth (official guide). — [Raspberry Pi](https://www.raspberrypi.com/news/create-your-own-cyberdeck/)
  - BlackBerry keyboard (Hackberry Pi). — [GitHub](https://github.com/CarbonComputers/Hackberry-Pi-CM5)
  - Custom split keyboard plus trackpad (Feb 2026 clamshell). — [Hackaday tag](https://hackaday.com/tag/cyberdeck/)
  - 30-key minimal keyboard. — [Boing Boing](https://boingboing.net/2026/06/19/cyberdeck-with-punishingly-minimal-30-keyboard.html/amp)
  - OLKB Preonic (MainboardTerminal). — [GitHub](https://github.com/penk/MainboardTerminal)
  - Gateron low-profile mechanical (Pi 500+). — [Tom's Hardware](https://www.tomshardware.com/raspberry-pi/raspberry-pi-500-plus-review)
- Pelican-style builds with detachable keyboards are praised for ergonomics over laptops. — [Hackaday comments (Apr 2026)](https://hackaday.com/2026/04/20/cyberdeck-build-gets-closer-to-regular-laptop-than-most/)

**Enclosures**
- Hard cases:
  - Pelican 1150 (Jake Simek's Pelican-Deck, three printed parts). — [Hackster](https://www.hackster.io/news/jake-simek-s-pelican-deck-is-an-open-source-3d-printed-framework-for-a-pelican-housed-raspberry-pi-0f820ccddd25)
  - Pelican 1300 (Doscher Recovery Kit). — [Hackster](https://www.hackster.io/news/jay-doscher-s-raspberry-pi-recovery-kit-is-an-all-in-one-off-grid-cyberdeck-0437d643fea5)
  - CASOMAN 11.5" waterproof case (official guide). — [Raspberry Pi](https://www.raspberrypi.com/news/create-your-own-cyberdeck/)
  - Pelican CAD files are not exact, so measure the real case before printing panels. — [Hackaday (2022)](https://hackaday.com/2022/03/12/rugged-cyberdeck-makes-the-case-for-keeping-things-water-tight)
- Repurposed and novelty cases:
  - clarinet case. — [Hackster](https://www.hackster.io/news/this-lora-linked-meshtastic-cyberdeck-repurposes-an-old-clarinet-case-as-a-robust-housing-7b65661aa74d)
  - Altoids tin (TN Deck) and lunchbox. — [Hackaday tag](https://hackaday.com/tag/cyberdeck/)
  - event badge conversion. — [Hackaday via Telegram mirror](https://t.me/s/hackadayBlog/63568)
- 3D-printed full cases are common, e.g. a brutalist printable case. — [Tom's Hardware](https://www.tomshardware.com/uk/news/the-brutalist-raspberry-pi-cyberdeck-case-you-can-3dprint-at-home)
- Laser cutting is endorsed by the official guide. — [Raspberry Pi](https://www.raspberrypi.com/news/create-your-own-cyberdeck/)
- No source covered ammo-can builds specifically.

### Inferences
These budget tiers are synthesized from the cited Dec 2026 prices. They are approximate and exclude tools, 3D-printer filament and shipping.

- **~$100 tier.** Pi Zero 2 W writer deck (ZeroWriter-class, "under $200" per sources, so $100 needs a cheap keyboard and screen), or a LoRa node plus phone or a T-Deck for mesh. A Pi 5 alone is no longer a $100 deck, since a 4GB board is $110 before screen, power or case.
- **~$300 tier.**
  - Pi 5 4GB ($110) or 8GB ($175), a 7" display, a USB-C PD 5 V/5 A source or a UPS HAT with cells, a Bluetooth or 40% keyboard, and a 3D-printed or budget hard case.
  - Suits a Kiwix library deck, a Meshtastic/APRS terminal, or a Kali home-lab deck.
  - The official guide's build lands near $250 by TechRadar's count, which predates some 2026 increases.
  - Alternatives in this range: the uConsole (~$249) and the Pi 500+ ($200 launch price, which may have risen; not verified).
- **$800+ tier.**
  - Jetson Orin Nano Super or a 16GB Pi 5 ($385) for local AI, or a Framework mainboard.
  - Sunlight-readable transflective display (~$789) or e-paper monitor ($599).
  - Rugged Pelican case, multiple radios (HF rig interface, SDR, LoRa) and large battery packs.
  - An assembled Hackberry Pi CM5 with high RAM reaches $1,049.
- Power design rule: if you plan to run USB SSDs, SDRs or Wi-Fi adapters from a Pi 5, you need a source that negotiates 5 V/5 A, or you must force the USB current limit and ensure the source can really deliver it. Derate theoretical battery runtimes by roughly 30–50%, per the UPS review's caution.
- Displays are the biggest outdoor-usability decision. A standard IPS panel washes out in sun; transflective is the best all-round outdoor option but expensive; e-ink suits text-only decks.

### Gaps
- No Dec 2026 prices were verified for the Pi Zero 2 W, Pi 500/500+, CM5, uConsole (current stock), Radxa, Orange Pi or LattePanda boards.
- No sources on LiFePO4 or solar charging for decks, or on 21700 vs 18650 pack comparisons, were retrieved.
- No sources on CNC-milled enclosures or ammo-can decks were found.
- No independent outdoor side-by-side test of transflective vs e-ink vs high-nit IPS was found.

---

## 9. Software options: Raspberry Pi OS, DietPi, Kali, Ubuntu, tiling WMs, terminal tools

### Takeaway
Most deck purposes have a ready-made, purpose-specific image, which is the strongest argument for choosing a purpose first. Examples include Raspberry Pi OS (Trixie-based as of late 2025), Kali ARM, HamPi, the Kiwix Hotspot and IIAB images, the RAK meshtasticd image, Batocera/Recalbox, Zynthian OS and JetPack. Minimal distros like DietPi save resources but can break hardware-specific stacks, as with the SPI issue reported for meshtasticd.

### Cited Findings
- Raspberry Pi OS was Trixie-based by the time of CNX Software's Pi 500+ review (Nov 2025). — [CNX Software](https://www.cnx-software.com/2025/11/08/raspberry-pi-500-mechanical-keyboard-pc-review-with-raspberry-pi-os-trixie/)
- The meshtasticd package was built for Debian Bookworm. — [Meshtastic Linux docs](https://meshtastic.org/docs/software/linux/hardware/)
- Kali ARM images for the Raspberry Pi gained Nexmon monitor-mode packages in July 2025. — [Kali blog](https://www.kali.org/blog/raspberry-pi-wi-fi-glow-up/)
- Kali builds for the uConsole/DevTerm (6.12.y kernel) are community-maintained. — [ClockworkPi forum](https://forum.clockworkpi.com/t/kali-6-12-y-for-the-uconsole-and-devterm/14463?page=5)
- The HamPi image bundles ham software: Pat, JS8Call, WSJT-X, ARDOP and AX.25. — [HamPi GitHub](https://github.com/dslotter/HamPi)
- Kiwix Hotspot is a turnkey Pi image. — [Kiwix](https://get.kiwix.org/en/solutions/hotspots/kiwix-hotspot/)
- Internet-in-a-Box is an installable offline-library platform. — [IIAB GitHub wiki](https://github.com/iiab/iiab/wiki)
- RAK ships a Pi image with meshtasticd preconfigured. — [CNX](https://www.cnx-software.com/2026/05/26/rakwireless-wismesh-pi-hat-rak6421-turns-your-raspberry-pi-4-5-into-a-modular-meshtastic-gateway/)
- Batocera 42 and Recalbox 10 ship official Pi 5 images. RetroPie installs via script. — [raspberry.tips](https://raspberry.tips/en/gaming/raspberry-pi-5-retro-gaming-retropie-recalbox-batocera)
- Zynthian provides its own OS/stack. — [zynthian.org](https://www.zynthian.org/)
- On Jetson, JetPack 7.2 (June 2026) is current per a community guide, and llama.cpp is the reliable LLM runtime. — [NVIDIA forums](https://forums.developer.nvidia.com/t/setting-up-the-nvidia-jetson-orin-nano-super-dev-kit-on-jetpack-7-2-a-practical-guide-june-2026/372490)
- On the Pi, Ollama/llama.cpp run on CPU, and Hailo provides its own model zoo and runtime for the AI HAT+ 2. — [CNX](https://www.cnx-software.com/2026/01/20/raspberry-pi-ai-hat-2-review-a-40-tops-ai-accelerator-tested-with-computer-vision-llm-and-vlm-workloads/); [Raspberry Pi AI HAT+ docs](https://raspberrypi.com/documentation/accessories/ai-hat-plus.html)
- DietPi caveat: meshtasticd reportedly could not run under DietPi v9.2 due to SPI issues. — [GitHub discussion #3796](https://github.com/meshtastic/firmware/discussions/3796)
- Headless/terminal operation reduces load:
  - Direwolf on a Pi 3+ without a GUI. — [VnutZ](https://www.vnutz.com/articles/direwolf_on_a_raspberry_pi_for_mobile_aprs)
  - Micro Journal's terminal-only UI for distraction-free writing. — [Micro Journal GitHub](https://github.com/unkyulee/micro-journal)
- Navit plus gpsd install via apt for offline navigation on Raspberry Pi OS. CoMaps is on Flathub for Linux. — [Linux Magazine](https://www.linux-magazine.com/Issues/2025/300/Navit); [OSM Wiki](https://wiki.openstreetmap.org/wiki/CoMaps)
- SDR++ supports the RTL-SDR Blog V4 on Pi. — [SunFounder docs](https://docs.sunfounder.com/projects/pironman5/en/latest/pironman5/optional_modules/rtl_sdr.html)

### Inferences
- The OS choice follows from the purpose:
  - writer deck: Pi OS Lite plus a terminal editor, or a project image (ZeroWriter/Micro Journal)
  - mesh/ham: Pi OS plus meshtasticd/HamPi
  - security: Kali ARM
  - library: Kiwix/IIAB
  - gaming: Batocera
  - music: Zynthian
  - AI: Pi OS plus Ollama/llama.cpp, or JetPack on Jetson
- Beginners should start with the purpose-specific image on Raspberry Pi OS or its derivatives, which get the widest community support. Treat DietPi, Ubuntu and minimal tiling-WM setups as second-build optimizations.
- Version drift is a real risk. The meshtasticd docs reference Bookworm while Raspberry Pi OS has moved to Trixie, so check package compatibility before upgrading a working deck.

### Gaps
- No sources were found on tiling window managers (i3, sway, Hyprland) or specific terminal toolchains as used on decks, or on Ubuntu for Pi 5 deck use.
- No source confirmed whether meshtasticd packages for Debian Trixie / Raspberry Pi OS Trixie are now available as of Dec 2026.
- No current DietPi release notes on SPI/HAT compatibility were retrieved.
