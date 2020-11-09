# library_event.js
This file contains the code for working with events. There is one object literal called evt and inside this object literal there are three methods that will handle attaching, detaching and preventing default actions. The methods inside the object literal will be cross-browser compatible.

**code*:
[`addEventListener method`](https://www.w3schools.com/jsref/met_document_addeventlistener.asp)
[`window.event property`](https://developer.mozilla.org/en-US/docs/Web/API/Event)
[`event.returnValue`](https://developer.mozilla.org/en-US/docs/Web/API/Event/returnValue)
[`<script></script>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script)
[`disabled`](https://www.w3schools.com/tags/att_input_disabled.asp)
***
## evt object
The evt object contains three methods named attach, detach and preventDefault. Each of these methods can be accessed by using object dot notation.

## attach method
The attach method accepts three parameters. The first parameter will be the node or element whose event will be handled by this method. The second parameter will be the event that will be handled, and the third method will be the event handler function. Within the body of this method, an if statement will check the the node object for the `addEventListener method`. For older versions of IE who don't support the addEventListener method, the function checks for the attachEvent method and if it does have the attachEvent method the function will add "on" before the event name. In both cases each method will be called, passing in the eventName and handler arguments.

## detach method
Similar to the attach method, this method accepts three parameters. This method will check for the removeEventListener and the detachEvent. Just like the attachEvent the detach event requires "on" be placed at the start of the eventName. The rest of the code runs the same as the attach method by calling the methods and passing in the eventName and handler arguments.

## preventDefault method
The prevent default method cancels the default action of an event. This method accepts one parameter which contains the event object that is created when an event occurs. This object contains the `preventDefault method` that can be used to prevent the default action from happening. This method will store the event parameter if the browser is DOM compliant or it will store the `window.event property` if the event parameter is null. Next, it will use an if statement to check if the e variable has the preventDefault method, if it does it will call the method. If the method is not found then the else clause sets the `returnValue property` of the global event object to false which will cancel the event.