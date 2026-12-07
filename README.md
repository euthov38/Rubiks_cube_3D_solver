# 🧩 Rubik's Cube 3D & Solveur Interactif

Une application web interactive en 3D permettant de manipuler, mélanger, peindre et résoudre un **Rubik's Cube** directement depuis son navigateur, sans aucune installation.

🔗 **[Jouer à la démo en ligne](https://github.io)**

---

## ✨ Fonctionnalités principales

* **Modèle 3D réaliste :** 27 petits cubes aux couleurs officielles (Blanc, Jaune, Vert, Bleu, Rouge, Orange) avec rotation fluide de la caméra à la souris et zoom à la molette.
* **Contrôles complets :** 12 boutons dédiés pour faire pivoter chaque face (Haut, Bas, Gauche, Droite, Avant, Arrière) dans le sens horaire ou anti-horaire.
* **🎲 Mélange random :** Applique automatiquement une séquence intelligente de 20 mouvements aléatoires.
* **🎨 Mélange manuel (Mode Peinture) :**
  * Passe le cube en gris vierge et affiche une palette des 6 couleurs.
  * **Contrôle en direct :** Empêche de peindre des combinaisons physiquement impossibles (quota de 9 facettes, cohérence des centres et des pièces).
  * Diagnostic complet de validité et bouton d'abandon à tout moment.
* **✨ Résolution guidée étape par étape :** Calcule la solution et permet de valider chaque mouvement coup par coup avec explication en français, ou de terminer automatiquement.
* **🎯 Confort de navigation :** Boutons rapides pour **Recentrer** la caméra ou **Réinitialiser** le cube à neuf.

---

## 🚀 Comment l'utiliser ?

1. **En ligne :** Ouvre simplement le lien de la démo ci-dessus dans ton navigateur.
2. **En local :** Télécharge le fichier `index.html` et ouvre-le d'un double-clic dans Chrome, Firefox, Edge ou Safari.

---

## 🛠️ Technologies utilisées

* **HTML5 / CSS3 / JavaScript**
* **[Three.js](https://threejs.org)** pour le rendu 3D et les animations fluides.
