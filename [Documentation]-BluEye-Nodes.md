**Init**

![Init Node](https://cloud.githubusercontent.com/assets/1334174/8038714/15ba516c-0dd3-11e5-9f59-e5f5496ebe4b.PNG)

> Initialize function. This should be called after **all** properties are set.

***

**Get Texture**

![Get Texture Node](https://cloud.githubusercontent.com/assets/1334174/8038788/92696914-0dd3-11e5-874c-6e48ddb1e964.PNG)

> Returns a reference to the BLUI drawing texture.

> Returns: Texture2D Reference

***

**Get Material Instance**

![Get Material Instance](https://cloud.githubusercontent.com/assets/1334174/8038911/59fa4ce6-0dd4-11e5-8216-dbca0c16c657.PNG)

> Returns a reference to a material instance used for drawing in BLUI

> Returns: Material Instance Dynamic Reference 

***

**Execute JS**

![Execute JS](https://cloud.githubusercontent.com/assets/1334174/8039042/30fdb610-0dd5-11e5-83d7-ffa78d71525f.PNG)

> Runs a single line of Javascript within the context of the current loaded page

***

**Execute Javascript With Params**

![JS With Params](https://cloud.githubusercontent.com/assets/1334174/8039272/94779750-0dd6-11e5-9cae-c26a5364cb8b.PNG)

(Above runs: `doThing("hello", 10.5, {"foo":"bar"}, "11");`)

> Runs a specified Javascript method by name, along with parameters defined as an Array of strings.

> Each element in the array will be passed into the function in order and separated by a ,

> If you want to pass a JSON string as an object, simply don't put quotes around the outside braces {"foo" : "bar"}

> If you want to pass a number, do similar: 10.5

> To pass as a string, place quotes around the param when adding to the array: "11" and "hello" are strings

***

**Load URL**

![load url](https://cloud.githubusercontent.com/assets/1334174/8039358/231d1494-0dd7-11e5-8469-51b24e3ed249.PNG)

> Causes the browser to load the specified URL

***

**Left/Right Click Operations**

![leftrightclick](https://cloud.githubusercontent.com/assets/1334174/8039471/fccb1718-0dd7-11e5-995b-8cf9031b4b64.PNG)

> Triggers specified mouse Left/Right click at specific coordinates taken from the Vector2D. (From top left of browser's page)

> Also allows for scale, which the vector will be divided by.

***

**Mouse Move**

![mousemove](https://cloud.githubusercontent.com/assets/1334174/8039524/63a575a0-0dd8-11e5-898d-67ad82899710.PNG)

> Move the "mouse" inside the browser to the specific coordinates taken from the Vector2D. (From top left of browser's page)

> Also allows for scale, which the vector will be divided by.

***

**Trigger Mouse Wheel**

![scrollwheel](https://cloud.githubusercontent.com/assets/1334174/8039579/d0860e6e-0dd8-11e5-8eac-de284e7fa04e.PNG)

> Trigger a scroll wheel event at the coordinates taken from the Vector2D

> Mouse wheel delta controls how far the page will scroll with one click

***

**Key Press**

![onkeydown](https://cloud.githubusercontent.com/assets/1334174/8039713/a2dffc26-0dd9-11e5-88f2-d5df9f01300d.PNG)

> Trigger a key press event

> Requires a FKeyEvent

***

**Key Char Press**

![onkeychar](https://cloud.githubusercontent.com/assets/1334174/8039775/01123656-0dda-11e5-9211-4c5857f20354.PNG)

> Trigger a Character key press using an FKeyEvent

***

**Raw Char Key Press**

![rawcharpress](https://cloud.githubusercontent.com/assets/1334174/8039875/8c815488-0dda-11e5-9629-dfbe0798b492.PNG)

> If you wish to trigger a character key press without an FKeyEvent, use this node.

***

**Special Key Press**

![specialkeypress](https://cloud.githubusercontent.com/assets/1334174/8039915/cfc976d0-0dda-11e5-921f-497b7b933ec2.PNG)

> If you wish to trigger a special key press without an FKeyEvent, use this node.

***

**Close Browser**

![closebrowser](https://cloud.githubusercontent.com/assets/1334174/8039973/11ea181c-0ddb-11e5-8295-671bfc5b61d0.PNG)

> Closes the browser process and stops drawing. Ensure ALL references to this BluEye and its textures are cleaned up and not in use.

***

**Is Browser Loading**

![isloading](https://cloud.githubusercontent.com/assets/1334174/8040063/9fc4db0e-0ddb-11e5-8b89-746a05befa3a.PNG)

> Returns a Boolean that indicates if the browser is still loading or not

***

**Navigate Forward/Back**

![navforwardback](https://cloud.githubusercontent.com/assets/1334174/8040108/f15407a6-0ddb-11e5-9cd1-7aa09d42db83.PNG)

> Make the browser go forward or backward in its history.

***

**Reload Browser**

![reload](https://cloud.githubusercontent.com/assets/1334174/8040155/38eb92a0-0ddc-11e5-954b-5c2a0a4fae41.PNG)

> Reload the current page in the browser.

> Allows ignoring cache to trigger a hard refresh.

**Resize Browser**

![resize](https://cloud.githubusercontent.com/assets/1334174/8040194/7c103a72-0ddc-11e5-8884-67a5c0402263.PNG)

> Internally re-size the browser size, this will also change the texture's draw size.