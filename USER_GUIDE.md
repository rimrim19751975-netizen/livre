# Guide d'Utilisation - Système de Gestion de Livre

## 📚 Vue d'ensemble

Cette application complète vous permet de présenter votre livre en ligne avec une page publique moderne et un panel d'administration pour gérer tous les aspects de votre livre, des commandes et des visiteurs.

## 🌐 Accès à l'Application

### Page Publique (Lecteurs)
- **URL**: `/` (page d'accueil)
- **Utilisation**: Pour afficher votre livre aux visiteurs et recevoir des commandes

### Panel d'Administration (CRUD)
- **URL**: `/admin`
- **Utilisation**: Pour gérer le contenu du livre, les commandes et voir les statistiques

## ✨ Fonctionnalités

### 1. Page Publique

**Éléments inclus:**
- ✅ Couverture du livre avec image
- ✅ Titre et sous-titre du livre
- ✅ Nom et titre du réalisateur
- ✅ Caractéristiques clés du livre
- ✅ Description/Synopsis détaillé
- ✅ Extrait du livre
- ✅ Formulaire de commande avec:
  - Nom, email, téléphone
  - Sélecteur de quantité (+/-)
  - Zone de notes
  - Calcul automatique du prix
- ✅ Prix affiché: 2000 MRU (modifiable)
- ✅ Design responsive (mobile, tablette, desktop)
- ✅ Support pour l'arabe (RTL)

### 2. Panel d'Administration

**Onglet Configuration:**
- Modifier tous les champs du livre:
  - Titre, sous-titre
  - Réalisateur/Auteur et son titre
  - Prix et devise
  - Description/synopsis
  - Extrait du livre
  - URL de l'image de couverture
  - Caractéristiques (ajouter/éditer/supprimer)
  - Activer/désactiver le livre

**Onglet Commandes:**
- Liste de toutes les commandes
- Détails de chaque commande:
  - Nom du client, email, téléphone
  - Quantité commandée
  - Prix total
  - Notes
  - Date de commande
- Changer le statut:
  - En attente (pending)
  - Confirmée (confirmed)
  - Expédiée (shipped)
  - Livrée (delivered)
  - Annulée (cancelled)
- Supprimer des commandes

**Onglet Visiteurs:**
- Statistiques:
  - Total des visites
  - Visiteurs uniques
- Liste des visites récentes:
  - Adresse IP
  - User agent
  - Date et heure

## 🚀 Première Utilisation

### 1. Voir la page publique
Ouvrez l'application à l'URL `/` pour voir la page de présentation du livre.

### 2. Accéder au panel d'administration
Allez à `/admin` pour gérer votre livre.

### 3. Modifier les informations du livre
1. Allez dans l'onglet "Configuration"
2. Modifiez les champs selon vos besoins
3. Cliquez sur "Enregistrer les modifications"
4. Les changements sont immédiatement visibles sur la page publique

### 4. Gérer les commandes
1. Allez dans l'onglet "Commandes"
2. Voyez toutes les commandes reçues
3. Changez le statut des commandes
4. Supprimez les commandes si nécessaire

### 5. Voir les statistiques
1. Allez dans l'onglet "Visiteurs"
2. Consultez les statistiques de visites
3. Voyez les visiteurs récents

## 💰 Gestion des Commandes

### Processus de commande:
1. **Client**: Remplit le formulaire sur la page publique
2. **Système**: Calcule automatiquement le prix total
3. **Admin**: Reçoit la commande dans le panel
4. **Admin**: Met à jour le statut de la commande
5. **Admin**: Contacte le client pour finaliser

### Statuts de commande:
- **En attente**: Nouvelle commande reçue
- **Confirmée**: Commande confirmée avec le client
- **Expédiée**: Livre envoyé au client
- **Livrée**: Livre reçu par le client
- **Annulée**: Commande annulée

## 📊 Statistiques en Temps Réel

Le panel d'administration affiche:
- Nombre total de commandes
- Nombre de commandes en attente
- Nombre de visiteurs uniques
- Revenus totaux (en MRU)

## 🎨 Personnalisation

### Changer l'image de couverture:
1. Allez dans `/admin`
2. Onglet "Configuration"
3. Modifiez le champ "URL de l'image de couverture"
4. Enregistrez

### Modifier le prix:
1. Allez dans `/admin`
2. Onglet "Configuration"
3. Changez le champ "Prix"
4. Enregistrez

### Modifier les caractéristiques:
1. Allez dans `/admin`
2. Onglet "Configuration"
3. Dans la section "Caractéristiques"
4. Cliquez sur "Ajouter" pour en ajouter
5. Modifiez l'icône et le texte
6. Cliquez sur l'icône poubelle pour supprimer
7. Enregistrez

## 🔄 Mise à jour des Données

### Actualiser les données:
- Cliquez sur le bouton "Actualiser" (icône de flèche circulaire) dans l'en-tête
- Ou rechargez la page

### Les modifications sont-elles immédiates?
Oui! Toutes les modifications sont enregistrées en base de données et visibles immédiatement sur la page publique.

## 📱 Design Responsive

L'application est entièrement responsive:
- **Mobile**: Navigation simplifiée, contenu empilé
- **Tablette**: Layout adapté avec grille
- **Desktop**: Expérience complète avec toutes les fonctionnalités

## 🌐 Support Multilingue

L'interface de l'application est en français, mais le contenu du livre peut être dans n'importe quelle langue, y compris l'arabe. L'application supporte le contenu RTL (droite à gauche).

## 🔧 Support Technique

### Problèmes fréquents:

**L'image de couverture ne s'affiche pas:**
- Vérifiez que l'URL de l'image est correcte
- Assurez-vous que l'image est dans le dossier `/public/` ou accessible via URL

**Les commandes ne s'affichent pas:**
- Vérifiez que la page d'administration est actualisée
- Regardez dans la console du navigateur pour les erreurs

**Les modifications ne s'affichent pas:**
- Cliquez sur "Enregistrer les modifications"
- Actualisez la page publique

### Aide supplémentaire:
Pour plus d'aide, consultez la documentation technique ou contactez l'équipe de développement.

---

**Bonne utilisation de votre application! 📖✨**
