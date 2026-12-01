---
technique: "Kerberos — AS-REP Roasting & Kerberoasting"
os: Windows / AD
categorie: Attaque de credentials
tags: [ad, active-directory, kerberos, kerberoasting, asrep]
---

> [[HOME]] · [[00-Methodologie-AD-Pentest]]
>
> Étape 3 : obtenir des credentials crackables

# Kerberos — AS-REP Roasting & Kerberoasting

Deux attaques qui exploitent le fonctionnement de Kerberos pour récupérer des **hashes crackables hors-ligne**, sans rien casser côté réseau.

---

## Rappel Kerberos (le minimum)
1. Le client demande un **TGT** au KDC (DC) → échange **AS-REQ / AS-REP** (basé sur le hash du user).
2. Avec le TGT, il demande un **TGS** pour un service → échange **TGS-REQ / TGS-REP** (basé sur le hash du compte de service).

Les deux attaques récupèrent un de ces messages chiffrés et le **cassent hors-ligne**.

---

## 1. AS-REP Roasting

**Condition :** un compte avec l'option **"Do not require Kerberos pre-authentication"** activée. Le KDC renvoie alors un **AS-REP** chiffré avec le hash du user, **sans authentification préalable** → crackable.

```bash
# Sans creds, avec une liste de users
GetNPUsers.py domaine.local/ -usersfile users.txt -no-pass -dc-ip <IP_DC>

# Avec un compte (liste tous les comptes vulnérables du domaine)
GetNPUsers.py domaine.local/user:pass -request -dc-ip <IP_DC>
```
Crack du hash `$krb5asrep$23$...` :
```bash
hashcat -m 18200 hash.txt rockyou.txt
```

---

## 2. Kerberoasting

**Condition :** un **compte de service** avec un **SPN** (ServicePrincipalName). N'importe quel user authentifié peut demander un **TGS** pour ce service → le ticket est chiffré avec le hash du compte de service → crackable. Les comptes de service ont souvent des mots de passe faibles et ne changent jamais.

```bash
# Depuis Linux (impacket), avec un compte valide
GetUserSPNs.py domaine.local/user:pass -dc-ip <IP_DC> -request

# Depuis Windows (Rubeus)
Rubeus.exe kerberoast
```
Crack du hash `$krb5tgs$23$...` :
```bash
hashcat -m 13100 hash.txt rockyou.txt
```

---

## Quand les utiliser
- **AS-REP** : tu as une **liste de users** (même sans mot de passe) → teste-la, c'est gratuit.
- **Kerberoast** : tu as **un compte valide** → cherche les SPN (BloodHound → "Kerberoastable accounts"). C'est souvent LE chemin vers un compte privilégié (comptes de service parfois Domain Admin).

## Pièges
- Le hash AS-REP et le hash Kerberoast ont des **modes hashcat différents** (18200 vs 13100) — ne les confonds pas.
- Un SPN kerberoastable ne garantit pas un mot de passe faible : si ça ne casse pas avec rockyou, passe à autre chose.

## Remédiation
- Mots de passe de comptes de service **longs et aléatoires** (25+ caractères), ou **gMSA**.
- Désactiver "Do not require pre-auth" (AS-REP).
- Surveiller les demandes de TGS anormales (event 4769).
