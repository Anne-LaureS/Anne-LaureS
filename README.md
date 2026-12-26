<div align="center">

# 🛡️ Anne-LaureS 🌺

### ⚡ Cybersecurity & Cloud Computing

<img src="banner.svg" alt="GRC · IAM Governance · Cloud Security · SecOps" />

---

</div>

## 🧬 Operator Profile

```yaml
Operator : "Anne-LaureS"
Status: "En formation : Expertise Cybersécurité & Cloud Computing, 5ème année"
Experience: "5 ans en Cybersécurité, dont 2 ans dédiés à l'IAM"
Career_Path:
- Cheffe de projet Sécurité & Conformité
- Assistante RSSI
- Administratrice SecOps : spécialité macOS
- Attachée Sécurité Informatique : spécialiste IAM (poste actuel)
Focus_Areas:
- IAM : gouvernance des accès et des identités (recertification, SoD, JML, IGA midPoint, identités non humaines, risque par identité)
- IAM : PAM (JIT, vault, bastion) · Fédération & SSO (Okta, OIDC, SAML, MFA, AD)
- Détection & SecOps : SIEM Wazuh, réseau (pfSense/Suricata, JA3/JA4), WAF (ModSecurity/OWASP CRS), Zero Trust Okta
- Cloud Security (AWS · Azure)
- Compliance & Security Project Management
- Infrastructure as Code (Terraform, Ansible, Kubernetes, Jenkins)
Open_To: "Opportunités Cybersécurité : GRC, SecOps, IAM, Cloud Security"
```

---

## 🛠️ Featured Security Projects

### 🛡️ [AccessRisk : Identity Risk Intelligence](https://anne-laures.github.io/IAM-Governance-Roadmap/accessrisk/)

