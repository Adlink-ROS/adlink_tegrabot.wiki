Welcome to the adlink_tegrabot wiki!
This is a more detailed tutorial about how to train your TensorFlow AI so it can recognize clothes.

## Steps
Please refer to the following wiki page:
* [[Installation of necessary package for executing TensorFlow]]
* [[TensorFlow training]]
* Deploying under ROS
    1. Modify **_object_detect.launch_**: `<include file="$(find openni2_launch)/launch/openni2.launch"/>` to your own camera
    2. Execution: `roslaunch tensorflow_object_detector object_detect.launch`  
        For unchanged package, the node will perform single shot multi-box detection (SSD) using ssd_mobilenet_v1_coco_11_06_2017 model, which is pre-trained with around 90 common objects.
    3. It is possible to change the model by editing lines in `detec_ros.py`
  
  

## 中文使用教學
歡迎各位來到凌華AI機器人 adlink_tegrabot，Github 的維基百科，以下是中文版教學
* [[安裝TensorFlow 所需的相關套件]]
* [[TensorFlow 模型訓練]]
* ROS(機器人作業系統)啟動設定
    1. 修改object_detect.launch內的 `<include file="$(find openni2_launch)/launch/openni2.launch"/>` 修改成自己的camera
    2. Execution: `roslaunch tensorflow_object_detector object_detect.launch`  
        會直接使用ssd_mobilenet_v1_coco_11_06_2017網絡模型已經訓練出90種不同物品
    3. 可替換網絡模型從detec_ros.py進行替換
  