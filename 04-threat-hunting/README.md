# 🔎 Projet 04 — Threat Hunting avec Wazuh & MITRE ATT&CK

**Statut:** ⏳ Planifié — Mai 2026  
**Durée estimée:** ~4-6h  
**Difficulté:** Intermédiaire-Avancé

---

## 🎯 Objectif

Simuler des attaques depuis Kali Linux, les détecter proactivement dans Wazuh,
et mapper chaque technique sur le framework MITRE ATT&CK.

---

## 🏗️ Infrastructure

```
Kali Linux (attaquant) ──→ Proxmox 2 / macOS (cibles)
                                    ↓ logs
                            Wazuh Server (détection)
                                    ↓
                        MITRE ATT&CK Navigator (mapping)
```

---

## 📋 Étapes planifiées

### Phase 1 — Reconnaissance (TA0043)
```bash
# T1046 — Network Service Discovery
nmap -sV -p- 192.168.1.0/24

# T1018 — Remote System Discovery  
nmap -sn 192.168.1.0/24
```

### Phase 2 — Accès initial (TA0001)
```bash
# T1110.001 — Brute Force SSH
hydra -l root -P /usr/share/wordlists/rockyou.txt ssh://192.168.1.x
```

### Phase 3 — Détection dans Wazuh
- Observer les alertes générées en temps réel
- Identifier les règles Wazuh déclenchées (Rule IDs)
- Capturer les événements dans le dashboard

### Phase 4 — Mapping MITRE ATT&CK
- Documenter chaque technique détectée avec son ID ATT&CK
- Créer une layer ATT&CK Navigator avec les techniques observées

---

## 📊 Résultats

> *(À remplir après le lab)*

| Technique MITRE | ID | Détecté par Wazuh | Rule ID |
|-----------------|----|--------------------|---------|
| Network Scanning | T1046 | ✅ | - |
| SSH Brute Force | T1110.001 | ✅ | - |
| ... | ... | ... | ... |

---

## 📸 Screenshots

> *(À ajouter après le lab)*

---

## 💡 Ce que j'ai appris

> *(À remplir après le lab)*
