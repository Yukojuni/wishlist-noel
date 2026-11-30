# Wishlist de Noël 🎁

One-page wishlist mobile-first : intro animée, portes qui tombent, fiche cadeau avec lien direct.

## Ajouter un cadeau

Tout est dans `index.html`, tableau `GIFTS` (en haut du `<script>`) :

```js
{
  id: 'casque', tag: 'Urgent', bg: '#C8321F', fg: '#FFF4E2', span: 1, rows: 1,
  name: 'Nom court (dans la case)',
  title: 'Nom complet (dans la fiche)',
  meta: 'Détails · taille · couleur', price: '99 €', envie: 5,
  quote: '« Une phrase drôle. »',
  image: 'https://…/photo.jpg',   // ou null
  url: 'https://…/produit',        // ou null si pas en ligne
  site: 'Nom du site', fine: 'Petite phrase en bas de la fiche.'
}
```

`span` = largeur (1 à 3 colonnes), `rows` = hauteur (1 ou 2).

## Mise en ligne

Hébergé sur GitHub Pages : chaque `git push` sur `main` met le site à jour en ~1 minute.
