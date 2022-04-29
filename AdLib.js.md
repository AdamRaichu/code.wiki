# AdLib.js

> This page is incomplete. It is missing information.

AdLib.js is a JavaScript library that copies normally bulky functions to shorthand. It uses a constructor with a unique name to prevent intervention with other functions on pages. All contributors get their names permanently added to the code, in the version you edit and all subsequent editions.

***

## Main Object Constructor

The library is run by defining an object constructor, adding several functions, and then creating a `new` object at the end of the file. AdLib's base object is called `AdamRaichuJsLib`. This name is intentionally unique so it could be added to existing files without conflicting. Its created prefix is `AR`.

### Values

The following values are stored as a default in the constructor.

* `this.authors`: an array with the names of all contributors to that and previous versions.

* `this.version`: a string containing the current version (complete; e.g. "1.3.0")

* `this.versionSplit`: an array with the different values of each aspect of `this.version` (equal to `this.version.split(".")`)

* `this.lastUpdated`: a string containing the date (MM/DD/YY) this specific version of the library was last updated/changed.


## Functions

AdLib currently has the following functions available to users: 

* [`about`](#about-function)
* [`help`](#help-function)
* [`id`](#id-function)
* [`class`](#class-function)
* [`Storage.setVar`](#storage-functions)
* [`Storage.getVar`](#storage-functions)
* [`randBetween`](#randBetween-function)
* [`CanvasRenderingContext2D.drawGrid`](#canvas-functions)

It also has the following functions used in self-maintenance:

* [`onLoad`](#onload-function)


### About Function
The about function doesn't require arguments. `about()`

This function lists information about the library in the console using `console.log` as saved in the main object's values, including
`this.authors`, `this.version`, `this.lastUpdated`, and available functions.

### Help Function
The help function doesn't require arguments. `help()`

This function redirects the user to this wiki page.

### Id Function
The id function accepts one argument. `id(elementId)`

This function is identical to `document.getElementById()`, just under a shorter name.

### Class Function
The class function accepts one argument. 