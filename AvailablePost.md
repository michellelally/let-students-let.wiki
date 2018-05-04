Once the user clicks on the 'Make a post' button from the Available page, this page is the displayed.

### Screenshot
![Available Post](https://github.com/michellelally/LetStudentsLet/blob/master/Screenshots/31938234_10209787942729928_9129032530442321920_n.png)
* This page is essentially a form that gathers all the information that is provided to create an advertisement of accommodation available. 
* Each input field is given a type and uses the ngModel directive to bind the value of the input filed to the instance variables on the .ts file which is then saved in the apps local storage and also to an array.
* I tried to use as many different types of input as I possibly could and see how the ngModel directive worked for each type and to try make it realistic by gathering information that would be necessary if you were actually advertising accommodation. 

### JSON Data
* On this page I use the Lifecycle event, ionViewDidLoad() which runs when the page is loaded.
* Inside this method, I am calling the getAreasData() method from the AreasProvider which calls the subscribe() method this assign an array with the the data from the web.
* I then use this data to populate an ion-select element which is basically a drop-down list of the areas in Galway City.
![Areas ](https://github.com/michellelally/LetStudentsLet/blob/master/Screenshots/31946828_10209787942609925_6991893208095522816_n.png)
### Ionic Native - Camera
* You will notice after the input fields, there are two buttons labelled 'Take photo' and 'Choose from gallery'.
* Using the Cordova Plugin, clicking on these buttons will allow the user to take photos or upload a photo they have stored in their gallery. 
* [Ionic Docs on Camera](https://ionicframework.com/docs/native/camera/) gave me all of the information I required to allow this feature. 
* This plugin provides you with the getPicture() method which passes a parameter of options that are necessary to allow the app to use the devices camera.

### takePhoto() method.
* Inside this method an array of type CameraOptions is created which defines settings that you need to pass to the camera.
* This is needed to define the quality, what format you want the photo to be returned in, the images file encoding and the type of media you are selecting the image from.

* The image and its data has to then be stored to a variable of your choice for outputting to the screen.
![Take Photo](https://github.com/michellelally/LetStudentsLet/blob/master/Screenshots/31776072_10209787941769904_1679049148621389824_n.png)
### choosePhoto() method.
* This method is almost identical to the takePhoto() method. There is only one change that has to be made in the CameraOptions array.
* It doesn't require a media type but instead the source of the picture needs to be set.

![Choose Photo](https://github.com/michellelally/LetStudentsLet/blob/master/Screenshots/31889036_10209787942449921_3234533574195544064_n.png)
## **Note:**
* Ionic Docs states that this feature is supported on Android, IOS, Browser and Windows, however, it doesn't allow you to upload images from your PC when it is run in a browser which makes the listings pages look quite bare without a photo.
* This is why I recommend this app is run using a mobile device.
* I only allowed for one photo to be uploaded at a time because it just seemed a bit unnecessary and it would have complicated things when displaying the image on the ion-card on the Available page.
