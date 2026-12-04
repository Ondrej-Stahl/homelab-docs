 VoIP ústředna: Asterisk na NixOS + stolní telefon Yealink T20P

Domácí VoIP ústředna běžící na serveru s NixOS. Dva mobilní klienti (Linphone na Androidu) a jeden stolní telefon Yealink T20P volají mezi sebou přes lokální síť.

## Cíl

- Postavit malou SIP ústřednu na vlastním serveru (bez cloudu a bez poskytovatele).
- Propojit mobily a stolní telefon, interní čísla 100, 101, 102.
- Zdokumentovat postup pro vlastní potřebu a portfolio.

## Hardware a software

| Část | Popis |
| --- | --- |
| Server | NixOS, Asterisk (PJSIP) |
| Klienti | 2× Android + Linphone (linky 100, 101) |
| Stolní telefon | Yealink SIP-T20P (linka 102), pořízený použitý |
| Síť | Domácí LAN, router s DHCP, bez VLAN |

## Topologie

```
Router ──── LAN port ──── Yealink T20P ──── PC port ──── Server (Asterisk)
                          (funguje jako switch,
                           režim Bridge, 10/100 Mb/s)
```

Server je zapojený přes vestavěný switch telefonu, protože má jen jednu síťovou kartu. Telefon provoz propouští, takže SSH a další služby serveru jedou beze změny. Nevýhody: rychlost max. 100 Mb/s a při restartu telefonu krátký výpadek spojení.

## Konfigurace Asterisku

Konfigurace je deklarativní v `configuration.nix` (`services.asterisk.confFiles`).

### PJSIP (příklad linky 102)

Každá linka má tři části: endpoint, auth a aor. Hesla v dokumentaci jsou nahrazená.

```ini
[102]
type=endpoint
context=interni
disallow=all
allow=alaw,ulaw
auth=102
aors=102
direct_media=no
rtp_symmetric=yes
force_rport=yes
rewrite_contact=yes

[102]
type=auth
auth_type=userpass
username=102
password=<HESLO>

[102]
type=aor
max_contacts=1
remove_existing=yes
```

Linky 100 a 101 mají stejnou strukturu, navíc povolují kodek Opus (Linphone ho umí, T20P ne).

### Dialplan (`extensions.conf`)

```ini
exten => 100,1,Dial(PJSIP/100,30)
exten => 101,1,Dial(PJSIP/101,30)
exten => 102,1,Dial(PJSIP/102,30)
exten => 600,1,Answer()   ; echo test
```

Po změně: `sudo nixos-rebuild switch`, potom `sudo asterisk -rx "pjsip reload"` a `sudo asterisk -rx "dialplan reload"`.

## Nastavení Yealinku T20P

Webové rozhraní telefonu, záložka **Účet → Účet 1**:

| Položka | Hodnota |
| --- | --- |
| Povolit účet | Zapnuto |
| Název, Jméno na displeji | 102 |
| Registrační jméno, Uživatelské jméno | 102 |
| Heslo | `<HESLO>` (shodné s auth v Asterisku) |
| Odchozí proxy server | **Vypnuto** |
| Přenos | UDP |
| NAT | Vypnuto |
| Adresa SIP serveru | `<IP serveru>`, port 5060 |

Doporučené další kroky na telefonu:
- Změnit výchozí heslo správce (záložka Zabezpečení).
- Vypnout automatický provisioning (Nastavení → Auto Provision).
- V routeru nastavit DHCP rezervaci, aby telefon měl stálou IP.

## Problémy, které jsem řešil

| Příznak | Příčina | Řešení |
| --- | --- | --- |
| Telefon se po zapojení pokoušel o update, v nastavení zůstala cizí adresa serveru | Použitý telefon si pamatoval konfiguraci předchozího majitele (auto provisioning) | Reset do továrního nastavení, vypnutí Auto Provision, přepsání účtu 1 |
| V telefonu zůstal účet předchozího majitele s chybou registrace | Reset nevyčistil všechna nastavení | Účet přepsán vlastním |
| Registrace nefungovala | Linka 102 ještě nebyla v Asterisku | Přidán blok endpoint, auth a aor |
| Telefon zaregistrovaný, ale hovor na 102 nešel | V dialplánu chyběl řádek pro 102 | Přidán `exten => 102,1,Dial(PJSIP/102,30)` |
| Zapnutý "odchozí proxy server" s prázdným polem | Chybné nastavení účtu | Přepnuto na Vypnuto |

## Ověření

- V telefonu: Stav → Účet 1 je "Registrován".
- V Asterisku: `sudo asterisk -rx "pjsip show endpoints"`.
- Hovory 100 ↔ 101 ↔ 102 v obou směrech a echo test na 600.

## Bezpečnost

- Telefon je starší model (poslední firmware 9.73.x), běží jen v domácí síti a není vystavený do internetu.
- Zvažuji šifrování hovorů: **WireGuard** pro přístup zvenku, případně **TLS + SRTP** (v Asterisku `media_encryption=sdes`, certifikát přes Let's Encrypt a DNS-01 u Cloudflare, bez otevřených portů).
- Hesla ke SIP účtům, IP adresy a MAC adresy nepublikuji.

## Další kroky

- Přesunout server z portu telefonu přímo na router nebo switch (1 Gb/s).
- Případně napájet telefon přes PoE (T20P má PoE 802.3af).
- Doplnit šifrování (TLS + SRTP) nebo přístup přes WireGuard.
- Doménu a e-mail řešit samostatně.
