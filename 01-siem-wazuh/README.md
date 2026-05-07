# 🛡️ Projet 01 — SIEM & Monitoring avec Wazuh

**Statut:** ✅ Complété — Mai 2026  
**Durée:** ~1 journée  
**Difficulté:** Intermédiaire

---

## 🎯 Objectif

Déployer un SIEM centralisé Wazuh sur infrastructure réelle pour monitorer plusieurs endpoints,
détecter des vulnérabilités CVE actives, et documenter la remédiation.

---

## 🏗️ Infrastructure

```
Wazuh Server — Ubuntu 24.04 LTS (VM Proxmox 2)
    ├── Agent: Proxmox 1 (192.168.1.x) — Debian
    ├── Agent: Proxmox 2 (192.168.1.189) — Debian  
    ├── Agent: Kali Linux — VM Proxmox
    └── Agent: macOS M3 — Endpoint local

Wazuh Version: 4.14
OpenSearch Dashboard: intégré
```

---

## 📋 Étapes réalisées

### 1. Déploiement du serveur Wazuh
```bash
# Installation via script officiel (Ubuntu 24.04)
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
sudo bash ./wazuh-install.sh -a
```

### 2. Enrollment des agents
```bash
# Sur chaque endpoint
curl -s https://packages.wazuh.com/4.14/wazuh-agent-install.sh |   WAZUH_MANAGER='192.168.1.189' sudo bash
sudo systemctl enable wazuh-agent && sudo systemctl start wazuh-agent
```

### 3. Activation Vulnerability Detection
- Module SCA (Security Configuration Assessment) activé
- Vulnerability Detection configuré pour tous les agents
- Feed NVD synchronisé

---

## 📊 Résultats

| Métrique | Valeur |
|----------|--------|
| Agents actifs | 4 (Linux x3, macOS x1) |
| CVE critiques détectés | 6 |
| CVE critiques résolus | 6 |
| CVE medium détectés | 10+ |
| Uptime serveur | 99.9% |

### CVE résolus
| CVE | Sévérité | Package | Action |
|-----|----------|---------|--------|
| CVE-2026-28417 | Critical | OpenSSL | `apt upgrade openssl` |
| CVE-2025-31133 | Critical | telnetd | `apt remove telnetd` |
| *(+ 4 autres)* | Critical | divers | remédiation documentée |

---

## 📸 Screenshots

> *(Ajouter les screenshots du dashboard Wazuh ici)*
> - `screenshots/dashboard-overview.png`
> - `screenshots/agents-list.png`
> - `screenshots/vulnerability-dashboard.png`
> - `screenshots/cve-detail.png`

---

## 💡 Ce que j'ai appris

- Déploiement et configuration d'un SIEM en environnement multi-OS réel
- Gestion des agents Wazuh (enrollment, configuration, dépannage)
- Analyse et remédiation de vulnérabilités CVE critiques
- Différence entre vulnérabilités avec/sans patch disponible
- Architecture SIEM : collecte de logs, indexation OpenSearch, dashboards

---

## 🔗 Ressources utilisées

- [Documentation officielle Wazuh](https://documentation.wazuh.com)
- [NVD — National Vulnerability Database](https://nvd.nist.gov)
