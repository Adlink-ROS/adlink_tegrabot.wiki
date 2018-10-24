Tutorial reference: https://github.com/EdjeElectronics/TensorFlow-Object-Detection-API-Tutorial-Train-Multiple-Objects-Windows-10  

The following tutorial has 5 sections:
* [Requisition](#Requisition)
* [Protobuf data parser](#Protobuf-data-parser)
* [Image tagging](#Image-tagging)
* [Model training configuration](#Model-training-configuration)
* [AI training](#AI-training)

### Requisition
1. Download TensorFlow models at https://github.com/tensorflow/models。Be careful, you should use the same version as the reference tutorial rather than the latest version。 ([Target Commit: 079d67d](https://github.com/tensorflow/models/tree/079d67d9a0b3407e8d074a200780f3835413ef99))
2. Extract the package to your **_tensorflow/_** folder (Folder structure: **_tensorflow/models/....._** )
2. Copy **_xml_to_csv.py_** and **_generate_tfrecord.py_** from the tutorial Github to **_tensorflow/models/research/object_detection_** directory. We'll need these files in the later training process.
3. **NOTICE** Do not download "Protobuf-compiler" in the section "Other dependencies" of the tutorial Github. The version is incorrect for later compiling process. We'll download protoc-3.3.0 manually in the next step.

### Protobuf data parser
1. Download and unzip **_protoc-3.3.0-linux-x86_64.zip_**. Move directory **_/bin_** and **_/include_** by the following command:

    ```shell
    sudo mv protoc3/bin/* /usr/local/bin/  	
    sudo mv protoc3/include/* /usr/local/include/
    ```
2. Tensorflow uses Protobuf to configure AI model and training parameters. We'll build Protobuf before we can start setting AI models. cd to directory **_tensorflow/models/research/_** and execute command：

    ```shell
    # From tensorflow/models/research/
    protoc object_detection/protos/*.proto --python_out=.
    ```

3. Setup environmental variable for python
    Environment variable `PYTHONPATH` should include directory **_tensorflow/models_** ,** _tensorflow/models/research_** and **_../slim_** beneath it. We'll add everything by executing following command at **_tensorflow/models/research/_** :

    ```shell
    # From tensorflow/models/research/
    export PYTHONPATH=$PYTHONPATH:`pwd`:`pwd`/slim
    ```
    ( `pwd` will return path to current directory)

4. TensorFlow AI model
    Download your desire model at https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/detection_model_zoo.md ，**NOTE: make sure you have the corret commit: 079d67d**. ADLINK tegraBot uses ssd_mobilenet_v1_coco。  
    Extract your model and put it under **_tensorflow/models/research/object_detection_** directory.

5. Directory structure at this moment:

### Image tagging
* Install "labelImg" software
    1. `git clone https://github.com/tzutalin/labelImg`
    2. Python 2 + Qt4版

        ```shell
        sudo apt-get install pyqt4-dev-tools 
        ```
    3. Build code
    
        ```shell
        cd labelImg
        make qt4py2
        ```
    4. Run the program
    
        ```shell
        python labelImg.py
        ```

* Add detection box and label to each image manually
* LabelImg generates a .xml file after finishing all training and testing set and save the work. The XML contains label data for each image tagged. We'll use these XML to generate **TFRecords** file needed by the TnesorFLow training process.
    * Note: you need to put your training and test image set in folder **_../images/train_** and **_../images/test_**, which is under **_../models/research/object_detection/_**, respectively. (The folder needs to be created manually)

* Next, generate all the XML to a csv. We'll generate two independent CSV from train set and test set.
    * Execute `python xml_to_csv.py` under **_../models/research/object_detection_** directory  

### Model training configuration
* Now, let's generate TFRecord for TensorFlow。
    1. First, we'll modify **_generate_tfrecord.py_** from the tutorial website. You need to assign id to each of your own category. The following tag configuration code is for the ADLINK tegraBot.
    Notice that we'll need to assign the same id to the same category when writing **_labelmap.pbtxt_**.

        ```python
        def class_text_to_int(row_label):
            if row_label == 'shirts':
                return 1
            elif row_label == 'polo':
                return 2
            elif row_label == 'tshirt':
                return 3
            elif row_label == 'suit':
                return 4
            else:
                None
        ```
    2. Execute following script under **_/models/research/object_detection_**

        ```shell
        python generate_tfrecord.py --csv_input=images/train_labels.csv –image_dir=images/train --output_path=train.record 
        python generate_tfrecord.py --csv_input=images/test_labels.csv –image_dir=images/test--output_path=test.record
        ```
* Next, we'll generate labelmap file
    1. Create directory **_/training_** under **_../models/research/object_detection_**.
    2. Create file **_labelmap.pbtxt_** under **_../training_** directory. ([click here](https://github.com/Adlink-ROS/tensorflow_object_detector/blob/master/data/labels/labelmap.pbtxt) for the tegraBot version, we'll also need this file for ROS node)

* Finally , create a configure file
    1. From **_../object_detection/samples/configs_** directory, copy **_ssd_mobilenet_v1_pets.config_** to **_../object_detection/training_**.
    2. Modify the configuration: Edit **_.config_**, change target detection count and replace anything starts with `PATH_TO_BE_CONFIGURED` to a proper path (where **_labelmap.pbtxt_** locate)。

### AI training
* Run python script： `python train.py --logtostderr --train_dir=training/ --pipeline_config_path=training/ssd_mobilenet_v1_pets.config` 
    You'll see following image if the configuration is correct and the training has begun.

* In each integer step of the optimization, the TensorFlow will record the network snapshot checkpoint as **_model.ckpt-XXXX_** during the recursive training.

* If you are happy with the current step count, then we'll generate the final "frozen inference graph", with extension .pb.
    Under directory **_../object_detection_** , execute the following command. Make sure you have replace the "XXXX" after `model.ckpt-XXXX` to the .ckpt checkpoint file with maximum training step in the **_../training_** folder.
    `python export_inference_graph.py --input_type image_tensor --pipeline_config_path training/ssd_mobilenet_v1_pets.config --trained_checkpoint_prefix training/model.ckpt-XXXX --output_directory inference_graph `

* Test your trained model
    1. We'll test our result under ROS. Copy directory **_../inference_graph_** to the **_../models_** in the tensorflow_object_detector node under your ROS workspace (usually catkin_ws/src). And **_labelmap.pbtxt_** to **_../labels_** directory.
    2. Modify file system path in **../script/_detect_ros.py_** ([tegraBot example](https://github.com/Adlink-ROS/tensorflow_object_detector/blob/master/scripts/detect_ros.py))
        ```python
        MODEL_NAME =  'inference_graph_200000'
        ...
        LABEL_NAME = 'labelmap.pbtxt'
        ```