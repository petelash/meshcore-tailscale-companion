# MeshCore Tailscale Companion

**Hrvatski** · [English](#english)

## 📘 Upute za početnike (PDF) · Beginner's guide (PDF)

| 🇭🇷 Hrvatski | 🇬🇧 English |
|:---:|:---:|
| **[⬇️ Preuzmi upute (PDF)](https://github.com/petelash/meshcore-tailscale-companion/raw/main/docs/MeshCore-Tailscale-Companion_MeshOne-Go_upute_HR.pdf)** | **[⬇️ Download the guide (PDF)](https://github.com/petelash/meshcore-tailscale-companion/raw/main/docs/MeshCore-Tailscale-Companion_MeshOne-Go_guide_EN.pdf)** |
| Spajanje nodea s aplikacijom MeshOne Go korak po korak, izrada Tailscale ključa, isključivanje key expiryja | Connecting the node to the MeshOne Go app step by step, creating the Tailscale key, disabling key expiry |

> ### 👉 [Web flasher: instalacija i nadogradnja jednim klikom](https://petelash.github.io/meshcore-tailscale-companion/)
> https://petelash.github.io/meshcore-tailscale-companion/ (Chrome ili Edge na računalu)

> 📶 **Postavljanje nakon flashanja:** spoji se na WiFi **`MC-TS-XXXX`**, lozinka **`password`**,
> pa otvori **http://192.168.4.1/** (XXXX = zadnja 4 znaka MAC adrese uređaja).

Firmware za MeshCore companion čvor **Seeed XIAO ESP32-S3 + Wio-SX1262** ili
**Heltec WiFi LoRa 32 V4** (V4.2 / V4.3, bez zaslona) s ugrađenim
**Tailscale VPN-om**. Čvor se sam spoji na WiFi, prijavi na tvoj tailnet i dobije
100.x.x.x adresu. MeshCore aplikacija ga tada vidi s bilo kojeg mjesta (mobilni podaci,
tuđi WiFi), bez Raspberry Pi-ja, subnet routera, otvaranja portova i javne IP adrese.

## Preporučena aplikacija: MeshOne Go
Firmware i Android aplikacija **[MeshOne Go](https://github.com/petelash/MeshOne-Go)**
su dva dijela istog projekta i rade najbolje zajedno.

- **MeshOne Go** je potpuna MeshCore aplikacija (kanali, poruke, karta, upravljanje
  repeaterima) s **ugrađenim Tailscale VPN-om**, pa na mobitelu ne treba zaseban
  Tailscale app.
- **Ovaj firmware** stavlja Tailscale u sam companion čvor, pa kod kuće više ne treba
  nikakvo dodatno računalo: dovoljni su čvor, WiFi i napajanje.

Čvor ostaje kod kuće na mjestu gdje antena najbolje radi, a ti ga preko MeshOne Go
koristiš odakle god. Firmware radi i sa službenim MeshCore appom (TCP na
`100.x.x.x:5000`, uz Tailscale app na mobitelu).

## Značajke
- MeshCore companion (osnova v1.19.0) preko WiFi/TCP-a, port 5000
- Tailscale u samom čvoru: direktna veza ili DERP relej, automatsko ponovno spajanje
- Web sučelje (HR/EN):
  - na pristupnoj točki `MC-TS-XXXX` pri prvom pokretanju, kad držiš USER tipku 5 s (Heltec: USER/PRG) ili nakon
    3 minute bez WiFi-ja
  - na Tailscale i lokalnoj adresi, uz admin lozinku
- Postavke: WiFi, Tailscale, naziv, lokacija, radio preseti, path hash, RX gain,
  multi-ACK, telemetrija, automatsko dodavanje kontakata
- Opcija "port 5000 samo preko Tailscalea"
- Serial CLI za sve postavke
- Nadogradnja:
  - s ovog repoa (gumb u portalu ili `ota update`), samo **potpisani** firmware
  - automatski povratak na staru verziju ako se nova ne spoji na WiFi u 2 minute
- Tvornički reset, uz opciju zadržavanja identiteta čvora

## 👉 Web flasher
### [**petelash.github.io/meshcore-tailscale-companion**](https://petelash.github.io/meshcore-tailscale-companion/)

Chrome ili Edge na računalu, uređaj spojen USB-om. Na stranici prvo **odaberi uređaj** (XIAO ili Heltec V4):
- **Instaliraj**: prva instalacija (briše uređaj)
- **Nadogradi (zadrži postavke)**: nova verzija preko USB-a, postavke i Tailscale ostaju

Adrese se postave same. Nadogradnja je moguća i bez USB-a, iz web sučelja uređaja (Firmware → Provjeri nadogradnju).

## Preuzimanje
**⬇️ Flash datoteka (.bin)** za prvo flashanje, adresa `0x0`:
- XIAO ESP32-S3 + Wio-SX1262: **[preuzmi](https://github.com/petelash/meshcore-tailscale-companion/raw/main/firmware/MeshCore-Tailscale-Companion_v1.19-tsc.0.6_XiaoS3WIO_merged.bin)**
- Heltec WiFi LoRa 32 V4: **[preuzmi](https://github.com/petelash/meshcore-tailscale-companion/raw/main/firmware/MeshCore-Tailscale-Companion_v1.19-tsc.0.6_HeltecV4_merged.bin)**

Firmware za jedan uređaj ne radi na drugom.

Flashanje (Chrome ili Edge na računalu):
1. Otvori https://espressif.github.io/esptool-js/
2. Spoji uređaj USB kabelom. Ako se port ne pojavi: drži **BOOT** (Heltec: **USER/PRG**), kratko pritisni **RESET** (**RST**), pusti BOOT.
3. **Connect** i odaberi port.
4. U polje *Flash Address* upiši **`0x0`** i odaberi preuzetu `.bin` datoteku.
5. **Program**, pričekaj kraj, pa pritisni **RESET** (**RST**).
6. Na mobitelu se pojavi WiFi **MC-TS-XXXX** (lozinka `password`). Spoji se i otvori http://192.168.4.1/

Datoteku obavezno preuzmi preko gornjeg linka. Ne koristi "Source code (zip)" ni link na GitHub
stranicu datoteke: to nije firmware.

Sve datoteke su i u **[Releases](../../releases)**:
- `…_merged.bin`: prvo flashanje od adrese `0x0`
- `…_ota.bin`: nadogradnja kroz web portal (GitHub nadogradnju uređaj radi sam)

Upute za flashanje, prvo postavljanje, Tailscale ACL, CLI, test i poznata ograničenja:
**[docs/UPUTE.md](docs/UPUTE.md)**.

Promjene po verzijama: **[CHANGELOG](CHANGELOG.md)**.

Ovaj repozitorij sadrži samo **izdanja** (firmware datoteke) i upute. Izvorni kod nije javan.

## Licenca
MeshCore Tailscale Companion © 2026 **Marinko Vrbanić** (MeshCore Hrvatska), objavljen pod
**[MIT licencom](LICENSE)**. Smiješ ga slobodno koristiti, kopirati i dijeliti, uz uvjet
da zadržiš napomenu o autorskim pravima i tekst licence.
Firmware se daje **"takav kakav jest", bez ikakvog jamstva**. Autor ne odgovara za štetu
nastalu njegovom upotrebom.

Neslužbeni projekt, nije povezan s MeshCore projektom ni s tvrtkom Tailscale Inc. MeshCore
i Tailscale pripadaju svojim vlasnicima. Komponente otvorenog koda i njihove licence:
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

---

## English
Firmware for the MeshCore companion node **Seeed XIAO ESP32-S3 + Wio-SX1262** or
**Heltec WiFi LoRa 32 V4** (V4.2 / V4.3, display unused) with
**Tailscale VPN built in**. The node joins WiFi and your tailnet by itself, so the MeshCore
app reaches it from anywhere (`100.x.x.x:5000`), with no subnet router, port forwarding
or public IP.

Recommended app: **[MeshOne Go](https://github.com/petelash/MeshOne-Go)**, a full Android
MeshCore client with Tailscale built in. Firmware and app are two halves of the same project.

Features: bilingual setup portal (access point `MC-TS-XXXX`, password `password`, plus the
tailnet/LAN with an admin password), serial CLI, signed over-the-air updates from this
repository with automatic rollback.

**Web flasher (install / update over USB): https://petelash.github.io/meshcore-tailscale-companion/** (Chrome or Edge on a computer). Choose your device (XIAO or Heltec V4) at the top of the page.

📘 **Beginner's guide (PDF):** [English](docs/MeshCore-Tailscale-Companion_MeshOne-Go_guide_EN.pdf) · [Hrvatski](docs/MeshCore-Tailscale-Companion_MeshOne-Go_upute_HR.pdf): connecting the node to the MeshOne Go app step by step, creating the Tailscale key and disabling key expiry.

📶 **Setup after flashing:** join the WiFi **`MC-TS-XXXX`**, password **`password`**, then open **http://192.168.4.1/**.

Download from **[Releases](../../releases)**: `…_merged.bin` for the first flash at `0x0` (`_XiaoS3WIO_` or `_HeltecV4_`, firmware for one board does not run on the other),
`…_ota.bin` for web upload. Full guide (Croatian): [docs/UPUTE.md](docs/UPUTE.md).

This repository holds only the **releases** and documentation. The source code is not public.

© 2026 Marinko Vrbanić, MIT licence. Provided "as is", without warranty. Unofficial; not
affiliated with MeshCore or Tailscale Inc.
