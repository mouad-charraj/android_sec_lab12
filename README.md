# Lab 12 - Bypass root Android avec Medusa

## Informations

- Auteur : CHARRAJ Mouad
- Alias : ZERO-XR7
- Copyright : © 2026 CHARRAJ Mouad / ZERO-XR7. Tous droits réservés.
- Usage : support de lab personnel et académique.

## Objectif

Ce lab montre le contournement de la détection root sur l'application OWASP UnCrackable Level 1 avec Medusa et Frida.

Application testée : OWASP UnCrackable Level 1  
Package : `owasp.mstg.uncrackable1`  
Environnement : Android Emulator 5554  
Outil utilisé : Medusa avec le module `root_detection/universal_root_detection_bypass`

## Préparation Frida

Le serveur Frida a été copié sur l'émulateur dans `/data/local/tmp/`.

![Push frida-server](screens/01-frida-server-push.png)

Les permissions d'exécution ont ensuite été ajoutées au binaire.

![Permissions frida-server](screens/02-frida-server-chmod.png)

## Installation de Medusa

Medusa a été récupéré depuis le dépôt GitHub officiel dans le dossier du lab.

![Clone Medusa](screens/03-medusa-clone.png)

Après l'installation des dépendances Python, Medusa démarre correctement et détecte l'émulateur Android.

![Démarrage Medusa](screens/04-medusa-start.png)

## Sélection du module anti-root

Les modules de la catégorie `root_detection` ont été listés.

![Modules root detection](screens/05-medusa-root-modules.png)

Le module `root_detection/universal_root_detection_bypass` a été sélectionné.

![Module sélectionné](screens/06-medusa-module-selected.png)

Le script a ensuite été compilé dans Medusa.

![Compilation](screens/07-medusa-compile.png)

## Résultat avant bypass

Sans bypass, l'application détecte le root et affiche un message d'arrêt.

![Root détecté](screens/08-before-root-detected.png)

## Résultat après bypass

L'application a été relancée avec Medusa :

```text
run -f owasp.mstg.uncrackable1
```

Medusa charge le script anti-root, modifie `Build.TAGS`, masque les fichiers `su` et lance l'application sans afficher le message de blocage.

![Bypass avec Medusa](screens/09-after-bypass.png)

## Conclusion

La détection root était active au lancement normal de l'application. Après injection du module anti-root avec Medusa, les vérifications root sont interceptées et l'application reste accessible.



## Informations

- Auteur : CHARRAJ Mouad
- Alias : ZERO-XR7
- Copyright : © 2026 CHARRAJ Mouad / ZERO-XR7. Tous droits réservés.
- Usage : support de lab personnel et académique.