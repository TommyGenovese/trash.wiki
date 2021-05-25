# Our Project
### The goal of this project was to create a **_garbage recogniser and disposer_** using a RaspBerry Pi and a python program with an AI
We followed this steps:
1. take pictures of the different type of garbage for the training of the AI
2. Test the new webcams and configurate it
3. Install cv2 and try to use the webcam via python
4. Try to have the images recognized on TeachableMachine(divided by categories):
> **1.Plastic <br>
 2.Paper <br>
 3.Bio <br>
 4.iron <br>
 5.glass <br>
 6.battery <br>
 7.other.**
5. Download the code from TeachableMachine and write a code to link it to the webcam
6. Test it and hope the stream's images will be recognized

***

## Problems:

We encountered several problems but the biggest one was the **"small"** number of images used to train the machine. <br>
We used around 120 images and we thought that those images were enough, but after several attempts we understand that we needed more, much more images... around 1000/10000 images to make this program work!!<br>
Another problem was to configurate the webcam and to install the huge amount of libraris for cv2, after 3 hours of download we did it, we tried it and **it worked**



