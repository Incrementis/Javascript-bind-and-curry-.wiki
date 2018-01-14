# Welcome to the Javascript-bind-and-curry- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-binding-/wiki)|
[NEXT PROJECT  :arrow_forward: ](#)
***

Currying is a technique which is named after the mathematician and logician [Haskell Curry](https://en.wikipedia.org/wiki/Haskell_Curry).

By dividing a functions multiple parameters into another function(s) could be called currying. An example shall now follow:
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

STILL IN WORK!