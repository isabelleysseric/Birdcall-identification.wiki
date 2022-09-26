## Résumé

## Introduction

### Présentation du problème

### Présentation du dataset

### Différence entre le projet et la compétition

## État de l'art

## Discussion

### Discussion des résultats

<p>Nous avons testé plusieurs modèles de ResNet (18 et 34) pour constater que nous avions de meilleurs résultats avec ResNet 34. Les modèles plus grands comme ResNet 50 ou 100 n’ont pas pu être testé car le Kaggle notebook ne nous permettait pas d’allouer assez de mémoire pour les entraîner. Nous aurions possiblement de légèrement meilleurs résultats en utilisant les architectures plus profondes.</p><br/>

<p>Les tests sur l’architecture VGG 11 ont été faits avec les mêmes hyperparamètres que ceux utilisés pour le ResNet 34, mais les résultats sont très décevants. L’ accuracy en entraînement et validation reste en dessous de 1%. Ce qui indique qu’il y a probablement un problème d’initialisation du réseau qui l’empêche d’apprendre le jeu de données d’entraînement. La deuxième expérimentation qui n’a pas très bien fonctionné est l’utilisation du masque ayant pour but de binariser nos images. En utilisant plusieurs seuils différents, peut-être que nous aurions été capable d’obtenir de meilleurs résultats avec cette approche.</p><br/>

<p>Nous pouvons aussi conclure que l’utilisation des réseaux pré-entrainés n’était pas utile pour notre tâche de classification. La nature très différentes de nos images avec celles de la base de données ImageNet sont d’après nous la cause principale qui explique pourquoi cette approche donne de
mauvais résultats.</p><br/>

<p>Les différentes techniques visant à réduire le surapprentissage (early stopping, dropout et taux d’apprentissage adaptatif) semblent améliorer nos résultats sur l’ensemble de test. Le ResNet 34, entraîné sans ces techniques, obtient une accuracy en test de 49.33% versus 52.48% avec l’entraînement utilisant ces techniques.</p><br/>

### Améliorations possibles

<p>La première amélioration qu’il serait possible d’implémenter est d’extraire le mel-spectogram des fichiers audio en version couleur plutôt qu’en teintes de gris. Ceci produirait probablement un meilleur contraste entre les signaux d’intérêt et le bruit contenu dans les images, ce qui permettrait aux réseaux de mieux classifier les données.</p><br/>

<p>Afin de régler le problème de débalancement des classes, il serait possible d’extraire plus de 3 mel-spectrogram par fichier audio pour les classes sous-représentés et de n’en extraire 3 pour les classes avec une grande quantité d’enregistrement. Nous pourrions aussi utiliser une autre métrique que l’accuracy afin de comparer nos modèles. Comme nous avons un très grand nombre de classes, le top-k accuracy ou le score F1 pourraient être appropriés.</p><br/>

<p>L’utilisation de plusieurs réseaux avec différentes architectures et effectuer un vote de majorité pour obtenir la prédiction finale pourrait aussi être une façon d’obtenir de meilleures performances.</p><br/>


## Conclusion

<p>Bien que la tâche de classifier les chants d’oiseaux n’est pas un problème simple à résoudre, le modèle le plus performant obtient une accuracy de 52.48% sur l’ensemble de test. Ceci peut sembler faible, mais puisque les données sont très bruitées et que le nombre de classe est très élevé, nous considérons ces performances comme raisonnables. En ayant accès à des ressources de calcul plus performantes et en implémentant différentes architectures plus profondes, nous pourrions probablement obtenir de meilleurs résultats. Nous croyons cependant qu’une extraction couleur et un traitement des images plus sophistiqué nous donneraient les meilleurs gains de performances.</p><br/>