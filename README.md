# TCP SYN-Flood Attack – Simulation, Analyse & Contre-mesures

Projet pratique de **sécurité réseau** réalisé dans un environnement virtualisé isolé afin d’étudier le fonctionnement d’une attaque **DoS (TCP SYN-Flood)**, d’en analyser l’impact sur un serveur web et d’évaluer les mécanismes de défense côté système d’exploitation.

> **Support complet :** la présentation détaillée avec captures d’écran et schémas est disponible dans le fichier [`tcp_syn_flood.pdf`](./tcp_syn_flood.pdf).

## 1. Objectifs du projet
- Comprendre les faiblesses liées au *Three-Way Handshake* TCP et à l’absence d’authentification native des adresses IP (IP spoofing).
- Mettre en place un environnement de test isolé (*Host-Only*) et simuler une attaque TCP SYN-Flood.
- Analyser le trafic réseau généré ainsi que le fonctionnement interne de `hping3`.
- Étudier les contre-mesures intégrées au noyau Linux (`sysctl`) et au niveau architectural (ex. NGINX).

## 2. Architecture du lab (VirtualBox 7.1.4)
Réseau local isolé (**Host-Only**) : `192.168.65.0/24`

| Machine | OS | IP | Outils / Services |
| :--- | :--- | :--- | :--- |
| **Attacker** | Kali Linux | `192.168.65.6` | `hping3`, `nmap`, `tshark` / Wireshark |
| **Serveur cible (SuA)** | Ubuntu Live Server 22.04.5 | `192.168.65.8` | Apache 2, MySQL, PHP 8, `tcpdump` / Wireshark |

## 3. Déroulement de la simulation
1. **Désactivation temporaire des protections côté serveur** via `/etc/sysctl.conf` :
   ```bash
   net.ipv4.tcp_syncookies = 0
   net.ipv4.tcp_max_syn_backlog = 8

