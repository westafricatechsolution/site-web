# Site West Africa Tech Solution

Quatre fichiers, aucune police ni bibliothèque chargée depuis l'extérieur : la
page s'affiche vite même sur une connexion mobile lente, et elle ne dépend
d'aucun service qui pourrait tomber.

| Fichier | Rôle |
|---|---|
| `index.html` | L'accueil : l'entreprise, ses produits, ses services, le contact. |
| `tirajou.html` | La page du produit Tirajou, avec le téléchargement. |
| `style.css` | La mise en forme, commune aux deux pages. |
| `apercu-tirajou.png` | La capture de l'écran Rapports (59 Ko). |

Pour voir le site avant de le publier, double-cliquez sur `index.html`.

## 1. Vos coordonnées

Elles sont déjà en place, aux trois endroits où elles doivent être :

- WhatsApp — `https://wa.me/221760287221`
- E-mail — `westafricatechsolution@gmail.com`
- Téléphone — `+221 76 028 72 21`

Si l'un change, cherchez-le dans `index.html` et dans `tirajou.html` : le
WhatsApp apparaît aussi en bas de la page Tirajou.

## 2. À refaire à chaque nouvelle version de Tirajou

Deux endroits, tous deux dans `tirajou.html`, marqués par le mot **VERSION** :

1. l'adresse du bouton, où `v0.1.0` et `0.1.0` deviennent le nouveau numéro ;
2. la ligne « Version 0.1.0 · 118 Mo » juste en dessous.

Si vous oubliez, le bouton sert l'ancienne version. Les ateliers qui l'ont déjà
installée recevront quand même la mise à jour automatiquement, mais les
nouveaux visiteurs téléchargeront un logiciel périmé.

Pour refaire la capture après une évolution de l'application, remplacez
`apercu-tirajou.png` en gardant le même nom.

## 3. Ajouter un produit

C'est prévu pour. Dans `index.html`, section `<!-- PRODUITS -->` :

1. copiez un bloc `<article class="produit"> … </article>` entier ;
2. changez l'étiquette, le titre, la ligne « Pour… », le texte et le lien ;
3. s'il a une image, déposez-la à côté et pointez-la ; sinon, supprimez le bloc
   `<a class="produit-image">`.

La grille est à deux colonnes et se réorganise toute seule : deux produits
tiennent aussi bien que six. Gardez en dernier la carte en pointillés « Et si le
vôtre n'y est pas encore ? » — c'est elle qui invite à vous écrire.

Chaque produit mérite ensuite sa propre page, sur le modèle de `tirajou.html` :
copiez le fichier, renommez-le, et changez le contenu. La feuille de style sert
pour toutes.

Pour ajouter un service, même chose dans la section `<!-- SERVICES -->` : un
bloc `<article>` de plus, et la grille s'ajuste.

## 4. Mise en ligne

Le site est publié depuis un dépôt Git, pas par envoi de fichiers : le service
« Site statique » de l'hébergeur va chercher les pages dans le dépôt GitHub
`westafricatechsolution/site-web` et les republie à chaque modification.

Les quatre fichiers (`index.html`, `tirajou.html`, `style.css`,
`apercu-tirajou.png`) doivent être **à la racine** de ce dépôt, pas dans un
sous-dossier.

Pour modifier le site ensuite, il suffit de changer le fichier dans le dépôt :
l'hébergeur republie tout seul. La marche à suivre complète est dans
`PUBLIER.md`, à la racine du projet.

## 5. Ce que le site ne fait pas

- **Aucun formulaire.** Les visiteurs vous joignent par WhatsApp, par téléphone
  ou par e-mail. Un formulaire demanderait un serveur, que le statique n'a pas.
- **Aucune mesure d'audience.** Pour savoir combien de visiteurs viennent, il
  faudra ajouter un outil de statistiques. Les téléchargements, eux, sont déjà
  comptés par GitHub.

## 6. Le logo

Le site utilise pour l'instant un carré bleu portant les lettres **WA**. Quand
vous aurez un vrai logo, remplacez dans les deux pages le bloc
`<span class="marque-sigle">WA</span>` par
`<img src="logo.png" alt="West Africa Tech Solution" height="38">` et déposez
`logo.png` à côté des autres fichiers.
