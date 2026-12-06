# asusctl – aura_support.ron: device overview and commands

[Čeština](asusctl-aura-devices.md) | **English**

Source: `/usr/share/asusd/aura_support.ron` (asusctl 6.5.0, 140 entries,
checked 2026-12-06). The file is a list of laptop models; asusd picks the
supported LED modes, zones and key layout by `device_name` (= DMI board
name, see `asusctl info` → *Board name*). This document was generated from
that file; the model descriptions were added by hand (approximate).

## Status for GA403WM

- `GA403WM` is **still missing** from `aura_support.ron` (only GA403U,
  GA403UM, GA403UV, GA403WR, GA403WW are there) → asusd would fall back to
  a default with Static only. Hence `/etc/asusd/asusd_user_ledmodes.ron`
  with a custom GA403WM entry (layout `ga401q`, 5 basic modes,
  `power_zones: [Keyboard]`). **Nothing else needs changing.**
- The entry is read in addition to the system file → a package update that
  overwrites `aura_support.ron` leaves the override intact.
- Once the entry lands upstream (see
  [asusctl-aura-ga403wm.en.md](asusctl-aura-ga403wm.en.md)) the override can
  be removed; after each asusctl update re-run
  `grep -c GA403WM /usr/share/asusd/aura_support.ron`.
- **Single zone, no per-key** (verified 2026-12-06 on ITE 19b6): the GA403WM
  keyboard lights the whole surface in one colour. `asusctl aura effect …
  --zone 1..4` fails with `NotSupported` (entry has `basic_zones: []`); raw
  `5d b3` zone writes to `/dev/aura-hidraw` are ignored by the controller
  (whole keyboard one colour). Per-key `5d bc` was tried with a guessed
  packet format only → keyboard went dark, neither confirmed nor ruled out.
  Use effects without `--zone`; `rainbow-cycle` requires `--speed`.
- **`rainbow-wave` does not animate** (verified 2026-12-06): `asusd`
  accepts it, but the keyboard stays static yellow-green for all directions
  and speeds. Use `rainbow-cycle --speed med`. The wave probably needs
  several zones; cause not verified.
- Check that the override was loaded: `journalctl -b -u asusd | grep -i aura`

## What the entry fields mean

- `device_name` – laptop board name.
- `product_id` – USB ID of the Aura board (e.g. 19b6); empty = any.
- `layout_name` – key layout file (`<layout>_US.ron`). `ga401q` for GA403WM.
- `basic_modes` – modes available via `asusctl aura effect`.
- `basic_zones` – zones `Key1`–`Key4` (4 keyboard zones), optionally
  Logo/BarLeft/BarRight.
- `advanced_type` – `None` (basic only), `Zoned` (zones) or `PerKey`
  (per-key RGB, driven by GUI/rogauracore, not the CLI).
- `power_zones` – what `aura power` can switch (Keyboard, Lightbar, Logo,
  Lid, RearGlow, Ally).

## Device classes (letter in the list below)

- **B** – basic: one colour for the whole keyboard, basic modes only.
  (GA403WM.)
- **4** – basic modes + 4 keyboard zones (`--zone 1..4`).
- **Z** – zoned lighting (one zone; G513I/G713RC have 10 incl. lightbar).
- **p** – per-key RGB, but only the 5 basic modes in the CLI.
- **P** – per-key RGB + all 12 modes (Star, Rain, Highlight, Laser, Ripple,
  Comet, Flash in addition).

Extra power zones follow the class (L = Lightbar, O = Logo, D = Lid,
R = RearGlow, A = Ally); every model has Keyboard.

## Terminal commands

Colours are hex RGB without `#`, speed is `low|med|high`.

### All classes (basic)

    asusctl info                              # model, board name
    asusctl leds set high                     # brightness: off|low|med|high
    asusctl leds get
    asusctl leds next                         # cycle brightness
    asusctl aura effect static -c ff0000
    asusctl aura effect breathe --colour ff0000 --colour2 0000ff \
        --speed med
    asusctl aura effect pulse -c 00ff00
    asusctl aura effect rainbow-cycle --speed low
    asusctl aura effect rainbow-wave --direction right --speed med
    asusctl aura effect --next-mode           # next mode
    asusctl aura effect --prev-mode

Only modes listed in the model's `basic_modes` work (GA403WM: Static,
Breathe, RainbowCycle, RainbowWave, Pulse). Others return `NotSupported`.

