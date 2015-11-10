Welcome to the css3rotator wiki!

## Syntax

`var obj = new Css3Rotator(element, options);`

## Members
The Css3Rotator object has these types of members:
 * Constructors
 * Events
 * Methods
 * Properties

### Constructors
The Css3Rotator object has these constructors.

Constructor  | Description
------------- | -------------
Css3Rotator Constructor  | Creates a new Css3Rotator.

### Events
The Css3Rotator object has these events.

Event |	Description
------------- | -------------
pagecompleted Event | Raised when the Css3Rotator flips to a page and its renderer function completes.
pageselected Event | Raised when the Css3Rotator flips to a page.


### Methods
The Css3Rotator object has these methods.

Method	| Description
------------- | -------------
addEventListener | Registers an event handler for the specified event.
count | Returns the number of items in the Css3Rotator control's itemDataSource.
dispatchEvent | Raises an event of the specified type and with additional properties.
dispose	| Releases resources held by this Css3Rotator. Call this method when the Css3Rotator is no longer needed. After calling this method, the Css3Rotator becomes unusable.
next Method | Navigates to the next page.
previous Method	| Navigates to the previous item.
removeEventListener Method | Removes an event handler for the specified event that the addEventListener method registered.

### Properties
The Css3Rotator object has these properties.

Property | Access type | Description
------------- | ------------- | -------------
currentPage Property | Read/write | Gets or sets the index of the currently displayed page.
element | Read-only | Gets the HTML element that hosts this Css3Rotator.
itemDataSource | Read/write | Gets or sets the data source that provides the Css3Rotator with items to display. The Css3Rotator displays one item at a time, on its own page.