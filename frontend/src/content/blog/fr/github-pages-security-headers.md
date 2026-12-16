---
title: "Headers de sécurité GitHub Pages : la solution Cloudflare"
description: "GitHub Pages ne permet pas de headers HTTP personnalisés : ce site avait un D. Comment je suis passé à A avec Cloudflare, puis à A+ sans script inline."
summary:
  - label: "Problème"
    text: "GitHub Pages ne peut pas envoyer de headers HTTP personnalisés : ce site obtenait un D sur securityheaders.com (5 headers manquants)."
  - label: "Solution"
    text: "Placer Cloudflare devant GitHub Pages et injecter les headers manquants avec une Transform Rule."
  - label: "Résultat"
    text: "Passage de D à A en environ 45 minutes, puis à A+ (115/100 sur Mozilla Observatory) une fois tous les scripts sortis du HTML."
pubDate: 2026-06-12
updatedDate: 2026-12-15
tags: ["Sécurité", "Headers HTTP", "GitHub Pages", "Cloudflare", "DNS"]
---

## Le problème

Scan de `zolenikokolo.com` sur [securityheaders.com](https://securityheaders.com) → **note D** 😓

5 headers HTTP de sécurité manquants :

| Header                    | Rôle                                                                 |
| ------------------------- | -------------------------------------------------------------------- |
| `Content-Security-Policy` | Liste blanche des sources de contenu autorisées → bloque le XSS      |
| `X-Frame-Options`         | Interdit d'afficher le site dans une iframe → anti-clickjacking      |
| `X-Content-Type-Options`  | Empêche le navigateur de "deviner" le type MIME d'un fichier         |
| `Referrer-Policy`         | Contrôle ce que le navigateur révèle aux sites visités via les liens |
| `Permissions-Policy`      | Désactive les APIs sensibles (caméra, micro, géoloc)                 |

Seul `Strict-Transport-Security` (HSTS) était présent — envoyé par GitHub.

> **La cause racine :** ces headers sont envoyés par le **serveur**, pas par le code HTML. Or **GitHub Pages ne permet pas de configurer des headers HTTP personnalisés**. Rien dans le repo n'était en cause — c'est une limitation de l'hébergeur. Quasiment tous les sites GitHub Pages ont la note D.

### Faut-il paniquer ?

Non. Ce sont des couches de **durcissement** (defense in depth). Pour un site statique sans login, sans BDD et sans entrée utilisateur, le risque réel est faible. Mais c'est une bonne occasion d'apprendre. (Côté Express/Node, le même problème se règle avec Helmet.)

## Les solutions possibles

1. **`<meta http-equiv="Content-Security-Policy">`** dans le `<head>` — gratuit mais partiel : seule la CSP fonctionne en meta, et les scanners ne lisent que les headers HTTP → la note reste D
2. **Migrer vers Netlify / Cloudflare Pages** — supportent un fichier `_headers` natif
3. ✅ **Mettre [Cloudflare](/fr/blog/what-is-cloudflare/) (gratuit) devant GitHub Pages** — solution retenue : on garde l'hébergement, Cloudflare injecte les headers au passage

## La mise en œuvre (≈ 45 min)

1. **Compte Cloudflare** (plan Free) → "Add a domain" → Cloudflare scanne et importe la zone DNS existante d'Infomaniak
2. **Vérifier les enregistrements importés** :
   - 4 records **A** → IPs GitHub Pages (`185.199.108-111.153`) + CNAME `www` → en **Proxied** (nuage orange 🟠 = le trafic passe par Cloudflare)
   - ⚠️ CNAME `autoconfig` / `autodiscover` (email Infomaniak) → en **DNS only** (nuage gris), sinon l'autoconfiguration des clients mail casse
   - MX / TXT (SPF, DMARC, domainkey) conservés → l'email continue de fonctionner
3. **Changer les nameservers chez Infomaniak** (registrar) : `ns1/ns2.infomaniak.com` → `abdullah.ns.cloudflare.com` / `khloe.ns.cloudflare.com`. Le bandeau d'avertissement d'Infomaniak est normal : sa zone DNS n'est plus utilisée, c'est le but.
4. **SSL/TLS → mode Full (strict)** ⚠️ piège classique : en "Flexible", boucle de redirection infinie avec GitHub Pages qui force déjà HTTPS
5. **Rules → Response Header Transform Rule** : une règle "All incoming requests" qui ajoute les 5 headers en "Set static" :

```text
Content-Security-Policy: default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; font-src 'self'; object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'; upgrade-insecure-requests
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
```

_Version de juin : la CSP finale est dans la mise à jour de décembre, plus bas._

## Résultat

**D → A** 🎉 (12 juin 2026)

> **Pourquoi pas A+ ?** La CSP contient `'unsafe-inline'` dans `script-src`, nécessaire pour le script d'obfuscation email inline (`is:inline`) du Footer et pour `main.js` (qu'Astro inline dans le HTML car trop petit). Le A+ est possible en remplaçant `'unsafe-inline'` par des hashes SHA-256 des scripts inline.
>
> **Décision : on reste à A.** Une CSP à hashes est fragile : l'empreinte correspond au contenu _exact_ du script, donc chaque modification du JS déployée casserait les hashes et bloquerait les scripts en prod (menu mobile, animations). Pour un portfolio, une note A robuste vaut mieux qu'un A+ qui demande une mise à jour manuelle de la règle Cloudflare à chaque déploiement. Sécurité = aussi un arbitrage avec la maintenabilité.

