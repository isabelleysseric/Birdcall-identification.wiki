<p align='center'>
  <a href="https://github.com/isabelleysseric/Birdcall-identification">Birdcall-identification</a> (GitHub)
  &nbsp; • &nbsp;<a href="https://github.com/isabelleysseric/Birdcall-identification/wiki">Birdcall-identification</a> (Wiki)<br/>
  <a href="https://github.com/isabelleysseric">isabelleysseric</a> (GitHub)
  &nbsp; • &nbsp;<a href="https://isabelleysseric.com/">isabelleysseric.com</a> (Portfolio)
  &nbsp; • &nbsp;<a href="https://www.linkedin.com/in/isabelle-eysseric/">isabelle-eysseric</a> (LinkedIn) <br/>
</p>
<br/>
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
