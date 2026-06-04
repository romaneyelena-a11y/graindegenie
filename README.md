# Réviser la 6ème — mise en ligne

Application web autonome (un seul fichier `index.html`). La progression de chaque
enfant est sauvegardée **sur son téléphone** via un prénom/code saisi au démarrage.

---

## Option A — GitHub Pages (sans terminal, le plus simple)

1. Sur github.com (compte `romaneyelena-a11y`) → **New repository**.
   Nom suggéré : `revision-6eme`. Coche **Public**. Crée le dépôt.
2. **Add file → Upload files** → glisse le fichier `index.html` → **Commit changes**.
3. **Settings → Pages** → *Build and deployment* → Source : **Deploy from a branch**
   → Branch : **main** / dossier **/(root)** → **Save**.
4. Au bout d'une minute, l'URL apparaît en haut de la page Pages, du type :
   `https://romaneyelena-a11y.github.io/revision-6eme/`

C'est cette URL que les enfants ouvrent sur leur téléphone.

---

## Option B — Vercel (terminal, ~1 min)

```bash
npm i -g vercel        # une seule fois
cd dossier-qui-contient-index.html
vercel                 # connexion, puis valider les questions par Entrée
vercel --prod          # déploiement en production → donne l'URL finale
```

Tu peux aussi connecter le dépôt GitHub de l'option A à Vercel
(**Add New → Project → Import**) : chaque mise à jour du `index.html` se redéploiera
toute seule.

---

## Sur le téléphone de l'enfant (effet « application »)

- Ouvrir l'URL dans Safari (iPhone) ou Chrome (Android).
- **Partager → Sur l'écran d'accueil** (iPhone) / menu **⋮ → Ajouter à l'écran d'accueil** (Android).
- Une icône « Révise 6ème » apparaît : elle ouvre l'app en plein écran.

## Le code / profil

- Au premier lancement : l'enfant tape son **prénom ou un code**.
- Sa progression est enregistrée **sur cet appareil** et reprise automatiquement ensuite.
- Bouton **« Changer »** en haut pour basculer entre plusieurs profils (utile si les
  enfants partagent un téléphone).

> Limite : la sauvegarde est **locale à l'appareil/navigateur**. Si un enfant change de
> téléphone, sa progression ne le suit pas. Pour une synchronisation entre appareils
> (vrai « code » partagé), il faudrait ajouter un petit back-end (ex. Upstash Redis).