> **Quelle identité traiter en premier, pourquoi et comment réduire son risque.**
> - [Démo en ligne](https://anne-laures.github.io/IAM-Governance-Roadmap/accessrisk/) : 92 identités du lab expérimental, évaluées en croisant campagne, SoD, privilèges, mobilités et relevé AD
> - Chaque score est **expliqué** : facteurs, points, fichier source et actions recommandées ; comptes d'une même personne rapprochés
> - Cinq écrans (vue globale, classement, fiche, analyse, remédiation) : retirer, désactiver, déroger, passer en juste-à-temps : les identités critiques et élevées passent de 9 à 0, les accès de 171 à 87
> - Moteur PowerShell testé sous 5.1 et 7, résultats reproduits en CI ; [cahier de conception](https://github.com/Anne-LaureS/IAM-Governance-Roadmap/blob/main/accessrisk/CONCEPTION.md)
>
> `Identity Risk` `Risk Scoring` `SoD` `IGA` `PowerShell` `JavaScript` `Dashboard`

### 🧭 [IAM-Governance-Roadmap](https://github.com/Anne-LaureS/IAM-Governance-Roadmap)

> **Le pilotage du programme IAM, mesuré plutôt que déclaré.**
> - Roadmap en 6 phases (Visibilité → Pilotage continu), RACI et comité, pilotage par le risque (délai et décideur par niveau), chaque phase reliée à son repo
> - [Dashboard des KPI du programme en ligne](https://anne-laures.github.io/IAM-Governance-Roadmap/kpi.html) : chaque KPI recalculé depuis les sorties réelles des scripts, sans saisie
> - SoD, recertification, comptes à privilèges, sessions du bastion, MFA par criticité, identités non humaines, avec historique
> - CI sous PowerShell 5.1 et 7 : le dashboard publié doit être reproduit à l'identique depuis les autres repos
>
> `IAM Governance` `Program Management` `RACI` `KPIs` `Dashboard` `Mermaid`

### 🔑 [Okta-SSO-Debug-Lab](https://github.com/Anne-LaureS/Okta-SSO-Debug-Lab)

> **Diagnostiquer et durcir la porte d'entrée, contre un vrai tenant Okta.**
> - Debug OIDC et SAML maillon par maillon (collection Bruno), flow `private_key_jwt` rejoué chaque semaine en CI
> - MFA exigé selon la criticité, contrôlé contre les politiques réelles : 4 applications sur 5 conformes, l'écart volontaire détecté
> - Plus aucun jeton d'API super administrateur : 3 applications de service OAuth 2.0, une par usage, clé au coffre du PAM
> - Moindre privilège vérifié appel par appel (403 hors périmètre) ; inventaire des identités non humaines : 0 jeton d'API
>
> `Okta` `OIDC` `OAuth 2.0` `SAML 2.0` `MFA` `JWT/JWKS` `Least Privilege` `Bruno CLI` `GitHub Actions` `Non-Human Identities`

### 🗝️ [AD-LDAP-Bind-Debug-Lab](https://github.com/Anne-LaureS/AD-LDAP-Bind-Debug-Lab)

> **L'authentification « legacy » : le bind LDAP direct sur Active Directory, à côté du SSO.**
> - Traduit les codes AD étendus (`52e`, `533`, `701`, `773`, `775`…) en diagnostic et en remédiation
> - Runbook de 8 pannes reproductibles à la demande sur un compte jetable, testées contre un AD réel
> - Inspection de la vraie chaîne de certificats LDAPS au lieu d'un message générique
> - Tests Pester en CI (5.1 et 7) ; l'analyse statique a fait retirer un mot de passe écrit en clair
>
> `PowerShell` `Active Directory` `LDAP` `LDAPS` `Legacy Auth` `Pester`

### 🔁 [IAM-Access-Recertification](https://github.com/Anne-LaureS/IAM-Access-Recertification)

> **Fermer la boucle de la gouvernance : détecter, faire décider, révoquer, vérifier.**
> - SoD, rôles alibi, comptes dormants ; deux campagnes (177 puis 173 lignes) priorisées par risque, 39 reviewers, relances par courrier ; campagne 2 close et scellée, critiques de 4 à 0 sur AccessRisk
> - Révocations vérifiées dans un nouvel audit de l'annuaire, preuves d'audit horodatées ; comparaison avec l'IGA midPoint
> - CMDB de lab : 22 applications et 5 outils d'administration, qui héritent de la criticité de ce qu'ils administrent
> - Identités non humaines (comptes de service, coffre, applications Okta) : **2 conformes sur 11 → 7 sur 13** après remédiation
>
> `PowerShell` `IAM Governance` `SoD` `Access Recertification` `Non-Human Identities` `midPoint` `CMDB` `Docker`

### 🔄 [IAM-JML-Lifecycle](https://github.com/Anne-LaureS/IAM-JML-Lifecycle)

> **Arrivées, mobilités et départs exécutés dans l'annuaire et répercutés dans Okta.**
> - Traitement d'un export RH : accès de base par département, accès de l'ancien poste retirés, départ avec preuve horodatée
> - Micro-certification des mobilités et catalogue de provisioning par application
> - Synchronisation Okta par une application de service OAuth 2.0 au **rôle personnalisé**, limitée aux groupes des départements
> - Vérifié contre le tenant : cycle complet ✅, suppression, réinitialisation MFA et accès hors périmètre refusés (403)
>
> `PowerShell` `Active Directory` `Okta` `OAuth 2.0` `Least Privilege` `IAM Lifecycle` `Provisioning`

### ⏱️🔒 [IAM-JIT-PAM](https://github.com/Anne-LaureS/IAM-JIT-PAM)

> **Aucun privilège permanent, aucun secret partagé, aucune session d'administration sans trace.**
> - Accès **juste-à-temps** : durée, justification, approbateur ; révocation planifiée toutes les 5 minutes
> - **Coffre** AES-256 : retrait motivé et consigné, rotation qui change réellement le mot de passe dans l'AD
> - **Bastion** Apache Guacamole : Okta + MFA, mot de passe injecté depuis le coffre puis changé, session enregistrée
> - Wazuh alerte en quelques secondes sur tout RDP hors bastion et tout privilège accordé hors JIT (niveau 12)
>
> `PowerShell` `Active Directory` `PAM` `Just-In-Time Access` `Secrets Vault` `Apache Guacamole` `Session Recording` `Wazuh`

### 🔍 [LDAP-App-Role-Audit](https://github.com/Anne-LaureS/LDAP-App-Role-Audit)

> **Savoir qui a accès à quoi : la donnée source de tout le programme.**
> - Audit LDAP application → rôles → membres, groupes imbriqués compris, export CSV et inventaire des comptes
> - Chaque rôle rattaché à une famille (administration, approbation, exécution financière…) et contrôlé contre la convention de nommage
> - Alimente la recertification, le JML et le dashboard ; validé sur un AD réel, démo sur un LDAP public
> - Tests Pester en CI : ils ont révélé un tri différent entre PowerShell 5.1 et 7, corrigé (rapports identiques)
>
> `PowerShell` `LDAP` `IAM` `Access Audit` `LDAPS` `Pester`

### 🔐 [Kubernetes-Kind-HA-Lab](https://github.com/Anne-LaureS/Kubernetes-Kind-HA-Lab)

> **Un cluster qui tient la panne d'un nœud et un SIEM qui voit ce qui contourne les contrôles d'accès.**
> - KinD HA (1 control-plane + 2 workers), SSO Okta (OIDC + PKCE, oauth2-proxy), Prometheus/Grafana/Alertmanager par CI
> - Wazuh sur le contrôleur de domaine du lab IAM : RDP hors bastion, privilège hors JIT (Kerberos et NTLM testés)
> - Journal système Okta collecté par OAuth : 13 règles (jeton d'API créé, rôle accordé, MFA retiré, utilisateur supprimé…)
> - Validé sur le journal réel ; 414 alertes rejetées par l'indexer repérées et corrigées, 47 cas de test automatisés
> - Lab purple team : WAF ModSecurity/OWASP CRS devant Juice Shop, Zero Trust Okta, segmentation
>   pfSense (DMZ, proxy Squid filtré), détection Suricata JA3/JA4, alertes remontées au SIEM
>
> `Kubernetes HA` `Okta SSO` `OIDC` `PKCE` `oauth2-proxy` `Helm` `Prometheus/Grafana` `Wazuh SIEM` `WAF` `pfSense/Suricata` `Zero Trust`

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
