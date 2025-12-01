# 🍕 Le Neuf Trois - Site Web Restaurant

Site web moderne et responsive pour le restaurant **Le Neuf Trois**, spécialisé dans les pizzas artisanales, sandwichs tunisiens et plats orientaux.

## 📋 Table des matières

- [Aperçu](#aperçu)
- [Fonctionnalités](#fonctionnalités)
- [Technologies utilisées](#technologies-utilisées)
- [Structure du projet](#structure-du-projet)
- [Installation](#installation)
- [Pages disponibles](#pages-disponibles)
- [Responsive Design](#responsive-design)
- [Personnalisation](#personnalisation)
- [Contact](#contact)

## 🎯 Aperçu

Site vitrine élégant avec design luxueux noir et doré, optimisé pour tous les appareils (mobile, tablette, desktop). Interface intuitive permettant aux clients de consulter les menus et commander facilement.

## ✨ Fonctionnalités

- ✅ **Design 100% Responsive** - S'adapte à toutes les tailles d'écran
- ✅ **Navigation fluide** entre les différents menus
- ✅ **Cartes produits animées** avec effet hover
- ✅ **Footer complet** avec réseaux sociaux et contact
- ✅ **Performance optimisée** avec CSS moderne (clamp, flexbox, grid)
- ✅ **Accessibilité** - Support tactile et clavier
- ✅ **Safe Area** - Compatible avec encoches iPhone/Android

## 🛠️ Technologies utilisées

- **HTML5** - Structure sémantique
- **CSS3** - Styling moderne avec:
  - `clamp()` pour tailles fluides
  - CSS Grid & Flexbox
  - Transitions & animations
  - Media queries
- **Google Fonts** - Typographies premium (Cinzel Decorative, Playfair Display, Poppins)
- **SVG** - Icônes vectorielles

## 📁 Structure du projet

```
le-neuf-trois/
│
├── index.html              # Page d'accueil
├── style.css               # Styles globaux
│
├── menu.html               # Menu Pizzas
├── bageutte.html          # Menu Baguettes
├── sandwitch.html         # Menu Sandwichs
├── libanais.html          # Menu Libanais
├── plats.html             # Menu Plats chauds
├── specialité.html        # Menu Fast-food
├── supplément.html        # Menu Suppléments
├── boisson.html           # Menu Boissons (à créer)
├── makloub.html           # Menu Makloub (à créer)
│
├── image/                 # Dossier images
│   ├── logoo.png          # Logo restaurant
│   ├── *.jpg/jpeg         # Photos produits
│   └── *.png              # Icônes réseaux sociaux
│
└── README.md              # Documentation
```

## 🚀 Installation

### Méthode 1 : Utilisation locale

1. **Télécharger** tous les fichiers dans un dossier
2. **Vérifier** que le dossier `image/` contient toutes les images
3. **Ouvrir** `index.html` avec un navigateur web

### Méthode 2 : Hébergement web

1. Uploader tous les fichiers sur votre serveur
2. Accéder à `https://votre-domaine.com/index.html`

### Méthode 3 : GitHub Pages (gratuit)

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/votre-username/le-neuf-trois.git
git push -u origin main
```

Puis activer GitHub Pages dans les paramètres du repository.

## 📱 Pages disponibles

| Page | Fichier | Description |
|------|---------|-------------|
| Accueil | `index.html` | Page principale avec toutes les catégories |
| Pizzas | `menu.html` | 5 variétés de pizzas (S/M/L) |
| Baguettes | `bageutte.html` | 3 types de baguettes farcies |
| Sandwichs | `sandwitch.html` | 4 sandwichs pain traditionnel |
| Libanais | `libanais.html` | 4 spécialités libanaises |
| Plats chauds | `plats.html` | 4 plats complets |
| Fast-food | `specialité.html` | 5 spécialités (tacos, panini...) |
| Suppléments | `supplément.html` | 6 options d'ajouts |

## 📐 Responsive Design

### Breakpoints utilisés

```css
/* Mobile First - Base */
Tout appareil : clamp() pour tailles fluides

/* Tablet */
@media (min-width: 768px) {
  - Cards horizontales
  - Padding augmenté
  - Texte aligné à gauche
}

/* Desktop */
@media (min-width: 1200px) {
  - 3 colonnes grid
  - Tailles maximales
}
```

### Tests recommandés

- ✅ iPhone SE (375px)
- ✅ iPhone 12/13/14 (390px)
- ✅ iPad (768px)
- ✅ Desktop HD (1920px)
- ✅ 4K (2560px)

## 🎨 Personnalisation

### Changer les couleurs

Dans chaque fichier HTML, modifier les variables CSS :

```css
/* Couleur or principal */
#ffd700 → votre couleur

/* Couleur or foncé */
#b8860b → votre couleur

/* Fond noir */
#000000 → votre couleur
```

### Modifier les prix

Chercher dans chaque fichier `.html` :

```html
<span>PRIX DT</span>
```

### Ajouter une nouvelle page menu

1. Dupliquer `menu.html`
2. Renommer (ex: `boisson.html`)
3. Modifier le contenu des cards
4. Ajouter le lien dans `index.html`

### Changer les images

1. Remplacer les fichiers dans `/image/`
2. Garder les mêmes noms OU
3. Mettre à jour les chemins dans le HTML :

```html
<img src="image/nouveau-nom.jpg" alt="Description">
```

## 📞 Contact

**Le Neuf Trois**
- 📱 Téléphone : 93 016 099 / 26 399 255
- 📍 Localisation : Tunisie (93)
- 🌐 WhatsApp : [+216 93 016 099](https://wa.me/21693016099)

### Réseaux sociaux

- [TikTok](https://www.tiktok.com/@leneuftrois____)
- [Facebook](https://www.facebook.com/share/1GpMBPKE98/)
- [Instagram](https://www.instagram.com/pizza_93__________)

## 🔧 Maintenance

### Mise à jour des menus

1. Ouvrir le fichier `.html` concerné
2. Modifier le contenu des cards
3. Sauvegarder et tester

### Ajout de nouveaux plats

```html
<div class="card highlight">
  <img src="image/nouveau-plat.jpg" alt="Nom" class="pizza-img">
  <div class="info">
    <h3>NOM DU PLAT</h3>
    <div class="sizes">
      <div>PRIX <span>XX DT</span></div>
    </div>
    <p class="description">Description du plat...</p>
  </div>
</div>
```

## 📊 Performance

- ⚡ **Chargement rapide** : CSS inline, pas de frameworks lourds
- 🎯 **SEO-friendly** : Structure HTML sémantique
- ♿ **Accessible** : Contraste élevé, textes lisibles
- 📱 **Mobile-first** : Optimisé pour smartphones

## 🐛 Résolution de problèmes

### Les images ne s'affichent pas

- Vérifier que le dossier `image/` est au même niveau que les fichiers HTML
- Vérifier l'orthographe des noms de fichiers (sensible à la casse)

### Le design est cassé sur mobile

- Vérifier la balise viewport dans `<head>` :
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

### Les liens ne fonctionnent pas

- Vérifier que tous les fichiers `.html` existent
- Respecter la casse des noms de fichiers

## 📝 Licence

© 2025 Le Neuf Trois - Tous droits réservés

---

**Développé avec ❤️ pour Le Neuf Trois**

Pour toute question technique : Consulter la documentation ou contacter l'équipe de développement.
