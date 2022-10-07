<p align='center'>
  <a href="https://github.com/isabelleysseric/Birdcall-identification">Birdcall-identification</a> (GitHub)
  &nbsp; • &nbsp;<a href="https://github.com/isabelleysseric/Birdcall-identification/wiki">Birdcall-identification</a> (Wiki)<br/>
  <a href="https://github.com/isabelleysseric">isabelleysseric</a> (GitHub)
  &nbsp; • &nbsp;<a href="https://isabelleysseric.com/">isabelleysseric.com</a> (Portfolio)
  &nbsp; • &nbsp;<a href="https://www.linkedin.com/in/isabelle-eysseric/">isabelle-eysseric</a> (LinkedIn) <br/>
</p>
<br/>
<br/>


<p align='justify'>Nous avons d’abord commencé par séparer chacun des fichiers audio en segments de 5 secondes. Nous utilisons une longueur de séquence de 5 secondes puisque la fréquence des chants n’est pas constante et nous voulions nous assurer d’obtenir au moins un chant par séquence. Par la suite, nous avons extrait le mel-spectrogramme des 3 premiers extraits de 5 secondes de chaque fichier audio. Nous nous limitons aux 3 premières séquences en raison du débalancement déjà présent des classes. En effet, en prenant toutes les séquences de 5 secondes contenues dans chacun des fichiers, le nombre d’images pour chacune des classes serait encore plus fortement débalancé. Nous utilisons 20% des fichiers audio comme ensemble de test et le 80% restant comme ensemble l’entraînement. Nous avons ensuite utilisé la classe ImageFolder pour charger nos données lors de l’entraînement du réseau.</p><br/>

<p align='justify'>Nous utilisons le Kaggle notebook puisqu’il était plus facile au départ d’obtenir les données de la compétition. Les fichiers contenant les extraits audio ont une taille totale de 40 Gb, ce qui rend l’utilisation d’autre alternative plus difficile. Le Kaggle notebook nous permet d’utiliser un GPU, à raison de 36 heures par semaine. De plus, la limite de mémoire disponible était de 15 Gb. Ces deux contraintes ont légèrement limité nos expérimentations. Par exemple, nous ne pouvions utiliser une batch size de 512 ou plus avec la plupart des architectures testées puisque la mémoire allouée était supérieure à la limite. De plus, puisque la durée d’entraînement des réseaux variait de 5 à 8 heures, selon l’architecture utilisée, nous étions limités quant au nombre d’expérimentations possibles.</p><br/>