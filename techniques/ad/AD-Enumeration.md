---
technique: "Énumération Active Directory"
os: Windows / AD
categorie: Énumération
tags: [ad, active-directory, enumeration, bloodhound, ldap]
---

> [[HOME]] · [[00-Methodologie-AD-Pentest]]
>
> Étape 2 de la kill chain AD

# Énumération Active Directory

Principe : avant d'attaquer, **cartographier** le domaine. Deux contextes — **sans credentials** (on cherche un premier compte) et **avec credentials** (on cherche le chemin vers Domain Admin).

---

## 1. Sans credentials (unauthenticated)

Objectif : récupérer des **noms d'utilisateurs**, tester des **sessions nulles**, des **mots de passe par défaut**.

```bash
# Vue d'ensemble SMB/LDAP/RPC (le couteau suisse)
enum4linux-ng -A <IP_DC>

# Sessions nulles SMB (shares, users)
smbclient -L //<IP_DC>/ -N
crackmapexec smb <IP_DC> -u '' -p ''          # null session
crackmapexec smb <IP_DC> --users              # liste users si autorisé

# LDAP anonyme (parfois ouvert)
ldapsearch -x -H ldap://<IP_DC> -b "DC=domaine,DC=local"

# Énumération d'utilisateurs via Kerberos (ne verrouille pas les comptes)
kerbrute userenum -d domaine.local --dc <IP_DC> users.txt

# RID cycling (deviner les comptes par SID)
lookupsid.py 'anonymous@<IP_DC>'
```

Ce qu'on cherche : une **liste de users** (pour spray / AS-REP roast) et des **shares lisibles** (creds qui traînent).

---

## 2. Avec credentials (authenticated)

Dès **un seul compte valide**, on passe à la vraie cartographie.

```bash
# BLOODHOUND — l'outil n°1, à faire en premier
bloodhound-python -u 'user' -p 'pass' -d domaine.local -ns <IP_DC> -c all
#   puis import des .json dans l'interface BloodHound

# Vue CrackMapExec / NetExec
crackmapexec smb <IP_DC> -u user -p pass --users --groups --shares
crackmapexec smb <range> -u user -p pass            # où suis-je admin local ? (Pwn3d!)

# Dump complet du domaine en LDAP
ldapdomaindump -u 'domaine\user' -p 'pass' <IP_DC>

# PowerView (depuis une machine Windows compromise)
Get-NetUser | select samaccountname
Get-NetGroupMember "Domain Admins"
Get-NetComputer
```

---

## Ce qu'on cherche dans BloodHound (requêtes clés)
- **Find Shortest Paths to Domain Admins** → ton objectif
- **Kerberoastable accounts** → [[Kerberos-Roasting]]
- **AS-REP Roastable users** → [[Kerberos-Roasting]]
- **Find Principals with DCSync Rights** → [[Domain-Dominance]]
- **Where am I local admin ?** → [[Lateral-Movement-PtH]]
- ACL exploitables : **GenericAll**, **WriteDACL**, **ForceChangePassword**

---

## Checklist rapide
```
[ ] enum4linux-ng -A <DC>         (sans creds)
[ ] kerbrute userenum             (liste users)
[ ] crackmapexec smb null session + spray
[ ] bloodhound-python -c all      (dès 1 compte)
[ ] shortest path to Domain Admins
[ ] SPN kerberoastables + comptes AS-REP
[ ] shares lisibles (creds, configs, scripts)
```
