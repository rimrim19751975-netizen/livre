# Guide de Personnalisation du Livre

## 📚 Vue d'ensemble

Cette page de présentation de livre a été créée avec Next.js 16, TypeScript, Tailwind CSS et shadcn/ui. Elle est entièrement modifiable selon vos besoins.

## 🎨 Modification du Contenu

### Où modifier ?

Toutes les informations modifiables sont centralisées dans le fichier:
```
/home/z/my-project/src/app/page.tsx
```

### Configuration facile

Au début du fichier `page.tsx`, vous trouverez un objet `BOOK_CONFIG` qui contient tous les éléments que vous pouvez modifier:

```javascript
const BOOK_CONFIG = {
  // Informations sur le livre
  title: "Les Secrets de l'Écriture",
  subtitle: "Un voyage passionnant à travers l'art de la création littéraire",
  author: "Auteur Talented",
  authorTitle: "Écrivain & Formateur",
  
  // Prix
  price: "2000",
  currency: "MRU",
  
  // Synopsis
  synopsis: `...`,
  
  // Extrait du livre
  excerpt: `...`,
  
  // Caractéristiques du livre
  features: [
    { icon: BookOpen, text: "Plus de 300 pages de contenu exclusif" },
    { icon: Award, text: "Exercices pratiques et études de cas" },
    { icon: Sparkles, text: "Conseils d'experts reconnus" },
    { icon: Clock, text: "Accessible à tous les niveaux" }
  ],
  
  // Messages
  preorderButtonText: "Précommander maintenant",
  registerTitle: "Inscivez-vous pour recevoir des mises à jour exclusives",
  registerSuccess: "Votre inscription a été enregistrée avec succès!",
  preorderSuccess: "Merci pour votre précommande!",
  submitText: "S'inscrire",
  submittingText: "Enregistrement..."
}
```

### Comment modifier ?

1. **Titre du livre**
   - Changez `title` pour le titre de votre livre
   - Changez `subtitle` pour le sous-titre

2. **Informations sur l'auteur**
   - `author`: Nom de l'auteur
   - `authorTitle`: Titre de l'auteur

3. **Prix**
   - `price`: Prix en chiffres (ex: "2000")
   - `currency`: Devise (ex: "MRU", "EUR", "USD")

4. **Synopsis**
   - Modifiez le texte dans `synopsis`
   - Utilisez des retours à la ligne pour les paragraphes

5. **Extrait**
   - Modifiez le texte dans `excerpt`
   - Cet extrait s'affiche avec des guillemets décoratifs

6. **Caractéristiques**
   - Chaque caractéristique a une icône et un texte
   - Vous pouvez ajouter, supprimer ou modifier des caractéristiques dans le tableau `features`
   - Icônes disponibles: `BookOpen`, `Award`, `Sparkles`, `Clock`, `Star`, `User`, `Mail`, etc.

7. **Messages de l'interface**
   - `preorderButtonText`: Texte du bouton de précommande
   - `registerTitle`: Titre du formulaire d'inscription
   - `submitText`: Texte du bouton d'inscription
   - `submittingText`: Texte pendant l'envoi du formulaire

## 🖼️ Modification de l'Image de Couverture

L'image de couverture actuelle est générée avec CSS et des dégradés. Pour utiliser votre propre image:

1. Placez votre image dans le dossier `/home/z/my-project/public/`
   - Par exemple: `/home/z/my-project/public/book-cover.jpg`

2. Dans `page.tsx`, trouvez la section de l'image de couverture et remplacez la div avec l'image:

```jsx
// Remplacez ceci (vers la ligne 70-100):
<div className="relative w-72 sm:w-80 md:w-96 aspect-[3/4] rounded-lg shadow-2xl overflow-hidden">
  <div className="absolute inset-0 bg-gradient-to-br from-amber-400 via-rose-500 to-purple-600"></div>
  {/* ... */}
</div>

// Par ceci:
<div className="relative w-72 sm:w-80 md:w-96 aspect-[3/4] rounded-lg shadow-2xl overflow-hidden">
  <img 
    src="/book-cover.jpg" 
    alt={BOOK_CONFIG.title}
    className="w-full h-full object-cover"
  />
  {/* ... vous pouvez garder le texte par-dessus ou le supprimer ... */}
</div>
```

## 🎨 Modification des Couleurs

Les couleurs principales sont définies avec les classes Tailwind CSS:

- **Couleur principale**: `amber` (pour les actions principales)
- **Couleur secondaire**: `rose` (pour les accents)
- **Couleurs de fond**: Gradients de `amber-50` à `rose-50`

Pour changer les couleurs:
- `from-amber-400 to-rose-500` → Changez `amber` et `rose` pour d'autres couleurs
- Options: `blue`, `green`, `purple`, `pink`, `indigo`, `red`, etc.

## 📱 Design Responsif

La page est déjà entièrement responsive:
- S'adapte automatiquement aux mobiles, tablettes et ordinateurs
- Utilise des breakpoints: `sm:`, `md:`, `lg:`

## 🗄️ Base de Données

Les inscriptions des lecteurs sont stockées dans la base de données SQLite:

### Voir les inscriptions
```bash
# Vous pouvez interroger l'API:
curl http://localhost:3000/api/book/register
```

### Supprimer toutes les inscriptions
```bash
# Dans le dossier du projet:
cd /home/z/my-project
rm db/custom.db
bun run db:push
```

## 🚀 Redémarrer le Serveur

Après avoir modifié des fichiers, le serveur se recharge automatiquement. Vous devriez voir les changements immédiatement dans le panneau de prévisualisation.

## ✅ Checklist de personnalisation

- [ ] Modifier le titre du livre
- [ ] Modifier le sous-titre
- [ ] Changer le nom de l'auteur
- [ ] Ajuster le prix
- [ ] Personnaliser le synopsis
- [ ] Mettre à jour l'extrait
- [ ] Modifier les caractéristiques du livre
- [ ] Traduire/adapter les messages de l'interface
- [ ] (Optionnel) Ajouter votre image de couverture
- [ ] (Optionnel) Ajuster les couleurs

## 📞 Support

En cas de questions ou de problèmes, n'hésitez pas à consulter la documentation ou à demander de l'aide.

---

**Bon succès avec votre livre! 📖✨**
