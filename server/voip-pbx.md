# VoIP ústředna: Asterisk na NixOS + stolní telefon Yealink T20P

Domácí VoIP ústředna běžící na serveru ondycloud (NixOS). Dva mobilní klienti (Linphone na Androidu) a jeden stolní telefon Yealink T20 volají mezi sebou přes lokální síť, bez externího poskytovatele a bez cloudu.

## Cíl
- Postavit malou SIP ústřednu na vlastním serveru.
- Propojit mobily a stolní telefon, interní čísla 100, 101, 102.
- Zdokumentovat postup pro vlastní potřebu a portfolio.

## Přehled

| | |
|---|---|
| Software | Asterisk, modul `pjsip`, služba `services.asterisk` |
| Linky | `100`, `101` (Android, aplikace Linphone), `102` (Yealink SIP-T20P, pořízený použitý) |
| Testovací linka | `600` (echo) |
| Dosah | jen LAN, firewall otevřený jen na LAN rozhraní |
| Porty | UDP 5060 (SIP), UDP 10000–10100 (RTP, zvuk) |
| Síť | domácí LAN, router s DHCP, bez VLAN |
| Telefon | Yealink SIP-T20P, firmware 9.73.64.3, napájení přes PoE nebo síťový adaptér |

## Zapojení do sítě
Server je zapojený přes vestavěný switch telefonu (router → telefon → server). Schéma, popis a nevýhody tohoto zapojení jsou v [network/topology.md](../network/topology.md).

## Konfigurace Asterisku
Celá konfigurace je deklarativní v `configuration.nix`. Hesla v dokumentaci jsou nahrazená.

```nix
services.asterisk = {
  enable = true;
  confFiles = {
    "rtp.conf" = ''
      [general]
      rtpstart=10000
      rtpend=10100
    '';

    "pjsip.conf" = ''
      [transport-udp]
      type=transport
      protocol=udp
      bind=0.0.0.0:5060

      [100]
      type=endpoint
      context=interni
      disallow=all
      allow=alaw,ulaw,opus
      auth=100
      aors=100
      direct_media=no
      rtp_symmetric=yes
      force_rport=yes
      rewrite_contact=yes
      [100]
      type=auth
      auth_type=userpass
      username=100
      password=ZMEN_HESLO_1
      [100]
      type=aor
      max_contacts=1
      remove_existing=yes

      [101]
      type=endpoint
      context=interni
      disallow=all
      allow=alaw,ulaw,opus
      auth=101
      aors=101
      direct_media=no
      rtp_symmetric=yes
      force_rport=yes
      rewrite_contact=yes
      [101]
      type=auth
      auth_type=userpass
      username=101
      password=ZMEN_HESLO_2
      [101]
      type=aor
      max_contacts=1
      remove_existing=yes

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
      password=ZMEN_HESLO_3
      [102]
      type=aor
      max_contacts=1
      remove_existing=yes
    '';

    "extensions.conf" = ''
      [interni]
      exten => 100,1,Dial(PJSIP/100,30)
      exten => 101,1,Dial(PJSIP/101,30)
      exten => 102,1,Dial(PJSIP/102,30)
      exten => 600,1,Answer()
       same => n,Echo()
       same => n,Hangup()
    '';
  };
};

networking.firewall.interfaces."enp2s0" = {
  allowedUDPPorts = [ 5060 ];
  allowedUDPPortRanges = [ { from = 10000; to = 10100; } ];
};
```

Každá linka má tři části: endpoint, auth a aor. Linky 100 a 101 povolují kodek Opus (Linphone ho umí), linka 102 ne, protože ho T20 neumí.

Po změně: `sudo nixos-rebuild switch`, potom `systemctl status asterisk`, případně `sudo asterisk -rx "pjsip reload"` a `sudo asterisk -rx "dialplan reload"`.

## Nastavení telefonů

### Linphone (linky 100 a 101)
V aplikaci volba "Use SIP account":

| Pole | Hodnota |
|---|---|
| Username | `100` (druhý telefon `101`) |
| Password | heslo z configu |
| Domain | IP serveru |
| Transport | UDP |

### Yealink T20P (linka 102)
Webové rozhraní telefonu, záložka **Účet → Účet 1**:

| Položka | Hodnota |
|---|---|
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

## Ověření

- V telefonu Yealink: Stav → Účet 1 je "Registrován".
- V Asterisku: `sudo asterisk -rx "pjsip show endpoints"` a `sudo asterisk -rx "pjsip show contacts"`. Všechny kontakty (100, 101, 102) jsou vidět. Stav `NonQual` je v pořádku, znamená jen, že Asterisk neposílá kontrolní pingy. Pro stav `Avail` stačí přidat do každého bloku `type=aor` řádek `qualify_frequency=30`.
- Z `100` na `600`: uslyším sám sebe (echo), tedy funguje zvuk.
- Hovory 100 ↔ 101 ↔ 102 fungují v obou směrech.
- Živý výpis při ladění: `sudo asterisk -rvvv`.

## Problémy, které jsem řešil

| Příznak | Příčina | Řešení |
|---|---|---|
| Telefon se neregistruje | špatná IP, heslo nebo firewall | kontrola `sudo nft list ruleset \| grep 5060` |
| Hovor jde, ale je ticho | zavřené RTP porty nebo izolace klientů na Wi-Fi | otevřený rozsah 10000–10100 na LAN rozhraní |
| Hovor funguje jen jedním směrem | aplikace Linphone uspaná na pozadí | vypnout úsporný režim pro aplikaci |
| Yealink se po zapojení pokoušel o update, v nastavení zůstala cizí adresa serveru | použitý telefon si pamatoval konfiguraci předchozího majitele (auto provisioning) | reset do továrního nastavení, vypnutí Auto Provision, přepsání účtu 1 |
| V telefonu zůstal účet předchozího majitele s chybou registrace | reset nevyčistil všechna nastavení | účet přepsán vlastním |
| Registrace Yealinku nefungovala | linka 102 ještě nebyla v Asterisku | přidán blok endpoint, auth a aor |
| Yealink zaregistrovaný, ale hovor na 102 nešel | v dialplánu chyběl řádek pro 102 | přidán `exten => 102,1,Dial(PJSIP/102,30)` |
| Zapnutý "odchozí proxy server" s prázdným polem | chybné nastavení účtu | přepnuto na Vypnuto |

## Bezpečnost

- Telefon je starší model (firmware 9.73.64.3), běží jen v domácí síti a není vystavený do internetu.
- Zvažuji šifrování hovorů: **WireGuard** pro přístup zvenku, případně **TLS + SRTP** (v Asterisku `media_encryption=sdes`, certifikát přes Let's Encrypt a DNS-01 u Cloudflare, bez otevřených portů).
- Hesla ke SIP účtům, IP adresy a MAC adresy nepublikuji.

## Další kroky

- Přesunout server z portu telefonu přímo na router nebo switch (1 Gb/s).
- Doplnit šifrování (TLS + SRTP) nebo přístup přes WireGuard.
- Doménu a e-mail řešit samostatně.
