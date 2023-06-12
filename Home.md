# Missing Object Detection
> Graduation Project

## Team Members
| Student ID | Name   | Email             |
| ---------- | ------ | ----------------- |
| 201635817  | 배용호 | yhrewind2022@gmail.com 
| 201732831  | 오현호 | dhgusgh@gachon.ac.kr |
| 201835509  | 임인범 | dlsdlaqja888@gmail.com 
| 201935069  | 신승건 | ssg2864@gmail.com |

## 1. Motivation
<img src="https://github.com/MissingObjectDetection/MOD-model/assets/54919474/acccaf9a-fee7-409a-a3cc-37e8f628dffe" width="50%" height="auto"/>

As the number of lost items in public places increases every year, 

we wanted to develop an algorithm to identify lost items and develop a web service that could inform managers that lost items have occurred.


## 2. Brief Description

**Detects people and objects from Live cams or videos, identifies the relationship between objects and people, and notifies you if it is considered lost.**

## 3. Getting Started

### Download Our Django Project

```bash
git clone https://github.com/MissingObjectDetection/MOD-back.git
```

### Open Project

```bash
cd MOD-back
```

### Run Django Server (PORT: 8000)
```bash
python manage.py runserver
```


### Download Our React Project
```bash
git clone https://github.com/MissingObjectDetection/MOD-front.git
```

### Open Project
```bash
cd MOD-front/hello/
```

### Run React Project (PORT: 3000)
```bash
npm install
npm start
```

After the above steps, connect localhost
> http://localhost:3000 

## 4. How to use

### Step 1. Modify the IP address of the server for sending the video file at src/pages/VideoSend.js
```javascript
Axios.post('http://${IP address}:8000/mod/upload/', formData, config)
   .then((response) => {
        console.log('Success');
    ...
```
> Use a localhost!

### Step 2. Click and Select your video file
<img src="https://github.com/MissingObjectDetection/MOD-model/assets/54919474/fcdd3467-7b85-402d-82e4-727aee3d4c17" width="40%" height="auto"/>

### Step 3. You can receive the analyzed results from the model through a server.
<img src="https://github.com/MissingObjectDetection/MOD-model/assets/54919474/8933f971-b99a-41a8-b404-f72209cfeca4" width="60%" height="auto"/>

## 5. Model Document
### Requirements
- Python: 3.9.12
- CUDA: 11.2
### Dependencies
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

### Run Deepsort with YOLOv4 weight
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

### Make custom dataset and YOLOv4 weight
#### Labeling Dataset
<img src="https://github.com/MissingObjectDetection/MOD-model/assets/54919474/cf23487a-4a8d-469a-9a7a-a1c78bd50996" width="50%" height="auto"/>

#### Save label name to `coco.names` file
<img src="https://github.com/MissingObjectDetection/MOD-model/assets/54919474/7af9903f-cfe3-4bd5-8755-bd9154c709f4" width="50%" height="auto"/>

#### Generate model `.pb` file trained as custom dataset
```bash
darknet.exe detector train cfg/coco.data cfg/yolov4.cfg yolov4.conv.137
``` 
- Visualize real-time training rate by using `-map` option 

```bash
darknet.exe detector train cfg/coco.data cfg/yolov4.cfg yolov4.conv.137 -map
``` 
<img src="https://github.com/MissingObjectDetection/MOD-model/assets/54919474/920f1472-9ece-4e6d-9ccf-ddd5e7cdbaa9" width="50%" height="auto"/>

### Model Test trained as custom dataset
<img src="https://github.com/MissingObjectDetection/MOD-model/assets/54919474/c9f3911e-ae10-444b-bb08-67599e2d6156" width="50%" height="auto"/>
 
## 6. Project Overview

### Key Features
| Main | Request | Processing | Result |
| ---- | ------- | -----------| ------ |
| <img src="https://github.com/MissingObjectDetection/MOD-model/assets/54919474/fe8c52ea-7ae6-4118-9851-18fc79a4255f"/>|<img src="https://github.com/MissingObjectDetection/MOD-model/assets/54919474/1f4aec93-10fe-4890-9213-761f2c73010d" /> | <img src="https://github.com/MissingObjectDetection/MOD-model/assets/54919474/b4740cf8-9df0-41ca-a324-345d6a32c4e8" /> | ![image](https://github.com/MissingObjectDetection/MOD-model/assets/54919474/2f1e6155-ce1f-4e5f-810f-c6fb91d7077d) |

- Detecting Humans and Objects
- Recognizing Relationships between human and object
- Sending real-time result
- If missing event detects, Alert to user


### System Architecture
<img src="https://github.com/MissingObjectDetection/MOD-model/assets/54919474/4b42be4f-c910-49bc-8cf5-3ed2fe430d9d" width="60%" height="auto"/>

- When a client sends a request with an image, the server connects sockets to run a lost and found algorithm on the input image on the server. 
- Pass real-time results obtained during execution through the socket to the client. It is also stored in the database.
- When the algorithm is finished, the resulting image containing the bounding box is delivered to the client in response.
- The client can re-review the image results and recall the results with the data stored in the database.

### Sequence Diagram
<img src="https://github.com/MissingObjectDetection/MOD-model/assets/54919474/5167bb46-9dff-44cf-b32b-dec57389042b" width="60%" height="auto"/>

### Database schema
<img src="https://github.com/MissingObjectDetection/MOD-model/assets/54919474/412b9bd2-78cf-4241-9188-cf3cd6c7d1dc" width="60%" height="auto"/>

### Model Process
<img src="https://github.com/MissingObjectDetection/MOD-model/assets/54919474/61e93b35-6183-4d16-980a-1bf1f51fb60b" width="60%" height="auto"/>

## Reference Open Source
[Deepsort] https://github.com/theAIGuysCode/yolov4-deepsort

[FairMOT] https://github.com/ifzhang/FairMOT

[YOLOv4] https://github.com/AlexeyAB/darknet

