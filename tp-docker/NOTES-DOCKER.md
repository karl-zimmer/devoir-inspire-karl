# Notes Docker

## Exercice 3 : comprendre les ports
Seul le port 9090 répond maintenant, car -p 9090:80 relie le port 9090 du Codespace au port 80 du conteneur
Le port 8080 ne mène plus à rien, plus aucun conteneur n'y est relié.

## Exercice 5 : Construire ta propre image
Quand je construis l'image, mon fichier HTML est copié à l'intérieur. Du coup, si je modifie le fichier ensuite, la page ne change pas : je dois refaire docker build et relancer le conteneur pour voir la nouvelle version.
Avec le volume de l'exercice 4, mes changements apparaissaient tout de suite, ce qui est pratique pendant qu'on travaille. L'image, elle, garde une version fixe de mon site, qui marchera pareil sur n'importe quelle machine.