### Class 4 – keyboard zones

    asusctl aura effect static -c ff0000 --zone 1
    asusctl aura effect static -c 00ff00 --zone 2
    asusctl aura effect static -c 0000ff --zone 3
    asusctl aura effect static -c ffff00 --zone 4

### Class Z/P – lightbar, logo (where listed in the zones)

    asusctl aura effect static -c ff00ff --zone logo
    asusctl aura effect static -c 00ffff --zone lightbar-left

### Class P – extended effects

    asusctl aura effect stars --colour ffffff --colour2 0000ff \
        --speed med
    asusctl aura effect rain --speed high
    asusctl aura effect highlight -c ff0000 --speed med
    asusctl aura effect laser -c ff0000 --speed med
    asusctl aura effect ripple -c 00ff00 --speed low
    asusctl aura effect comet -c ffffff
    asusctl aura effect flash -c ffffff

### LED power (`power_zones`)

What stays lit at boot/awake/sleep/shutdown; options not given = off:

    asusctl aura power keyboard --boot --awake --sleep --shutdown
    asusctl aura power keyboard --awake          # only while running
    asusctl aura power lightbar --boot --awake   # classes with L
    asusctl aura power logo --awake              # classes with O
    asusctl aura power lid --awake               # classes with D
    asusctl aura power rear-glow --awake         # classes with R
    asusctl aura power ally --awake              # RC71L, RC72L
    asusctl aura power-tuf --awake --boot        # older ROG/TUF

### Debugging

    journalctl -b -u asusd | grep -i aura
    asusctl aura effect static -c ff0000   # NotSupported = not in modes

## Device list

Format: **DEVICE** – model [class + power zones] – layout; modes.
Model descriptions are approximate (derived from the board name);
grouped by series.

### FA/FX – TUF Gaming

- **FA506I** – TUF Gaming A15 (2020, Ryzen 4000) [B] – fa506i; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **FA506N** – TUF Gaming A15 (2020) [B] – fa506i; Static, Breathe, RainbowCycle
- **FA506Q** – TUF Gaming A15 (2021, Ryzen 5000) [B] – fa506i; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **FA507** – TUF Gaming A15/A17 (2022–23, Ryzen 6000/7000) [B] – fa507; Static,
  Breathe, RainbowCycle, RainbowWave, Pulse
- **FA608PM** – TUF Gaming A16 (2024) [B] – fa608; Static, Breathe,
  RainbowCycle, Pulse
- **FA608UH** – TUF Gaming A16 (2024) [B] – fa608; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse, Flash
- **FA608WI** – TUF Gaming A16 (2025) [B] – fa608; Static, Breathe,
  RainbowCycle, Pulse
- **FA617NS** – TUF Gaming A17 (2023) [B] – fa507; Static, Breathe, Pulse
- **FA617NT** – TUF Gaming A17 (2023) [B] – fa507; Static, Breathe, Pulse
- **FA617XS** – TUF Gaming A17 (2023) [B] – fa507; Static, Breathe, Pulse
- **FA617XT** – TUF Gaming A17 (2023) [B] – fa507; Static, Breathe, Pulse
- **FA707NU** – TUF Gaming A17 (2023) [B] – fa507; Static, Breathe,
  RainbowCycle, Pulse
- **FX505** – TUF Gaming FX505 (2019) [B] – fx505d; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **FX506** – TUF Gaming F15 (2020–21) [B] – fa506i; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **FX507VU** – TUF Gaming F15 (2023) [B] – fa507; Static, Breathe,
  RainbowCycle, Pulse
- **FX507VV** – TUF Gaming F15 (2023) [B] – fa506i; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **FX507Z** – TUF Gaming F15 (2022) [B] – fa506i; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **FX516P** – TUF Gaming F15 (2021) [B] – fa506i; Static, Breathe, Pulse
- **FX517Z** – TUF Gaming F15 (2022) [B] – fa506i; Static, Breathe, Pulse
- **FX607J** – TUF Gaming F16 (2023) [B] – fa506i; Static, Breathe, Pulse
- **FX607V** – TUF Gaming F16 (2024) [Z] – fa506i; Static, Breathe,
  RainbowCycle, Pulse
- **FX608JH** – TUF Gaming F16 (2025) [Z] – fa506i; Static, Breathe,
  RainbowCycle, Pulse
- **FX608JM** – TUF Gaming F16 (2025) [Z] – fa506i; Static, Breathe,
  RainbowCycle, Pulse
