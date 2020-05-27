# Project Tech - Linting (Research)

## What is a linter used for?

Linting is basically a parser. It parses your code and looks for any mistakes in it. It can really help you with optimizing the effectiveness of your code. It helps you make sure you work error-free and overall helps you write better code.

## Why is it useful

Linting tools mark or flag any potential errors in your code. These can be syntax errors or other errors. When these are marked, you know exactly where the problem is and where you should fix it. This means you can work faster and more effective.

## An example

Let's say you are writing an if else statement, but you forget the opening curly bracket. You might forget that and will think you wrote your code right. A linter will pop up and tell you about a tiny mistake you made. This helps because instead of your code just not working and you having to work hours to find what you did wrong, it just immediately pinpoints where you made the mistake.

## Linting is commonly used to enforce a consistent code style, what do we mean by that?

Especially when you are working on code as a team, this can help. Everybody writes code in their own way. This is just like the famous discussion about if you use tabs or spaces. When defining a consistent code style with a linter, every code, written by every team member, is written in the same style. This makes it easier to understand and read back.

## What are common tools for linting & how can you integrate them in to your project?

### JSLint

This is a very simple tool. It consists of a website with one big textfield. You paste your code in to it and then run it. The website will analyse your code and return any errors.

### standardJS

This linter is opinionated. This means it is not customizable. If you do not care about that or do not have a very particular style guide, this is a good tool to use. You can download it with Node in a CLI and can do this globally or in a dev Dependency. It is quick and reliable.

### JSHint

This tool once began as a fork of JSLint. It is more configurable. The website lets you paste your code in to a text field, but then features more benefits like a metrics part where you get real time updates whilst typing.

### ESLint

One of the most popular tools is ESLint, which helps you by analyzing your quickly and finding problems so you can fix them, just like the above mentioned tools. There is a difference. It is, just like standardJS, installed through Node. It can even fix problems automatically since the tool is very syntax aware. Besides, you can customize it and write your own rules that can work alongside the ESLint built-in rules. 

## What is the difference between syntax errors and stylistic errors?

Syntax errors are things that break if you make a mistake. And stylistic errors have to do with a code style. Like, do you use a comma or not, the tabs or the spaces. 

## Investigate EditorConfig. What could be te advantage of using it alongside a linter in your project?

### What is EditorConfig

EditorConfig is a file that helps maintain consistent coding styles in files for multiple developers that work together on the same project across various editors. It consists of a file format in which you can define coding styles and a collection of text editor plugins that enable editors to actually read the file format to make it possible to read the file easily.

### What are the advantages of using it alongside a linter in your project?

It can be very useful when working with multiple people on the same projects. It sets the basic rules for the code style, which makes it easier to read and understand the work other people do.

## Sources Used
ESLint. (n.d.). ESLint. Retrieved May 27, 2020, from https://eslint.org/                             
C. (2019, September 8). What is Linting? Code Linting in JavaScript Explained with example tools. Retrieved May 27, 2020, from https://www.freecodecamp.org/forum/t/what-is-linting-code-linting-in-javascript-explained-with-example-tools/14680                             
Reynolds, F. (2019, December 18). 4 options to help you get started linting your JavaScript. Retrieved May 27, 2020, from https://blog.logrocket.com/four-options-to-help-you-get-started-linting-your-javascript-b4b829828648/                             
Sternlicht, D. (2018, June 14). Thoughts about JavaScript linters and “lint driven development.” Retrieved May 27, 2020, from https://medium.com/@danielsternlicht/thoughts-about-javascript-linters-and-lint-driven-development-7c8f17e7e1a0                              
EditorConfig Team. (n.d.). EditorConfig. Retrieved May 27, 2020, from https://editorconfig.org/                              