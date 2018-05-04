# Available Page
Once you click on the Available card from the home screen, you will be navigated to a page that should look like this. 

### Screenshot

* Using the ion-cards element for outputting information that is inputted by the user, this page will display any listing that has been posted in a nice tidy layout.
* I used the Storage plugin from Ionic to store the data from the input fields on the page where the user posts listings which I then used the get() method to pull the data from storage and store it in a local instance variable. 
* This method is called using the Lifecycle events which fires an event during navigation. I made use of the ionViewDidEnter() method for this functionality which runs each time the page is about to be entered.
* The ngModel directive available to use from Angular allowed me to bind the data from the local variables on the .ts page and display the value of it on the .html file. 

