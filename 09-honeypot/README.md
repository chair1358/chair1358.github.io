# 🍯 Projet 09 — Honeypot SSH (Cowrie) sur VPS Cloud

**Statut:** ⏳ Planifié — Mai 2026  
**Durée estimée:** ~3-4h de déploiement + 24h de collecte  
**Difficulté:** Intermédiaire

---

## 🎯 Objectif

Déployer un honeypot SSH Cowrie sur un VPS exposé à internet pour capturer
des attaques réelles, analyser les patterns, et intégrer les alertes vers Wazuh via Tailscale.

---

## 🏗️ Architecture

```
Internet (attaquants réels)
        │
        ▼ Port 22 (Cowrie — faux SSH)
[Oracle Cloud Free Tier VPS]
  ├── Cowrie SSH Honeypot
  ├── OpenCanary (services additionnels)
  └── Wazuh Agent
        │
        │ Tailscale VPN (chiffré)
        ▼
[Proxmox 2 — 192.168.1.189]
  └── Wazuh Server (SIEM)
```

---

## 📋 Étapes de déploiement

### 1. VPS Oracle Cloud Free Tier
```
VM.Standard.A1.Flex — ARM64
4 vCPU · 24 GB RAM · Ubuntu 22.04
Gratuit pour toujours
```

### 2. Installation Cowrie
```bash
sudo apt update && sudo apt install -y python3-virtualenv libssl-dev libffi-dev git
git clone https://github.com/cowrie/cowrie /opt/cowrie
cd /opt/cowrie
virtualenv cowrie-env
source cowrie-env/bin/activate
pip install -r requirements.txt
cp etc/cowrie.cfg.dist etc/cowrie.cfg
```

### 3. Configuration
```ini
# etc/cowrie.cfg
[ssh]
listen_port = 22
hostname = ubuntu-server
```

### 4. Intégration Wazuh
```bash
# Installer agent Wazuh sur le VPS
# Pointer les logs Cowrie vers Wazuh
```

### 5. Connexion Tailscale
```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

---

## 📊 Résultats

> *(À remplir après 24h de collecte)*

| Métrique | Valeur |
|----------|--------|
| Tentatives de connexion | - |
| IPs sources uniques | - |
| Pays distincts | - |
| Top credential essayé | - |
| Malwares téléchargés | - |

### Top pays sources

> *(Carte à générer avec les logs)*

---

## 📸 Screenshots

> *(À ajouter après le lab)*

---

## 🔍 Analyse des logs

```bash
# Top IPs attaquantes
cat var/log/cowrie/cowrie.json | jq '.src_ip' | sort | uniq -c | sort -rn | head 20

# Top credentials essayés
cat var/log/cowrie/cowrie.json | jq 'select(.eventid=="cowrie.login.failed") | .username' | sort | uniq -c | sort -rn | head 20

# Commandes exécutées par les attaquants
cat var/log/cowrie/cowrie.json | jq 'select(.eventid=="cowrie.command.input") | .input'
```

---

## 💡 Ce que j'ai appris

> *(À remplir après le lab)*

---

## ⚠️ Notes de sécurité

- VPS isolé du homelab — aucune route réseau vers 192.168.1.0/24
- Tailscale utilisé uniquement pour les logs (unidirectionnel)
- VPS détruit après le projet = aucune trace permanente
