# TUTO CAPACITOR - ZIGZAG App

Rq : tested only for ios.

## Quick recap 

### Commandes Backend
   ```bash
cd BACKEND/zigzag
python manage.py runserver 0.0.0.0:8000
   ```
Commandes Frontend
   ```bash
cd FRONTEND/zigzag
npm run build
   ```
=> dist file

### Commandes Capacitor

   ```bash
# Ajouter la plateforme iOS
npx cap add ios

# Synchroniser les fichiers après modifications
npx cap sync

# Ouvrir Xcode
npx cap open ios

# Ouvrir Android Studio
npx cap open android

# Lancer avec live reload
npx cap run ios --livereload
   ```

=> ios file

### Commandes système:

   ```bash
ipconfig getifaddr en0
   ```

=> find ip address

## Prérequis

- **Xcode** installé sur macOS
- **Node.js** et **npm** installés
- **Python** et **Django** pour le backend

## Configuration du Firewall macOS

1. Ouvrir **Préférences Système** > **Réseau** > **Pare-feu**
2. Désactiver le pare-feu temporairement pour les tests
3. Obtenir l'adresse IP de votre Mac :
   ```bash
   ipconfig getifaddr en0
   ```
   Exemple de résultat : `192.168.1.13`

## Configuration du Backend Django

1. Naviguer vers le dossier backend :
   ```bash
   cd BACKEND/zigzag
   ```

2. Modifier le fichier `settings.py` pour ajouter votre adresse IP :
   ```python
   ALLOWED_HOSTS = ['localhost', '127.0.0.1', '192.168.1.13']
   ```

3. Démarrer le serveur Django :
   ```bash
   python manage.py runserver 0.0.0.0:8000
   ```

## Configuration du Frontend Vite

1. Naviguer vers le dossier frontend :
   ```bash
   cd FRONTEND/zigzag
   ```

2. Modifier l'URL de l'API dans `src/api/api.js` :
   ```javascript
   const API_URL = 'http://192.168.1.13:8000/api/';
   ```

3. Construire l'application :
   ```bash
   npm run build
   ```
   Ceci crée le dossier `dist/` avec les fichiers optimisés.

## Configuration de Capacitor

1. Ajouter la plateforme iOS :
   ```bash
   npx cap add ios
   ```
   Ceci crée le dossier `ios/` avec la configuration Xcode.

2. Modifier le fichier `capacitor.config.json` :
   ```json
   {
     "appId": "com.votreentreprise.zigzag",
     "appName": "ZIGZAG",
     "webDir": "dist",
     "server": {
       "androidScheme": "https"
     },
     "ios": {
       "contentInset": "automatic"
     }
   }
   ```

3. Synchroniser les fichiers :
   ```bash
   npx cap sync
   ```

4. Ouvrir Xcode :
   ```bash
   npx cap open ios
   ```

## Configuration dans Xcode

1. **Sélectionner le projet** dans le navigateur de gauche
2. **Onglet "Signing & Capabilities"** :
   - Cocher "Automatically manage signing"
   - Sélectionner votre **Team** (votre compte Apple ID)
   - Entrer votre **Bundle Identifier** unique (ex: `com.votreentreprise.zigzag`)

3. **Entrer votre mot de passe Mac** plusieurs fois si demandé

4. **Sélectionner la destination** :
   - **Simulateur iOS** pour tester sur l'émulateur
   - **iPhone physique** connecté via USB pour tester sur l'appareil

5. **Cliquer sur le bouton "Run"** (▶️) ou appuyer sur `Cmd + R`

## Configuration Android (Bonus)

Pour Android 15, ajouter dans `capacitor.config.json` :
```json
{
  "android": {
    "overlaysWebView": false,
    "windowOptOutEdgeToEdgeEnforcement": true
  }
}
```

## Gestion de la Safe Area

Capacitor gère automatiquement la **safe area** des iPhones (notch, Dynamic Island) grâce à la propriété :
```json
{
  "ios": {
    "contentInset": "automatic"
  }
}
```

## Commandes utiles

- **Synchroniser après modifications** :
  ```bash
  npx cap sync
  ```

- **Ouvrir Xcode** :
  ```bash
  npx cap open ios
  ```

- **Ouvrir Android Studio** :
  ```bash
  npx cap open android
  ```

- **Voir les logs** :
  ```bash
  npx cap run ios --livereload
  ```

## Dépannage

1. **Erreur de connexion API** : Vérifier que l'adresse IP est correcte et que le pare-feu est désactivé
2. **Erreur de signature** : Vérifier que votre compte Apple ID est configuré dans Xcode
3. **App ne se lance pas** : Vérifier que `npm run build` a bien créé le dossier `dist/`

## Notes importantes

- Toujours faire `npm run build` avant `npx cap sync`
- L'adresse IP peut changer, la mettre à jour si nécessaire
- Pour la production, utiliser des URLs HTTPS
- Tester sur un appareil physique pour les fonctionnalités natives