- **FX608JP** – TUF Gaming F16 (2025) [Z] – fa506i; Static, Breathe,
  RainbowCycle, Pulse
- **FX617X** – TUF Gaming F17 (2022) [B] – fa506i; Static, Breathe, Pulse
- **FX705D** – TUF Gaming FX705 (2019) [B] – fx505d; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **FX706H** – TUF Gaming F17 (2021) [B] – fx505d; Static, Breathe, RainbowCycle

### G – ROG Strix / Scar

- **G512L** – ROG Strix G15/S15 (2019–20) [4L] – g512; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **G513I** – ROG Strix G15 (2021, Ryzen) [ZL] – g513i; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **G513Q** – ROG Strix G15 (2021) [4L] – g513i; Static, Breathe, RainbowCycle,
  RainbowWave, Pulse
- **G513QR** – ROG Strix G15 (2021, RTX 3070) [PL] – g513i-per-key; all 12
- **G513R** – ROG Strix G15 (2022) [PL] – g513i-per-key; all 12
- **G513RC** – ROG Strix G15 (2022) [ZL] – g513i; Static, Breathe, RainbowCycle,
  RainbowWave, Pulse
- **G513RW** – ROG Strix G15 (2022, RTX 3070 Ti) [PL] – g513i-per-key; all 12
- **G531G** – ROG Strix Scar/Hero II (2019) [4L] – gx502; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **G531GW** – ROG Strix Scar/Hero II (2019, RTX 2070) [4] – gx502; all 12
- **G532** – ROG Strix G15/G17 (2019–20) [P] – gx502; all 12
- **G533Q** – ROG Strix Scar 15 (2021) [PL] – g533q-per-key; all 12
- **G533QS** – ROG Strix Scar 15 (2021, RTX 3080) [PL] – g533q-per-key; all 12
- **G533Z** – ROG Strix Scar 15 (2022) [P] – g533q-per-key; all 12
- **G614FM** – ROG Strix G16 (2025) [PLO] – g634j-per-key; all 12
- **G614FP** – ROG Strix G16 (2025) [pL] – g634j-per-key; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **G614FR** – ROG Strix G16 (2025) [PLO] – g634j-per-key; all 12
- **G614J** – ROG Strix G16 (2023) [BL] – g634j-per-key; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **G614JI** – ROG Strix G16 (2023, RTX 4070) [PLO] – g634j-per-key; all 12
- **G614JIR** – ROG Strix G16 (2023) [PL] – g513i-per-key; all 12
- **G614JJ** – ROG Strix G16 (2023) [4L] – g634j-per-key; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **G614JU** – ROG Strix G16 (2023, RTX 4050) [PLO] – g634j-per-key; all 12
- **G614JZ** – ROG Strix G16 (2023, RTX 4080) [4L] – g634j-per-key; Static,
  Breathe, RainbowCycle, RainbowWave, Pulse
- **G614PM** – ROG Strix G16 (2025, AMD) [PLO] – g634j-per-key; all 12
- **G614PP** – ROG Strix G16 (2025, AMD) [pL] – g634j-per-key; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **G614PR** – ROG Strix G16 (2025, AMD) [pL] – g614pr-per-key; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **G614PW** – ROG Strix G16 (2025, AMD) [pL] – g634j-per-key; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **G615JHR** – ROG Strix G16 (2024) [PLO] – g634j-per-key; all 12
- **G615JM** – ROG Strix G16 (2024) [4L] – g634j-per-key; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **G615LM** – ROG Strix G16 (2025) [4L] – g634j-per-key; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **G615LP** – ROG Strix G16 (2025) [PLO] – g634j-per-key; all 12
- **G615LR** – ROG Strix G16 (2025) [4L] – g634j-per-key; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **G615LW** – ROG Strix G16 (2025) [PL] – g634j-per-key; all 12
- **G634J** – ROG Strix Scar 16 (2023) [PLOR] – g634j-per-key; all 12
- **G635L** – ROG Strix Scar 16 (2024–25) [PLO] – g635l-per-key; all 12
- **G712LI** – ROG Strix G17 (2020) [BL] – gl503; Static, Breathe, RainbowCycle,
  RainbowWave, Pulse
- **G712LV** – ROG Strix G17 (2020) [4L] – ga401q; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **G712LW** – ROG Strix G17 (2020) [4L] – ga401q; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **G713IC** – ROG Strix G17 (2021, Ryzen) [4L] – gx502; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **G713P** – ROG Strix G17 (2023) [4L] – ga401q; Static, Breathe, RainbowCycle,
  RainbowWave, Pulse
