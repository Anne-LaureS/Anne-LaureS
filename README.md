<div align="center">

# 🛡️ Anne-LaureS 🌺

### ⚡ Cybersecurity & Cloud Computing

<img src="banner.svg" alt="GRC · IAM Governance · Cloud Security · SecOps" />

---

</div>

## 🧬 Operator Profile

```yaml
Operator : "Anne-LaureS"
Status: "En formation — Expertise Cybersécurité & Cloud Computing, 5ème année"
Experience: "5 ans en Cybersécurité, dont 2 ans dédiés à l'IAM"
Career_Path:
- Cheffe de projet Sécurité & Conformité
- Assistante RSSI
- Administratrice SecOps — spécialité macOS
- Attachée Sécurité Informatique — spécialiste IAM (poste actuel)
Focus_Areas:
- IAM : gouvernance des accès (recertification, SoD, JML, IGA midPoint, identités non humaines) · PAM (JIT, vault, bastion) · Fédération & SSO (Okta, OIDC, SAML, MFA, AD) · Détection (Wazuh : annuaire et journal Okta)
- Cloud Security (AWS · Azure)
- Compliance & Security Project Management
- SecOps
- Infrastructure as Code (Terraform, Ansible, Kubernetes, Jenkins)
Open_To: "Opportunités Cybersécurité — GRC, SecOps, IAM, Cloud Security"
```

---

## 🛠️ Featured Security Projects

### 🧭 [IAM-Governance-Roadmap](https://github.com/Anne-LaureS/IAM-Governance-Roadmap)

> Pilotage du programme IAM : roadmap en phases (Visibilité → Gouvernance → Automatisation → PAM →
> Authentification → Pilotage continu), RACI et comité de pilotage, chaque phase reliée au repo qui la livre.
> Un [dashboard Access Risk en ligne](https://anne-laures.github.io/IAM-Governance-Roadmap/) recalcule chaque KPI
> depuis les sorties réelles des scripts, sans saisie manuelle : SoD, recertification, comptes à privilèges,
> sessions du bastion, MFA par criticité, identités non humaines.
>
> `IAM Governance` `Program Management` `RACI` `KPIs` `Dashboard` `Mermaid`

### 🔑 [Okta-SSO-Debug-Lab](https://github.com/Anne-LaureS/Okta-SSO-Debug-Lab)

> Debug SSO OIDC et SAML de bout en bout contre un tenant Okta réel : collection Bruno qui isole chaque maillon,
> flow `private_key_jwt` rejoué en CI. MFA exigé selon la criticité des applications, contrôlé contre les
> politiques Okta ; Okta est aussi la porte d'entrée de midPoint, du bastion et de Wazuh.
> Plus aucun jeton d'API super administrateur : une application de service OAuth 2.0 par usage (lecture,
> SIEM, provisioning), aux droits minimaux, clé privée au coffre du PAM. Tests Pester en CI.
>
> `Okta` `OIDC` `OAuth 2.0` `SAML 2.0` `MFA` `JWT/JWKS` `Least Privilege` `Bruno CLI` `GitHub Actions` `Non-Human Identities`

### 🗝️ [AD-LDAP-Bind-Debug-Lab](https://github.com/Anne-LaureS/AD-LDAP-Bind-Debug-Lab)

> Pendant « legacy » d'Okta-SSO-Debug-Lab : le bind LDAP direct contre Active Directory, toujours répandu à côté
> du SSO (VPN, Wi-Fi, applications internes). Traduit les codes d'erreur AD étendus (`52e`, `533`, `701`, `773`,
> `775`…) en diagnostic lisible, avec un runbook de 8 pannes reproductibles à la demande sur un compte jetable
> (désactivé, expiré, verrouillé, LDAPS absent…), testées contre un AD réel.
> Tests Pester en CI sous Windows PowerShell 5.1 et PowerShell 7.
>
> `PowerShell` `Active Directory` `LDAP` `Legacy Auth` `Pester`