## Mise à jour (décembre 2026) : A+

### Un deuxième scanner, un autre verdict

Six mois plus tard, j'ai scanné le site avec [Mozilla Observatory](https://developer.mozilla.org/en-US/observatory) : **C+ (60/100)**, alors que securityheaders.com affichait toujours A. Les deux outils ne vérifient pas la même chose :

- securityheaders.com vérifie surtout que chaque header **existe** : une CSP est présente → vert
- Observatory **lit le contenu de la CSP** : `'unsafe-inline'` dans `script-src` → **−20**

Il a aussi constaté que, contrairement à ce que j'avais noté en juin, aucun header `Strict-Transport-Security` n'arrivait jusqu'aux visiteurs → **encore −20**.

### HSTS : un seul réglage

**SSL/TLS → Edge Certificates → HTTP Strict Transport Security (HSTS)**, activé avec un `max-age` de 6 mois (le minimum accepté par Observatory). J'ai laissé `includeSubDomains` et `preload` désactivés : le preload est très difficile à annuler.

### `'unsafe-inline'` : plus aucun script inline, plutôt que des hashes

Le raisonnement de juin sur les hashes tient toujours. La meilleure solution était de **ne plus avoir de script inline du tout**, pour que `script-src 'self'` suffise :

1. **`main.js`** : Astro inline les scripts plus petits que l'`assetsInlineLimit` de Vite (4 ko). À `0`, il est servi en fichier `/_astro/*.js` :

   ```js
   // astro.config.mjs
   vite: {
     build: { assetsInlineLimit: 0 },
   },
   ```

2. **Le script du formulaire de contact** était un `<script is:inline define:vars={…}>` : `define:vars` produit toujours un script inline (avec un hash différent par langue, puisque ses messages sont traduits). C'est maintenant un script Astro normal : les messages traduits sont passés dans des attributs `data-msg-*` du `<form>`, et il s'initialise sur `astro:page-load`, car avec le `ClientRouter` un script bundlé ne s'exécute qu'une fois.
3. **Un test de build** échoue si un `<script>` inline exécutable réapparaît. Les blocs JSON-LD ne posent pas de problème : ce sont des données, jamais exécutées, donc la CSP ne les bloque pas.

Effet secondaire : tant que `main.js` était inliné, la minification recollait les deux moitiés de mon adresse de contact, qui se retrouvait en clair dans 23 pages, exactement ce que le découpage devait empêcher. Ce n'est plus le cas.

### L'ordre compte

1. Déployer d'abord le code (`dev` → `main`)
2. Vérifier qu'aucune page ne contient plus de `<script>` inline
3. **Seulement ensuite**, retirer `'unsafe-inline'` de la règle Cloudflare

Dans l'autre sens, la CSP bloque les scripts encore inline : plus de menu mobile, plus de formulaire de contact.

### Surprise : les statistiques étaient bloquées

En testant la CSP stricte dans un navigateur, une seule violation est apparue : `static.cloudflareinsights.com/beacon.min.js`. Cloudflare Web Analytics injecte ce script dans chaque page… et ma CSP le bloquait, donc Web Analytics ne recevait rien. La solution : autoriser ce domaine dans `script-src`. Le script envoie ses données vers `/cdn-cgi/rum`, sur le domaine du site lui-même, que `'self'` couvre déjà : pas besoin de `connect-src`.

La CSP finale :

```text
Content-Security-Policy: default-src 'self'; script-src 'self' https://static.cloudflareinsights.com; style-src 'self' 'unsafe-inline'; img-src 'self' data:; font-src 'self'; object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'; upgrade-insecure-requests
```

`style-src` garde `'unsafe-inline'` : Observatory ne retire pas de points pour ça, et les attributs `style="--i:…"` ainsi que les view transitions en ont besoin.

**C+ → A+ : 115/100 et 12/12 tests sur Mozilla Observatory** 🎉 (15 décembre 2026)

## À retenir

- La CSP `'self'` est très stricte : **si j'ajoute une ressource externe** (CDN, analytics, iframe YouTube…), elle sera bloquée, y compris le script Web Analytics de Cloudflare → mettre à jour la règle dans Cloudflare
- Vérifier les erreurs CSP dans la console navigateur (F12) après chaque changement
- Cloudflare met les pages en cache → "Purge cache" si un déploiement ne s'affiche pas
- Utiliser plus d'un scanner : securityheaders.com vérifie que les headers existent, Mozilla Observatory lit leur contenu
- Plutôt que de hasher les scripts inline, les servir en fichiers : `script-src 'self'` ne demande alors aucun entretien à chaque déploiement

---

_Adapté de mes notes personnelles d'infrastructure, rédigées juste après la correction des headers de sécurité de ce site._
