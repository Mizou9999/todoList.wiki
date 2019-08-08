# Audit performance  
By Using Whatruns extension  that read the source code of the website we find that http://todolistme.net/ use :  
1. **widgets**:   
* Facebook.
* Google plus .
* Twitter.   
2. **Analytics**:   
* Google analytics UA : a web analytics service which measure website traffic with a lot of other features .   
 
3.**Webserver**:   
* Apache : its an OpenSource cross-platform web-server software.   
  
4.**Fonts Script**:   
* Google Fonts API : a directory of open source designer web  fonts . it serves the requested fonts to the web-pages in a compressed format that is supported by the client browser.   

5.**Javascript library**:   
* list JS:  a Javascript library used for adding search , sort, filter features to tables .  
* jQuery: A fast and feature-rich Javascript library .its an event handling , animations , and ajax features .  
* jQuery UI : a set of user interface interactions , effects, widgets,themes... built on top of jQuery library .  

6.**Advertising**:( expand Audience reach )    
* DoubleClick Ad Exchange(Adx)  
* Google AdSense ( the Most Popular )   
* Twitter Ads  
*  Google Ads 
*  Facebook Pixel.  

6.**Fonts**:  
* Abel  
* Lucida Sans Unicode  
* Lucida Grande  
* Tahoma  
* Garuda  
* Verdana  
* Sans Serif

***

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

## **competitor site:**  
 
-Using Google chrome Developer's tools we are able to measure and analyse the competitor website and we can see its quit low as below 
![compititor ](https://i.imgur.com/tYhwINP.jpg)  
**Performance** 
* Speed Index is taking 4.8s which is long(a score of <1000 is considered good) and to fix this we need to optimize the page to visually load faster.  
* Time to Interactive measure how long it takes the app to become interactive (display useful content, event handlers, respond to user interactions) in the competitor website it take 10s to fix this we need to remove unnecessary JavaScript code that occurs during page load (code splitting for example).  
* First CPU Idle First CPU Idle marks the first time at which the page's main thread is quiet enough to handle input. in the app it take 9.1s , to fix it we should minimize the number of resources that must be downloaded or executed before the page can load, and optimize the content by minimizing the size of the resources.   
* Max Potential First Input Delay measures the time from when a user first interacts with the app (click on a button for example) to the time when the browser is actually able to respond to that interaction , and the delay generally happens because the browser main thread is busy doing something else(executing a large javascript file loaded by the app for example) 
* Texture.png can save 2.55 s using a jpeg format , or even more using css sprites which is a collection of images put into a single image which will reduce the number of server requests and save bandwidth, and With CSS, we can show just the part of the image we need.  
* Minifying Html,Css and Javascript files can reduce playload sizes and script parse time   
* Remove the Jquery will make the app work much faster

***
 
**Accessibility** 
* Background and foreground colors do not have a sufficient contrast ratio. 
* Names and labels  are opportunities to improve the semantics of the controls in the app. This may enhance the experience for users of assistive technology, like a screen reader.
* Frame or iframe elements do not have a title and screen reader users rely on frame titles to describe the contents of frames.
* Image elements do not have alt attributes.  
* Form elements do not have associated labels.  
* Html element does not have a lang attribute, and if a page doesn't specify a lang attribute a screen reader assumes that the page is in the default language that the user chose when setting up the screen reader

***
**Best Practices** 
* Add a viewport meta tag to optimize the app for mobile screens.  
* Add alt attributes to the images
***

**Best Practices**   
* HTTPS : all sites should be protected with https, https prevents intruders from listening to the communication between users and the app.
* Includes front-ends Javascript libraries with known security vulnerabilities.(in this app case should update Jquery) 







  
 # These optimizations can speed up the page load:  

