### 🔁 [IAM-Access-Recertification](https://github.com/Anne-LaureS/IAM-Access-Recertification)

> Gouvernance des accès inspirée de SailPoint : SoD, rôles alibi, comptes dormants, campagnes de recertification
> priorisées par risque, relances par courrier, révocations vérifiées dans l'annuaire, preuves d'audit.
> Comparée à un IGA, midPoint, sur le même annuaire. CMDB de lab : 21 applications et 5 outils d'administration,
> qui héritent de la criticité de ce qu'ils administrent. Revue des identités non humaines (comptes de service,
> secrets du coffre, applications Okta) : 2 conformes sur 11, puis 7 sur 13 après remédiation.
>
> `PowerShell` `IAM Governance` `SoD` `Access Recertification` `Non-Human Identities` `midPoint` `CMDB` `Docker`

### 🔄 [IAM-JML-Lifecycle](https://github.com/Anne-LaureS/IAM-JML-Lifecycle)

> Joiner/Mover/Leaver sur Active Directory à partir d'un export RH : accès de base par département, accès de
> l'ancien poste retirés à la mobilité, départ avec preuve horodatée, micro-certification des mobilités.
> Chaque évènement se synchronise vers Okta par une application de service OAuth 2.0 au rôle personnalisé :
> utilisateurs et groupes des départements seulement. Suppression, réinitialisation du mot de passe ou du MFA
> et accès hors périmètre refusés, vérifiés contre le tenant (403).
>
> `PowerShell` `Active Directory` `Okta` `OAuth 2.0` `Least Privilege` `IAM Lifecycle` `Provisioning`

### ⏱️🔒 [IAM-JIT-PAM](https://github.com/Anne-LaureS/IAM-JIT-PAM)

> PAM sur Active Directory en trois volets : accès **juste-à-temps** (durée, justification, approbateur,
> révocation automatique planifiée), **coffre de secrets** (AES-256, retrait motivé et tracé, rotation réelle
> du mot de passe AD) et **bastion** Apache Guacamole (Okta + MFA, session RDP enregistrée, mot de passe injecté
> depuis le coffre puis changé). Revue des comptes à privilèges ; Wazuh alerte sur tout RDP hors bastion et
> tout privilège accordé hors JIT.
>
> `PowerShell` `Active Directory` `PAM` `Just-In-Time Access` `Secrets Vault` `Apache Guacamole` `Session Recording` `Wazuh`

### 🔍 [LDAP-App-Role-Audit](https://github.com/Anne-LaureS/LDAP-App-Role-Audit)

> Audit LDAP « qui a accès à quoi » : application → rôles → membres (groupes imbriqués compris), export CSV,
> inventaire des comptes en lecture seule. Rattache chaque rôle à une famille (administration, approbation,
> exécution financière…) et contrôle la convention de nommage. C'est la donnée source de la recertification,
> du JML et du dashboard. Validé sur un AD réel ; tests Pester en CI, rapports identiques sous 5.1 et 7.
> Popups de connexion ou mode non interactif, démo possible sur un LDAP public.
>
> `PowerShell` `LDAP` `IAM` `Access Audit` `LDAPS` `Pester`

### 🔐 [Kubernetes-Kind-HA-Lab](https://github.com/Anne-LaureS/Kubernetes-Kind-HA-Lab)

> Cluster Kubernetes HA reproductible (KinD, 1 control-plane + 2 workers) : SSO Okta devant les services
> (OIDC + PKCE, oauth2-proxy), observabilité Prometheus/Grafana/Alertmanager provisionnée par CI, SIEM Wazuh.
> Wazuh surveille le contrôleur de domaine du lab IAM (RDP hors bastion, privilège hors JIT) et lit le journal
> système Okta par une application de service dédiée : 13 règles (jeton d'API créé, rôle accordé, MFA retiré,
> utilisateur supprimé…), testées et validées sur le journal réel.
>
> `Kubernetes HA` `Okta SSO` `OIDC` `PKCE` `oauth2-proxy` `Helm` `Prometheus/Grafana` `Wazuh SIEM` `Okta System Log` `Detection Engineering`

