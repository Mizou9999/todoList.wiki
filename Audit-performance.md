## Todo-list App performance
 -Using Google chrome Developer's tools we are able to measure and analyse the performance of our application and we can see its high but the Accessibility, best practice And SEO are not so , like in the image bellow 
![our app performance](https://i.imgur.com/HnwqaxL.jpg)   

***

 **Accessibility**:  
*  **The background color** do not have sufficient contrast ratio (Low-contrast text is difficult or impossible to read for many users), Failing Elements with the contrast are an **h1** and the **p** tags in the footer.  
*  **Names and labels** : The input must have a label , in the input with the class 'new-todo' and the placeHolder 'what needs to be done ?' have no label .

***

**Best Practice**:  
![best practice](https://i.imgur.com/sLvZmQh.jpg)
* there is 12 requests using http/1 , but using http2 it can serve the app resources faster, and with less data moving.  

***

**SEO**: 
* Add a viewport meta tag to optimize the app for mobile screens. (Does not have a < meta name='viewport' > tag with width or initial-scale) .  
* Document doesn't use legible font sizes, Font sizes less than 12px are too small to be legible and require mobile visitors to “zoom” in order to read.   
* Interactive elements like buttons and links should be large enough (48x48px), and have enough space around them, to be easy enough to tap . 
* Document does not have a meta description,Descriptions can be displayed in Google's search results. High-quality, unique descriptions can make results more relevant to search users and can increase the app search traffic.

***
* There is also a learn.json ajax call who takes 2 seconds  but actually it is missing . 

***

**competitor site:**  
