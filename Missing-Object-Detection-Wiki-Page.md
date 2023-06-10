# Graduation Project
## Contents

## Members
| Student ID | Name   | Email             |
| ---------- | ------ | ----------------- |
|            | 배용호 |                   |
|            | 오현호 |                   |
|            | 임인범 |                   |
| 201935069  | 신승건 | ssg2864@gmail.com |

## Motivation
## Project Description
## Tech Stack
`React.js`, `Django`, `Tensorflow`, `OpenCV`, 

## How to Use
## Demo Video

## Install
```
activation==0.1.0
anaconda-navigator==2.1.4
conda==4.12.0
config==0.5.1
cython-bbox==0.1.3
cytoolz==0.11.0
einops==0.4.1
install==1.3.5
keras==2.10.0
Keras-Preprocessing==1.1.2
pandas==1.1.5
Pillow==9.0.1
tensorflow==2.10.0
torch==1.7.1
torchvision==0.8.2
yacs==0.1.8
```

## Run Deepsort with YOLOv4 weight
```bash
# Run yolov4 deep sort object tracker on video
python object_tracker.py --video ${your input video path} --output ${your output video path} --model yolov4
```
> default input video path → ./data/video/{file_name}

> default output video path → ./outputs/demo.avi
```bash
# Run yolov4 deep sort object tracker on webcam (set video flag to 0)
python object_tracker.py --video 0 --output ${your output video path} --model yolov4
```
> default output video path → ./outputs/webcam.avi

## Make custom dataset and YOLOv4 weight
### Labeling Dataset
![image](https://github.com/MissingObjectDetection/MOD-model/assets/54919474/cf23487a-4a8d-469a-9a7a-a1c78bd50996)
### Save label name to `coco.names` file
![image](https://github.com/MissingObjectDetection/MOD-model/assets/54919474/7af9903f-cfe3-4bd5-8755-bd9154c709f4)

### Generate model `.pb` file trained as custom dataset
```bash
darknet.exe detector train cfg/coco.data cfg/yolov4.cfg yolov4.conv.137
``` 
- Visualize real-time training rate by using `-map` option 

```bash
darknet.exe detector train cfg/coco.data cfg/yolov4.cfg yolov4.conv.137 -map
``` 
<img src="https://github.com/MissingObjectDetection/MOD-model/assets/54919474/920f1472-9ece-4e6d-9ccf-ddd5e7cdbaa9" width="60%" height="auto"/>

### Model Test trained as custom dataset
<img src="https://github.com/MissingObjectDetection/MOD-model/assets/54919474/c9f3911e-ae10-444b-bb08-67599e2d6156" width="60%" height="auto"/>
 
## Project Overview

### System Architecture
<img src="https://github.com/MissingObjectDetection/MOD-model/assets/54919474/4b42be4f-c910-49bc-8cf5-3ed2fe430d9d" width="60%" height="auto"/>

### Sequence Diagram
<img src="https://github.com/MissingObjectDetection/MOD-model/assets/54919474/5167bb46-9dff-44cf-b32b-dec57389042b" width="60%" height="auto"/>

### Database schema
<img src="https://github.com/MissingObjectDetection/MOD-model/assets/54919474/412b9bd2-78cf-4241-9188-cf3cd6c7d1dc" width="60%" height="auto"/>

## Reference Open Source
[Deepsort] https://github.com/theAIGuysCode/yolov4-deepsort

[FairMOT] https://github.com/ifzhang/FairMOT

[YOLOv4] https://github.com/AlexeyAB/darknet

