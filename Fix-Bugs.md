1- **Controller.js** the first bug was a typing mistake the function was **adddItem()** and it should be **addItem()** .  
2- **Store.js** a function that produce ids with random number generator , replaced with **Date.now()** which generate a number in milliseconds .   
* Not bugs but improvements:  
   1- **Controller.js** Removed an unnecessary **console.log()** .  
   2- **Store.js** Removed one for loop because the id is the same already  .  
   3- **Controller.js** Removed two for loops and replaced them with trim() .  
   4- **index.html** Add **id='toggle-all'** to the input with checkbox type to make it work .  