# MK Concept — site vitrine

Salon de coiffure mixte, barbier et head spa, 235 rue de Paris, 59500 Douai.

Site statique d'une seule page (`index.html`, CSS et JS intégrés), sans framework ni étape de build.

```
python3 -m http.server 8000   # puis http://localhost:8000
```

## L'idée
Même construction que le site du Carré d'Hair (refonte POLOW), en version épurée noir et or : hero avec une vraie vidéo du salon dans une arche, prestations en liste, galerie de vraies photos, 5 vidéos du salon, tarifs, appel à réserver, questions fréquentes, contact. La réservation passe par Planity. Polices auto-hébergées : Fraunces (titres) et DM Sans (texte), dans `assets/fonts`.

## Structure
- `index.html` : contenu, styles, script, SEO, Open Graph, Schema.org `HairSalon` (avec catalogue de prix) et `FAQPage`
- `mentions-legales.html`, `404.html`
- `assets/img` : vraies photos (`*.webp` + version `-480.webp` pour mobile), logo, icônes, image de partage `og.jpg`
- `assets/video` : vidéos du salon (MP4 720p sans son) et leurs images d'attente (`.webp`). Elles ne se chargent qu'à l'écran.
- Le plan Google Maps ne se charge qu'au clic sur « Afficher le plan » (plus rapide, pas de cookie Google par défaut).

## Sources des informations (vérifiées le 20/11/2026)
- Horaires, tarifs, prix du head spa, note (4,9 sur 410 avis) : page Planity du salon.
- Téléphone `06 28 50 60 98` : donné par Paul le 19/12/2026 (remplace le 03 27 08 07 81 de PagesJaunes).
- Forme juridique (SARL), SIREN et SIRET : PagesJaunes.
- Accord pour les photos de clientes : donné par le salon (20/11/2026).

## À compléter avant mise en ligne
- **Équipe** : Christophe a quitté le salon le 16/12/2026, il n'apparaît plus nulle part. Pas de section équipe pour l'instant.
- **Prix du barbier** : donnés par le salon le 19/12/2026 (barbe 11 €, taille et tracé 16 €, rasage à l'ancienne 25 €).
- **Capital social** : à ajouter dans les mentions légales.
- **Domaine** : `mkconcept-douai.fr` est un nom provisoire (canonical, OG, JSON-LD, sitemap).

## Déploiement (Vercel)
Projet statique, sans build : importer le dépôt, Framework Preset « Other », déployer. Chaque push redéploie.

`vercel.json` envoie un en-tête `X-Robots-Tag: noindex` tant que le site est en préversion. **Retirer ce bloc à la mise en ligne**, sinon Google n'indexera pas le site.

## Référencement (SEO local)
Fait dans le code : titre, description et H1 avec « coiffeur barbier Douai », Schema.org `HairSalon` (adresse, horaires, téléphone, note Planity, prix) et `FAQPage`, questions fréquentes, textes alternatifs des images, `robots.txt`, `sitemap.xml`, page 404. Lighthouse en local (18/12/2026) : performance 95, accessibilité 100, bonnes pratiques 100, SEO 100.

À faire au lancement :
1. **Nom de domaine** : brancher le vrai domaine sur Vercel, puis remplacer l'adresse provisoire partout en une commande :
   `grep -rl 'mkconcept-douai.fr' . | xargs sed -i 's#www.mkconcept-douai.fr#www.VRAI-DOMAINE.fr#g'`
2. **Retirer `noindex`** dans `vercel.json` (bloc `X-Robots-Tag`), et décommenter la ligne `Sitemap:` de `robots.txt`.
3. Déclarer le site dans Google Search Console et envoyer le sitemap.
4. **Fiche Google Business Profile** : la compléter à fond (catégorie, horaires, photos, lien vers le site, réponses aux avis). Pour une recherche « coiffeur Douai », la fiche pèse plus que le site.
5. Même nom, adresse et téléphone partout (Google, Planity, Facebook, Instagram, PagesJaunes).
