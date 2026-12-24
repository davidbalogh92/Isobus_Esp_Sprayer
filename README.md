# Folyadékkijuttató ISOBUS vezérlő / Liquid applicator ISOBUS controller – ESP32-S3

**[English](#english) · [Magyar](#magyar)**

![Main screen / Főképernyő](docs/vt_preview/01_fokepernyo.png)

---

## English

A home-made ISOBUS implement controller (ECU) for liquid applicators – field sprayers, CULTAN injectors, front tanks
feeding a cultivator or a seed drill – built on the same base as my seeder controller. It
shows its own user interface on a Müller (or any other ISO 11783 VT3+) terminal, works with a Task Controller
(TC-BAS / SEC / GEO), can be operated from an AUX-N joystick or button box, connects to **AgOpenGPS** over Ethernet
(UDP), and has a Wi-Fi web interface and a **Windows program**, with over-the-air (OTA) updates.

**Board:** **ESP32S3 RCv1.7** (AgOpenGPS Rate Controller board by F. Vági / B. Gunics) – with real outputs (PCA9685
valve outputs, H-bridge + Cytron for the regulating valve, ADS1115 analogue inputs, W5500 Ethernet). Description,
pinout, first flash: [docs/HARDVER_RCV17_HU.md](docs/HARDVER_RCV17_HU.md) (Hungarian). Test board (no outputs):
AgIsoAuxInputs ESP32-S3R8N8. Boom hydraulics: a separate module on a Waveshare ESP32-S3-ETH-8DI-8RO-C
([hidraulika/](hidraulika/README_HU.md)).

> ⚠️ **Work in progress.** The firmware runs on the test bench with a real terminal and joystick. **The sprayer controller (and the hydraulics module)
> has not been tested in the field yet – so far only on the bench.** The **enclosure,
> the power supply, the fuses and the implement / tractor wiring are still being designed** – the current setup is a
> test bench, not yet a permanent installation on a machine. The outputs are **disabled by default** (Settings →
> Outputs → "Enable outputs"); switch them on after wiring and checking them on the Diagnostics page.
>
> 📖 **A user manual is coming soon.**

#### Please read before you build one

This is a hobby project, shared in the hope that it is useful to others. It is **not a certified ISOBUS (AEF)
product**, and the fact that it works with my machines is no guarantee that it will work with yours.

The controller and the firmware alone are not enough for success. Most of my own problems were not in the software
but in the wiring: CAN-H and CAN-L were not on the same pins on the joystick and on the ECU harness, and the bus
termination (120 Ω resistors) was wrong. Before connecting to a real machine, please make sure you know the pinout
of your harness and **measure the bus** (with power off, about 60 Ω between CAN-H and CAN-L).

Building, connecting and using it – especially on factory ECUs and machines – is **at your own risk**. I cannot take
responsibility for damage to anyone else's machine, ECU or equipment, or for any consequences of its use. When in
doubt, test it on a bench first, not on the machine in the field.

The licence below covers the software. The **hardware side – choosing the parts, the power supply, fuses, cables,
connectors, the electrical installation in the vehicle / on the machine, and for this controller the driven outputs
(valves, motors, relays) – is done by whoever builds it**, and is their own responsibility. Faulty wiring or a
missing fuse can damage electronics or even cause a fire. If you are not sure about vehicle electrics, have the
installation done or checked by a qualified person. I accept no liability for damage, fire or injury resulting from
building, wiring or installing it, or from moving the machine with it.

### Features

| Area | Function |
|---|---|
| Application | 3 target rates (l/ha), ±% steps, AUTO / MANUAL mode, "spraying off below" and "regulation off below" speed thresholds |
| Regulation | **Motorised regulating valve (PWM + DIR)** or **proportional valve for a hydraulic-motor pump (PWM)**; PWM min / max, ramp up / down, tolerance, regulation constant, PWM frequency, DIR invert; option: *the motorised valve is also the main shut-off* |
| Sections | 1–16 sections, individual widths, **bypass** or **dynamic** section control, master switch, single sections ON / OFF, up to 4 sections **1-2-3-4 keys** on the main page, above that the usual sprayer **close from left / open to left, close from right / open to right** stepping (AUX-N, web too) |
| Circulation, work switch | *Circulation circuit* = none: sections don't close with the main valve / master switch; **work switch** on the WORK1 input (NO / NC, optionally a condition for TC / AgOpenGPS automatic section control); its state shown as a switch symbol on the main screen (closed, green = working; open = lifted) |
| Edge nozzles, work lamp | left and right edge nozzle: **independent** (own key) or **together with a selected section**; drawn at the boom ends (outline = enabled, filled = spraying). **Work lamp** on a switchable output |
| Automatic greaser | optional output for the central greaser (via a car relay): in **automatic** mode it runs while at least one section is open (it follows the sections, not the main valve) and stops when all are closed; key on soft-key page 2: Automatic → Manual ON → Manual OFF (always Automatic after power-up); output selectable |
| Pressure | **pressure sensor** (ADS1115 analogue input: channel, voltage at 0 bar / at full scale, range, zeroing) or, without a sensor, **theoretical pressure** from the selected ISO nozzle (01…10) and spacing: `p = 3 bar × (q / q3bar)²`; min / max alarm |
| Outputs (RCv1.7) | 8 valve outputs, **16 / 24 / 32 with additional PCA9685s (0x41–0x43)** (two- or one-wire valves, direction invert); outputs for the main valve, edge nozzles and nozzle rows are selectable, the sections take the rest in order; regulating valve on the H-bridge, Cytron enable |
| Flow meter | pulses/litre by hand or **calibration by weighing the tank** (with density correction), measured l/min, actual l/ha |
| Speed | wheel sensor (pulses/100 m, **100 m calibration**; the RCv1.7 has no wheel input), ISOBUS (ground / radar / GPS, tractor wheel, machine-selected, NMEA GPS), wheel fallback if ISOBUS drops out, simulated speed |
| Tank | tank size, filling (full / new level / add), consumption, low-level alarm, remaining ha and km |
| Counters | daily (resettable) and total: area, volume applied, distance, working time |
| Task Controller | **TC-BAS** (documentation), **TC-SEC** (automatic section control, latency ON / OFF), **TC-GEO** (target rate from a prescription map); geometry: self-propelled front / rear boom, mounted, trailed; **per-section fore / aft offset** |
| AgOpenGPS | as a machine module in AgIO over Ethernet: speed (PGN 254/239), section states (PGN 239) for automatic section control, painting / work switch (PGN 234) sent back; fixed IP (default 192.168.5.132) or DHCP |
| AUX-N | master, rate + / − (in manual mode moves the valve while held), close / open from left / right, automatic sections, all sections, left / right edge nozzle, AUTO / MANUAL, acknowledge, rate 100%, nozzle automatic, work lamp, droplet + / −, **all 16 sections individually**, and the **hydraulic functions** (with the hydraulics module, hold-to-run); assignments are kept. **Touch Joystick** ([Aix-N_Isobus_-Touch_Joystick](https://github.com/davidbalogh92/Aix-N_Isobus_-Touch_Joystick)): the controller tells it which function is on which key (PGN 0xFFA5, `protocol/aux_label_protocol.h`), and the joystick shows the sprayer's own icon and the on / off state |
| Diagnostics | on the VT (Settings → Service → Diagnostics) and on the web: raw inputs and outputs – valve outputs, H-bridge, flow and wheel Hz + pulse count, AIN0–3 voltages, measured / theoretical pressure, currents, I2C state, AgOpenGPS, AUX-N |
| Nozzle switching | **twin / quattro** nozzle bodies (ISO nozzles and **TeeJet CP4916 orifice plates**, density correction); the **NOZZLES unit**: nozzle body drawn in ISO colours, manual A–D / automatic, **droplet − / + key** (1–6), diagram; **automatic switching** with overlap (the new one opens first); the main page shows which nozzle is working |
| Hydraulics | **separate module** (Waveshare ESP32-S3-ETH-8DI-8RO-C): freely configurable – boom lift, tilt, wing tilt, pendulum lock, manual drawbar, free functions, boom folding with 1–4 valves in sequence; end switches, interlocks, guard relay – [hidraulika/README_HU.md](hidraulika/README_HU.md) (operated from the terminal's **Hydraulics** page, an AUX-N joystick and the web) |
| Operation | VT terminal, Wi-Fi web (phone / tablet), **Windows program** (Ethernet or Wi-Fi), OTA updates |
| Alarms | no flow, target rate cannot be held, no speed signal, tank low / empty, section width mismatch, pressure min / max, pressure sensor fault, TC / AgOpenGPS connection lost, outputs disabled, nozzle outside its pressure range, etc. |

The user interface on the terminal and on the web is in Hungarian.

### Terminal screens

The images are rendered from the generated object pool (`docs/vt_preview/`); the right-hand column holds the soft keys.

| Main screen (page 1) | Soft key page 2 | Settings menu |
|---|---|---|
| ![](docs/vt_preview/01_fokepernyo.png) | ![](docs/vt_preview/01b_fokepernyo_2lap.png) | ![](docs/vt_preview/04_menu.png) |

| NOZZLES unit | Nozzle switching (diagram) | Hydraulics |
|---|---|---|
| ![](docs/vt_preview/08_fuvokak.png) | ![](docs/vt_preview/08b_fuvokavaltas_diagram.png) | ![](docs/vt_preview/05_hidraulika.png) |

The design size is 480×480 (80×80 soft keys). On terminals of other sizes the firmware **rescales the pool itself
during upload** to the terminal's real dimensions (mask content, fonts and soft-key icons), so nothing overflows.

### How it works, briefly

**Target flow:** `Q [l/min] = target rate [l/ha] × speed [km/h] × width [m] / 600`

* **Bypass section control:** the width is always the full working width; a switched-off section returns the liquid.
  Only the share of the switched-on width counts as applied (counters, tank level).
* **Dynamic section control:** the width is the sum of the switched-on sections; the target flow drops at once.
* **Main valve:** open when the master switch is ON, at least one section is on, the speed reaches the "spraying off
  below" value and (if fitted) the work switch says working. When closed, all liquid is recirculated.
* After power-up the master switch is **always OFF** – a fault or a restart never starts spraying.
* The TC cannot switch the master on; AgOpenGPS / TC sections only switch within the sections preselected by hand.

Parameter list: [docs/PARAMETEREK_HU.md](docs/PARAMETEREK_HU.md) (Hungarian).

### Firmware files and installation

After every push to `main`, GitHub builds the firmware and publishes it under **Releases → "Legújabb firmware"**:

* `PERMETEZO_RCV17_16MB_vXXX_FULL_0x0.bin` / `…_OTA.bin` – RCv1.7 board
* `PERMETEZO_AGISOAUX_8MB_vXXX_FULL_0x0.bin` / `…_OTA.bin` – AgIsoAuxInputs test board
* `HIDRAULIKA_WAVESHARE_16MB_vXXX_FULL_0x0.bin` / `…_OTA.bin` – hydraulics module
* `PERMETEZO_WINDOWS_vXXX.exe` – Windows program (runs without installation)
* `RCV17_ELSO_FELTOLTES.zip` – first flash of a new RCv1.7 board (burns the 3.3 V flash eFuse, see below)

**First flash (USB):** Chrome / Edge → <https://espressif.github.io/esptool-js/> → Connect (if it doesn't connect:
hold BOOT, press RESET, release BOOT) → address **0x0**, file `…_FULL_0x0.bin` → Program → reset. The FULL image
resets the settings and counters – export them first on the web (System → Export).

**Before the first flash of an RCv1.7 board, its flash VDD_SPI eFuse must be burned to 3.3 V** (GPIO45 → W5500 INT);
the `RCV17_ELSO_FELTOLTES.zip` Windows script does this and then flashes the FULL image.

**Update over Wi-Fi (OTA):** connect to `PERMETEZO-XXXX` (password `12345678`, changeable) → <http://192.168.4.1>
→ System → Firmware update → `…_OTA.bin` (master switch OFF). If the new firmware doesn't start properly, the board
rolls back to the previous one. Settings and counters are kept.

**Web:** <http://192.168.4.1> on Wi-Fi, or the controller's IP on Ethernet (default 192.168.5.132): live values, boom
with touchable sections, settings, flow meter calibration wizard, tank, hydraulics, diagnostics, OTA, event log.

**Windows program:** `PERMETEZO_WINDOWS_vXXX.exe` connects over Ethernet (AgIO network) or the controller's Wi-Fi.
Its *Terminal* tab shows the same VT interface as the terminal (mouse, F1–F12 for the soft keys); plus diagnostics,
log, recording (curves, CSV) and system (OTA, export / import). It can run alongside the terminal.

**AgOpenGPS:** Settings → Section control, TC → AgOpenGPS = Yes, IP address. Speed from AgOpenGPS: Settings →
Measurement, calibration → Speed → *AgOpenGPS (Ethernet)*. Automatic sections from AgOpenGPS: *Auto section source* =
AgOpenGPS and the *Automatic sections* key ON on the main screen.

### Safety and limits

* Development prototype, not a certified ISOBUS ECU (manufacturer code 0 = experimental). No AEF certification.
* The Wi-Fi password is the only protection for the settings and OTA – stronger authentication is needed before
  regular use.
* Connect outputs only with suitable power stages, protection (fuses) and an emergency stop.

---

## Magyar

Saját ISOBUS munkagép-vezérlő (ECU) folyadékkijuttatóhoz/permetezőhöz, a vetőgép-vezérlő
alapjaira építve. A Müller (és más ISO 11783 VT3+) terminálon saját
kezelőfelülettel jelenik meg, Task Controllerrel együttműködik (TC-BAS / SEC / GEO), AUX-N
joystickkal / gombdobozzal kezelhető, **AgOpenGPS-hez** Etherneten (UDP) csatlakozik, Wi-Fi-n
webes felülete és **Windows-programja** is van, OTA frissítéssel.

**Panel:** **ESP32S3 RCv1.7** (AgOpenGPS Rate Controller, Vági F. / Gunics B.) – valódi kimenetekkel
(PCA9685 szelepkimenetek, H-híd + Cytron a szabályzónak, ADS1115 analóg bemenetek, W5500 Ethernet).
Leírás, lábkiosztás, első feltöltés: [docs/HARDVER_RCV17_HU.md](docs/HARDVER_RCV17_HU.md).
Tesztpanel (kimenetek nélkül): AgIsoAuxInputs ESP32-S3R8N8.

> ⚠️ **Fejlesztés alatt.** A firmware tesztpadon, valódi terminállal és joystickkal működik. **A permetezővezérlő (és a hidraulikamodul)
> még nem vett részt valós terepi teszten – eddig csak tesztpadon működött.** A **doboz (tokozás),
> a tápellátás, a biztosítékok és a gépi / traktoros kábelezés még készül** – a mostani összeállítás tesztpad, még
> nem végleges gépi beépítés. A kimenetek alapból **le vannak tiltva** (Beállítások → Kimenetek → „Kimenetek
> engedélyezése”); bekötés és a Diagnosztika oldalon való ellenőrzés után kapcsold be.
>
> 📖 **Használati útmutató hamarosan készül.**

#### Mielőtt megépíted, kérlek olvasd el

Ez egy hobbi projekt, abban a reményben osztom meg, hogy másnak is hasznos lehet. **Nem minősített (AEF) ISOBUS
termék**, és az, hogy az én gépeimmel működik, nem garancia arra, hogy a tiéddel is fog.

A vezérlő és a firmware önmagában nem elég a sikerhez. Nálam a legtöbb gondot nem a szoftver okozta, hanem a
bekötés: a CAN-H és a CAN-L nem ugyanazon a lábon volt a joystickon és a vezérlő kábelkötegén, és a busz lezárása
(a 120 Ω-os ellenállások) sem volt jó. Mielőtt valódi gépre kötöd, győződj meg róla, hogy ismered a kábelköteged
lábkiosztását, és **mérd ki a buszt** (kikapcsolt állapotban CAN-H és CAN-L között kb. 60 Ω legyen).

A megépítés, a bekötés és a használat – különösen gyári vezérlőkre és gépekre – **mindenkinek a saját felelőssége**.
Más gépéért, vezérlőjéért vagy eszközéért, illetve a használatból eredő következményekért felelősséget nem tudok
vállalni. Ha bizonytalan vagy, először tesztpadon próbáld ki, ne kint a gépen.

A lenti licenc a szoftverre vonatkozik. A **hardver oldal – az alkatrészek kiválasztása, a tápellátás, a biztosítékok,
a kábelek, a csatlakozók, a járműbe / gépre történő villamos beépítés, és ennél a vezérlőnél a meghajtott kimenetek
(szelepek, motorok, relék) – annak a dolga és felelőssége, aki megépíti.** A hibás bekötés vagy a hiányzó biztosíték
elektronikai kárt, akár tüzet is okozhat. Ha nem vagy biztos a járművillamosságban, végeztesd vagy ellenőriztesd a
beépítést szakemberrel. A megépítésből, bekötésből, beépítésből vagy a gép mozgatásából eredő kárért, tűzért vagy
sérülésért felelősséget nem vállalok.

### Mit tud

| Terület | Funkció |
|---|---|
| Kijuttatás | 3 előírt érték (l/ha), ±% léptetés, AUTO/KÉZI mód, „Permetezés ez alatt ki” és „Szabályzás ez alatt ki” sebességküszöb |
| Szabályzás | **Motoros szabályzószelep (PWM + DIR)** vagy **arányos szelep hidromotoros szivattyúhoz (PWM)**; PWM min/max, felfutás/lefutás, tolerancia, szabályzási állandó, PWM frekvencia, DIR fordítás; opció: *a motoros szabályzó egyben a főelzáró* |
| Szakaszolás | 1–16 szakasz, egyedi szélesség (alapból a munkaszélesség egyenlő osztása cm-re), **bypass-os** vagy **dinamikus** szakaszolás, főkapcsoló, egyenkénti BE/KI, 4 szakaszig a főlapon **1-2-3-4 szakaszgomb**, fölötte a permetezőknél megszokott **balról zár / balra nyit, jobbról zár / jobbra nyit** léptető (választható; AUX-N, web) |
| Cirkuláció, munkakapcsoló | *Cirkulációs kör* = Nincs: a szakaszok nem zárnak a főelzáróval / főkapcsolóval; **munkakapcsoló** a WORK1 bemeneten (NO / NC, a TC / AgOpenGPS automatában választhatóan feltétel); állapota a főképernyőn kapcsolójellel (zárt, zöld = munkában; nyitott = nincs munkában) |
| Szélszóró fúvóka, munkalámpa | bal és jobb szélszóró: **önálló** (gombbal) vagy **egy kiválasztott szakasszal együtt**; a főképernyőn a keret végén körvonallal, ha engedélyezve, kitöltve, ha szór. **Munkalámpa** kapcsolható kimenettel |
| Automata zsírzó | választható kimenet a központi zsírzónak (gépjármű-relén keresztül): **automata** módban jár, ha legalább egy szakasz nyitva van (a szakaszokra épül, nem a főelzáróra), és megáll, ha mind zárva; gomb a 2. softkey-lapon: Automata → Kézi BE → Kézi KI (bekapcsoláskor mindig Automata) |
| Nyomás | **nyomásszenzor** (ADS1115 analóg bemenet: csatorna, feszültség 0 baron / a méréshatáron, méréshatár, nullázás) vagy szenzor nélkül **elméleti nyomás** a kiválasztott ISO fúvókából (01…10) és a fúvókatávolságból: `p = 3 bar × (q / q3bar)²`; min./max. riasztás |
| Kimenetek (RCv1.7) | 8 szelepkimenet, **további PCA9685-ökkel (0x41–0x43) 16 / 24 / 32** (két- vagy egyvezetékes, irányfordítás); a főelzáró (polaritásváltós vagy csak kivezérlés, inverz), a szélszórók és a fúvókasorok kimenete választható, a szakaszok sorban a többit kapják; a szabályzó H-hídon (motoros: irány szerint IN1/IN2, arányos: IN1), Cytron engedélyezés |
| Átfolyásmérő | imp/liter kézzel vagy **tartály-mérlegeléses kalibrálással** (sűrűség-korrekcióval), mért l/min, tényleges l/ha |
| Sebesség | kerékszenzor (imp/100 m, **100 m-es kalibrálás**; az RCv1.7-en nincs kerékbemenet), ISOBUS (föld/radar/GPS, traktor kerék, gép által választott, NMEA GPS), ISOBUS kiesésnél kerék tartalék, szimulált sebesség |
| Tartály | tartályméret, feltöltés (tele / új szint / hozzáadás), fogyásjelzés, maradék riasztás, hátralévő ha és km |
| Számlálók | napi (törölhető) és összesítő: terület, kijuttatott mennyiség, út, munkaidő |
| Task Controller | **TC-BAS** (dokumentáció), **TC-SEC** (automatikus szakaszvezérlés, tehetetlenség BE/KI), **TC-GEO** (kijuttatási térkép előírt értéke); geometria: önjáró első/hátsó keret, függesztett, vontatott; **szakaszonkénti előre/hátra eltolás** a keret vonalához képest |
| AgOpenGPS | Etherneten gépmodulként az AgIO-ban: sebesség (PGN 254/239), szakaszállapot (PGN 239) az automata szakaszkapcsoláshoz, festés / munkakapcsoló (PGN 234) küldése – a munkakapcsoló a főkapcsoló (kezelt területen sem áll le az AOG automatikája), a permetezőn kézzel lekapcsolt szakasz az AOG-ban is KI; fix IP (alap 192.168.5.132) vagy DHCP |
| AUX-N | főkapcsoló, dózis + / − (kézi módban a szabályzót mozgatja, amíg nyomva), balról zár / balra nyit / jobbra nyit / jobbról zár, automata szakasz, minden szakasz, bal / jobb szélszóró, AUTO/KÉZI, nyugtázás, dózis 100%, fúvóka automata, munkalámpa, csepp + / −, **mind a 16 szakasz külön**, valamint a **hidraulikafunkciók** (a hidraulikamodullal, nyomva tartós); a hozzárendelés megmarad. **Touch Joystick** (Aix-N_Isobus_-Touch_Joystick, v0.10.0-tól): a permetező elküldi, melyik gombon melyik funkciója van (PGN 0xFFA5, `protocol/aux_label_protocol.h`), a joystick a permetező ikonját és a kapcsolók be/ki állapotát mutatja |
| Diagnosztika | VT-n (Beállítások → Szerviz → Diagnosztika) és weben a nyers be- és kimenetek: 8 (bővítőkkel 32) szelepkimenet, H-híd IN1/IN2, átfolyás és kerék Hz + impulzusszám, AIN0–3 feszültség, mért / elméleti nyomás, áramok, I2C állapot, AgOpenGPS, AUX-N |
| Fúvókaváltás | **tandem / quattro** fúvókatartó (a gép profiljában; szakaszolás **szakaszszelepekkel** vagy **a tartókkal** – kimenet = szakasz × sor, pl. 1A, 1B, 2A, 2B; ISO fúvókák és **TeeJet CP4916 adagolólapkák**, sűrűség-korrekcióval; A–D sor külön kimeneten, mátrix a szakaszszelepekkel): egy helyen a **FÚVÓKÁK egység** – szórótest rajza ISO színekkel, kézi A–D / automata, **csepp −/+ gomb** (1–6), diagram; fúvókánként *részt vesz az automatában*, a tiltott kombinációk és a max. együtt a diagramról; **automata váltás** átfedéssel (előbb az új BE); a főlapon a fúvókaszínek mutatják, melyik dolgozik |
| Hidraulika | **külön modul** (Waveshare ESP32-S3-ETH-8DI-8RO-C): szabadon beállítható séma – keretemelés, billentés, szárnybillentés, ingazár, kézi vonórúd, szabad funkciók, keretnyitás 1–4 szeleppel sorrendben; végállások, reteszelések, őrrelé – [hidraulika/README_HU.md](hidraulika/README_HU.md) (ISOBUS-kapcsolat; kezelés a terminál **Hidraulika** oldalán, AUX-N joystickkal és a webes felületen) |
| Kezelés | VT terminál, Wi-Fi web (telefon/tablet), **Windows-program** (Ethernet vagy Wi-Fi), OTA frissítés |
| Riasztások | nincs átfolyás, előírt érték nem tartható, nincs sebességjel, tartály alacsony/üres, szakaszszélesség-eltérés, nyomás min./max., nyomásszenzor hiba, TC / AgOpenGPS kapcsolat megszakadt, kimenetek letiltva, fúvóka a munkanyomáson kívül stb. |

### A terminál képernyői

A képek a generált object poolból készülnek (`docs/vt_preview/`), a jobb oldali oszlop a softkey-ek.

| Főképernyő (1. lap) | 2. softkey lap | Beállítás menü |
|---|---|---|
| ![](docs/vt_preview/01_fokepernyo.png) | ![](docs/vt_preview/01b_fokepernyo_2lap.png) | ![](docs/vt_preview/04_menu.png) |

| FÚVÓKÁK egység | Fúvókaváltás (diagram) | Diagnosztika (I/O) |
|---|---|---|
| ![](docs/vt_preview/08_fuvokak.png) | ![](docs/vt_preview/08b_fuvokavaltas_diagram.png) | ![](docs/vt_preview/06_diagnosztika_io.png) |

**Főképernyő softkey-lapok** (10 gombos terminál, 2 × 5; a lapváltó mindig a bal oszlop alján, körbe
lapoz, 15 s után vissza az 1. lapra; a gépen nem létező funkció helye üres marad):

| Lap | Jobb oszlop | Bal oszlop |
|---|---|---|
| 1. Munka | Főkapcsoló · + · − · 100% · AUTO/KÉZI | Szakasz 1–4 (vagy balról zár / balra nyit / jobbra nyit / jobbról zár) · Lapváltó |
| 2. Fúvóka, kiegészítők | Automata szakasz · Csepp + · Csepp − · Fúvókák · Előírt érték 1-2-3 | Bal szélszóró · Jobb szélszóró · Munkalámpa · – · Lapváltó |
| 3. Egyéb | Szakaszok egyenként · Számlálók · Tartály töltés · Beállítások | Lapváltó |

AUTO módban a +/− az előírt értéket lépteti (alapból ±10%), KÉZI módban a szabályzót mozgatja (nyomva
tartva folyamatosan).
**Beállítások:** 8 csoport – Kijuttatás · Gép · Fúvóka és nyomás · Szabályzó · Mérés, kalibrálás ·
Kimenetek · Szakaszolás, TC · Szerviz. Egyoldalas csoport rögtön az oldalt nyitja, a többi almenüt;
minden beállítás pontosan egy helyen van. Az általános gombok (beállítások, TC, AgOpenGPS, szimuláció,
diagnosztika, vissza, mentés…) ugyanazok a piktogramok, mint a vetőgépen.

**Szakaszok színei:** kék = permetez (csepp alatta) · szürke = kész, de a főelzáró zárva ·
piros = zárva munka közben · fehér = kikapcsolva.

A tervezési méret 480×480 (softkey 80×80). Más méretű terminálon (Müller BASIC 400×400 / 120×80,
Dammann HD12 / Touch1200 stb.) a firmware **feltöltéskor maga méretezi át a poolt** a terminál
valódi méreteire: a maszk tartalma a maszk szélességével arányos, a fontok a legközelebbi
támogatott méretre váltanak, a softkey-ikonok pedig a gomb kisebbik oldalához igazodnak, középre
zárva – így nem lógnak ki. (Az AgIsoStack++ beépített méretezője a softkey-képeket a maszk
arányában nagyította, ezért négyzetes vagy kisebb softkey-s terminálon kilógtak.) PC-s
szimulációval négy terminálméretre ellenőrizzük. A pool verziócímkéje a tartalomból képződik, így a terminál
nem tölt be régi, tárolt változatot.

### Működési logika röviden

**Cél-átfolyás:** `Q [l/min] = előírt érték [l/ha] × sebesség [km/h] × szélesség [m] / 600`

* **Bypass-os szakaszolás:** a szélesség mindig a teljes munkaszélesség – csak a sebesség
  változtatja a célt, a lekapcsolt szakasz a folyadékot visszavezeti.
* **Dinamikus szakaszolás:** a szélesség a bekapcsolt szakaszok összege; szakasz lekapcsolásakor
  a cél-átfolyás azonnal arányosan csökken.
* **Mennyiség-elszámolás bypass-nál:** az átfolyásmérő a szakaszolók előtt van, ezért a rajta
  átfolyó mennyiségből csak a bekapcsolt szélesség arányos része számít kijuttatottnak
  (számlálók, tartályfogyás); a többi visszamegy a tartályba („Vissza (bypass)” kijelzés).
* **Főelzáró:** nyitva, ha a főkapcsoló BE, van bekapcsolt szakasz, és a sebesség eléri a
  „Permetezés ez alatt ki” értéket. Zárva minden folyadék visszakeringetésre kerül.
* **Szabályzás ez alatt ki:** e sebesség alatt (de a permetezési küszöb felett) a szabályzó a
  helyén marad, nem korrigál.
* **Motoros szelep:** inkrementális impulzus–szünet szabályzás; a lépés nagysága a becsült
  szelepállásból és a hibából adódik, a felfutási rámpát is figyelembe véve.
  *Szabályzó = főelzáró* módban leállításkor végállásba fut (teljes visszakeringetés), indításkor
  visszaáll az előző helyzetébe.
* **Arányos szelep / hidromotor:** PI-jellegű szabályzás, sebességváltozásra előrecsatolással;
  a beállt kitöltést megtanulja, a következő indításkor abból indul.
* Bekapcsoláskor a főkapcsoló **mindig KI** – hiba vagy újraindulás nem indít kijuttatást.
* A TC nem kapcsolhatja be a főkapcsolót; TC-SEC módban a kézi szakaszkapcsolás felülírja a TC-t.
  Ugyanígy az AgOpenGPS szakaszai: csak a kézzel előválasztott szakaszokon belül kapcsolhatnak.
* **Balról zár:** a bal szélső nyitott szakasz zár (befelé haladva); **balra nyit:** a legbelső zárt
  szakasz nyit vissza kifelé. Jobbról ugyanígy.

A részletes paraméterlista: [docs/PARAMETEREK_HU.md](docs/PARAMETEREK_HU.md).

Fejlesztési lista és állapota: [docs/FEJLESZTESI_LISTA_HU.md](docs/FEJLESZTESI_LISTA_HU.md).

### Kalibrálás

**Átfolyásmérő (tartály mérlegeléssel)** – VT: Beállítások → Mérés, kalibrálás → Átfolyásmérő, vagy web: Kalibrálás.
1. Tartály feltöltése tiszta vízzel, mérlegelés → „Tömeg előtte”.
2. *Start*, főkapcsoló és minden szakasz BE (kalibrálás közben álló helyzetben is kijuttat).
3. Néhány száz liter kijuttatása (ne fogyjon ki), *Stop*.
4. Újramérlegelés → „Tömeg utána” (vagy közvetlenül a liter), *Mentés*.
   `imp/l = impulzus / (tömegkülönbség / sűrűség)` – víznél a sűrűség 1,00.

**Kerékszenzor (100 m)** – VT: Beállítások → Mérés, kalibrálás → Sebesség. *Start* → végighaladás a kimért szakaszon →
*Stop* → (szükség esetén az impulzusszám kézi javítása) → *Mentés*. A mérési távolság állítható.

### Task Controller és geometria

A DDOP a beállításokból automatikusan készül (eszköz → csatlakozó → szórókeret → tartály +
szakaszok), és szakaszszám, szélesség, geometria vagy TC-opció változásakor magától újratöltődik.

| Géptípus | Referenciapont (DRP) | Keret helye |
|---|---|---|
| Önjáró, első keret | a terminálban megadott referenciapont | előtte (+X) |
| Önjáró, hátsó keret | a terminálban megadott referenciapont | mögötte (−X) |
| Függesztett | hárompont-felfüggesztés | mögötte |
| Vontatott | a gép tengelye; a vonópont előtte („Vonópont → tengely”) | a tengely mögött |

A „Tehetetlenség BE/KI” (ms) a TC-SEC kapcsolási késleltetése: ha túl későn kapcsol, növeld.

### Hardver

| Panel | Környezet / fájl | Kimenetek | Ethernet |
|---|---|---|---|
| **ESP32S3 RCv1.7** (WROOM-1U, 16 MB, PSRAM nélkül) | `rcv17_16mb` → `PERMETEZO_RCV17_16MB_…` | PCA9685 8 szelep, H-híd + Cytron | W5500 |
| AgIsoAuxInputs ESP32-S3R8N8 (8 MB) | `agisoaux_8mb` → `PERMETEZO_AGISOAUX_8MB_…` | nincs (számolt értékek) | nincs |

RCv1.7 lábkiosztás és bekötés: [docs/HARDVER_RCV17_HU.md](docs/HARDVER_RCV17_HU.md).
**Az RCv1.7 első feltöltése előtt a flash VDD_SPI eFuse-t 3,3 V-ra kell égetni** (GPIO45 → W5500 INT).
Új, nyers panelhez kész Windows-szkript: a kiadásban `RCV17_ELSO_FELTOLTES.zip` (eFuse ellenőrzés / égetés +
FULL firmware feltöltés), leírás: [docs/HARDVER_RCV17_HU.md](docs/HARDVER_RCV17_HU.md).

### Telepítés

#### 1. A .bin fájlok letöltése
Minden `main` ágra küldés után a GitHub lefordítja a firmware-t, és a repó jobb oldalán a
**Releases → „Legújabb firmware”** alatt közvetlenül letölthető fájlként teszi közzé:

* `PERMETEZO_RCV17_16MB_vXXX_FULL_0x0.bin` / `…_OTA.bin` – RCv1.7 panel
* `PERMETEZO_AGISOAUX_8MB_vXXX_FULL_0x0.bin` / `…_OTA.bin` – AgIsoAuxInputs tesztpanel
* `PERMETEZO_WINDOWS_vXXX.exe` – Windows-program (telepítés nélkül fut)
* `…_FULL_0x0.bin` – USB-s telepítés, **0x0 címre**; `…_OTA.bin` – frissítés Wi-Fi-n
* `MANIFEST_*.json` – méretek, SHA256

(Ugyanezek ZIP-ben az Actions futás „Artifacts” részében is megvannak.)

#### 2. Telepítés USB-n az Espressif oldalán (első alkalommal és bármikor később)
1. Chrome vagy Edge böngészőben: <https://espressif.github.io/esptool-js/>
2. A panel USB csatlakozóját (RCv1.7: natív micro-USB) kösd a géphez → **Connect** → válaszd a soros portot
   (ha nem csatlakozik: BOOT gombot nyomva tartva nyomd meg a RESET-et, majd engedd el a BOOT-ot).
3. **Flash Address: `0x0`**, fájl: a **`…_FULL_0x0.bin`** → **Program**.
4. Kész után RESET (vagy táp ki/be).

A FULL kép tartalmazza a bootloadert és a partíciós táblát is, ezért USB-n mindig ezt használd
(a korábbi, pl. vetőgépes firmware-t is lecseréli). **Figyelem:** a FULL kép a beállításokat és a
számlálókat is alapra állítja – előtte érdemes a weben exportálni a beállításokat (Rendszer →
Exportálás), utána visszaimportálni. Az OTA frissítés megtartja őket.

#### 2/b. Frissítés Wi-Fi-n (OTA), USB nélkül
Az esptool-js csak USB-n működik; vezeték nélkül a vezérlő saját weboldala frissít:
<http://192.168.4.1> → **Rendszer → Firmware frissítés (OTA)** → a **`…_OTA.bin`** kiválasztása →
Feltöltés (főkapcsoló KI). Az eszköz újraindul; ha az új firmware nem indul el rendben,
automatikusan visszaáll az előzőre. **A FULL fájlt ide ne töltsd fel** (a firmware elutasítja).

#### 3. Wi-Fi és web
Hálózat: `PERMETEZO-XXXX`, jelszó: `12345678` (a webes Beállítások → Rendszer alatt
módosítható, újraindítás után él). Böngésző: **http://192.168.4.1**

| Munka | Beállítások | Kalibrálás |
|---|---|---|
| Élő értékek, szórókeret (érintéssel kapcsolható szakaszok), főkapcsoló, AUTO/KÉZI, ±, tartály | Témakörönként csoportosítva, minden paraméter, azonnali mentés | Lépésenkénti varázsló mindkét kalibráláshoz |

A *Munka* fülön a szakaszok balról/jobbról, a szélszórók és a nyomás is, a *Tartály* fülön a
feltöltés és a számlálók, a *Rendszer* fülön az ISOBUS-diagnosztika, a panel nyers be- és kimenetei,
AgOpenGPS, AUX-N, lábkiosztás, beállítás-export/import, **OTA frissítés** és az eseménynapló.

#### 3/b. Windows-program
`PERMETEZO_WINDOWS_vXXX.exe` (telepítés nélkül fut). Kapcsolódás Etherneten (AgIO hálózat, alap
**192.168.5.132**) vagy a vezérlő Wi-Fi-jén (**192.168.4.1**). A *Terminál* fül ugyanazt a
VT felületet mutatja, mint a terminál (egérrel, F1–F12 a softkey-ek), mellette *Diagnosztika*
(teljes állapot + AUX-N próbagombok), *Napló*, *Felvétel* (görbék, CSV, riasztáskori pillanatkép)
és *Rendszer* (OTA, export/import, lábkiosztás). A terminállal egyszerre is használható.

#### 3/c. AgOpenGPS
Beállítások → Szakaszolás, TC → AgOpenGPS: *AgOpenGPS* = Igen, IP-cím (fix, alap 192.168.5.132, vagy DHCP).
Sebesség az AgOpenGPS-ből: Beállítások → Mérés, kalibrálás → Sebesség → *AgOpenGPS (Ethernet)*. Automata szakaszok az
AgOpenGPS-ből: *Auto szakasz forrás* = AgOpenGPS, és a főképernyőn az *Automata szakasz* gomb BE.

#### 4. Első terminálteszt
Lásd: [docs/TESZTELES_HU.md](docs/TESZTELES_HU.md).

### Biztonság és korlátok
* Fejlesztői prototípus, nem tanúsított ISOBUS ECU (gyártókód 0 = kísérleti). AEF-tanúsítvány nincs.
* A Wi-Fi jelszó az egyetlen védelem a beállítások és az OTA előtt – üzemszerű használat előtt
  erősebb hitelesítés kell.
* Kimenetek bekötése csak megfelelő teljesítményfokozattal, védelemmel és vészleállítással.

---

## Development / Fejlesztés

PlatformIO + ESP-IDF (`platformio.ini`: `rcv17_16mb`, `agisoaux_8mb`; hydraulics module: `hidraulika/`),
[AgIsoStack++](https://github.com/Open-Agriculture/AgIsoStack-plus-plus) (pinned commit, a small thread-safety fix is
applied at build time by `tools/patch_agisostack.py` – see [CLAUDE.md](CLAUDE.md)). Code comments and docs are in
Hungarian. / A kód-megjegyzések és a dokumentáció magyarul vannak.

```
tools/params_def.py         ← every parameter in one place (C++ table, VT pages, web, docs are generated from it)
tools/gen_params.py         → include/sprayer/params_gen.hpp, docs/PARAMETEREK_HU.md
tools/pool/generate_pool.py → generated/object_pool.iop, include/sprayer/vt_ids.hpp, docs/vt_preview/
src/core/                   controller core (portable C++, no hardware, no ISOBUS)
src/app/                    ISOBUS layer (VT, TC/DDOP, speed, AUX-N) + web API – AgIsoStack++
src/esp/                    ESP32 platform (CAN, pulse inputs, outputs, NVS, Wi-Fi/web/OTA, Ethernet/AgOpenGPS)
hidraulika/                 hydraulics module (separate PlatformIO project)
windows/PermetezoVT/        Windows program (C#, .NET 8)
web/index.html              web interface (embedded in the firmware)
host/                       PC build: unit tests, pool check, ISOBUS simulation, web demo
```

After changing a parameter or a screen: `python tools/gen_params.py` and `python tools/pool/generate_pool.py --preview`
(needs pillow + numpy). CI checks that the generated files are up to date.

**PC tests** (Linux / macOS / WSL):
```
cmake -S host -B build-host && cmake --build build-host -j
ctest --test-dir build-host --output-on-failure
```

**Web demo on a PC:** `cmake -S host -B build-host -DSPRAYER_WEB_DEMO=ON && cmake --build build-host`, then
`./build-host/web_demo` → <http://localhost:8080> (simulated machine; the Windows program can connect to it too).

`-DSPRAYER_VIRTUAL_IMPLEMENT=ON`, then `./build-host/virtual_sprayer --interface 127.0.0.1:30004` – virtual implement:
the sprayer as a PC program on a real terminal such as AgIsoVirtualTerminal, without hardware, over a TCP hub or a
CANlink (`--speed 8` if there is no tractor on the bus). Hub, terminal and virtual tractor:
[try ISOBUS at home](https://gunicsba.github.io/ISOBUS/otthoni_proba_en.html) / virtuális munkagép: a permetező PC-s
programként egy valódi terminálon ([ISOBUS otthoni próba](https://gunicsba.github.io/ISOBUS/otthoni_proba_hu.html)).

**Licence / Licenc:** [GNU GPL v3](LICENSE) (see also [NOTICE](NOTICE)) – free to use, modify and share; modified
versions that are distributed must stay open under the same licence. Provided **without any warranty and without
liability** (GPL sections 15–16). Third-party components keep their own licences. /
Szabadon használható, módosítható és továbbadható; a továbbadott módosított változatnak is nyíltnak kell maradnia,
ugyanezzel a licenccel. **Garancia és felelősségvállalás nélkül** (GPL 15–16. pont). A külső könyvtárakra a saját
licencük vonatkozik.

**Készítette / Made by:** Balogh Dávid & Claude
