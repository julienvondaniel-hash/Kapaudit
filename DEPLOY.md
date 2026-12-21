# Kapaudit — Déploiement (100 % client, sans backend)

Kapaudit est un **générateur d'audits patrimoniaux entièrement côté navigateur** :
la saisie, les calculs, la génération du **PowerPoint (.pptx)** et du livret imprimable
se font localement, sans serveur. **Aucune dépendance** à Supabase, Vercel ou Stripe.

- **Données** : enregistrées dans le **navigateur** (localStorage) + **export / import JSON**
  (boutons dans l'app). Rien n'est envoyé sur Internet.
- **Aucun compte, aucun paiement, aucune base de données.**
- **Marque blanche** : logo et mentions du cabinet portés par les documents générés.

## Contenu du dépôt

| Élément | Rôle |
|---|---|
| `docs/index.html` | page de l'application |
| `docs/css/` | styles |
| `docs/js/` | logique : `app.js`, `hexa-brand/compute/content/form/print/slides/succession.js`, `logo-data.js` |
| `build_standalone.py` | fabrique un **fichier HTML autonome** unique (tout inliné) |
| `README.md` | présentation |

> Seule ressource externe : la bibliothèque **PptxGenJS**, chargée depuis un CDN
> (jsdelivr, repli unpkg). Pour un usage **100 % hors-ligne**, la vendoriser localement.

## Déployer — 3 options

### A. GitHub Pages (recommandé, gratuit)
1. Repo → **Settings → Pages**.
2. **Source : Deploy from a branch** → branche `main`, dossier **`/docs`** → **Save**.
3. Site publié sur `https://<utilisateur>.github.io/Kapaudit/` sous quelques minutes.

### B. Hébergement statique (Netlify, Cloudflare Pages, OVH, serveur web…)
Publier le **contenu du dossier `docs/`** à la racine du site. Aucune configuration
serveur ni variable d'environnement.

### C. Fichier autonome (sans aucun serveur)
```bash
python build_standalone.py
```
Produit un **seul fichier `.html`** (styles + scripts inlinés) que l'on ouvre directement
dans un navigateur ou que l'on distribue (clé USB, e-mail, intranet).

## Utilisation
- **Charger l'exemple** : jeu de démonstration « Monsieur et Madame X ».
- **Vider le dossier** : repartir d'un dossier vierge.
- **Exporter / Importer (JSON)** : sauvegarder un dossier dans un fichier et le recharger
  (autre machine, archivage, partage).
- **Générer** : télécharge la présentation **.pptx**. **Livret** : aperçu imprimable
  (PDF via l'impression du navigateur).

## Vérifier qu'il n'y a aucun backend
**DevTools → onglet Réseau**, puis utiliser l'app : aucune requête vers `supabase.co`,
Stripe ou une API `/api/…`. Tout est local.

## Confidentialité
Les données saisies **restent dans le navigateur** (localStorage) et dans les fichiers JSON
exportés. Pour effacer : bouton **Vider le dossier**, ou vider les données de site du
navigateur.
