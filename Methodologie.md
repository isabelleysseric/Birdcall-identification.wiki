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


<p align='justify'>Nous avons d’abord commencé par séparer chacun des fichiers audio en segments de 5 secondes. Nous utilisons une longueur de séquence de 5 secondes puisque la fréquence des chants n’est pas constante et nous voulions nous assurer d’obtenir au moins un chant par séquence. Par la suite, nous avons extrait le mel-spectrogramme des 3 premiers extraits de 5 secondes de chaque fichier audio. Nous nous limitons aux 3 premières séquences en raison du débalancement déjà présent des classes. En effet, en prenant toutes les séquences de 5 secondes contenues dans chacun des fichiers, le nombre d’images pour chacune des classes serait encore plus fortement débalancé. Nous utilisons 20% des fichiers audio comme ensemble de test et le 80% restant comme ensemble l’entraînement. Nous avons ensuite utilisé la classe ImageFolder pour charger nos données lors de l’entraînement du réseau.</p><br/>

<p align='justify'>Nous utilisons le Kaggle notebook puisqu’il était plus facile au départ d’obtenir les données de la compétition. Les fichiers contenant les extraits audio ont une taille totale de 40 Gb, ce qui rend l’utilisation d’autre alternative plus difficile. Le Kaggle notebook nous permet d’utiliser un GPU, à raison de 36 heures par semaine. De plus, la limite de mémoire disponible était de 15 Gb. Ces deux contraintes ont légèrement limité nos expérimentations. Par exemple, nous ne pouvions utiliser une batch size de 512 ou plus avec la plupart des architectures testées puisque la mémoire allouée était supérieure à la limite. De plus, puisque la durée d’entraînement des réseaux variait de 5 à 8 heures, selon l’architecture utilisée, nous étions limités quant au nombre d’expérimentations possibles.</p><br/>