### 🪪 [Pipeline-DevSecOps](https://github.com/Anne-LaureS/Pipeline-DevSecOps)

> Fédération OIDC GitHub ↔ AWS sans secret permanent : deux rôles IAM aux trust policies distinctes
> (`sub` immuable en `StringEquals`, moindre privilège EC2), 4 règles EC2 qui refusent l'inconnu et
> 14 règles Rego sur trust policies et permissions, 93 tests. Faute de compte AWS, la décision d'AWS
> est **simulée** sur 10 jetons puis **recoupée par OpenBao avec de vrais jetons GitHub** en CI : ce
> test a révélé que le `sub` réel portait des identifiants numériques absents de la trust policy,
> corrigé et verrouillé par une vérification d'intention.
>
> `OIDC Federation` `IAM Trust Policy` `Least Privilege` `Policy as Code` `OpenBao` `Conftest/OPA` `Terraform`

### 🎯 [SOC-Lab-Vulnerability-Assessment](https://github.com/Anne-LaureS/SOC-Lab-Vulnerability-Assessment)

> Rapport de test d'intrusion complet (méthodologie PTES + OWASP) contre un lab Metasploitable3 :
> 11 vulnérabilités critiques (EternalBlue, BlueKeep, GhostCat, injection SQL, XSS...), chaîne
> d'exploitation de bout en bout jusqu'à l'accès SYSTEM/root, remédiations vérifiées.
>
> `PTES` `Metasploit` `Kali Linux` `CVE` `Pentest`

---

## 💻 Tech Stack & Arsenal

#### ⚡ Languages

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white)

#### ☁️ Cloud & Infrastructure

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![GitHub Actions](<https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white>)

#### 🔐 IAM & Security

![Active Directory](<https://img.shields.io/badge/Active%20Directory-0078D4?style=for-the-badge&logo=windows&logoColor=white>)
![Okta](https://img.shields.io/badge/Okta-007DC1?style=for-the-badge&logo=okta&logoColor=white)
![midPoint](https://img.shields.io/badge/midPoint-IGA-1E6FA8?style=for-the-badge)
![Apache Guacamole](https://img.shields.io/badge/Apache%20Guacamole-Bastion%20PAM-578B34?style=for-the-badge)
![SAML](https://img.shields.io/badge/SAML%202.0-MFA-0d1117?style=for-the-badge)
![Wazuh](https://img.shields.io/badge/Wazuh-SIEM-3585F9?style=for-the-badge)
![LDAP](<https://img.shields.io/badge/LDAP-IAM%20Audit-0d1117?style=for-the-badge>)
![OIDC](https://img.shields.io/badge/OIDC-Federation-0d1117?style=for-the-badge)
![OPA](<https://img.shields.io/badge/OPA%20%2F%20Rego-Policy%20as%20Code-7D9199?style=for-the-badge&logo=openpolicyagent&logoColor=white>)
![LDAPS](<https://img.shields.io/badge/LDAPS-Encrypted%20Bind-0d1117?style=for-the-badge>)

#### 🎯 Offensive Security

![Kali Linux](<https://img.shields.io/badge/Kali%20Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white>)
![Metasploit](https://img.shields.io/badge/Metasploit-2596CD?style=for-the-badge&logo=metasploit&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-0d1117?style=for-the-badge)
![PTES](https://img.shields.io/badge/PTES-0d1117?style=for-the-badge)

---

## 🏆 TryHackMe Achievements

<div align="center">

[![TryHackMe Top 1%](https://img.shields.io/badge/TryHackMe-Top_1%25_🏆-red?style=for-the-badge&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/Ann3LAu43)

| Rank | Rooms Completed | Badges Earned |
| :---: | :---: | :---: |
| 🥇 **Top 1%** (#19758) | **226** | **42** |

</div>

---

## 📡 Connect & Contact

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/annelaures/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Anne-LaureS)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-222222?style=for-the-badge&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/Ann3LAu43)

</div>
