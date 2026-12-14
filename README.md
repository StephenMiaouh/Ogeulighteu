# Ogeulighteu

Version modifiée du userscript [OGLight](https://greasyfork.org/fr/scripts/514909-oglight) pour OGame.

**Nouveauté :** les ressources et les vaisseaux gagnés grâce aux anomalies d'Orion sont comptés dans le tableau des gains. Une ligne *anomaly waves* est ajoutée après *raids* : elle compte les vagues d'anomalies récupérées (un clic sur **Accepter** = une vague), pas les anomalies elles-mêmes. Elle est incluse dans le **Total** (et le mini-récap) mais pas dans la **Moyenne**. Les gains sont ajoutés quand vous cliquez sur **Accepter** dans la fenêtre « Récupérer les récompenses ».

## Fichiers

| Fichier | Rôle |
| --- | --- |
| `Ogeulighteu.user.js` | Le script à installer |
| `backup-OGLight-5.5.0.js` | Copie de l'OGLight 5.5.0 d'origine (non modifiée) |

## Installation dans Tampermonkey

Il n'y a pas de mise à jour automatique : pour mettre à jour, répétez la procédure avec le nouveau contenu du fichier.

### 1. Exporter vos données OGLight (avant toute chose)

Ogeulighteu est vu par Tampermonkey comme un script différent d'OGLight : il démarre **sans vos données** (réglages, stats, galaxie, etc.). Exportez-les d'abord, pendant que OGLight est encore actif.

1. Ouvrez OGame, avec OGLight activé.
2. Ouvrez les paramètres d'OGLight et cliquez sur le bouton **Gestion des données OGLight** (icône base de données).
3. Cliquez sur **Export data** : un fichier `oglight_<univers>_<langue>_<date>` est téléchargé.
4. Les données sont propres à chaque univers : refaites l'export pour chaque univers où vous jouez.

### 2. Installer Ogeulighteu

1. Ouvrez [`Ogeulighteu.user.js`](Ogeulighteu.user.js) sur GitHub, puis cliquez sur **Copy raw file** (icône de copie en haut à droite du fichier).
2. Dans Tampermonkey, cliquez sur **Créer un nouveau script** (l'icône **+** dans le tableau de bord).
3. Supprimez tout le modèle proposé, puis collez le contenu copié.
4. Enregistrez avec `Ctrl + S`.

### 3. Désactiver OGLight

**Ogeulighteu et OGLight ne doivent jamais être actifs en même temps.** Ils modifieraient la page tous les deux et se gêneraient.

1. Ouvrez le tableau de bord Tampermonkey.
2. Dans la liste des scripts, désactivez l'interrupteur de **OGLight** et vérifiez que celui de **Ogeulighteu** est activé.
3. Rechargez OGame : le menu de gauche affiche **Ogeulighteu 1.0.0**.

### 4. Importer vos données dans Ogeulighteu

1. Dans OGame, ouvrez les paramètres d'Ogeulighteu, puis **Gestion des données OGLight**.
2. Cliquez sur **Import all data** et choisissez le fichier exporté pour cet univers. La page se recharge.
3. Refaites l'import pour chaque univers (le fichier doit correspondre à l'univers ouvert).

> **Import stats** n'importe que les statistiques : utile pour récupérer l'historique sans toucher aux réglages déjà faits dans Ogeulighteu.

## Retour à OGLight

Désactivez Ogeulighteu et réactivez OGLight dans Tampermonkey. Les données restent séparées entre les deux scripts : exportez depuis Ogeulighteu et importez dans OGLight si vous voulez garder les stats récentes.
