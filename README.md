# Template 5 — Atelier & Proximité

Site one-page **100 % statique** (HTML / CSS / JS Vanilla, zéro build) pensé pour les artisans accueillant du public à l'atelier : **garage automobile, mécanique toutes marques, entretien rapide, atelier local**.

- **Palette** : Béton clair `#F5F5F2`, blanc `#FFFFFF`, asphalte `#17181B`, rouge signal `#C62B22`.
- **Polices** : `Barlow Condensed` + `Barlow`.
- **Fonctionnalités** : bouton **Itinéraire Google Maps**, encart adresse/horaires sous le hero, tableau complet des horaires d'ouverture, galerie lightbox `<dialog>`, avis Google, formulaire prise de RDV, barre fixe mobile `Appeler` / `Itinéraire`, mentions légales auto-remplies, SEO local + JSON-LD.

## Personnalisation rapide (15 min)
1. Modifiez `site.config.js` (nom, téléphone, adresse, lien Google Maps, horaires jour par jour, services, avis, SIREN).
2. Remplacez les photos dans `images/` (`hero.jpg`, `real-1.jpg`, `real-2.jpg`).
3. Mettez à jour `<title>`, `<meta>`, `og:*` et JSON-LD dans `index.html` pour un aperçu SMS propre.
4. Renseignez `formulaire.endpoint` (Formspree / Web3Forms) pour recevoir les demandes de RDV en production.

## Déploiement Cloudflare Pages
- **Build command** : *(laisser vide)*
- **Build output directory** : `/`

> Toutes les coordonnées présentes dans ce template sont fictives (`02 40 00 00 00`, `SIREN 000 000 000`).
