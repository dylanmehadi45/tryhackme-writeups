---
technique: "Broken Access Control & IDOR"
os: Web
categorie: Contrôle d'accès
tags: [web, idor, access-control, privilege-escalation]
---

> [[HOME]] · [[00-Methodologie-Web-Pentest]]

# Broken Access Control & IDOR

Principe : accéder à des ressources ou fonctions **qui ne devraient pas nous être autorisées**, parce que l'appli ne vérifie pas correctement les droits. L'**IDOR** (Insecure Direct Object Reference) en est la forme la plus courante.

---

## 1. IDOR — détection
Un identifiant d'objet est exposé et **modifiable** sans contrôle d'autorisation :
```
/profile?id=1001        → change en 1002, 1000...  (compte d'un autre user)
/invoice/4521.pdf       → 4520, 4522...
/api/user/5/details     → /api/user/6/details
```
Signes : des **IDs prévisibles** (incrémentaux) dans URL, paramètres, corps JSON, cookies.

Tester efficacement : crée **2 comptes**, et avec la session du compte A essaie d'accéder aux ressources du compte B (change juste l'ID).

---

## 2. Escalade de privilèges par contrôle d'accès
- **Forced browsing** : accéder directement à une page admin sans y être autorisé :
  ```
  /admin   /admin/dashboard   /manage/users
  ```
  (gobuster aide à les trouver — [[00-Methodologie-Web-Pentest]])
- **Manipulation de rôle** : paramètre/cookie/JSON `role=user` → `role=admin`, `isAdmin=false` → `true`
- **Mass assignment** : ajouter un champ non prévu dans une requête (`"admin":true`)
- **Changement de méthode HTTP** : une action bloquée en GET passe parfois en POST/PUT (ou inversement)

---

## 3. Exemples typiques en examen
```
# Lire la facture / le profil d'un autre
GET /account?user_id=2

# Reset le mot de passe d'un autre (IDOR sur l'endpoint)
POST /reset {"user_id": 1, "new_password": "pwned"}

# Accès à un endpoint admin sans rôle
GET /api/admin/users
```

---

## Méthode
1. Repère tous les **identifiants d'objets** (Burp aide à les lister).
2. Pour chaque, **incrémente/décrémente** ou substitue, avec une session **moins privilégiée**.
3. Teste l'accès direct aux **fonctions sensibles** (admin, suppression, reset).

## Pièges
- Certains IDs sont des **UUID/hash** → l'IDOR brut ne marche pas, mais cherche s'ils **fuient** ailleurs (listing, réponse JSON).
- Vérifie bien que l'accès réussit **avec la session de l'autre compte**, pas juste parce que tu es admin.

## Remédiation
- Vérification d'autorisation **côté serveur** sur chaque objet (l'utilisateur possède-t-il la ressource ?).
- Références indirectes (ID mappés à la session), contrôle de rôle centralisé.
