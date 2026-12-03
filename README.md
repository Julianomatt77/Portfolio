# Portfolio de Julien MARTIN

Site portfolio de Julien MARTIN, développeur web full-stack (Angular, React, Symfony, PHP) basé à Montpellier.

🌐 **Site en ligne** : [www.martin-julien-dev.fr](https://www.martin-julien-dev.fr)

## Contenu du site

Page unique composée de :

- **Présentation** : parcours et positionnement
- **Projets** : applications personnelles (Jobby, Mon déménagement, Devis Generator, Moto Manager, Compty, Batchy…)
- **Expérience professionnelle**
- **Compétences / technologies**
- **Contact**

## Technologies

- HTML5 sémantique, CSS (SCSS), JavaScript vanilla
- [Bootstrap 5.2](https://getbootstrap.com/) et Bootstrap Icons
- [AOS](https://michalsnik.github.io/aos/) pour les animations au défilement
- Google Analytics (GA4)

## Structure du projet

```
.
├── index.html        # Page unique du site
├── robots.txt
├── sitemap.xml
└── assets/
    ├── css/          # style.scss (source), style.css (compilé), glitch.css
    ├── js/           # main.js
    ├── images/
    ├── font/         # Bootstrap Icons
    ├── bootstrap-5.2.0-dist/
    └── aos-master/
```

## Lancer le site en local

Aucune étape de build n'est nécessaire pour le HTML. Depuis la racine du projet :

```bash
python3 -m http.server 8000
```

Puis ouvrir <http://localhost:8000>.

### Modifier les styles

Les styles sont écrits en SCSS et à compiler en CSS (adapter les chemins à ton arborescence) :

```bash
sass assets/css/style.scss assets/css/style.css --watch
```

## SEO

- Balises `title`, `description`, Open Graph et Twitter Card renseignées
- Données structurées JSON-LD (`ProfessionalService` et `Person`)
- `sitemap.xml` et `robots.txt` à la racine

Penser à mettre à jour la date `lastmod` du `sitemap.xml` à chaque modification du contenu.

## Contact

📧 [contact@martin-julien-dev.fr](mailto:contact@martin-julien-dev.fr)
🔗 [LinkedIn](https://www.linkedin.com/in/julien-martin-8b484954/) · [GitHub](https://github.com/Julianomatt77)

## Licence

© 2026 Julien MARTIN, tous droits réservés.