# **Welcome to the 'Let Students Let' wiki!**

### 'Let Students Let' is an app designed for the students of Galway City who are continuously struggling with the lack of accommodation and suitable housing.

**I have created this on behalf of the project my course as assigned as part of our Mobile Applications Development Project.**
***
## How it works: 

* This app is provide a basic advertising process where the user is able to upload a post to advertise an availability they may have or if they are on the house hunt. 

* Once a post has been added, it will be listed on a page with all the other advertisements on the available or wanted pages to allow the user to browse through the ads posted. 

Please do navigate through the different Wiki pages and let me explain the ins and the outs of the functionality of each page I've created for this app. 

### Issues: 
* The main issue I have had while creating this project, is that I extremely struggled with using the ngFor directive to allow the app to display as many ads on the listings pages that are created by the user. 
* I was trying to assign all the information inputted from the AvailablePost/WantedPost pages to an object array.
* Once I done this, I tried a numerous amount of different paths to allow the data to be available between pages. I searched the web for hours and read so many different forums and done everything that was suggested without any luck from any of them. 
* The closest I got to getting it working, was using navCtrl to push the array and then storing it to a local array using navParams.get(). It ran a couple of times, but then I just kept getting an 'invalid link' error. 
* I also tried setting the array in storage and I seen online that a lot of people suggested JSON.stringify() to store it then getting the information using JSON.parse() which also proved to be unsuccessful.
* I began to run out of time to get the rest of the project completed and decided to keep working on how to improve this and get a better understanding of how it works.
* Please refer to my [Screenshots folder](https://github.com/michellelally/LetStudentsLet/tree/master/Screenshots) for pictures of some code snippets of what I was doing and maybe let me know what I was doing wrong.

### Conclusion
* There are so many features I would've loved to include in my project. Unfortunately, with having several exams, other project deadlines and my current skill set, I didn't have enough time or knowledge to implement them all.
* I do plan on continuing to learn about Ionic and hopefully over the next few months I will be able to add some of the following features: 

* Learning and understanding how to use object arrays and ngFor to display multiple listings.
* User profiles would be another essential which I would like to include for gathering information about the person advertising and searching for accommodation.
* Linking the app to Facebook for the same reason as above. Also, it is a great tool for communication and I think a link to a users Messenger would be very useful.
* Allow the user to upload multiple photos of a room/house instead of just one.
* Functionality for removing posts would be essential once I am able to display multpiple ads.
* Using the phones location hardware for getting where the accommodation is available. 
