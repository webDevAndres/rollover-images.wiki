# rollover.js
This file is the main file for the application.

**code*:
[`new Image() object`](https://www.w3schools.com/jsref/dom_obj_image.asp)
[`window.event property`](https://developer.mozilla.org/en-US/docs/Web/API/Event)
[`event.returnValue`](https://developer.mozilla.org/en-US/docs/Web/API/Event/returnValue)
***
## $ function expression
This function accepts a parameter that contains the name of an id. This function will use the document.getElementById() method to reference the element/object with that id attribute and return the element/object.

## createRollover function
This  function accepts three parameters, the img object, the url for the second image, and the alt attribute for the second image. The method will first store the src attribute and the alt attribute of the first image into two variables. Next, this method preloads the second images. This can be accomplished by creating a `new Image() object` and storing that in a variable named image. This creates a new image node that's empty. Then, the url of the second image that is to be preloaded is stored in the new src property of the image object. This causes the web browser to preload the image.


## mouseover event handler
This function changes the src and alt attributes to that of the second image when the mouse goes over the image.

## mouseout event handler
This function sets the src and alt attributes back to the first image when the mouse leaves the image.

## attaching the event handlers
To get everything to work right, the createRollover function uses the attach method in the event library to attach these event handlers to the image tag's events. Here you can see that the imgTag, the name of the event and the function that handles the event are being passed to the attach method of the evt object literal.

## onload event handler
When the page loads this function calls the createRollover function twice. Each time it passes the image tag for the rollover and the url and alt values for the second image.