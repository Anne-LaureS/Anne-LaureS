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

> Le volet pilotage du programme IAM ci-dessous : roadmap en phases (Visibilité → Gouvernance →
> Automatisation → PAM → Authentification → Pilotage continu), RACI, comité de pilotage, KPIs
> calculés automatiquement à partir des sorties réelles des scripts et affichés dans un
> [dashboard Access Risk en ligne](https://anne-laures.github.io/IAM-Governance-Roadmap/) :
> SoD, campagne de recertification, comptes à privilèges, sessions du bastion, MFA par criticité
> des applications, identités non humaines. Chaque phase est reliée au repo technique qui la livre concrètement.
>
> `IAM Governance` `Program Management` `RACI` `KPIs` `Dashboard` `Mermaid`

### 🔑 [Okta-SSO-Debug-Lab](https://github.com/Anne-LaureS/Okta-SSO-Debug-Lab)

> Procédure de debug SSO de bout en bout contre un tenant Okta réel : une app OIDC
> (`client_credentials`, JWT/JWKS, `private_key_jwt`) et une app SAML 2.0 (assertions,
> bindings, signature XML), avec une collection Bruno qui automatise chaque étape de
> vérification. Le flow OIDC est rejoué automatiquement en CI (GitHub Actions) — le badge
> reflète un test qui échoue réellement si le flow casse, pas juste une affirmation. MFA exigé
> selon la criticité des applications, vérifié par script contre les politiques Okta ; Okta est
> aussi la porte d'entrée de midPoint (OIDC) et du bastion d'administration (SAML). Ses jetons d'API et
> applications de service sont inventoriés pour la revue des identités non humaines. Les scripts
> n'utilisent plus de jeton d'API super administrateur : une application de service OAuth 2.0
> (`private_key_jwt`) limitée à 4 autorisations en lecture, clé privée chiffrée au coffre du PAM,
> jeton d'une heure. Lecture des utilisateurs et écriture refusées (403), vérifié ; tests Pester en CI.
> Le journal système Okta alimente le SIEM Wazuh, par une seconde application de service dédiée.
>
> `Okta` `OIDC` `OAuth 2.0` `SAML 2.0` `MFA` `JWT/JWKS` `Least Privilege` `Bruno CLI` `GitHub Actions` `Non-Human Identities`

### 🗝️ [AD-LDAP-Bind-Debug-Lab](https://github.com/Anne-LaureS/AD-LDAP-Bind-Debug-Lab)

> Counterpart "legacy" d'Okta-SSO-Debug-Lab : debug de l'authentification par bind LDAP direct
> contre Active Directory, toujours répandue en entreprise à côté du SSO fédéré. Traduit les
> codes d'erreur AD étendus (`data 52e`, `533`, `701`, `775`...) en diagnostic humain, avec un
> runbook de 8 scénarios de panne (compte désactivé/expiré/verrouillé, bind anonyme, LDAPS non
> configuré...) reproductibles à la demande et testés pour de vrai contre un AD réel.
>
> `PowerShell` `Active Directory` `LDAP` `Legacy Auth`

### 🔁 [IAM-Access-Recertification](https://github.com/Anne-LaureS/IAM-Access-Recertification)

> Boîte à outils de gouvernance des accès IAM inspirée des campagnes de recertification type
> SailPoint : détection de violations de séparation des tâches (SoD), repérage des rôles
> "alibi" quasi-inutilisés, détection des comptes dormants, campagnes de recertification
> priorisées par score de risque, micro-certification des mobilités, relances par courrier,
> preuves d'audit horodatées et vérification des révocations dans l'annuaire. Les propriétaires
> et la criticité viennent d'une CMDB de lab (interface web et API) : les 21 applications métier et les
> 5 outils d'administration des accès (midPoint, bastion, coffre et JIT, Okta, Wazuh), qui héritent de la
> criticité la plus haute de ce qu'ils administrent et fixent ainsi le MFA exigé par Okta. Comparée à
> un outil IGA, midPoint, sur le même annuaire : campagne de certification native, révocations
> appliquées dans l'AD, connexion par Okta. Revue des identités non humaines : comptes de
> service et de test, secrets du coffre, jetons d'API et applications de service Okta, contrôlés
> (propriétaire nominatif, âge du secret, coffre, usage, droits du jeton) et recertifiés par leur
> propriétaire : 2 conformes sur 11 avant remédiation, 6 sur 12 après. Ferme la boucle sur les données produites par `LDAP-App-Role-Audit`.
>
> `PowerShell` `IAM Governance` `SoD` `Access Recertification` `Non-Human Identities` `midPoint` `CMDB` `Docker`

### 🔄 [IAM-JML-Lifecycle](https://github.com/Anne-LaureS/IAM-JML-Lifecycle)

> Automatisation Joiner/Mover/Leaver sur Active Directory : création de compte avec accès de
> base par département, mise à jour lors d'un changement de poste, désactivation complète à la
> sortie — y compris la gestion du matériel perdu/retrouvé/non rendu. Ferme le cycle de vie que
> `LDAP-App-Role-Audit` et `IAM-Access-Recertification` laissent ouvert : ces deux repos
> détectent et décident quoi faire, celui-ci exécute réellement dans l'annuaire. V2 : chaque
> événement se synchronise aussi vers Okta, testé contre un tenant réel.
>
> `PowerShell` `Active Directory` `Okta` `IAM Lifecycle` `Provisioning`

### ⏱️🔒 [IAM-JIT-PAM](https://github.com/Anne-LaureS/IAM-JIT-PAM)

> Trois volets PAM (Privileged Access Management) sur Active Directory : accès **juste-à-temps**
> (appartenance à un groupe à privilège, durée et justification obligatoires, révocation
> automatique à l'expiration), **coffre-fort de secrets** (stockage chiffré AES-256, retrait
> tracé, rotation qui change réellement le mot de passe côté AD) et **bastion d'administration**
> Apache Guacamole : connexion par Okta avec MFA, session RDP accordée juste à temps avec le mot
> de passe injecté depuis le coffre, enregistrée, puis mot de passe changé ; un contrôle vérifie
> qu'aucune connexion au contrôleur de domaine ne contourne le bastion, et le SIEM Wazuh lève une
> alerte de niveau 12 dans les secondes qui suivent toute session RDP ouverte hors bastion. Le JIT
> s'exécute avec son propre compte de service au moindre privilège : tout ajout à un groupe à privilège
> fait par un autre compte déclenche l'alerte « privilège accordé hors JIT ».
>
> `PowerShell` `Active Directory` `PAM` `Just-In-Time Access` `Secrets Vault` `Apache Guacamole` `Session Recording` `Wazuh`

### 🔍 [LDAP-App-Role-Audit](https://github.com/Anne-LaureS/LDAP-App-Role-Audit)

> Script PowerShell d'audit d'accès applicatifs via LDAP : authentification + sélection des
> applications par popups, recherche récursive application → rôles → membres, export CSV
> (nom, description, nombre et identité des membres par rôle), plus un inventaire des comptes
> en lecture seule. Testé de bout en bout contre un serveur LDAP réel avant publication.
>
> `PowerShell` `LDAP` `IAM` `Access Audit` `LDAPS`

### 🔐 [Kubernetes-Kind-HA-Lab](https://github.com/Anne-LaureS/Kubernetes-Kind-HA-Lab)

> Cluster Kubernetes HA reproductible (KinD, 1 control-plane + 2 workers) avec SSO Okta devant les
> services exposés : application OIDC dédiée (Authorization Code + PKCE, affectation par
> utilisateur, Federation Broker Mode désactivé), oauth2-proxy et ingress-nginx, session de 3 h,
> secret client en Secret Kubernetes. Autour : observabilité complète (Prometheus/Grafana/
> Alertmanager via Helm, dashboards et alertes provisionnés par API et CI), SIEM Wazuh (managers
> master + worker, indexer, TLS générés) et Elasticsearch/Metricbeat pour la santé du cluster.
> Wazuh surveille le contrôleur de domaine du lab IAM par un agent Windows : des règles de
> détection maison, testées automatiquement (Kerberos et NTLM), signalent tout accès RDP qui
> contourne le bastion d'administration (MITRE T1021.001) ou privilège accordé hors JIT. Wazuh lit aussi
> le journal système Okta, par une application de service OAuth 2.0 dédiée (`okta.logs.read` seulement,
> clé en Secret Kubernetes) : 13 règles (jeton d'API créé, rôle d'administration accordé, MFA retiré,
> secret client affiché, jeton de rafraîchissement réutilisé, utilisateur supprimé, force brute…), validées sur le journal réel.
>
> `Kubernetes HA` `Okta SSO` `OIDC` `PKCE` `oauth2-proxy` `Ingress NGINX` `Helm` `Prometheus/Grafana` `Wazuh SIEM` `Okta System Log` `Detection Engineering` `Observability`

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
