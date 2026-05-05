# Auto Shoot 2 — Page de politique de confidentialité

Page statique destinée à être hébergée sur **GitHub Pages**.
URL finale (une fois Pages activé) : `https://<ton-pseudo-github>.github.io/autoshoot2-privacy/`

## Étapes pour mettre en ligne

1. Crée un dépôt **public** sur https://github.com/new — nom suggéré : `autoshoot2-privacy`
2. Dans ce dossier, lie le dépôt distant et pousse :

   ```bash
   cd /home/dams/autoshoot2-privacy
   git add .
   git commit -m "Politique de confidentialité Auto Shoot 2"
   git remote add origin https://github.com/<ton-pseudo>/autoshoot2-privacy.git
   git push -u origin main
   ```

3. Sur GitHub : **Settings → Pages → Source : Deploy from a branch → Branch : `main` / dossier `/ (root)`** → Save
4. Attends ~1 minute, l'URL s'affichera en haut de la page Pages
5. Copie cette URL dans Google Play Console → *Détails de l'application → Politique de confidentialité*
