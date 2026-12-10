# Changelog

## v1.19-tsc.0.8 (2026-12-10)
- **Ispravak rušenja:** node se povremeno rušio i sam restartao dok je Tailscale slao promet, a nakon toga se često nije uspio ponovno spojiti na tailnet. Uzrok je pronađen i ispravljen.
- **Pouzdanija veza s Tailscale koordinacijskim serverom:** veće poruke sa servera (popis uređaja, novi ključevi, nove adrese) više se ne gube. Zato node sada odmah sazna kad app promijeni ključ ili adresu.
- Node sada primijeti kad mu veza sa serverom tiho prestane raditi ili je server zatvori, pa se sam ponovno spoji. Prije je mogao ostati "spojen" na mrtvu vezu.
- **WiFi:** nakon pada i povratka WiFi-ja Tailscale se uvijek ponovno poveže na novu vezu. Ponovno spajanje na WiFi više se ne prekida svakih 10 sekundi, pa spori routeri stignu dovršiti spajanje.
- **Samooporavak:** ako Tailscale ne radi 3 minute iako ima WiFi-ja, node ponovno pokrene Tailscale. Ako ne radi ni nakon 10 minuta, ili 20 minuta nema WiFi-ja, node se sam restarta. Ako se problem ponavlja, razmak između restarta se udvostručuje (najviše 60 min). Nema restarta za vrijeme nadogradnje, kad je netko spojen na WiFi točku za postavljanje ni kad WiFi još nije postavljen.

## v1.19-tsc.0.7 (2026-12-09)
- **Ispravak veze preko Tailscalea:** kad mobitel (app) dobije novi Tailscale ključ, a zadrži istu Tailscale adresu (npr. nakon ponovne prijave u appu), node je zadržavao i stari ključ i odgovarao na njega. App se tada nije mogao spojiti (`context deadline exceeded`, u logu appa `Received packet with invalid mac1`) dok se node ne restarta. Node sada stari ključ odmah izbaci.
- Web flasher: **Nadogradi (zadrži postavke)** više ne briše čip i uz program upisuje i bootloader i tablicu particija.

## v1.19-tsc.0.6 (2026-12-09)
- **Ispravak (XIAO):** v1.19-tsc.0.5 se na XIAO-u nije pokretao kad nije spojen na računalo (punjač, power bank): čekao je USB serijsku vezu koja nikad ne dođe, pa nije bilo ni WiFi-ja ni Tailscalea. Sada se pokreće normalno i bez računala.
- Heltec V4: bez promjena u odnosu na 0.5 (samo nova oznaka verzije).

## v1.19-tsc.0.5 (2026-12-09)
- **MeshCore companion 1.19.0** kao osnova (prije 1.18.0).
- **Ispravak veze preko Tailscalea:** node sada primijeti kad mu veza prema Tailscale releju (DERP) tiho pukne (npr. kad router zaboravi vezu) i sam se ponovno spoji. Prije je app u tom slučaju javljao `context deadline exceeded` / `derp-N does not know about peer` i nije se mogao spojiti dok se node ne restarta. Ponovno spajanje na relej više ne odustaje nakon 3 pokušaja.
- Relej (DERP) je sada **Frankfurt** umjesto Dallasa: brža veza kad ide preko releja.
- Web sučelje prikazuje za koju je ploču firmware i upozori ako učitaš datoteku za drugi uređaj.
- Ako se LoRa radio ne pokrene, node i dalje upali WiFi `MC-TS-XXXX`, a portal pokaže grešku (prije se uređaj tiho zaustavio).
- Heltec V4: manja SPIFFS particija, brže prvo pokretanje.
- Web flasher: gumb **Obriši flash**; "Instaliraj" uvijek prvo obriše uređaj.

## v1.18-tsc.0.4 (2026-11-17)
- **Novo (29. 11. 2026): Heltec WiFi LoRa 32 V4** (V4.2 i V4.3, zaslon se ne koristi). Isti firmware kao za XIAO, s datotekama `_HeltecV4_`. U web flasheru prvo odaberi uređaj. Tipka za postavljanje na Heltecu je **USER/PRG** (drži 5 s dok radi).
- WiFi točka za postavljanje upaljena tipkom (5 s) ili naredbom `portal` sama se **gasi nakon 10 minuta** ako nitko nije spojen na nju. Tako stranica za postavljanje, koja na toj mreži ne traži admin lozinku, ne ostaje otvorena. Dok nije postavljen WiFi, točka ostaje uključena.

## v1.18-tsc.0.3 (2026-11-17)
- Držanje tipke **USER** na Wio pločici **5 sekundi** dok node radi pali WiFi točku za postavljanje `MC-TS-XXXX` (lozinka `password`). Ostaje uključena do restarta.
- Ispravak: serijska naredba `portal` više ne gasi pristupnu točku odmah ako je node spojen na WiFi.

## v1.18-tsc.0.2 (2026-11-17)
- Web sučelje: gumb **Skeniraj** pokraj SSID-a prikaže WiFi mreže u blizini (jačina signala, zaštita); klik odabere mrežu. Ručni upis i dalje radi.
- Jednostavna adresa po imenu: **http://<naziv>.local/** kod kuće (mDNS) i **http://<naziv>/** preko Tailscalea (MagicDNS). Naziv je ime uređaja na tailnetu, npr. "TS test" → `ts-test.local`. Isto ime vidi i router.
- Nadogradnja s GitHuba se u web sučelju prikazuje samo kad je uređaj spojen na WiFi s internetom; bez interneta ostaje ručni upload `_ota.bin`.
- Ispravak: flash datoteka za prvu instalaciju (bootloader u DIO načinu).

## v1.18-tsc.0.1 (2026-11-16) – prvo izdanje
- MeshCore companion (osnova v1.18.0) za XIAO ESP32-S3 + Wio-SX1262 preko WiFi/TCP-a (port 5000)
- Tailscale ugrađen u čvor: prijava auth ključem, automatsko ponovno spajanje nakon pada WiFi-ja
- Web sučelje HR/EN: SoftAP `MC-TS-XXXX` (captive portal) te tailnet/LAN uz admin lozinku
- Postavke: WiFi, Tailscale, naziv, lokacija, radio preseti, path hash, RX gain, multi-ACK,
  telemetrija, automatsko dodavanje kontakata, "port 5000 samo preko Tailscalea"
- Serial CLI za sve postavke
- Nadogradnja s GitHuba (potpisani firmware, stabilni i beta kanal) i ručni upload kroz portal;
  automatski povratak na staru verziju ako se nova ne spoji na WiFi u 2 minute
- Tvornički reset, uz opciju zadržavanja identiteta čvora
