<h2 align="center">    

  <!-- GitHub -->
  <a href="https://github.com/isabelleysseric/">
    <img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" >
  </a>  

  <!-- Project Repo -->
  <a href="https://github.com/isabelleysseric/Birdcall-identification/">
    <img src="https://img.shields.io/badge/Repo-Birdcall_identification-green?style=for-the-badge&logo={Birdcall-identification}&logoColor=white" >
  </a>

  <!-- Wiki Project -->
  <a href="https://github.com/isabelleysseric/Birdcall-identification/wiki/">
    <img src="https://img.shields.io/badge/Wiki-Birdcall_identification-green?style=for-the-badge&logo={Birdcall-identification}&logoColor=white" >
  </a><br>
    
  <!-- AI Page -->
  <a href="https://isabelleysseric.ai/">
    <img src="https://img.shields.io/badge/AI-Page-blue?style=for-the-badge&logo={AI-Page}&logoColor=white" >
  </a>
    
  <!-- Portfollio -->
  <a href="https://isabelleysseric.com/Resume.html">
    <img src="https://img.shields.io/badge/Portfollio-bfbfbf?style=for-the-badge&logo={Portfollio}&logoColor=white" >
  </a>
    
  <!-- LinkedIn -->
  <a href="https://www.linkedin.com/in/isabelleysseric/">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" >
  </a>
  <!-- GMAIL -->
  <a href="mailto: isabelleysseric@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" >
  </a>
  
  <!-- Docker Hub -->
  <a href="https://hub.docker.com/u/isabelleysseric">
    <img src="https://img.shields.io/badge/Docker_Hub-2496ED?style=for-the-badge&logo={dockerhub}&logoColor=#2496ed" >
  </a>

  <!-- Gazebo Sim -->
  <a href="https://hub.docker.com/u/isabelleysseric">
    <img src="https://img.shields.io/badge/Gazebo_Sim-orange?style=for-the-badge&logo={gazebosim}&logoColor=#2496ed" >
  </a><br/>
  
</h2>
<br/>


## Introduction

<p align="justify">La section expérimentation explique les différents tests que nous avons effectués. Les paramètres d’entraînement de notre meilleur modèle se trouvent dans la section entraînement et validation de ce rapport.</p><br/>

<p align="justify"><b>Traitement des images</b>: Afin d’améliorer nos résultats, nous avons essayé différentes combinaisons par rapport à l’architecture du modèle et le traitement des images données en entrée. Le premier type de traitement d’image utilisé est le mel-spectogramme en teinte de gris. Puisque ces images semblaient être plutôt bruités, nous avons tenté un deuxième type de traitement d’image qui consistait à binariser l’image en noir et blanc. Pour y arriver, nous avons utilisé la librairie OpenCV et nous avons appliqué un masque à chacune des images. Les pixels avec une intensité plus élevé qu’un certain seuil devenaient blancs et les pixels avec une intensité plus faible devenait noir. Il était cependant difficile d’identifier le seuil optimal pour conserver un maximum d’information puisque les différences d’intensité entre le bruit et les signaux d’intérêt n’étaient pas toujours très marquées. De plus, les résultats obtenus sur les images noir et blanc ne représentaient pas une amélioration par rapport aux images originales dans aucun des cas testé, nous avons donc passé une majeure partie de nos expérimentations à utilisé les images originales.</p><br/>

<p align="justify"><b>Architecture</b>: Le premier modèle que nous avons testé était principalement pour s’assurer qu’il était possible d’apprendre nos données d’entraînement. Nous avons donc utilisé un ResNet 18 sans pré-entraînement pour 10 époques avec une batch size de 128 et un learning rate de 0.1. Nous avons utilisé la fonction de perte de l’entropie croisée puisqu’il s’agit d’une tâche de classification. De plus, l’algorithme d’optimisation de la descente stochastique du gradient a été utilisé. Lors de ce premier test, il nous a été possible de confirmer que notre réseau pouvait apprendre. Cependant 10 époques était trop peu puisque les métriques telles que la perte en validation et l’accuracy en validation n’avaient pas encore atteint de plateau. Nous avons donc augmenté le nombre d’époques à 30 et augmenté la batch size à 256 afin de diminuer le temps d’entraînement. De plus, puisque nous avons un très grand nombre de classe et qu’un débalancement des classes est présent, une batch size plus grande nous permet d’avoir un échantillon plus représentatif lors de chaque modification des poids du réseau. L’accuracy obtenu en test pour ce premier modèle est de 48.06%.</p><br/>

