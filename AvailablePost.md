Once the user clicks on the 'Make a post' button from the Available page, this page is the displayed.

### Screenshot

* This page is essentially a form that gathers all the information that is provided to create an advertisement of accommodation available. 
* Each input field is given a type and uses the ngModel directive to bind the value of the input filed to the instance variables on the .ts file which is then saved in the apps local storage and also to an array.
* I tried to use as many different types of input as I possibly could and see how the ngModel directive worked for each type and to try make it realistic by gathering information that would be necessary if you were actually advertising accommodation. 

### Ionic Native - Camera
* You will notice after the input fields, there are two buttons labelled 'Take photo' and 'Choose from gallery'.
* Using the Cordova Plugin, clicking on these buttons will allow the user to take photos or upload a photo they have stored in their gallery. 
* [Ionic Docs on Camera](https://ionicframework.com/docs/native/camera/) gave me all of the information I required to allow this operation. 
* This plugin provides you with the getPicture() method which passes a parameter of options that are necessary to allow the app to use the devices camera.

### takePhoto() method.
* Inside this method an array of type CameraOptions is created which defines settings that you need to pass to the camera.
* This is needed to define the quality, what format you want the photo to be returned in, the images file encoding and the type of media you are selecting the image from.
* The image and its data has to then be stored to a variable of your choice for outputting to the screen.


**Note:**
* Supported platforms

* It is very simple navigation but in my opinion, it looks neat and appealing.
