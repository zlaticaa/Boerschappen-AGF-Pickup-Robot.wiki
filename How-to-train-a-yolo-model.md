I used this tutorial for training the model: https://www.ejtech.io/learn/train-yolo-models
# Setup environment
- Install anaconda from [https://anaconda.com/download](https://anaconda.com/download)
- Create environment in anaconda using command: 
  `create --name yolo5-env python=3.12 -y`
- Enter environment using the command: 
  `cona ectivate yolo5-env`
- Make sure Ultralytics is installed in your environment using:
  `pip install ultralytics`
- For GPU accelerated learning make sure you have Cuda installed you can so this by running this command: `
  pip install `--upgrade torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu124`
  (or get the version for your system through here https://pytorch.org/get-started/locally/)
- To make sure you have Cuda is installed correctly run this command 
  `python -c "import torch; print(torch.cuda.get_device_name(0))"`
  This should return the name of your graphics card

# Make training data
- If you do not wish to make you own training data at first you can download one online for example this euro dataset https://www.kaggle.com/datasets/janstaffa/euro-coins-dataset
- To make our own datasets we will use label studio you can install it using this guide: https://labelstud.io/guide/install.html#Install-using-pip
- Make sure you install label studio in your anaconda environment
- `conda install psycopg2` Install this in your environment
- pip install --upgrade label-studio` install label studio in your environment
2j9mIFtSsYSRtwWI
# Setup training data
- You need to split up the data where 80% goes into the train folder and 20% in the validation folder
- The folder structure is important and need to be followed
```
model_name_folder
│   data.yaml
│
└───data
    │
 	└───train
    │   │
    │   └───images
    │   │   │   img_001.jpg
    │   │   │   ...
    │   │
    │   └───labels
    │       │   img_001.txt
    │       │   ...
    │
    └───validation
        │
        └───images
        │   │   img_002.jpg
        │   │   ...
        │
        └───labels
            │   img_002.txt
            │   ...
```
- Place your training data within these folder with the 80/20 split between the train and validation folder
- Create the data.yaml file containing the following:
```
path: C:\Users\<username>\Documents\yolo\data
train: train\images
val: validation\images

nc: 5

names: ["class1", "class2", "class3", "class4", "class5"]
```
- Path: directory to your data folder
- Train: relative path to training images folder
- Val: relative path to validation images
- nc: amount of classes in your model (names)
- Names: array of all the labels in your model

# Train your model
- Selecting a model (for our use case i need to be yolov5 or below in order to run on the oak-d pro)

| Model                                                                                    | size  <br>(pixels) | mAPval  <br>50-95 | Speed  <br>CPU ONNX  <br>(ms) | Speed  <br>A100 TensorRT  <br>(ms) | params  <br>(M) | FLOPs  <br>(B) |
| ---------------------------------------------------------------------------------------- | ------------------ | ----------------- | ----------------------------- | ---------------------------------- | --------------- | -------------- |
| [yolov5n.pt](https://github.com/ultralytics/assets/releases/download/v8.3.0/yolov5nu.pt) | 640                | 34.3              | 73.6                          | 1.06                               | 2.6             | 7.7            |
| [yolov5s.pt](https://github.com/ultralytics/assets/releases/download/v8.3.0/yolov5su.pt) | 640                | 43.0              | 120.7                         | 1.27                               | 9.1             | 24.0           |
| [yolov5m.pt](https://github.com/ultralytics/assets/releases/download/v8.3.0/yolov5mu.pt) | 640                | 49.0              | 233.9                         | 1.86                               | 25.1            | 64.2           |
| [yolov5l.pt](https://github.com/ultralytics/assets/releases/download/v8.3.0/yolov5lu.pt) | 640                | 52.2              | 408.4                         | 2.50                               | 53.2            | 135.0          |
| [yolov5x.pt](https://github.com/ultralytics/assets/releases/download/v8.3.0/yolov5xu.pt) | 640                | 53.2              | 763.2                         | 3.81                               | 97.2            | 246.4          |
This data is from: https://docs.ultralytics.com/models/yolov5/#performance-metrics

The command to train your model has a few paramaters
- data: this is your data.yaml file
- model: the model you want to use to train
	- We will use the yolov5s because its the smallest which we need for the camera
- epochs: Amount of times it goes through the dataset
	- As for the epoch it means the amount of times it will go through the whole dataset. If you have less then 200 images 60 epochs is good starting point of if you have more images you will need less epochs
- imgsz: image size which is 640

Command: (Make sure you are in conda in the right directory when trying to run this command)
`yolo detect train data=data.yaml model=yolov5s.pt epochs=60 imgsz=640`

Now it will start training and this might take some time

# Training results
After it finished it will have created some new folders in your directory like
```
model_name_folder
│   data.yaml
│
└───data
│
└───runs
	│
	└───detect
		│
		└───train
			│   result.png
			│
			└───weights
				│   best.py
				│   last.pt
```
- result.png contains a few graphs of your models performance and training. If the mAP50 score doesn’t increase above 0.60, there is likely something wrong with your dataset (such as incorrect or conflicting labels)
- best.pt / last.pt these are your models you trained the best is the best model and last the last it produced. Highly recommend using best.pt

# Testing your model
- The guide I was following made a script to run the pt files models on your computer using your webcam, video source or image to test the models detection
- Install in your directory the python script using the following command
`curl -o yolo_detect.py https://raw.githubusercontent.com/EdjeElectronics/Train-and-Deploy-YOLO-Models/refs/heads/main/yolo_detect.py`

The script has the following parameters
- model : Path to the trained model weights (e.g. “runs/detect/train/weights/best.pt”)
- source: Path to a image file (“test_img.jpg”), a folder of images (“img_dir”), a video file (“test_vid.mp4”), or the index for a connected USB camera (“usb0”).

`python yolo_detect.py --model=runs/detect/train/weights/best.pt --source=usb0`

my results using euro coin detection (my webcam is not so good with focusing close up)
<img width="640" height="480" alt="python_2CGisjrSw3" src="https://github.com/user-attachments/assets/a74e5f62-cf97-4210-9138-a5de2e0009ac" />

# Convert .pt to .blob
In order to run your new trained model on the oak-d pro we need to convert it to a .blob file which requires some conversion steps. To convert to a .blob we can use the blob converter from Luxonis https://blobconverter.luxonis.com/

To use the blob converter tool you must first convert your .pt to .onnx to do this use this python script which should run from the root directory of your project (same where data.yaml is in)
```
from ultralytics import YOLO

PathToFile = "runs/detect/train/weights/best.pt"

# convert .pt file to onnx
model = YOLO(PathToFile)
model.export(format="onnx", imgsz=640)
```
This will put an .onnx file in the same folder the best.pt file is in. Use this onnx file in the blob converter tool online.

A better way to convert to .onnx to so specify to use multiple outputs which speeds up detection
to do this install the tools-cli package from Luxonis with the following commands
```
1. git clone --recursive https://github.com/luxonis/tools.git
2. cd tools
3. pip install .
```

Then convert the .pt file to onnx using the following command
`tools best.pt --imgsz "640 640"`

In the tool you an set the amount of shaves. for my coin project i do 6 as it recommended it after running my model on the camera
<img width="938" height="35" alt="Pasted image 20260103183620" src="https://github.com/user-attachments/assets/3697c07b-895b-41fa-8fa7-ddd516a3d3a1" />

After using the tool you now have a .blob file

# Run .blob files on your oak-d pro
Make sure you have DepthAI v2 installed and not the later version v3 or higher
Install DepthAI v2 inside your environment
`pip install depthai==2.25.0.0 --only-binary=:all:`

Setup the label.txt file because it cant read them from the .blob file. WE have to make sure these match the exact order as in the yaml file