<p align="center">
  <img src="https://github.com/isabelleysseric/Birds-identification/blob/main/images/bird-experimentation.png" />
</p>
<p align="center">Figure 1: En A, le signal sonore transformé en mel-spectrogram tons gris et en B, les images de ton gris converti en noir et blanc.</p>
<br/>

<p align="justify">Nous avons par la suite testé, toujours avec le Resnet 18, l’utilisation du pré-entraînement. Nous avons effectué un premier test en gelant les deux premières couches et ensuite en gelant seulement la première. Les résultats obtenus en test étaient nettement inférieurs à ceux du dernier modèle, avec des valeurs d’accuracy en test de 18.97% et 34.58% respectivement. Nous croyons que cette baisse de performance est dû au fait que le ResNet a été entraîné sur la base de données ImageNet et que les images sont très différentes des nôtres. Les attributs appris sur ImageNet par les premières couches du réseau ne semblent donc pas être appropriées pour le type d’image que nous utilisons. Nous limitons donc nos entraînements futurs au réseau non-initialisé.</p><br/>

<p align="justify">Nous avons par la suite testé l’architecture du ResNet 34 en diminuant le taux d’apprentissage à 0.01 et utilisant l’algorithme d’optimisation Adam. Cet entraînement nous permet d’obtenir nos meilleurs résultats en test jusqu’à présent avec une accuracy de 49.33%. Cependant, nous remarquons que la perte en validation avait commencé à augmenter dans les 15 dernières époques. Ceci suggère donc que le réseau commence à surapprendre les données d’entraînement.</p><br/>


## Entrainement

<p align="justify">Pour régler le problème du surapprentissage nous avons utilisé trois techniques différentes, la combinaison de ces trois techniques nous a permis d’obtenir nos meilleurs résultats en test. Nous avons d’abord testé notre modèle en ajoutant un taux d’apprentissage adaptatif. Nous avons utilisé la fonction de la librairie Pytorch ReduceLROnPlateau. Cette fonction prend en entrée un argument patience qui indique après combien d’époques diminuer le taux d’apprentissage lorsque la perte en validation atteint un plateau. Nous avons aussi implémenté le early stopping. Cette technique dépend, elle aussi d’un argument patience, qui indique après combien d’époque arrêter l’entraînement lorsque la perte en validation ne diminue plus. Les poids du réseau avec la plus petite perte lors de l’entraînement sont sauvegardés et remplacent les poids du réseau en cours à la fin de l’entraînement. Le dernier test que nous avons effectué consistait à ajouter du dropout à certaines couches, encore une fois dans le but de réduire le surapprentissage du réseau.</p><br/>
<br/>


## Validation

<p align="justify">Le modèle le plus performant est le ResNet 34 avec une batch size de 256 et taux d’apprentissage initial de 0.001. L’optimiseur utilisé est Adam. Le taux d’apprentissage adaptatif, le early stopping et le dropout ont tous été utilisés sur ce réseau. L’entraînement s’est terminé après seulement 13 époques. L’accuracy en test obtenu avec ce réseau est de 52.48%.</p><br/>
<p align="center">
  <img src="https://github.com/isabelleysseric/Birds-identification/blob/main/images/bird-validation.png" />
</p>
<p align="center">Figure 2: Entraînement du Resnet 34 avec les paramètres d’entraînement spécifié ci-dessus.</p>
<br/>

<p align="justify">Nous pouvons voir dans cette figure les bénéfices du early stopping qui arrête l’entraînement à l’époque 13. Les poids utilisés pour le test sont ceux de la neuvième époque.</p><br/> 