- **G713QC** – ROG Strix G17 (2021) [4L] – gx502; Static, Breathe, RainbowCycle,
  RainbowWave, Pulse
- **G713QE** – ROG Strix G17 (2021) [4L] – gx502; Static, Breathe, RainbowCycle,
  RainbowWave, Pulse
- **G713QM** – ROG Strix G17 (2021) [PL] – gx502; all 12
- **G713QR** – ROG Strix G17 (2021, RTX 3070) [PL] – gx502; all 12
- **G713RC** – ROG Strix G17 (2022) [ZL] – gx502; Static, Breathe, RainbowCycle,
  RainbowWave, Pulse
- **G713RM** – ROG Strix G17 (2022) [4] – ga401q; Static, Breathe, RainbowCycle,
  RainbowWave, Pulse
- **G713RS** – ROG Strix G17 (2022) [PL] – gx502; all 12
- **G713RW** – ROG Strix G17 (2022) [4L] – ga401q; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **G731** – ROG Strix Scar II/III G731 (2019) [P] – g533q; all 12
- **G731G** – ROG Strix Scar II G731 (2019) [B] – g533q; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **G731GV** – ROG Strix Scar III G731 (2019) [4] – g533q; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **G731GW** – ROG Strix Scar III G731 (2019) [4] – g533q; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **G733C** – ROG Strix Scar 17 (2022) [PLOD] – g513i-per-key; all 12
- **G733P** – ROG Strix Scar 17 (2023) [PL] – g733pz-per-key; all 12
- **G733Q** – ROG Strix Scar 17 (2021) [P] – gx502; all 12
- **G733QS** – ROG Strix Scar 17 (2021) [PLOD] – g513i-per-key; all 12
- **G733Z** – ROG Strix Scar 17 (2022) [PLOD] – g513i-per-key; all 12
- **G814J** – ROG Strix Scar 18 (2023) [PL] – g814ji-per-key; all 12
- **G815L** – ROG Strix Scar 18 (2025) [PL] – g814ji-per-key; all 12
- **G834J** – ROG Strix Scar 18 (2023) [PLOR] – g814ji-per-key; all 12
- **G835L** – ROG Strix Scar 18 (2025) [PLO] – g814ji-per-key; all 12

### GA – ROG Zephyrus G14/G15/G16

- **GA401I** – ROG Zephyrus G14 (2020) [B] – ga401q; Static, Breathe, Pulse
- **GA401Q** – ROG Zephyrus G14 (2021) [B] – ga401q; Static, Breathe, Pulse
- **GA402N** – ROG Zephyrus G14 (2022) [B] – ga401q; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **GA402NU-0002** – ROG Zephyrus G14 (2023) [B] – ga401q; Static, Breathe,
  Pulse
- **GA402R** – ROG Zephyrus G14 (2022) [B] – ga401q; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **GA402X** – ROG Zephyrus G14 (2023) [B] – ga401q; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **GA402XV-NC012** – ROG Zephyrus G14 (2023, RTX 4060) [B] – ga401q; Static,
  Breathe, Pulse
- **GA403U** – ROG Zephyrus G14 (2024) [B] – ga401q; Static, Breathe, Pulse ◀
  rodina tvého stroje
- **GA403UM** – ROG Zephyrus G14 (2024, RTX 4060) [B] – ga401q; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse ◀ rodina GA403
- **GA403UV** – ROG Zephyrus G14 (2024, RTX 4060) [B] – ga401q; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse ◀ rodina GA403
- **GA403WR** – ROG Zephyrus G14 (2025, RTX 5070 Ti) [B] – ga401q; Static,
  Breathe, RainbowCycle, RainbowWave, Pulse ◀ rodina GA403
- **GA403WW** – ROG Zephyrus G14 (2025, RTX 5080) [B] – ga401q; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse ◀ rodina GA403
- **GA503Q** – ROG Zephyrus G15 (2021) [B] – ga401q; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **GA503QE** – ROG Zephyrus G15 (2021) [B] – ga401q; Static, Breathe, Pulse
- **GA503R** – ROG Zephyrus G15 (2022) [B] – ga401q; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **GA605W** – ROG Zephyrus G16 (2025, AMD) [Z] – ga401q; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse

