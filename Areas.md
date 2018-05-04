This is a provider which I used to get the information from the web and manipulate the data to provide information in my project.

### Screenshot
![JSON Blob](https://github.com/michellelally/LetStudentsLet/blob/master/Screenshots/JSON.png)

* This is the API I created using [www.jsonblob.com](JSON Blob).
* It stores an array called 'areas' which lists name of all the suburbs in Galway City.
* It is used throughout the pages provided for creating a post as an ions-select to choose which area of the city the house is located or the area that they may be searching for a house in.
* The provider contains a single method, getAreasData() which returns an Observable using HTTPClient.