# Installation of necessary package for executing TensorFlow
Required installations:
* ROS kinetic
* [CUDA 8.0](#CUDA-80)
* [cuDNN 6.0](#cuDNN-60)
* [TensorFlow 1.6](#TensorFlow-16)
* [ROS tensorflow_object_detector node](#ROS-tensorflow_object_detector-node)


### CUDA 8.0  
1. Dependencies  

    ``` 
    sudo apt-get install freeglut3-dev build-essential libx11-dev libxmu-dev libxi-dev libgl1-mesa-glx libglu1-mesa libglu1-mesa-dev
    ```  
2. Installation  

    ```
    export CUDA_REPO_PKG="cuda-repo-ubuntu1604_8.0.61-1_amd64.deb“  
    wget http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1604/x86_64/${CUDA_REPO_PKG}  
    sudo dpkg -i ${CUDA_REPO_PKG}  
    sudo apt-get update 
    sudo apt-get -y install cuda  
    ```  
3. Environmental variables
    Open the file: `sudo gedit /etc/profile`
    Add following lines a the bottom:

    ```
    export PATH=/usr/local/cuda-8.0/bin:$PATH
    export LD_LIBRARY_PATH=/usr/local/cuda-8.0/lib64:$LD_LIBRARY_PATH
    ```  
4. check if installation is good by `nvcc -V`  
  
### cuDNN 6.0
1. Download, extract and install

    ```
    CUDNN_TAR_FILE="cudnn-8.0-linux-x64-v6.0.tgz“
    wget http://developer.download.nvidia.com/compute/redist/cudnn/v6.0/${CUDNN_TAR_FILE}
    tar -xzvf ${CUDNN_TAR_FILE}
    sudo cp cuda/include/cudnn.h /usr/local/cuda/include
    sudo cp cuda/lib64/* /usr/local/cuda/lib64/
    ```
2. Creating alias of shared library object (.so). There are two files that need the steps.
    The directory **_/usr/local/cuda/lib64/_** should contains following files:**_libcudnn.so_**, **_libcudnn.so.6_**, **_libcudnn.so.6.0.21_**. We need to delete the first two files.

    ```
    cd /usr/local/cuda/lib64/
    sudo rm -rf libcudnn.so libcudnn.so.6
    sudo ln -s libcudnn.so.6.0.21 libcudnn.so.6
    sudo ln -s libcudnn.so.6 libcudnn.so
    ```

### TensorFlow 1.6
1. First, clone repository that contains the already-compiled .whl file.
        `git clone https://github.com/openzeka/Tensorflow-for-Jetson-TX2.git`
2. For Python2.7 in ARM architecture

    ```
    cd Tensorflow-for-Jetson-TX2/Jetpack-3.1/1.6 
    sudo pip install tensorflow-1.6.0rc1-cp27-cp27mu-linux_aarch64.whl
    ```
3. Test tensor flow:
    a. Initial python shell environment by terminal command: `python`
    b. Test TensorFlow module by:
    ```
    import tensorflow as tf 
    hello = tf.constant('Hello, TensorFlow!') 
    sess = tf.Session() 
    print(sess.run(hello))
    ```
    c. The installation is success if the output shows `Hello, TensorFlow!`.

### ROS tensorflow_object_detector node (if you want to replicate our repo yourself)
* Clone and build necessary packages
    ```
    cd ~/catkin_ws/src
    git clone https://github.com/Kukanani/vision_msgs.git
    git clone https://github.com/osrf/tensorflow_object_detector.git
    cd ~/catkin_ws && catkin_make
    ```
* **Fix bug**: Modify the script **_scripts/detec_ros.py_**
    Reverse `image_height` and `image_width`
