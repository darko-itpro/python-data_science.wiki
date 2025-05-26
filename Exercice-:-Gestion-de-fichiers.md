## Contexte
Vous développez une application de gestion de fichiers. Un fichier ou un dossier sont tous deux des "éléments" du système, mais un dossier peut contenir plusieurs éléments (fichiers ou sous-dossiers). Vous devez modéliser cette structure avec le pattern Composite.

## Spécifications
Implémentez un système de fichiers simplifié en Python, avec les contraintes suivantes :
 * Créez une classe abstraite FileSystemElement avec :
   * un attribut name
   * une méthode display(indent=0) à surcharger (affichage en arbre)
   * une méthode get_size() à surcharger
 * Créez une classe File qui hérite de FileSystemElement, avec :
   * un attribut size (en Ko)
   * get_size() retourne sa propre taille
   * display(indent) affiche son nom avec l’indentation fournie
 * Créez une classe Directory qui hérite aussi de FileSystemElement, avec :
   * une liste d’enfants children (éléments du système de fichiers)
   * une méthode add(element) pour ajouter un fichier ou dossier
   * get_size() retourne la somme des tailles de tous ses enfants (récursivement)
   * display(indent) affiche son nom et appelle display() sur tous ses enfants avec indentation augmentée
 * Créez une arborescence de test comme ci-dessous, puis affichez sa structure et sa taille totale :

```
root/
│
├── file1.txt (10 Ko)
├── file2.txt (20 Ko)
└── folder1/
    ├── file3.txt (15 Ko)
    └── folder2/
        └── file4.txt (30 Ko)
```