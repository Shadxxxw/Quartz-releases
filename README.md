# QUARTZ

## Télécharger

### Windows

**[Télécharger QUARTZ pour Windows](https://github.com/Shadxxxw/Quartz-releases/releases/latest/download/QUARTZ-Installer-Windows.exe)**, puis double-cliquez sur le fichier. QUARTZ s'installe et s'ouvre.

Si Windows affiche « Windows a protégé votre ordinateur », cliquez sur « Informations complémentaires », puis sur « Exécuter quand même ».

### Mac

Ouvrez le Terminal (Applications › Utilitaires), collez cette ligne, puis appuyez sur Entrée. QUARTZ s'installe et s'ouvre.

```
curl -fsSL https://github.com/Shadxxxw/Quartz-releases/releases/latest/download/installer-macos.sh | sh
```

Puce Apple : macOS 11 ou plus récent. Mac Intel : macOS 10.13 ou plus récent.

### Déjà installé ?

QUARTZ se met à jour tout seul, à l'ouverture. Rien à télécharger.

## Les mises à jour

Les autres fichiers de chaque [version](https://github.com/Shadxxxw/Quartz-releases/releases/latest) (archives `.zip`, manifestes `.json`) servent à l'installation et à la mise à jour automatique : vous n'avez rien à en faire.

Chaque version est décrite par un manifeste signé (Ed25519). Le programme refuse toute archive dont la signature, la taille ou l'empreinte ne correspond pas, et refuse de revenir à une version antérieure. La vérification ne repose pas sur TLS seul : TLS fait confiance à cent cinquante autorités de certification et à l'hébergeur, la signature à une seule clé. Les deux, jamais l'un ou l'autre.

## Avertissement

QUARTZ tient un portefeuille **de papier**. Aucune clé d'échange n'est demandée, aucun ordre n'est envoyé. Les rendements affichés sont des mesures, pas des promesses.
