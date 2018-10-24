# 安裝TensorFlow 所需的相關套件
必要的軟體：
* ROS kinetic
* [CUDA 8.0](#CUDA-80)
* [cuDNN 6.0](#cuDNN-60)
* [TensorFlow 1.6](#TensorFlow-16)
* [ROS機器人系統 tensorflow_object_detector node 節點](#ROS-tensorflow_object_detector-node)


### CUDA 8.0  
1. 安裝上游相依套件  

    ``` 
    sudo apt-get install freeglut3-dev build-essential libx11-dev libxmu-dev libxi-dev libgl1-mesa-glx libglu1-mesa libglu1-mesa-dev
    ```  
2. 本體安裝  

    ```
    export CUDA_REPO_PKG="cuda-repo-ubuntu1604_8.0.61-1_amd64.deb“  
    wget http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1604/x86_64/${CUDA_REPO_PKG}  
    sudo dpkg -i ${CUDA_REPO_PKG}  
    sudo apt-get update 
    sudo apt-get -y install cuda  
    ```  
3. 環境變數
    以gedit開啟檔案: `sudo gedit /etc/profile`
    在最下面加入以下兩行:

    ```
    export PATH=/usr/local/cuda-8.0/bin:$PATH
    export LD_LIBRARY_PATH=/usr/local/cuda-8.0/lib64:$LD_LIBRARY_PATH
    ```  
4. 以指令 `nvcc -V` 檢查安裝是否完成  
  
### cuDNN 6.0
1. 下載、解壓縮、安裝套件檔

    ```
    CUDNN_TAR_FILE="cudnn-8.0-linux-x64-v6.0.tgz“
    wget http://developer.download.nvidia.com/compute/redist/cudnn/v6.0/${CUDNN_TAR_FILE}
    tar -xzvf ${CUDNN_TAR_FILE}
    sudo cp cuda/include/cudnn.h /usr/local/cuda/include
    sudo cp cuda/lib64/* /usr/local/cuda/lib64/
    ```
2. 接下來要建立兩個共享函式庫.so文件檔案系統連結(ln)。進入**_/usr/local/cuda/lib64/_**目錄，有**_libcudnn.so_**、**_libcudnn.so.6_**、以及**_libcudnn.so.6.0.21_**，刪除前兩個檔案，並建立檔案系統鏈

    ```
    cd /usr/local/cuda/lib64/
    sudo rm -rf libcudnn.so libcudnn.so.6
    sudo ln -s libcudnn.so.6.0.21 libcudnn.so.6
    sudo ln -s libcudnn.so.6 libcudnn.so
    ```

### TensorFlow 1.6
1. 可以直接下載已經編譯完成的.whl文件
        `git clone https://github.com/openzeka/Tensorflow-for-Jetson-TX2.git`
2. Python2.7版 arm架構

    ```
    cd Tensorflow-for-Jetson-TX2/Jetpack-3.1/1.6 
    sudo pip install tensorflow-1.6.0rc1-cp27-cp27mu-linux_aarch64.whl
    ```
3. Test tensor flow:
    a. 開啟python shell環境
    b. 輸入:
    ```
    import tensorflow as tf 
    hello = tf.constant('Hello, TensorFlow!') 
    sess = tf.Session() 
    print(sess.run(hello))
    ```
    c. 如果結果顯示： `Hello, TensorFlow!` 則表示安裝完成

### ROS tensorflow_object_detector node
機器人系統 tensorflow_object_detector 節點包
* 下載並安裝必要的節點包  
    ```
    cd ~/catkin_ws/src
    git clone https://github.com/Kukanani/vision_msgs.git
    git clone https://github.com/osrf/tensorflow_object_detector.git
    cd ~/catkin_ws && catkin_make
    ```
* **程式瑕疵**下載完成後須修改 **_scripts/detec_ros.py_**：將中心位置的image_height與image_width對調才正確
