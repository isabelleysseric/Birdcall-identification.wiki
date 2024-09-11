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


<p align='justify'>We first started by separating each of the audio files into 5-second segments. We use a sequence length of 5 seconds since the frequency of the songs is not constant and we wanted to make sure to get at least one song per sequence. Then, we extracted the mel-spectrogram of the first 3 5-second excerpts of each audio file. We limit ourselves to the first 3 sequences because of the already present class imbalance. Indeed, by taking all the 5-second sequences contained in each of the files, the number of images for each of the classes would be even more strongly imbalanced. We use 20% of the audio files as a test set and the remaining 80% as a training set. We then used the ImageFolder class to load our data when training the network.</p><br/>

<p align='justify'>We use the Kaggle notebook since it was easier to get the competition data at the beginning. The files containing the audio excerpts have a total size of 40 GB, which makes it more difficult to use other alternatives. The Kaggle notebook allows us to use a GPU, for 36 hours per week. In addition, the available memory limit was 15 GB. These two constraints slightly limited our experiments. For example, we could not use a batch size of 512 or more with most of the tested architectures since the allocated memory was higher than the limit. In addition, since the training time of the networks varied from 5 to 8 hours, depending on the architecture used, we were limited in the number of possible experiments.</p><br/>