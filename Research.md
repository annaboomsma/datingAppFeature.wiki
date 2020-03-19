# Benchmark research
To get a better idea of the dating app world I did a benchmark research. I installed multiple dating apps to see what their filter options were.

## Tinder
Tinder is a really simple dating app. You could meet anyone because everyone who's older than eighteen can join. The filter options are also really simple. The filter options are:
* Age
* Distance
* Gender
![tinder filter](https://github.com/annaboomsma/datingAppFeature/blob/master/documentatie/images/IMG_0595.jpg)

## Badoo
Badoo has a lot of filter options. When you open the app for the first time you get an option to tell them what you're looking for, you can tell them if you want to find a serious relationship or just something casual. You can also filter on the basic things like gender, age and distance. But you can also filter on interests.  
![Badoo screenshots](https://github.com/annaboomsma/datingAppFeature/blob/master/documentatie/images/badoo.png)

## Happn
Happn has a different way of filtering. When you open the app for the first time you are asked a few questions about yourself like "What are you looking for" or "What type of chef are you" Happn will then find the people who are most compatible. Later in the app you can also filter the basic things like gender and age.
![happn screenshots](https://github.com/annaboomsma/datingAppFeature/blob/master/documentatie/images/happn.png)

## Bumble
On bumble you can filter in two ways. You can filter the basic things like gender, age and distance but you can also select extra filters. These are very specific like hight, star sign and if they have pets. You can also answer these questions yourself so if others use that filter they can find you.
![bumble screenshots](https://github.com/annaboomsma/datingAppFeature/blob/master/documentatie/images/bumble.png)

# Code principles research
## Html
1. **Keep your Css and Javascript external.** If you keep your Css and Javascript external you can apply the codes to multiple pages. 
2. **Use whitespace and enters.** To make your code easier to read place elements on different levels and when you nest elements use tabs to create a look of nesting. This way your code won't look confusing and you know what element contains what elements.
3. **Always use a header, main and footer.**  This prevents using unnecessary div's but is also gives structure to your code.

## Css
1. **Be consistent.**  If you use a certain way to give an element styling use this way on every element. 
2. **Short and power full.**  Don't use unnecessary lines of code. Make the code as short as possible. 
3. **Make comments** To make your code easy to read by adding comments like: "this section is for the header". This way other people who read your code can understand what you're writing but it's also better for yourself as it can get very confusing writing or changing so many lines of code.

## Javascript
1. **A function has one purpose.** You don't want a function to have multiple things to do. Because if that function breaks the whole code will break because everything is in one function. Also if you want to change something in your code later on it will be easier to find the thing you want to change. So give a function one purpose it will make your code easier to read and it prevents big bugs in your code.
2. **Naming elements.** Give elements names that give meaning to the element. This makes it easier for you to read but it makes it easier for others to. 
3. **Use a logical order.** Javascript reads your code in order make sure the code you write your code in the same order so it's not confusing.

# Technical research
## Packages / npm modules
Npm is a company that manages Node packages. These packages are made by developers from all over the world. Because everyone can write a package. The packages will make your programming life easier. <br>
**Installing a package**<br>
When you want to install a package write this in your terminal:<br>
`npm install <name package>`<br>
to use a package you have to require the package in your server.js to require the package write this code at the top of your code:<br>
`const <name package> = require('<name package>')`<br>

**Popular packages:** <br>
* **Express** Express is a Node.js application that makes it quite easy to make a web application. It's the standard server framework for node.js
* **Body-parser** It Parses incoming request bodies in a middleware before your handlers, available under the req.body property.
* **Lodash** Lodash makes JavaScript easier by taking the hassle out of working with arrays, numbers, objects, strings, etc.
* **Babel-core** This package can convert programming languages into other programming languages.
* **Async** Async is a utility module which provides straight-forward, powerful functions for working with asynchronous JavaScript. Although originally designed for use with Node.js, it can also be used directly in the browser.

## VSC extensions 
To make Visual Studio Code an even better working environment you can install extensions. These extensions will most off the time make your time more efficient and will help you make your code clean and problem free. 
Installing extensions is quite easy. You look for a extension in vsc and click on install sometimes there are a few more steps but for most extensions that's it. For some extensions you have to include certain parts of code in your code but if that's needed it will tell you on it's install page.

*Popular extensions:** <br>

* **Path Intellisence** This is a extension that helps your productivity. Because it will remember the path name for you so when you work with a complicated map structure you wont get lost.
* **Live Server** This extension will show you live changes. 
* ** Visual Studio Intellicode** This extension is built for helping developers and programmers with smart code completion suggestions and has pre-built support for a wide array of programming languages.
* ** Bracket Pair Colorizer ** This extension will give pairs of brackets the same color so you can always find the brackets that aren't right.
* ** Code Spell Checker ** The Code Spell Checker is a great extension that makes it easy to maintain professional codebases. It is a must to remove spelling errors as much as possible if you’re working on high-quality products. 




# Linters research
## What are linters?
You can use linters to increase your code's quality. They can detect potential bugs or code that is difficult to maintain. So linters check your code so you won't make mistakes in the way of writing codes. 

## What linters are there?
There are quite a lot of linters to choose from. They all have different pro's and cons. Some are really strict in what you can and can't change in the settings but others are really flexible.
A few linters:
* EsLint
* JsHint
* Jscs
* JsLint
* Validator pro
The most used linter is EsLint.

## How to use linters?
You have to install linters a linter from your choice. The most linter have quite similar install instructions but you should follow the starting guide from the linter you have chosen to prevent problems. 

You can make your own rules the linter has to follow, for example you can say that all the lines code you write have to end with ; so when you forget to end a line with a ; the linter tells you you did and it can even fix it with a lint.fix.
If you don't want to write your own rules you can also install a config made by someone else. You have to install those config's as well. 

# Requirement list
## User requirements:
* I want to be able to find people nearby
* I want to find someone that is close in age to me
* I want to be able to find a man or woman
* I want to be able to find someone with the same music and movie style

## Luvely requirements:
* We want our users to find love
* We want to be a save app






