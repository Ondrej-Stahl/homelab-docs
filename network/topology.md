# Topologie sítě

## Cíl
Přehled, jak spolu zařízení komunikují a jak se z internetu dostanu na server. Adresy jsou záměrně zobecněné.

## Diagram

```mermaid
flowchart LR
    subgraph NET["Internet"]
        PHONE["Telefon<br/>WireGuard klient"]
        AWAY["Notebook mimo domov<br/>WireGuard klient"]
    end

    ISP["Poskytovatel připojení"]
    ROUTER["Domácí router<br/>NAT, forward UDP 51820"]

    subgraph LAN["Domácí síť 192.168.X.0/24"]
        YEALINK["Yealink T20P, linka 102<br/>stolní telefon + switch, režim Bridge"]
        SERVER["ondycloud<br/>NixOS<br/>WireGuard server 10.X.X.1<br/>Asterisk"]
        NIXOS["Notebook NixOS<br/>10.X.X.2"]
        DEBIAN["Notebook Debian<br/>10.X.X.4"]
        ANDROID["2× Android, Linphone<br/>linky 100 a 101"]
    end

    PHONE -- "UDP 51820" --> ISP
    AWAY -- "UDP 51820" --> ISP
    ISP --> ROUTER
    ROUTER -- "forward" --> YEALINK
    YEALINK -- "PC port, provoz propouští" --> SERVER
    ANDROID -. "SIP a RTP, jen LAN" .-> SERVER
    NIXOS -. "LAN a VPN" .-> SERVER
    DEBIAN -. "LAN a VPN" .-> SERVER
```

## Popis
- **Hvězdicová VPN:** server je střed, klienti (notebooky, telefon) se k němu připojují přes WireGuard (`10.X.X.0/24`). Detaily v [wireguard.md](wireguard.md).
- **Jediný vstup zvenku:** UDP 51820 na routeru, přesměrovaný na server. Viz [port-forwarding.md](port-forwarding.md).
- **Služby jen přes VPN:** SSH, Gitea a Nextcloud jsou dostupné z rozhraní `wg0`, z veřejné sítě ne. Viz [hardening.md](../server/hardening.md).
- **Yealink T20P před serverem:** server má jen jednu síťovou kartu, proto je zapojený přes vestavěný switch stolního telefonu (router → LAN port telefonu, PC port telefonu → server). Telefon v režimu Bridge provoz propouští, takže SSH, WireGuard i ostatní služby fungují beze změny. Nevýhody: rychlost nejvýš 100 Mb/s a při restartu telefonu krátký výpadek spojení se serverem. Nastavení telefonu je v [voip-asterisk-yealink-t20p.md](../server/voip-asterisk-yealink-t20p.md).
- **VoIP jen v LAN:** telefony (dva Androidy s Linphone, linky 100 a 101, a Yealink, linka 102) se registrují přímo k Asterisku na serveru. SIP a RTP jsou otevřené jen na LAN rozhraní, viz [voip-pbx.md](../server/voip-pbx.md).
- **Doma:** notebooky se k serveru připojují i přes veřejnou adresu routeru (hairpin NAT), takže jdou stejnou cestou jako klient zvenku.
- **Záloha přístupu:** Tailscale zatím zůstává jako druhá cesta na server, než ho odstraním.

## Toky

| Odkud | Kam | Protokol | Poznámka |
|---|---|---|---|
| Klient mimo domov | router (veřejná adresa) | UDP 51820 | jediný otevřený port |
| Router | server | UDP 51820 | port forward |
| Klient ve VPN | server | TCP 22, 80, 443, 3000 | jen přes `wg0` |
| Telefony v LAN (100, 101, 102) | server | UDP 5060 (SIP) | jen LAN |
| Telefony v LAN | server | UDP 10000–10100 (RTP) | zvuk hovorů, jen LAN |
| Internet | server (ostatní porty) | cokoli jiného | zahozeno (router, ufw) |
