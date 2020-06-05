# Progressive enhancement 
Your application should work on every device even a computer with a browser that can only run HTML but also in mobile browsers or on tablets. So progressive enhancement means that you start with the most important content on your page (HTML) make sure this works and looks clean. Then you add nuanced and technically rigorous layers of presentation on top of that (CSS and Javascript). So with all the layers the ux is at it's  best but even without all those layers you can still use the application. <br>
<br>
I used progressive enhancement in my the form you can see on the first screen the form is working just fine with HTML only. But to make the experience better I added some css (second screen) to make the form more user friendly and to make it look nice. The form has gotten quite long if you only use CSS so to maintain the focus of the user I'm going to add progressive disclosure with Javascript (third screen). 
![progressive enhancement](https://github.com/annaboomsma/datingAppFeature/blob/master/documentatie/images/progressive%20enhancement%20.png)

If you want to know how I used progressive enhancement in my feature in more detail check my [codeplan](https://github.com/annaboomsma/datingAppFeature/wiki/In-class-Front-end#code-plan) or my [front-end github](asdg)
# Progressive disclosure 
You can use progressive disclosure to help maintain the focus of your user by showing them parts of the information on a page. For example you can only show the part of the form relevant for the user. If you show the whole form they might think it's too much work and stop. <br>
<br>
I used progressive disclosure in my filter form. Because it's quite a long form  the user has to fill in (first screen). I wanted them to maintain there focus so I made the form so they can fill it in step by step with the use of Javascript (second screen).

![progressive disclosure](https://github.com/annaboomsma/datingAppFeature/blob/master/documentatie/images/disclosure.png)
If you want to know how I used  disclosure enhancement in my feature in more detail check my [codeplan](https://github.com/annaboomsma/datingAppFeature/wiki/In-class-Front-end#code-plan) or my [front-end github](asdg)

# Javascript prototypes
Every element (objects, functions, array, etc.) in Javascript automatically has __proto__ methods. We can use those methods like this: <br>
`element.length`

# Higher order functions
A higher order function is a function that returns another function or takes a function as an argument. <br>
Examples:<br>
``` 
let random = function(){
    return Math.random()
} 
```
 This is a higher order function that returns another function <br> 
```
let random = function(function multiply(x,y){ 
return x*y ){something}
```
 This is a higher order function with a function as a parameter. <br>


# Looping
There are a few types of looping in Javascript. Im going to explain:
* .map
* .filter
* .reduce

## .map
The .map method creates a new array with the results of calling a function for every array element. <br>
``` 
var numbers = [65, 44, 12, 4]; 
var newarray = numbers.map(myFunction)
function myFunction(num) { return num * 10; } 
```
The function will return every number multiplied by 10 <br>
## .filter
The .filter method creates a new array with all the array elements that passed the test (given by the funtion)<br>
```
var ages = [32, 33, 16, 40];
function checkAdult(age) {
  return age >= 18; } 
```
 This function will return an array with all the ages above or equivalent to 18
## .reduce
The .reduce method reduces the array to a single value

# Scope
A scope defines to what variables you have access to. In Javascript there are two kinds of scope.
* **Global scope** When code is not in a function or in curly brackets it is in the global scope. If you created a variable in global scope you can use that variable anywhere in your code even in functions. This is possible because of [closures](https://github.com/annaboomsma/datingAppFeature/wiki/Front-end-explained#closures)). 
```
var name = "Anna"

function greeting(){
    console.log("Hallo " + name)
}

greeting();

```
* **Local scope** When code is in a function or in between curly brackets it is in local scope. If you created a variable in local scope it can only be used in a specific part of your code. That's why sometimes these variables are referred to as local variables. 
```
function greeting(){
    var name = "Anna"
    console.log("Hallo " + name)
}
greeting();

```

# Execution Context (EC)
The execution context is the environment in which the Javascript code is executed. 

## Global EC
This is the default context in which the code starts it's execution when the file loads in the browser. The global EC is also called the global object. All the code that's not inside a function or an object is global. You can refer to the global object as:
* **Global** This is the global object at any time. But you do not refer to the object in the browser
* **Window** The window is the global object in the browser
* **This** This always refers the the element it's placed in. So when you put it in global scope you can refer tho the window which is the global object in the browser. <br>
 
### This
This refers to the object that is executing the current function. So when a function is a method (a function in an object) this refers to the object. When this is in a function that is global scoped this refers to the window of the browser. (Programming with Mosh, 2018, 03:15–05:21)

```
function showingThis(){
    console.log(this)
}

showingThis();  

// The console will show 'Window'
```
```
const showingThisObject = {
    car: "red",
    showThis(){
        console.log(this)
    }
}

showingThisObject.showThis();

// the console.log will show the object
```

## Functional EC
The functional EC is the execution context created by Javascript when it finds an function call. So each function has it's own execution context. So you can have more than one functional execution context. All these contexts can use the information from the global execution context (This is because of [closures](https://github.com/annaboomsma/datingAppFeature/wiki/Front-end-explained#closures)). <br>
<br>
example: <br>
``` 
var name = "Anna"; // Global EC

function greeting(){
var name = "Anna" // Functional EC
return "Hallo " + name
}
```

source: [Medium.com](https://medium.com/@happymishra66/execution-context-in-javascript-319dd72e8e2c)


# Hoisting
Hoisting is Javascripts default behavior of moving all declarations on the top of the current scope. Javascript has to phases it goes trough:
1. **Creation phase** During this phase Javascript reads your code and makes memory for the variables and functions in your code.  
2. **Execution phase** In this phase Javascript executes the code. 
<br>
However in the creation phase Javascript will actually not save the assignment you give the variable. So it will make some memory ready for the variable but not his assignment. So the variable will get his assignment later in the Execution phase. This means if you use the variable before you assigned it this will cause trouble in your code. So f a developer doesn't understand hoisting, programs may contain bugs (errors). To avoid bugs, always declare all variables at the beginning of every 
[scope](https://github.com/annaboomsma/datingAppFeature/wiki/Front-end-explained#scope). Since this is how JavaScript interprets the code, it is always a good rule.

```
var name = "Anna";

console.log(name); // Anna
```
```
console.log(name); // undefined 
var name = "Anna";

```

# Closures 
This means that if a function is in another function the inner function still has access to the information in the outer function. But the outer function does not have access to the inner function's information. <br>
```
function petname(){
    var name = "jochem";
    function print(){
        console.log(name)
    }
    print();
}

petname();  
```
This function will actually console log the name of the pet because the inner function has acces to the information in the outer function
```
function petname(){
    function namePet(){
        var name ="joep"
    }

    namePet();
    console.log(name)
}

petname(); 
```
This function on the other hand will not print the name because it can't reach the information in the inner function.

# Bronnen
dcode. (2018). How to use Local Storage in JavaScript [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=k8yJCeuP6I8&t=788s <br>
<br>
Dev Ed. (2019). Simple Form Animation With Javascript Tutorial | HTML Forms | Learn Javascript [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=wc5k2AMPED0&t=1660s<br>
<br>
Just a moment... (z.d.). Geraadpleegd op 5 juni 2020, van https://codepen.io/bikeman01/pen/WxGbzj<br>
<br>
MDN Web Docs. (2020, 2 juni). Geraadpleegd op 3 juni 2020, van https://developer.mozilla.org/nl/<br>
<br>
Prieto, R. (2018, 25 augustus). Progressive Disclosure with CSS •. Geraadpleegd op 5 juni 2020, van https://www.silocreativo.com/en/progressive-disclosure-with-css/<br>
<br>
Programming with Mosh. (2018). JavaScript this Keyword [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=gvicrj31JOM<br>
<br>
Sandhu, S. (2020, 4 april). What is Hoisting in JavaScript? Geraadpleegd op 5 juni 2020, van https://medium.com/javascript-in-plain-english/https-medium-com-javascript-in-plain-english-what-is-hoisting-in-javascript-a63c1b2267a1<br>
<br>
W3Schools Online Web Tutorials. (z.d.). Geraadpleegd op 5 juni 2020, van https://www.w3schools.com/<br>
<br>
What is the difference between scope and context in JavaScript. (2018, 28 februari). Geraadpleegd op 5 juni 2020, van https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/<br>
<br>
Witkowski, M. (2017, 6 september). The many faces of this in javascript. Geraadpleegd op 3 juni 2020, van https://blog.pragmatists.com/the-many-faces-of-this-in-javascript-5f8be40df52e<br>

