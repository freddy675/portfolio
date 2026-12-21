# Ton portfolio est en ligne — récap du 21 décembre

**Ton adresse publique :** https://freddy675.github.io/portfolio/
**Ton dépôt GitHub :** https://github.com/freddy675/portfolio
**Ton dossier sur ton PC :** `C:\Users\aidek\Documents\portfolio`

C'est le dossier local, pas celui de OneDrive. C'est là que sont `index.html`, `style.css`, `photo.jpg` et `README.md`.

## Le cycle à retenir pour mettre ton site à jour

Imagine GitHub comme un coffre en ligne, et ton dossier sur ton PC comme ta copie de travail.

1. Tu modifies ton code dans VS Code.
2. Tu enregistres avec `Ctrl + S`.
3. Tu regardes le résultat dans ton navigateur avec `F5`.
4. Quand c'est bon, tu envoies dans le coffre, dans le terminal de VS Code :

```
git status
git add .
git commit -m "Message qui explique ton changement"
git push
```

- `git status` : Git te montre ce qui a changé.
- `git add .` : tu mets les fichiers dans l'enveloppe. Le point veut dire « tous les fichiers du dossier ».
- `git commit -m "..."` : tu fermes l'enveloppe avec un message.
- `git push` : tu envoies l'enveloppe dans le coffre GitHub.

Après un `git push`, attends 1 à 2 minutes : GitHub Pages refabrique ton site, puis ton adresse publique affiche la nouvelle version.

## Ce que tu as appris et fait toi-même ce matin

- Créer ton dépôt GitHub `freddy675/portfolio`.
- Cloner un dépôt avec `git clone https://github.com/freddy675/portfolio.git`, par le terminal quand le bouton de VS Code buguait.
- Écrire ta première page en HTML : `<h1>` pour le grand titre, `<h2>` pour les sections, `<p>` pour les paragraphes, `<ul>` et `<li>` pour les listes, `<a href="...">` pour un lien, `<img src="...">` pour une image, `<header>` pour l'en-tête et `<section>` pour chaque carte.
- Styliser en CSS : fond sombre, titres bleus, photo ronde avec `border-radius: 50%`, centrage avec `text-align: center` et `margin: 0 auto`, cartes avec fond plus clair et coins arrondis.
- Faire trois cycles complets `git add`, `git commit`, `git push`.
- Publier ton site avec GitHub Pages, branche `main`, dossier `/ (root)`.

## Les pièges que tu as déjà su corriger

- `index.htlm` au lieu de `index.html` : les lettres comptent, renommer le fichier.
- `photo.jpg.jpeg` : double extension cachée par Windows, corrigée avec `mv photo.jpg.jpeg photo.jpg`. Si une image ne s'affiche pas et que le texte `alt` apparaît, vérifie le nom exact du fichier avec `ls`.
- `</header>` fermé trop tôt : une balise qui se ferme avant ton nom laisse ton nom en dehors de l'en-tête, donc non centré.
- Documents OneDrive contre Documents locaux : ton portfolio est dans les Documents locaux de ton PC.
- `cd document` sans le `s`, et une adresse GitHub collée sans la commande devant : PowerShell a besoin du nom exact et de la commande complète.

## La suite, quand tu voudras

- Boutons Contact et GitHub bien visibles.
- Ton e-mail ou ton LinkedIn, seulement si tu veux les afficher.
- Tes projets au fur et à mesure, à commencer par Cloud Audit Express.

Aujourd'hui, repose-toi. Demain mardi 22 décembre, on démarre ta formation : audit de 10 h à 12 h, puis Python de 16 h à 17 h 30.
