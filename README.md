# VLAN, DHCP et routage inter-VLAN avec KVM et Open vSwitch

TP réalisé en DUT2 TR, ESP Dakar (année 2026-2027).

Trois VLAN sur un commutateur virtuel Open vSwitch. Une seule VM
assure le service DHCP et le routage entre les VLAN.

## Topologie

```
                 Hôte SAITAMA (KVM / libvirt)

                        [ VM-DHCP ]
                             |
                             | trunk 802.1Q : 10, 20, 30
                             |
                    [ Open vSwitch : ovs-lab ]
                    /        |               \
             VLAN 10      VLAN 20          VLAN 30
                /            |                 \
          [VM-CL10]      [VM-CL20]         [VM-CL30]
```

## Machines

```
+---------+------------------------------+----------------------+
| Machine | Rôle                         | Réseau               |
+---------+------------------------------+----------------------+
| SAITAMA | Hôte KVM et commutateur OVS  | ovs-lab              |
| VM-DHCP | Serveur DHCP et routeur      | trunk (10, 20, 30)   |
| VM-CL10 | Client                       | VLAN 10              |
| VM-CL20 | Client                       | VLAN 20              |
| VM-CL30 | Client                       | VLAN 30              |
+---------+------------------------------+----------------------+
```

## Plan d'adressage

```
+------+----------------+---------------+------------+--------------+
| VLAN | Usage          | Réseau        | Passerelle | Plage DHCP   |
+------+----------------+---------------+------------+--------------+
| 10   | Utilisateurs   | 10.29.10.0/24 | 10.29.10.1 | .100 à .200  |
| 20   | Administration | 10.29.20.0/24 | 10.29.20.1 | .100 à .200  |
| 30   | Serveurs       | 10.29.30.0/24 | 10.29.30.1 | .100 à .200  |
+------+----------------+---------------+------------+--------------+
```

DNS : 1.1.1.1 et 9.9.9.9. Durée du bail : 600 secondes.

## Technologies

- Ubuntu (hôte), Ubuntu Server 24.04.3 (VM)
- KVM, libvirt, Open vSwitch
- Netplan, isc-dhcp-server, tcpdump

## Vérifications

Sur l'hôte SAITAMA :

```bash
sudo ovs-vsctl show
```

Sur VM-DHCP :

```bash
ip -br addr
sudo systemctl status isc-dhcp-server
sudo cat /var/lib/dhcp/dhcpd.leases
sudo tcpdump -i enp1s0 -n -e icmp
```

Sur VM-CL10 :

```bash
ip -br addr show enp1s0
ping -c 4 10.29.20.100
tracepath -n 10.29.20.100
```

## Résultats

- Chaque client reçoit une adresse dans la plage de son VLAN.
- Les trois VLAN communiquent entre eux (TTL = 63).
- L'échange DHCP (Discover, Offer, Request, Ack) est capturé.
- Limite : pas de NAT, les clients n'ont pas accès à Internet.

## Rapport

[Voir le rapport complet](TP_VLAN_DHCP_UBUNTU_ALASSANE_POUYE.pdf)

## Auteur

**Alassane Pouye** - [@Alassane-dev-esp](https://github.com/Alassane-dev-esp)
