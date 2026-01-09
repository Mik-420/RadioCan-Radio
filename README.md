# 🎵 Bot Discord NRJ - Radio 24/7

Bot Discord qui diffuse NRJ Radio en continu dans les canaux vocaux.

## 📋 Fonctionnalités

- Diffusion 24/7 de NRJ Radio dans un canal vocal
- Commandes slash pour contrôler le bot
- Reconnexion automatique en cas de déconnexion
- Possibilité de changer le lien du stream

## 🛠️ Installation

### Prérequis

- [Node.js](https://nodejs.org/) v16.9.0 ou supérieur
- Un bot Discord créé sur le [Portail des développeurs Discord](https://discord.com/developers/applications)
- FFmpeg installé sur votre système

### Installation de FFmpeg

**Windows:**
1. Téléchargez FFmpeg depuis [ffmpeg.org](https://ffmpeg.org/download.html)
2. Extrayez l'archive et ajoutez le dossier `bin` au PATH de Windows
3. Vérifiez l'installation avec `ffmpeg -version` dans un terminal

**Linux (Ubuntu/Debian):**
```bash
sudo apt update
sudo apt install ffmpeg
```

**macOS:**
```bash
brew install ffmpeg
```

### Configuration

1. **Cloner ou télécharger le projet**

2. **Installer les dépendances**
```bash
npm install
```

3. **Configurer le bot**

Créez un fichier `.env` à la racine du projet (copiez `.env.example`) :
```env
DISCORD_TOKEN=votre_token_discord_ici
CLIENT_ID=votre_client_id_ici
STREAM_URL=https://26313.live.streamtheworld.com/CKMFFM_SC
```

Pour obtenir ces informations :
- Allez sur https://discord.com/developers/applications
- Sélectionnez votre application
- `DISCORD_TOKEN` : Onglet "Bot" > Token
- `CLIENT_ID` : Onglet "General Information" > Application ID

4. **Activer les intents nécessaires**

Dans le portail Discord Developer :
- Onglet "Bot"
- Activez **SERVER MEMBERS INTENT** et **MESSAGE CONTENT INTENT**

5. **Déployer les commandes slash**
```bash
npm run deploy
```

6. **Lancer le bot**
```bash
npm start
```

## 📱 Commandes

| Commande | Description |
|----------|-------------|
| `/invites` | Affiche les informations du bot et génère un lien d'invitation |
| `/play` | Connecte le bot au canal vocal où vous êtes et lance la diffusion |
| `/stop` | Déconnecte le bot du canal vocal |
| `/link <url>` | Change le lien du stream (Admin uniquement) |

## 🔗 Inviter le bot

Utilisez la commande `/invites` pour obtenir un lien d'invitation personnalisé, ou créez un lien manuellement :

```
https://discord.com/api/oauth2/authorize?client_id=VOTRE_CLIENT_ID&permissions=36700160&scope=bot%20applications.commands
```

Remplacez `VOTRE_CLIENT_ID` par l'ID de votre bot.

## 🎯 Permissions requises

Le bot nécessite les permissions suivantes :
- Voir les salons
- Envoyer des messages
- Utiliser les commandes slash
- Se connecter aux canaux vocaux
- Parler dans les canaux vocaux

## ⚙️ Changer le stream

Si le lien du stream ne fonctionne plus, utilisez la commande `/link` (nécessite les permissions administrateur) :

```
/link url:https://nouveau-lien-stream.com
```

Ensuite, utilisez `/stop` puis `/play` pour appliquer le changement.

## 🐛 Dépannage

### Le bot ne se connecte pas
- Vérifiez que le token dans `.env` est correct
- Assurez-vous que le bot est activé dans le portail Discord
- Vérifiez votre connexion internet

### Pas de son
- Vérifiez que FFmpeg est installé et dans le PATH
- Assurez-vous que le lien du stream est valide
- Vérifiez les permissions du bot dans le canal vocal

### Commandes non disponibles
- Exécutez `npm run deploy` pour déployer les commandes
- Attendez quelques minutes (Discord peut prendre du temps pour synchroniser)
- Essayez de recharger Discord (Ctrl+R)

## 📝 Logs

Le bot affiche des logs dans la console pour faciliter le débogage :
- Connexion au bot
- Connexion aux canaux vocaux
- Erreurs de lecture du stream

## 🚀 Déploiement en production

Pour héberger le bot 24/7, vous pouvez utiliser :
- Un VPS (OVH, DigitalOcean, AWS, etc.)
- Des services d'hébergement de bots Discord (Heroku, Railway, etc.)
- Un Raspberry Pi

Pensez à utiliser un gestionnaire de processus comme PM2 :
```bash
npm install -g pm2
pm2 start index.js --name "bot-nrj"
pm2 save
pm2 startup
```

## 📄 Licence

Ce projet est libre d'utilisation.

## 🤝 Contribution

Les contributions sont les bienvenues ! N'hésitez pas à ouvrir une issue ou une pull request.

## ⚠️ Avertissement

Assurez-vous d'avoir les droits de diffuser le contenu du stream. Ce bot est fourni à titre éducatif.
