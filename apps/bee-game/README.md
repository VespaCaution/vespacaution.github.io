# 🐝 Vespacaution - Sauvez l'abeille (Mini-jeu)

Un jeu léger, développé en HTML5 Canvas et entièrement jouable hors ligne, conçu pour remplacer l'écran « Pas d'Internet » par défaut des navigateurs (comme le jeu du dinosaure sur Chrome ou le jeu hors ligne sur Edge) au sein de la plateforme Vespacaution.

---

## 🎮 Gameplay et mécaniques

- **Objectif :** Collecter autant de fleurs (🌻) que possible tout en évitant les boules à pointes (🪨).
- **Commandes :**
- **Mobile :** Balayez vers la gauche ou la droite pour changer de voie. 
- **Ordinateur :** Utilisez les touches `←` / `A` ou `→` / `D` pour changer de voie.
- **Vies :** Vous commencez avec 3 cœurs (❤️❤️❤️). Vous perdez une vie si vous heurtez une boule à pointes OU si vous laissez une fleur sortir par le bas de l'écran.
- **Soins :** Collectez 10 fleurs pour récupérer 1 cœur (jusqu'à un maximum de 3 cœurs).
- **Score :** Chaque fleur rapporte **+10 points**. Heurter une boule à pointes retire **20 points** (le score ne peut pas descendre en dessous de 0).
- **Niveaux de vitesse :** Le jeu propose 3 niveaux de vitesse qui augmentent à mesure que votre score progresse (niveau 2 à 100 points, niveau 3 à 250 points).
- **Partage :** En fin de partie (« Game Over »), vous pouvez partager votre score via l'API native « Web Share » (ou le copier dans le presse-papiers sur ordinateur).

---

## 🌍 Support multilingue

Le jeu détecte automatiquement la langue préférée de l'utilisateur via la clé `vespacaution_lang` stockée dans le `localStorage` du site principal. Il prend en charge 5 langues :
- 🇬🇧 Anglais (`en`)
- 🇫🇷 Français (`fr`)
- 🇩🇪 Allemand (`de`)
- 🇮🇹 Italien (`it`)
- 🇨🇭 Romanche (`rm`)

---

## 📱 PWA et fonctionnalités hors ligne

Ce jeu est conçu comme une **Progressive Web App (PWA)**. Il peut être installé directement sur l'écran d'accueil de vos appareils iOS ou Android. ### Fichiers inclus :
1. `index.html` – Le moteur de jeu, l'interface utilisateur (UI) et le style.
2. `manifest.json` – Manifeste PWA pour l'installation.
3. `sw.js` – Service Worker permettant de mettre en cache le jeu et ses ressources pour une utilisation hors ligne.

### Fonctionnement du mécanisme de secours hors ligne :
Lorsqu'un utilisateur consulte le site principal Vespacaution et perd sa connexion Internet :
1. Le navigateur tente de charger la page demandée.
2. Le Service Worker du site principal détecte l'échec de la connexion réseau.
3. Au lieu d'afficher l'écran par défaut (type « Chrome Dino »), il charge `/apps/bee-game/index.html`.
4. Un message s'affiche : *« Cette section est en cours de maintenance, a été supprimée, ou vous êtes hors ligne. »*
5. L'utilisateur peut jouer au jeu et cliquer sur « ← Retour au site principal » pour tenter de se reconnecter.

---

## 🎨 Mode sombre

Le jeu respecte intégralement les préférences système de l'utilisateur (`prefers-color-scheme`).
- **Mode clair :** Utilise le thème habituel de Vespacaution, composé de doré et de blanc.
- **Mode sombre :** Utilise un thème gris foncé/noir avec des touches dorées, afin de réduire la fatigue visuelle et de s'intégrer parfaitement au mode sombre du site principal.

---

## 🛠️ Détails techniques

- **Moteur :** HTML5 Canvas natif et JavaScript pur (aucune bibliothèque externe requise).
- **Style :** Utilisation de variables CSS pour une gestion simplifiée des thèmes.
- **Ressources :** Utilise des émojis natifs (🐝, 🌻, 🪨, ❤️) pour les éléments graphiques ; aucun téléchargement d'image externe n'est nécessaire. Le jeu se charge instantanément, même sur une connexion 2G.
- **Audio :** Désactivé par défaut, par souci de confidentialité et pour éviter toute nuisance sonore lors d'une utilisation hors ligne.

---

## 🚀 Intégration (pour les développeurs)

Si vous configurez un Service Worker sur le site principal, assurez-vous que votre route de secours (fallback) pointe vers ce jeu :

```javascript
const OFFLINE_URL = '/apps/bee-game/index.html';
``` self.addEventListener('fetch', (event) => {

if (event.request.mode === 'navigate') {

event.respondWith(

fetch(event.request).catch(() => {

return caches.match(OFFLINE_URL);

})

);

}
});
