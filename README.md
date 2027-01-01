# Portfolio — Michaël Bongonda

Portfolio professionnel statique de Michaël Bongonda, étudiant en génie logiciel et développeur Python à Kinshasa (RDC).

## Structure

```text
.
├── index.html
├── _config.yml
├── robots.txt
├── sitemap.xml
├── cv-michael-bongonda.pdf
├── README.md
└── assets/
    ├── css/styles.css
    ├── js/script.js
    ├── icons/logo.svg
    └── images/
        ├── og.png
        ├── repere-*.webp
        └── postbac-*.webp
```

## Choix techniques

- Une seule page HTML : `index.html`
- CSS natif, responsive et sans framework
- JavaScript natif, sans dépendance
- Ressources statiques regroupées dans `assets/`
- GitHub Pages pour l’hébergement

## Développement local

Aucune compilation n'est nécessaire. Ouvrir `index.html` dans un navigateur ou lancer :

```bash
python -m http.server
```

Puis visiter http://localhost:8000.
