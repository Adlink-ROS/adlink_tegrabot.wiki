教學參考網站: https://github.com/EdjeElectronics/TensorFlow-Object-Detection-API-Tutorial-Train-Multiple-Objects-Windows-10  
以下教學分為五個階段，分別為：
* [前置準備](#前置準備)
* [Protobuf 資料結構協定套件](#Protobuf-資料結構協定套件)
* [影像標註](#影像標註)
* [模型訓練設定](#模型訓練設定)
* [AI模型訓練](#AI模型訓練)

### 前置準備
1. 下載TensorFlow 的完整模型套件 https://github.com/tensorflow/models。 注意不要安裝最新版本，而是以教學網站的版本為主。 ([教學目標提交(Commit): 079d67d](https://github.com/tensorflow/models/tree/079d67d9a0b3407e8d074a200780f3835413ef99))
2. 解壓縮以上軟體包至 tensorflow/ 資料夾下(結構：_tensorflow/models/....._)
2. 將教學網站內的 **_xml_to_csv.py_** 與 **_generate_tfrecord.py_** 複製到 _tensorflow/models/research/object_detection_ 目錄內，後面訓練時需要使用到
3. **注意** 教學網站 Other dependencies 中的 Protobuf-compiler 指令不要下載。下載後版本過低，後面編譯會有問題，需要手動去下載protoc-3.3.0版(見下一步驟)。

### Protobuf 資料結構協定套件
1. 自行下載 **_protoc-3.3.0-linux-x86_64.zip_** 後解壓縮，並將內部 _/bin_ 以及 _/include_ 目錄下的東西移動到指定地點

    ```shell
    sudo mv protoc3/bin/* /usr/local/bin/  	
    sudo mv protoc3/include/* /usr/local/include/
    ```
2. 由於 Tensorflow 目標偵測的程式介面使用 Protobufs 來設定模型和訓練參數。所以在設定AI模型結構之前，我們須先手動編譯 Protobuf。移動到目錄 _tensorflow/models/research/_ ，並執行以下指令：

    ```shell
    # From tensorflow/models/research/
    protoc object_detection/protos/*.proto --python_out=.
    ```

3. 設定python使用之環境變數
    環境變數`PYTHONPATH`應該要包含_tensorflow/models_ 、 _tensorflow/models/research_ 以及其下的 _slim_ 目錄。我們首先切換到 _tensorflow/models/research/_ 目錄，定執行以下指令：

    ```shell
    # From tensorflow/models/research/
    export PYTHONPATH=$PYTHONPATH:`pwd`:`pwd`/slim
    ```
    (`pwd`指令用以回傳目前終端機所在目錄)
4. AI網絡模型下載
    開啟 https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/detection_model_zoo.md ，**注意需使用前述之提交版本079d67d**，下載欲使用之模型。在凌華 tegraBot 上我們用的是 ssd_mobilenet_v1_coco。  
    將下載的模型解壓縮放至 _tensorflow/models/research/object_detection_ 目錄內。

5. 節至目前為止的目錄結構：(見下圖)

### 影像標註
* 軟體安裝
    1. `git clone https://github.com/tzutalin/labelImg`
    2. Python 2 + Qt4版

        ```shell
        sudo apt-get install pyqt4-dev-tools 
        ```
    3. 建譯
    
        ```shell
        cd labelImg
        make qt4py2
        ```
    4. 標註軟體執行
    
        ```shell
        python labelImg.py
        ```

* 手動為每張照片新增標註框以及物件標籤
* 步驟3：標註完所有的訓練以及測試影像後，LabelImg 會產生一個 .xml 檔，這個 .xml 包含了每張影像標籤數據的資料。在之後的步驟這個 .xml 檔產生出做為 TensorFlow 訓練所需的 **TFRecords**。
    * 注意:訓練與測試影像要分別放到 _../models/research/object_detection/_ 目錄下的 _../images/train_ 和 _../images/test_ (須手動新增資料夾)

* 步驟4:將所有的xml檔轉成csv檔，train與test各會產生一個csv檔
    * 在/models/research/object_detection目錄下運行 `python xml_to_csv.py`

### 模型訓練設定
* 步驟5：產生 TFRecord 檔。
    1. 修改之前在參考網站下載的 **_generate_tfrecord.py_** ，根據自行定義的標籤定義流水號。以下是凌華 tegraBot 上面訓練的標籤
    注意，之後產生 **_labelmap.pbtxt_** 檔時，要使用相同的編號分配。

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
    2. 在 _/models/research/object_detection_ 目錄下執行轉檔程式

        ```shell
        python generate_tfrecord.py --csv_input=images/train_labels.csv –image_dir=images/train --output_path=train.record 
        python generate_tfrecord.py --csv_input=images/test_labels.csv –image_dir=images/test--output_path=test.record
        ```
* 步驟6: 產生 labelmap 文件
    1. 在 _../models/research/object_detection_ 下新增資料夾 _/training_
    2. 在 _../training_ 目錄下新增 **_labelmap.pbtxt_** (在ROS中也會用到，[點此下載](https://github.com/Adlink-ROS/tensorflow_object_detector/blob/master/data/labels/labelmap.pbtxt) tegraBot 使用的版本)

* 步驟7：新增模型設定檔  
    1. 到 _../object_detection/samples/configs_ 目錄下將 **_ssd_mobilenet_v1_pets.config_** 文件複製到 _../object_detection/training_ 資料夾內。
    2. 修改 **_.config_** 文件：修改偵測種類數量，並換掉文件中所有以`PATH_TO_BE_CONFIGURED`開頭的路徑 (指向**_labelmap.pbtxt_**所在目錄)。

### AI模型訓練
* 執行python： `python train.py --logtostderr --train_dir=training/ --pipeline_config_path=training/ssd_mobilenet_v1_pets.config` 
    如果設定都正確會看到以下圖示，表示開始訓練。

* 訓練遞迴過程中，每一個最佳化整步數的階段，類神經網路都會把當下的網路模型儲存成 **_model.ckpt-XXXX_** 暫存檔。

* 如果滿意節至目前為止的步數，則最後一步是生成「網絡凝態介面」(frozen inference graph)，副檔名以 .pb 表示。
    到 _../object_detection_ 目錄下執行下述指令。其中 `model.ckpt-XXXX` 的 「XXXX」 應替換為 _../training_ 目錄中編號(步數)最大的.ckpt文件。
    `python export_inference_graph.py --input_type image_tensor --pipeline_config_path training/ssd_mobilenet_v1_pets.config --trained_checkpoint_prefix training/model.ckpt-XXXX --output_directory inference_graph `

* 訓練成果檢測
    1. 訓練完成後，將 _../inference_graph_ 目錄複製到ROS工作區，tensorflow_object_detector 節點中的 _../models_ 下； **_labelmap.pbtxt_** 複製到節點中 _../labels_ 目錄下。
    2. 修改 **../script/_detect_ros.py_** 中的檔案指向 ([tegraBot的範例](https://github.com/Adlink-ROS/tensorflow_object_detector/blob/master/scripts/detect_ros.py))
        ```python
        MODEL_NAME =  'inference_graph_200000'
        ...
        LABEL_NAME = 'labelmap.pbtxt'
        ```