# Welcome to the Javascript-bind-and-curry- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-binding-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-closures-over-strings-/wiki)
***

Currying is a technique which is named after the mathematician and logician [Haskell Curry](https://en.wikipedia.org/wiki/Haskell_Curry).

By dividing a function`s multiple parameters into another function(s) could be called currying. An example shall now follow:
```javascript
/*
This function will be curried
function A(x , y , z)
{
    return x * y * z;
}
*/

//The curried version of function "A"
function A(x)
{
    return function B(y)
    {
       return function C(z)
       {
          return x * y * z;
       }
    }
}

//Outputs "4", because "1 * 2 * 2 = 4"
console.log(A(1)(2)(2));

//Another way to call
var a = A(1);
var b = a(2);
var c = b(2);

//Outputs "4"
console.log(c);
``` 
This should work because of [closures fact two](https://github.com/Incrementis/Javascript-closures-fact-two-/wiki). That means here that the paramter of _**A**_ is known to _**B**_ and _**C**_ and the parameter of _**B**_ is known to _**C**_.

Currying could also be useful when some of the parameters of a function are already known and due this they are defined beforehand. If so then it seems using Javascript`s [_**bind**_](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/bind) method is recommended. Here follows an example:
```javascript
function Album(genre, title)
{
    return genre + ": " + title;
}

var List = ["Title 1", "Title 2", "Title 3"];

//Receiver is "null", because in this example 
//there is no need to bind the function to any object
var musicList = List.map(Album.bind(null, "Music"));

/*
    Outputs:
    ["Music: Title1", "Music: Title2", "Music: Title3"]
*/
console.log(musicList);
```
The parameter _**genre**_ in _**Album**_ could be useful when there is more than one list with titles. Every list could be its own genre in that case (e.g. Video, Article, Book).

## Content
The user interaction part could look like the content as seen below by starting "**index.html**" in a web browser and interacting with its features.

![ERROR: No image found!](https://github.com/Incrementis/Javascript-bind-and-curry-/blob/master/wiki_images/Figure1.gif)

* 🅱️ utton "_RANDOM(Good Luck!)_" generates for every input an own youtube video ID

* The youtube IDs could be given manually if wanted

* 🅱️ utton "_GO_" uses the youtube ID to show the found results by the system

To use the project just download the files and execute "**index.html**". Note that all files(folder "**wiki_images**" excluded) should be placed in the same folder so that the functionality of the code is guaranteed.