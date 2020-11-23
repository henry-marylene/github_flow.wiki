# Introduction
Dans ce dépôt, on retrouvera un ensemble de notes permettant d'aborder les concepts suivants :
🔢 

> * GitHub Flow 
> * Git/ Github
> * Gestion des notifications relatives à des évènements
> * Les commits : mettre à jour la source d'un projet
> * Introduire les changements : les Pull Requests (`PR`)
> * Déployer une page web : GitHub Pages
> * Différence entre une duplication (`fork`) et un clône (`clone`)
> * Gestion des labels


#  GitHub Flow 

Lorsque l'on travaille (seul ou à plusieurs mais c'est encore plus prégnant pour un projet faisant intervenir plusieurs développeurs) sur un projet, il y a un ensemble de fonctionnalités et d'idées qui doivent être implémentées. Créer une branche permet de développer simultanément mais également si l'on travaille seul sur un projet de travailler sur l'implémentation d'une fonctionnalité de manière organisée.
En effet, en créant une branche, on crée un environnement dans lequel on va pouvoir tester de nouvelles idées sans affecter la branche `main`. cela libère les potentialités d'exploration et de test de nouvelles fonctionnalités. 
Tous les changements effectués sur la nouvelle branche n'affecteront pas la branche `main`. 

### La création de branches

La création de branches est un _core concept_ de Git. **GitHub Flow** repose entièrement sur ce concept.

Il n'y a qu'une seule règle à retenir🥇 
**Tout ce qui est sur la branche `main` est déployable**

