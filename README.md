# Phone Caster

**Affiche ton téléphone Android sur ton PC Windows, et pilote-le à la souris.** Par le Wi-Fi ou par un câble. Gratuit.

🇬🇧 [Read this page in English](README.en.md)

## ⬇️ [Télécharger Phone Caster pour Windows](https://github.com/theermite/phone-caster/releases/download/v0.10.0/PhoneCaster-Setup-0.10.0.exe)

Version 0.10.0 · environ 135 Mo · Windows 10 ou 11 (64 bits)

![Phone Caster prêt à afficher le téléphone](images/3-pret-fr.png)

## 1. Installer sur le PC

1. **Clique sur le lien de téléchargement** ci-dessus.
2. Ton navigateur peut dire que ce fichier est rarement téléchargé : choisis **Conserver**.
3. **Ouvre le fichier** `PhoneCaster-Setup-0.10.0.exe`, dans tes Téléchargements.
4. Si une fenêtre bleue « Windows a protégé votre ordinateur » apparaît : clique sur **Informations complémentaires**, puis sur **Exécuter quand même**.
5. Choisis la langue d'installation, clique sur **Suivant**, puis sur **Installer**. Aucun mot de passe administrateur n'est demandé.

> Ces deux avertissements apparaissent parce que l'application n'a pas de certificat payant d'éditeur. Télécharge-la uniquement depuis cette page.

## 2. Premier lancement : un clic

L'application suit la langue de Windows (français ou anglais). Le bouton drapeau, en haut, permet d'en changer.

Phone Caster a besoin de deux outils gratuits. Clique sur **Installer les deux** : il s'occupe de tout.

![Installation des deux outils en un clic](images/1-outils-fr.png)

## 3. Préparer le téléphone (une seule fois)

Les noms des menus changent un peu selon la marque du téléphone.

1. Sur le téléphone, ouvre **Paramètres → À propos du téléphone**.
2. Touche **7 fois** « Numéro de build » (ou « Numéro de version »), jusqu'au message « Vous êtes maintenant développeur ».
3. Un nouveau menu apparaît : **Options pour les développeurs**.

Ensuite, choisis ta façon de relier le téléphone.

### 📶 Sans fil (Android 11 ou plus récent)

À la première connexion, Phone Caster affiche ces étapes à l'écran. Le bouton **Guide de connexion** les rouvre.

![Le guide de première connexion](images/5-guide-fr.png)

1. Mets le téléphone et le PC sur **le même Wi-Fi**.
2. Dans les Options pour les développeurs, active **Débogage sans fil**.
3. Touche les mots « Débogage sans fil », puis **Associer l'appareil avec un code d'association**. Garde cet écran ouvert.
4. Dans Phone Caster, clique sur **Relier ce téléphone**, puis tape le code à 6 chiffres affiché sur le téléphone.

![Bouton pour relier le téléphone](images/2-relier-fr.png)

Si Windows demande d'autoriser l'accès au réseau, accepte pour les réseaux privés.

### 🔌 Avec un câble

1. Dans les Options pour les développeurs, active **Débogage USB**.
2. Branche le téléphone au PC.
3. Sur le téléphone, accepte **Autoriser le débogage USB**.

## 4. C'est parti

Clique sur **Afficher mon téléphone**. Une fenêtre s'ouvre avec l'écran de ton téléphone.

La vue **Simple** montre l'essentiel. La vue **Complet** ouvre tous les réglages : qualité, son, enregistrement, écran éteint.

![Tous les réglages](images/4-reglages-fr.png)

## Un souci ?

| Ce que tu vois | Ce que tu peux faire |
|---|---|
| « Aucun téléphone pour l'instant » | Vérifie que le débogage est activé et que le Wi-Fi est le même. Puis clique sur **Rechercher**. |
| Le téléphone attend ton accord | Regarde son écran et accepte la demande. |
| Le sans fil ne fonctionne pas | Essaie avec un câble. |
| Autre chose | [Signale-le ici](https://github.com/theermite/phone-caster/issues) (un compte GitHub est nécessaire). |

## Bon à savoir

- Le débogage donne la main sur ton téléphone. Active-le sur un réseau de confiance, et coupe-le quand tu n'en as plus besoin.
- À l'ouverture, l'application regarde sur GitHub si une nouvelle version existe. Rien ne s'installe sans ton clic.
- Pour désinstaller : Paramètres de Windows → Applications → Phone Caster → Désinstaller.
- Phone Caster s'appuie sur [scrcpy](https://github.com/Genymobile/scrcpy), de Genymobile.

---

*Créé par The Ermite, assisté par Takumi (IA). Texte généré par IA. Images : captures d'écran de l'application, avec un téléphone fictif.*
<!-- Iptc4xmpExt:DigitalSourceType text=trainedAlgorithmicMedia images=screenCapture -->
