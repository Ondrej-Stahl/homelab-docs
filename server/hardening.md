# Hardening serveru ondycloud

## Cíl
Zmenšit útočnou plochu domácího serveru (NixOS, Gitea a další služby) po hrozbě DoS útoku. Žádná hesla, žádný root a žádná služba veřejně na internetu. Zvenku je dostupný jen UDP port WireGuardu.

> **Stav:** politika vznikla na Ubuntu a níže je zapsaná deklarativně pro NixOS (`configuration.nix`). Podle [upgrade-logu](upgrade-log.md) zatím firewall a fail2ban po migraci nebyly potvrzené, proto je část Ověření zatím otevřená.

## Přehled

| Vrstva | Opatření | NixOS |
|---|---|---|
| SSH | jen klíče, root vypnutý, whitelist uživatelů | `services.openssh` |
| Firewall | výchozí deny, služby jen přes VPN rozhraní | `networking.firewall` |
| VPN | WireGuard (`wg0`), 3 klienti, Tailscale jako záloha | `networking.wireguard` |
| Obrana proti útokům | fail2ban s eskalací banu, SYN flood ochrana | `services.fail2ban`, `boot.kernel.sysctl` |

## Konfigurace

Všechno je v `configuration.nix`, takže se nic nenastavuje v `/etc` ručně. Po změně `sudo nixos-rebuild switch`. Změny SSH a firewallu radši nejdřív přes `sudo nixos-rebuild test`: po restartu se vrátí předchozí konfigurace, takže se při chybě nezamknu.

### SSH

```nix
services.openssh = {
  enable = true;
  openFirewall = false;          # SSH jen přes wg0, ne veřejně
  settings = {
    PasswordAuthentication = false;
    PermitRootLogin = "no";
    PubkeyAuthentication = true;
    MaxAuthTries = 3;
    LoginGraceTime = 20;
    AllowUsers = [ "ondy" "gitea" ];
    X11Forwarding = false;
  };
};
```

Každé zařízení má vlastní klíč (ed25519). NixOS generuje `/etc/ssh/sshd_config` z těchto voleb, takže problém s pořadím souborů z Ubuntu tu odpadá.

### Firewall

```nix
networking.firewall = {
  enable = true;
  allowedTCPPorts = [ ];              # z veřejné sítě nic
  allowedUDPPorts = [ 51820 ];        # WireGuard
  interfaces."wg0".allowedTCPPorts = [ 22 80 443 3000 ];   # SSH, web, Gitea jen přes VPN
  # interfaces."tailscale0".allowedTCPPorts = [ 22 80 443 3000 ];   # záloha, odstraním s Tailscalem
};
```

- Výchozí politika: příchozí **deny**, ostatní porty se zahazují
- SSH a web jen na VPN rozhraní (`wg0`)
- Jediný veřejně povolený port: `51820/udp` (WireGuard), na routeru přesměrovaný na server (viz [port-forwarding.md](../network/port-forwarding.md))
- Pravidla jsou seznam povolených portů, ne řetěz s pořadím, takže problém s pořadím pravidel z ufw tu odpadá
- Porty pro VoIP (SIP, RTP) jsou otevřené jen na LAN rozhraní, viz [voip-pbx.md](voip-pbx.md)

### VPN (WireGuard)
- Rozhraní `wg0`, síť `10.X.X.0/24`, server `10.X.X.1`
- Klienti: notebook s NixOS, telefon, notebook s Debianem
- Každý klient má vlastní pár klíčů a `AllowedIPs` omezené na jedinou adresu `/32`

```nix
networking.wireguard.interfaces.wg0 = {
  ips = [ "10.X.X.1/24" ];
  listenPort = 51820;
  privateKeyFile = "/var/lib/wireguard/private.key";   # mimo Nix store
  peers = [
    {
      # klient
      publicKey = "(veřejný klíč klienta)";
      allowedIPs = [ "10.X.X.2/32" ];
    }
  ];
};
```

### fail2ban

```nix
services.fail2ban = {
  enable = true;
  maxretry = 3;
  bantime = "1h";
  bantime-increment = {
    enable = true;
    factor = "2";
    maxtime = "168h";     # týden
  };
  jails.DEFAULT.settings.findtime = "10m";
  jails.sshd.settings = {
    enabled = true;
    maxretry = 3;
  };
};
```

Při opakování se ban zdvojnásobuje, maximálně na týden.

### Kernel (sysctl)

```nix
boot.kernel.sysctl = {
  "net.ipv4.tcp_syncookies" = 1;
  "net.ipv4.tcp_max_syn_backlog" = 2048;
};
```

## Ověření

Kontroly přímo na serveru:

```bash
sudo sshd -T | grep -Ei 'permitrootlogin|passwordauthentication|allowusers'
sudo nft list ruleset | grep -E 'dport'
sudo wg show
sudo fail2ban-client status sshd
```

Sken zvenku (mobilní hotspot, VPN vypnuté):

```bash
nmap -Pn -p 22,80,443,3000,4242 X.X.X.X
sudo nmap -Pn -sU -p 51820 X.X.X.X
nmap -6 -Pn -p 22,80,443,3000 Y::Y
```

Očekávaný výsledek:

| Cíl | Výsledek |
|---|---|
| IPv4 (router), TCP 22/80/3000/4242 | `filtered` |
| IPv4 (router), UDP 51820 | `open\|filtered` (WireGuard neodpovídá neautorizovaným) |
| IPv6 (přímo server, bez NATu), TCP 22/80/443/3000 | `filtered` (firewall) |

Stav po migraci na NixOS:
- [ ] kontroly na serveru
- [ ] sken zvenku (IPv4 i IPv6)
- [ ] přístup na server jen s klíčem WireGuardu, ověřený z mobilního hotspotu

Na Ubuntu před migrací jsem stejnou politiku ověřil skenem zvenku (ufw): TCP porty `filtered`, UDP 51820 `open|filtered`, IPv6 `filtered`, a přístup byl možný jen přes WireGuard.

## Co to chrání a co ne
- **Chrání** proti průniku: hádání hesel, skenování a útokům na služby, které zvenku nejsou vidět.
- **Nechrání** proti DDoS. Ten zahltí přípojku dřív, než pakety dorazí k firewallu. Skutečná obrana je malá viditelná plocha: WireGuard na pakety od neznámých klientů vůbec neodpovídá.

## Další kroky
- Dokončit a ověřit firewall a fail2ban po migraci na NixOS
- Odstranit Tailscale a s ním pravidlo pro `tailscale0`
- Pokročilejší firewall (zatím stačí vestavěný `networking.firewall`)

## Problémy, na které jsem narazil
Na Ubuntu, podrobně v [troubleshooting/incidents.md](../troubleshooting/incidents.md):
- konfigurace sshd se nepoužila kvůli pořadí souborů (první shoda vyhrává)
- pravidla ufw nefungovala kvůli pořadí
- vypršelý klíč Tailscale zamkl přístup, proto přechod na WireGuard
- SSH přes WireGuard nešlo kvůli chybějící adrese rozhraní
