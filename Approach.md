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
<p>We initially chose this project because we wanted to use a recurrent network (RNN) rather than a convolutional network (CNN). We thought, a priori, that an RNN would be suitable for the problem since the recordings are basically sequential data. However, after reading different articles on audio classification, we noticed that the most used technique is to transform the recording into an image and then classify the resulting images using a convolutional network.</p><br/>
<br/>

## Transformation of recordings
<p>A frequently used technique to transform an audio file into an image is to use a Mel-Spectrogram. To capture audio digitally, it is generally necessary to take 44,100 samples per second, that is to say 44.1 kHz, which corresponds to a waveform for the signal[6].
Using the melspectrogram method from the Librosa library, we transform these sound waves into images in order to subsequently give them to our neural network.</p><br/>
<br/>

## Architecture
<p>Since we are looking to classify images following the transformation of audio files, we use a convolutional layer network architecture. We favor the ResNet architecture (18, 34 and 50 layers). Since we have 397 classes, we also modify the size of the linear output layer of the network. We also experimented slightly with the VGG 11 architecture, but the results obtained were not very promising.</p><br/>
<br/>
