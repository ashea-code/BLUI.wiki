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

> Triggers specified mouse Left/Right click at specific coordinates taken from the Vector2D.

> Also allows for scale, which the vector will be divided by.