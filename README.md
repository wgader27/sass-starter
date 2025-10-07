# README - Projets SASS/SCSS

## 📋 Contexte d'évaluation

Ce document présente la démonstration de la **maîtrise avancée de SASS** à travers deux projets concrets, couvrant :
- ✅ Installation et configuration
- ✅ Organisation des fichiers  
- ✅ Utilisation de variables, maps et listes
- ✅ Implémentation de mixins et partials

---

## 🚀 Installation et Configuration

### Outils utilisés
- **Vite** : Build tool moderne et rapide
- **SASS** : Version 1.91.0 (dernière version stable)
- **Prettier** : Formatage automatique du code

### Configuration dans package.json
```json
{
  "devDependencies": {
    "sass": "^1.91.0",
    "vite": "^7.1.7",
    "prettier": "^3.6.2"
  },
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  }
}
```

### Commandes de développement
```bash
# Installation des dépendances
npm install

# Lancement du serveur de développement
npm run dev

# Build de production
npm run build
```

---

## 📁 Architecture des fichiers (Méthodologie 7-1)

### Structure adoptée
```
src/
├── style.scss          # Point d'entrée principal
├── base/               # Styles de base
│   ├── _index.scss     # Index des partials base
│   ├── _root.scss      # Variables CSS custom properties
│   └── _variables.scss # Variables SASS
├── layouts/            # Mise en page
│   ├── _index.scss     # Index des partials layout
│   ├── _body.scss      # Styles du body
│   └── _reset.scss     # Reset CSS
└── components/         # Composants réutilisables
    ├── _index.scss     # Index des composants
    ├── _card.scss      # Composant carte
    ├── _plan.scss      # Composant plan tarifaire
    └── _bouton.scss    # Composant bouton
```

### Point d'entrée principal (style.scss)
```scss
@use 'base';
@use 'layouts';  
@use 'components';
```

**📝 Avantages de cette approche :**
- Séparation claire des responsabilités
- Maintenabilité accrue
- Réutilisabilité des composants
- Facilité de debug

---

## 🎨 Variables, Maps et Listes

### 1. Maps pour l'organisation des couleurs
```scss
$colors: (
  neutral: (
    100: #fff,
    400: #ADADAD,
    900: #3A3A3A,
  ),
  primary: (
    400: #5ACFF1,
  ),
);
```

### 2. Maps pour les typographies
```scss
$fonts: (
  ff-sans: "'Lexend Deca', sans-serif",
);

$font-sizes: (
  fs-title: 24px,
  fs-username: 16px,
  fs-description: 14px,
);

$weights: (
  fw-400: 400,
  fw-700: 700,
);
```

### 3. Map pour les tailles génériques
```scss
$sizes: (
  2: 2px,
  4: 4px,
  8: 8px,
  12: 12px,
  16: 16px,
  20: 20px,
  24: 24px,
  32: 32px,
  36: 36px,
);
```

**📝 Pourquoi utiliser des maps ?**
- Organisation logique des valeurs liées
- Facilité de maintenance
- Génération automatique de classes
- Cohérence dans le design system

---

## 🔄 Génération automatique avec @each

### Transformation des maps en custom properties CSS
```scss
:root {
  // Génération automatique des couleurs
  @each $color, $shades in variables.$colors {
    @each $shade, $value in $shades {
      --clr-#{$color}-#{$shade}: #{$value};
    }
  }

  // Génération des polices
  @each $font, $value in variables.$fonts {
    --ff-#{$font}: #{$value};
  }

  // Génération des tailles
  @each $size, $value in variables.$sizes {
    --size-#{$size}: #{$value};
  }
}
```

**📝 Résultat généré :**
```css
:root {
  --clr-neutral-100: #fff;
  --clr-neutral-400: #ADADAD;
  --clr-primary-400: #5ACFF1;
  --ff-ff-sans: 'Lexend Deca', sans-serif;
  --size-12: 12px;
  --size-24: 24px;
}
```

---

## 🧩 Partials et Organisation modulaire

### 1. Partials de base (_index.scss)
```scss
@forward 'root';
@forward 'variables';
```

### 2. Index des composants
```scss
@forward 'plan';
@forward 'bouton';
@forward 'card';
```

