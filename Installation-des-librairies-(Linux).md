Toutes ces installations on été effectué sur la configuration suivante:

> OS: Linux Ubuntu 18.04 LTS

> architecture: 64 bits

# installation de Open CV sous Linux

## Mise à jour de Ubuntu/linux

> sudo apt-get update
> sudo apt-get upgrade

## installation des dépendances

**ATTENTION** certaines librairies peuvent ne plus être disponible. Dans ce cas il est nécessaire de la rechercher avec la commande
> apt search xxxxx

la liste des dépendances peut être trouvée sur le site de OpenCV à cette adresse:
[OpenCV Dependencies](https://docs.opencv.org/2.4/doc/tutorials/introduction/linux_install/linux_install.html)

en résumé:
Compilateur et git:
> sudo apt-get install build-essential cmake git

requis pour openCV
> sudo apt-get install libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev

optionnel:
> sudo apt-get install python-dev python-numpy libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libjasper-dev libdc1394-22-dev

## telechargement de OpenCV

Nous allons cloner le répertoire git d'OpenCV

> **$** sudo -s

> **$** cd /opt

> **/opt$** git clone https://github.com/Itseez/opencv.git

> **/opt$** git clone https://github.com/Itseez/opencv_contrib.git


Il est important par la suite de changer de branche, pour une version moins récente, car la version 
4.0 de OpenCV est très différente de celle que nous utilisons, pour cela:

> cd opencv

> git checkout 3.4.1

> cd ../opencv_contrib

> git checkout 3.4.1

## installation de OpenCV

> **/opt$** cd opencv

> **/opt/opencv$** mkdir release

> **/opt/opencv$** cd release

> **/opt/opencv/release$** cmake -D BUILD_TIFF=ON -D WITH_FFMPEG=1 -D WITH_CUDA=OFF -D ENABLE_AVX=OFF -D WITH_OPENGL=OFF -D WITH_OPENCL=OFF -D WITH_IPP=OFF -D WITH_TBB=ON -D BUILD_TBB=ON -D WITH_EIGEN=OFF -D WITH_V4L=OFF -D WITH_VTK=OFF -D BUILD_TESTS=OFF -D BUILD_PERF_TESTS=OFF -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local -D OPENCV_EXTRA_MODULES_PATH=/opt/opencv_contrib/modules /opt/opencv/

Cette opération peu direr 10 à 15 minutes:

> **/opt/opencv/release$** make -j4 (remplacer 4 par le nombre de coeurs de votre ordinateur)

>**/opt/opencv/release$** make install

>**/opt/opencv/release$** ldconfig

>**/opt/opencv/release$** exit

>**/opt/opencv/release$** cd ~
