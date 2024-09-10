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


## Description
<p>Nous avions d’abord choisi ce projet puisque nous souhaitions utiliser un réseau de type récurrent (RNN) plutôt qu’un réseau à couches de convolutions (CNN). Nous pensions, à priori, qu’un réseau de type RNN serait adapté au problème puisque les enregistrements sont à la base une donnée séquentielle. Cependant, suite à la lecture de différents articles sur la classification audio, nous remarquons que la technique la plus utilisée est de transformer l’enregistrement en image et d’ensuite classifier les images résultantes à l’aide d’un réseau à couches de convolution.</p><br/>
<br/>


## Transformation des enregistrements
<p>Une technique fréquemment utilisée pour transformer un fichier audio en image est d’utiliser un Mel-Spectrogram. Pour capturer l’audio numériquement, il faut généralement prélever 44 100 échantillons par seconde, c’est-à-dire 44.1 kHz, ce qui correspond à une forme d’onde pour le signal[6].
À l’aide de la méthode melspectrogram de la librairie Librosa, nous transformons ces ondes sonores en images afin de les donner ultérieurement à notre réseau de neurones.</p><br/>
<br/>


## Architecture
<p>Puisque nous cherchons à classifier des images à la suite de de la transformations des fichiers audio, nous utilisons une architecture de type réseau à couche de convolution. Nous privilégions l’architecture du ResNet (18, 34 et 50 couches). Puisque nous avons 397 classes, nous modifions aussi la taille de la couche de sortie linéaire du réseau. Nous avons aussi expérimenté légèrement avec l’architecture du VGG 11, mais les résultats obtenus n’étaient pas très prometteurs.</p><br/>
<br/>