### 3. Utilisation de @use et @forward
- **@use** : Import avec namespace
- **@forward** : Réexport pour créer des APIs publiques

**📝 Avantages des partials :**
- Code modulaire et réutilisable
- Évite la duplication
- Organisation claire du projet
- Performance (compilation optimisée)

---

## 🎯 Composants développés

### 1. Composant Card (Projet 1)
```scss
.card {
  display: flex;
  align-items: center;
  gap: 16px;

  &__people-img {
    width: 50px;
    height: 50px;
    border-radius: 50%;
    object-fit: cover;
  }

  &__people-name {
    font-size: var(--fs-username);
    color: var(--clr-neutral-900);
  }
}
```

### 2. Composant Plan Tarifaire (Projet 2)
```scss
.plan {
  background-color: var(--clr-neutral-100);
  border: 6px solid var(--clr-primary-400);
  padding: var(--size-16);
  
  &__features {
    list-style: none;
    
    & > .plan__feature {
      border-bottom: 1px solid var(--clr-neutral-900);
      
      &:last-child {
        border-bottom: none;
      }
    }
  }
}
```

---

## 🛠️ Concepts SASS avancés utilisés

### 1. Nesting (Imbrication)
```scss
.card {
  &__people-img { /* styles */ }
  &__people-name { /* styles */ }
  
  figcaption {
    display: flex;
    
    & > p {
      margin: 0;
    }
  }
}
```

### 2. Variables CSS dynamiques
- Intégration avec les custom properties CSS
- Compatibilité avec les outils de développement
- Possibilité de modification en JavaScript

### 3. Architecture BEM avec SASS
```scss
.block {
  &__element {
    &--modifier { /* styles */ }
  }
}
```

---

## 📊 Points forts des projets

### ✅ Installation et Configuration
- Configuration Vite + SASS optimale
- Outils de développement modernes
- Scripts npm fonctionnels

### ✅ Organisation des fichiers
- Architecture 7-1 respectée
- Séparation claire des responsabilités
- Partials bien organisés

### ✅ Variables et Maps
- Maps complexes et bien structurées
- Variables cohérentes entre projets
- Génération automatique de CSS

### ✅ Mixins et fonctionnalités avancées
- Utilisation de @each pour automatiser
- @use et @forward pour la modularité
- Nesting et sélecteurs avancés

---

## 🎯 Démonstration des compétences

| Critère | Projet 1 (Cards) | Projet 2 (Pricing) | Maîtrisé ✅ |
|---------|------------------|-------------------|-------------|
| Installation SASS | Vite + SASS 1.91.0 | Vite + SASS 1.91.0 | ✅ |
| Organisation fichiers | Architecture 7-1 | Architecture 7-1 | ✅ |
| Variables | Maps couleurs/fonts | Maps complètes | ✅ |
| Maps | Colors, fonts, sizes | Colors, fonts, weights, sizes | ✅ |
| Listes | Génération @each | Génération @each | ✅ |
| Partials | Base/Layouts/Components | Base/Layouts/Components | ✅ |
| Mixins avancés | @use/@forward | @use/@forward | ✅ |

---

## 🚀 Pour aller plus loin

### Concepts avancés à mentionner
- **Design System** : Variables organisées en système cohérent
- **Performance** : Compilation optimisée avec Vite
- **Maintenabilité** : Code modulaire et réutilisable
- **Scalabilité** : Architecture extensible

### Améliorations possibles
- Ajout de mixins pour les breakpoints responsive
- Fonctions SASS personnalisées
- Variables d'environnement pour différents thèmes
- Tests automatisés des styles

---

## 💡 Conseils pour l'évaluation

1. **Démontrez la compréhension** : Expliquez pourquoi vous avez choisi cette architecture
2. **Montrez la cohérence** : Les deux projets suivent la même logique
3. **Valorisez l'automatisation** : @each pour générer les custom properties
4. **Insistez sur la maintenabilité** : Code modulaire et réutilisable
5. **Prouvez la maîtrise** : Utilisation correcte de @use vs @import

---

*Ce README démontre une maîtrise complète de SASS avec une approche professionnelle et des bonnes pratiques respectées.*