### GL/GM – older ROG Strix

- **GL503** – ROG Strix GL503 (2018) [4] – gl503; Static, Breathe, RainbowCycle,
  RainbowWave, Pulse
- **GL503V** – ROG Strix GL503V (2018) [4] – gl503; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **GL504G** – ROG Strix Scar GL504 (2018) [4] – gl503; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **GL531** – ROG Strix GL531 (2019) [P] – g512; all 12
- **GL553V** – ROG Strix GL553 (2017) [4] – g533q; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **GL703G** – ROG Strix GL703 (2018) [B] – gl503; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **GL704GM** – ROG Strix Hero II GL704 (2018) [BLR] – gl503; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **GM501G** – ROG Strix GM501 (2018) [4] – fa507; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse

### GU/GX/GZ – Zephyrus M/S/Duo, Flow Z

- **GU502GU** – ROG Zephyrus M15 (2019) [P] – gx502; all 12
- **GU502GV** – ROG Zephyrus M15 (2019) [P] – gx502; all 12
- **GU502L** – ROG Zephyrus M15 (2020) [P] – gx502; all 12
- **GU603H** – ROG Zephyrus M16 (2022) [Z] – ga401q; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **GU603V** – ROG Zephyrus M16 (2023) [Z] – ga401q; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **GU603Z** – ROG Zephyrus M16 (2022) [Z] – ga401q; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **GU604V** – ROG Zephyrus M16 (2023) [Z] – ga401q; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **GU605C** – ROG Zephyrus M16 (2024) [Z] – ga401q; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **GU605M** – ROG Zephyrus M16 (2024) [Z] – ga401q; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **GU606** – ROG Zephyrus M16 (2024) [Z] – ga401q; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **GX502** – ROG Zephyrus S GX502 (2019) [P] – gx502; all 12
- **GX531** – ROG Zephyrus S GX531 (2018) [4] – gx531-per-key; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **GX550L** – ROG Zephyrus Duo 16 (2025) [P] – gx531-per-key; all 12
- **GX551Q** – ROG Zephyrus Duo 15 SE (2021) [p] – gx531-per-key; Static,
  Breathe, RainbowCycle, RainbowWave, Pulse
- **GX650P** – ROG Zephyrus Duo 16 (2023) [P] – gx531-per-key; all 12
- **GX650R** – ROG Zephyrus Duo 16 (2023) [PL] – gx531-per-key; all 12
- **GX651AR** – ROG Zephyrus Duo (2025) [B] – ga401q; Static, Breathe,
  RainbowCycle, Pulse
- **GX701** – ROG Zephyrus S17 (2020) [P] – gx531-per-key; all 12
- **GX703H** – ROG Zephyrus S17 GX703 (2018) [B] – gx531-per-key; all 12
- **GZ301V** – ROG Flow Z13 (2023) [B] – ga401q; Static, Breathe, Pulse
- **GZ301Z** – ROG Flow Z13 (2022) [B] – ga401q; Static, Breathe, Pulse
- **GZ302** – ROG Flow Z13 (2025) [B] – ga401q; Static, Breathe, Pulse

### GV – ROG Flow X

- **GV301Q** – ROG Flow X13 (2021) [B] – ga401q; Static, Breathe, Pulse
- **GV301V** – ROG Flow X13 (2023) [B] – ga401q; Static, Breathe, Pulse
- **GV601R** – ROG Flow X16 (2022) [B] – ga401q; Static, Breathe, RainbowCycle,
  RainbowWave, Pulse
- **GV601V** – ROG Flow X16 (2023) [Z] – ga401q; Static, Breathe, Pulse
- **GV604V** – ROG Flow X16 (2023) [B] – ga401q; Static, Breathe, RainbowCycle,
  RainbowWave, Pulse

### RC – ROG Ally

- **RC71L** – ROG Ally (2023, handheld) [BA] – ga401q; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse
- **RC72L** – ROG Ally X (2024, handheld) [BA] – ga401q; Static, Breathe,
  RainbowCycle, RainbowWave, Pulse

## Notes

- `product_id` values 19b6 / 1866 / 18c6 / 1a30 / 1ce6 are USB IDs of the
  Aura board; most entries have none and match by `device_name`.
- `G614FM/FP`, `G614PM/PP`, `G615LM` and `GA403WM` (override) share
  the 19b6 board.
- The GUI (`rog-control-center`) also handles per-key RGB; the CLI only
  zones and effects.