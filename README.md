# MatLab--Object-detection-Extraction-and-Motion-Tracking-

Implementing moving object detection and then applying a motion tracking algorithm. Then, outputing a video for each tracked object, the final output have multiple videos with each video having only one object and the rest of the image is black.

A MATLAB script that finds the people walking through a video, cuts each detected person out of the frame and places them on a black canvas, and writes one RGB video per person. It was built as the Final Project of the Advanced Media Lab course (DMET1002).

| Input frame | Output video 1 | Output video 2 |
| --- | --- | --- |
| ![Input frame 360](Input%20Images/360.jpg) | ![Output 1, frame 360](Ouput%20Images%201/360.jpg) | ![Output 2, frame 360](Output%20Images%202/360.jpg) |

## Task

1. Read the video and extract the different video frames into images.
2. Convert the video frames from RGB to Grayscale.
3. Find and use any predefined algorithm capable of detecting and classifying people within images.
4. Use the algorithm to draw bounding boxes around the objects.
5. Track the objects within the scene.
6. Extract each tracked object within a separate video (the table at the top shows an example).
7. The output should be a number of videos according to the tracked objects (ex: 2 tracked objects = 2 output videos).
8. The output videos must be RGB.

## Method

1. **Read the video** `input.mp4` with `VideoReader`. A commented block in `FinalProject.m` exports every frame to `Input Images/` (413 frames).
2. **Detect people** in each frame with MATLAB's pretrained ACF people detector (`peopleDetectorACF` and `detect`), which returns a bounding box and a score per person.
3. **Extract each person**: every bounding box is cropped with `imcrop` and pasted at the same position on a black 720 x 480 RGB frame.
4. **One stream per object**: with two detections, the first person goes to output 1 and the second to output 2; with one detection, that person is written to both outputs; with none, both outputs get a black frame.
5. **Save the frames** as JPG images in `Ouput Images 1/` and `Output Images 2/`.
6. **Write the videos**: the saved frames are read back in order and written to `Output1.avi` and `Output2.avi`.

## Tech stack

- MATLAB
- Computer Vision Toolbox (`peopleDetectorACF`)
- Image Processing Toolbox (`imcrop`)

## Repository structure

```
.
├── FinalProject.m      # detection, extraction and video export
├── input.mp4           # input video
├── Input Images/       # 413 extracted input frames
├── Ouput Images 1/     # 413 frames of the first object
├── Output Images 2/    # 413 frames of the second object
├── Output1.avi         # video of the first object
├── Output2.avi         # video of the second object
└── README.md
```

## How to run

1. Open the repository folder in MATLAB with the Computer Vision Toolbox and the Image Processing Toolbox.
2. In `FinalProject.m`, change the hard-coded paths (`D:\...\Final Project\Ouput Images 1\` and `...\Output Images 2\`) to the two output folders on your machine.
3. Run `FinalProject.m`. It prints the boxes and scores per frame and writes `Output1.avi` and `Output2.avi` at the end.

## Results

The repository holds the 413 input frames, the 413 frames of each output stream and the two output videos `Output1.avi` and `Output2.avi`. In frames with two people, each output video shows one of them on a black background (see the table at the top).

## Author

Abdelrahman Abdelrahman — https://abdelrahman.eu
