## Step Detector App

The step detector mobile application tracks the user's footsteps when they click a button to begin tracking their movements.
Simply tap 'start pedometer' to begin tracking footsteps and 'stop pedometer' to stop tracking footsteps. 

(Note: When walking, you sometimes have to move the phone up and down in order for the steps to register.  For best results, jogging in place almost always triggers the android motion sensor).

## Mobile Lesson 4

## Eye/Smile Detection App

Using the built in Android camera and FaceDetector API, results showing which people smiled or had their eyes closed during a video is displayed in a listview. The camera will display an overlay or different colored rectangles over a person's face indicating that the application has detected a human face.  Once a human face has been captured, the probabilities that a person is smiling or has eyes open is saved, regardless if the person goes out of frame.

Currently, it is difficult to tell which person smiled or had eyes open in the listview.  Each person is assigned an id when their face is captured but there is no way to tell who the person is.