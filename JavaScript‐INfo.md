


# Fundamentals


***
### Variables

* To create a variable in JavaScript, use the let keyword.  `let message;`
* In older scripts, you may also find another keyword: var instead of let:
* There are two limitations on variable names in JavaScript:
> 1. The name must contain only letters, digits, or the symbols $ and _.
> 2. The first character must not be a digit.
* When the name contains multiple words, `camelCase` is commonly used. That is: words go one after another, each word except first starting with a capital letter: `myVeryLongName`.
* What’s interesting – the dollar sign `'$'` and the underscore `'_'` can also be used in names. They are regular symbols, just like letters, without any special meaning.
* It is possible to use any language, including Cyrillic letters, Chinese logograms and so on, but not recommended 
* There is a [list of reserved words](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Lexical_grammar#Keywords), which cannot be used as variable names because they are used by the language itself.
* Normally, we need to define a variable before using it. But in the old times, it was technically possible to create a variable by a mere assignment of the value without using let. This still works now if we don’t put use strict in our scripts to maintain compatibility with old scripts.
* **Constants variable**
> * To declare a constant (unchanging) variable, use `const` instead of let:
> * Variables declared using `const` are called “constants”. They cannot be reassigned. An attempt to do so would cause an error:
> * When a programmer is sure that a variable will never change, they can declare it with `const` to guarantee and communicate that fact to everyone.
> * Upper case constants
> > * There is a widespread practice to use constants as aliases for difficult-to-remember values that are known before execution. Such constants are named using capital letters and underscores. It benefits:-
> > > * Is the upper case `const` variable is is much easier to remember than the value
> > > * It is much easier to mistype "value" than the `const` upper case variable name.
> > > * When reading the code, the `const` upper case variable name is much more meaningful than value.
> > * In other words, capital-named constants are only used as aliases for “hard-coded” values.
> * Being a “constant” just means that a variable’s value never changes. But some constants are known before execution (like a hexadecimal value for red) and some constants are calculated in run-time, during the execution, but do not change after their initial assignment.
* Name things right
> * Variable naming is one of the most important and complex skills in programming. A glance at variable names can reveal which code was written by a beginner versus an experienced developer.
> * Some good-to-follow rules are:
> > * Use human-readable names like userName or shoppingCart.
> > * Stay away from abbreviations or short names like a, b, and c, unless you know what you’re doing.
> > * Make names maximally descriptive and concise. Examples of bad names are data and value. Such names say nothing. It’s only okay to use them if the context of the code makes it exceptionally obvious which data or value the variable is referencing.
> > * Agree on terms within your team and in your mind. If a site visitor is called a `“user”` then we should name related variables `currentUser` or `newUser` instead of `currentVisitor` or `newManInTown`.

* **Summary**
* We can declare variables to store data by using the var, let, or const keywords.
> * `let` – is a modern variable declaration.
> * `var` – is an old-school variable declaration. Normally we don’t use it at all, but we’ll cover subtle differences from let in the chapter The old "var", just in case you need them.
> * `const` – is like let, but the value of the variable can’t be changed.
* Variables should be named in a way that allows us to easily understand what’s inside them.

* **Example**

      let message;
      message = 'Hello'; // store the string 'Hello' in the variable named message

      //We can also declare multiple variables in one line:
      let user = 'John', age = 25, message = 'Hello';
      
      //Some people also define multiple variables in this multiline style:
      let user = 'John',
        age = 25,
        message = 'Hello';
      //…Or even in the “comma-first” style:
      let user = 'John'
        , age = 25
        , message = 'Hello';      
      
      //In older scripts, you may also find another keyword: var instead of let:
      var message = 'Hello';
      
      const myBirthday = '18.04.1982';
      myBirthday = '01.01.2001'; // error, can't reassign the constant!

      const COLOR_RED = "#F00";
      const COLOR_GREEN = "#0F0";
      const COLOR_BLUE = "#00F";
      const COLOR_ORANGE = "#FF7F00";

      // ...when we need to pick a color
      let color = COLOR_ORANGE;
      alert(color); // #FF7F00


***
### Data types

* A value in JavaScript is always of a certain type. For example, a string or a number.
* We can put any type in a variable. For example, a variable can at one moment be a string and then store a number:
* Programming languages that allow such things, such as JavaScript, are called “dynamically typed”, meaning that there exist data types, but variables are not bound to any of them.

**Number**
* The number type represents both integer and floating point numbers.
* Besides regular numbers, there are so-called “special numeric values” which also belong to this data type: `Infinity`, `-Infinity` and `NaN`.
> * `Infinity` represents the mathematical Infinity ∞. It is a special value that’s greater than any number. We can get it as a result of division by zero: Or just reference it directly:
> * `NaN` represents a computational error. It is a result of an incorrect or an undefined mathematical operation.
> * `NaN` is sticky. Any further mathematical operation on `NaN` returns `NaN`
> * Doing maths is “safe” in JavaScript. We can do anything: divide by zero, treat non-numeric strings as numbers, etc. The script will never stop with a fatal error (“die”). At worst, we’ll get NaN as the result.

**BigInt**
* BigInt type was recently added to the language to represent integers of arbitrary length.
* A BigInt value is created by appending n to the end of an integer: `const bigInt = 1234567890123456789012345678901234567890n;`

**String**
* A string in JavaScript must be surrounded by quotes.
* In JavaScript, there are 3 types of quotes.
> 1. Double quotes: `"Hello"`.
> 1. Single quotes: `'Hello'`.
> 1. Backticks: `Hello`'`.
* Double and single quotes are “simple” quotes. There’s practically no difference between them in JavaScript.
* Backticks are “extended functionality” quotes. They allow us to embed variables and expressions into a string by wrapping them in ${…}, for example:

**Boolean (logical type)**
* The boolean type has only two values: true and false.
* This type is commonly used to store `yes/no` values: `true` means `“yes, correct”`, and `false` means `“no, incorrect”`.

**The "null" value**
* The special null value does not belong to any of the types described above.
* It forms a separate type of its own which contains only the null value:
* In JavaScript, null is not a “reference to a non-existing object” or a “null pointer” like in some other languages. It’s just a special value which represents “nothing”, “empty” or “value unknown”.

**The "undefined" value**
* The special value `undefined` also stands apart. It makes a type of its own, just like `null`. The meaning of `undefined` is “value is not assigned”.
* If a variable is declared, but not assigned, then its value is `undefined`: `let age; alert(age);`
* Technically, it is possible to explicitly assign `undefined` to a variable: `let age = 100; age = undefined; alert(age); // "undefined"`
* …But we don’t recommend doing that. Normally, one uses null to assign an “empty” or “unknown” value to a variable, while undefined is reserved as a default initial value for unassigned things.

**Objects and Symbols**
* The object type is special.
* All other types are called “primitive” because their values can contain only a single thing (be it a string or a number or whatever). In contrast, objects are used to store collections of data and more complex entities.
* The symbol type is used to create unique identifiers for objects. 


**The typeof operator**
* The `typeof` operator returns the type of the operand. It’s useful when we want to process values of different types differently or just want to do a quick check.
* A call to `typeof x` returns a string with the type name: `typeof 0 // "number" typeof 10n // "bigint" typeof true // "boolean"`
* You may also come across another syntax: `typeof(x)`. It’s the same as `typeof x`.


**Summary**
* There are 8 basic data types in JavaScript.
* Seven primitive data types:
> 1. `number` for numbers of any kind: integer or floating-point, integers are limited by `±(253-1)`.
> 2. `bigint` for integer numbers of arbitrary length.
> 3. `string` for strings. A string may have zero or more characters, there’s no separate single-character type.
> 4. `boolean` for `true/false`.
> 5. `null` for unknown values – a standalone type that has a single value `null`.
> 6. `undefined` for unassigned values – a standalone type that has a single value `undefined`.
> 7. `symbol` for unique identifiers.
* And one non-primitive data type:
> 8. `object` for more complex data structures.
* The `typeof` operator allows us to see which type is stored in a variable.
> * Usually used as `typeof x`, but `typeof(x)` is also possible.
> * Returns a string with the name of the type, like `"string"`.
> * For null returns "object" – this is an error in the language, it’s not actually an object.

***

### Interaction: alert, prompt, confirm

**alert**
* This one we’ve seen already. It shows a message and waits for the user to press “OK”. `alert("Hello");`
**prompt**
* The function prompt accepts two arguments: `result = prompt(title, [default]);`
**confirm**
* The syntax: `result = confirm(question);`


***

### Type conversion
* Most of the time, operators and functions automatically convert the values given to them to the right type.

**String conversion**
* String conversion happens when we need the string form of a value.`let value = true; value = String(value);`

**Numeric conversion**
* Numeric conversion in mathematical functions and expressions happens automatically.
* For example, when division / is applied to non-numbers:
* We can use the Number(value) function to explicitly convert a value to a number:

      alert( "6" / "2" ); // 3, strings are converted to numbers
      let str = "123";
      let num = Number(str); // becomes a number 123


**Boolean conversion**
* Boolean conversion is the simplest one.
* It happens in logical operations (later we’ll meet condition tests and other similar things) but can also be performed explicitly with a call to Boolean(value).
* The conversion rule:
> * Values that are intuitively “empty”, like 0, an empty string, null, undefined, and NaN, become false.
> * Other values become true.

***

### Basic operators, maths

**operand**
* An operand – is what operators are applied to. For instance, in the multiplication of 5 * 2 there are two operands: the left operand is 5 and the right operand is 2. Sometimes, people call these “arguments” instead of “operands”.
* An operator is unary if it has a single operand. For example, the unary negation - reverses the sign of a number:
* An operator is binary if it has two operands. The same minus exists in binary form as well:

**Maths**
* The following math operations are supported:
> * Addition +,
> * Subtraction -,
> * Multiplication *,
> * Division /,
> * Remainder %,
> * Exponentiation **.
* The first four are straightforward, while % and ** need a few words about them. 

**Remainder**
* The remainder operator %, despite its appearance, is not related to percents.
* The result of a % b is the remainder of the integer division of a by b.

**Exponentiation **
* The exponentiation operator a ** b raises a to the power of b.

**String concatenation with binary +**
* Let’s meet the features of JavaScript operators that are beyond school arithmetics. Usually, the plus operator + sums numbers.
* But, if the binary + is applied to strings, it merges (concatenates) them:

**Numeric conversion, unary +**
* The plus + exists in two forms: the binary form that we used above and the unary form.
* The unary plus or, in other words, the plus operator + applied to a single value, doesn’t do anything to numbers. But if the operand is not a number, the unary plus converts it into a number.

**Operator precedence**
* If an expression has more than one operator, the execution order is defined by their precedence, or, in other words, the default priority order of operators.
* From school, we all know that the multiplication in the expression `1 + 2 * 2` should be calculated before the addition. That’s exactly the precedence thing. The multiplication is said to have a higher precedence than the addition.
* Parentheses override any precedence, so if we’re not satisfied with the default order, we can use them to change it. For example, write `(1 + 2) * 2`.
* There are many operators in JavaScript. Every operator has a corresponding precedence number. The one with the larger number executes first. If the precedence is the same, the execution order is from left to right.
* Here’s an extract from the [precedence table](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Operator_Precedence) (you don’t need to remember this, but note that unary operators are higher than corresponding binary ones)

**Bitwise operators**
* Bitwise operators treat arguments as 32-bit integer numbers and work on the level of their binary representation.
* These operators are not JavaScript-specific. They are supported in most programming languages.
* The list of operators:
> * AND ( & )
> * OR ( | )
> * XOR ( ^ )
> * NOT ( ~ )
> * LEFT SHIFT ( << )
> * RIGHT SHIFT ( >> )
> * ZERO-FILL RIGHT SHIFT ( >>> )
* These operators are used very rarely, when we need to fiddle with numbers on the very lowest (bitwise) level. We won’t need these operators any time soon, as web development has little use of them, but in some special areas, such as cryptography, they are useful. You can read the [Bitwise Operators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Expressions_and_Operators#bitwise_operators) chapter on MDN when a need arises.

***
### Comparisons

* We know many comparison operators from maths.
* In JavaScript they are written like this:
> * Greater/less than: a > b, a < b.
> * Greater/less than or equals: a >= b, a <= b.
> * Equals: a == b, please note the double equality sign == means the equality test, while a single one a = b means an assignment.
> * Not equals: In maths the notation is ≠, but in JavaScript it’s written as a != b.
* In this article we’ll learn more about different types of comparisons, how JavaScript makes them, including important peculiarities.
* At the end you’ll find a good recipe to avoid “JavaScript quirks”-related issues.

**Boolean is the result**
* All comparison operators return a boolean value:
> * true – means “yes”, “correct” or “the truth”.
> * false – means “no”, “wrong” or “not the truth”.

**String comparison**
* To see whether a string is greater than another, JavaScript uses the so-called “dictionary” or “lexicographical” order.
* In other words, strings are compared letter-by-letter.
* The algorithm to compare two strings is simple:
> 1. Compare the first character of both strings.
> 2. If the first character from the first string is greater (or less) than the other string’s, then the first string is greater (or less) than the second. We’re done.
> 3. Otherwise, if both strings’ first characters are the same, compare the second characters the same way.
> 4. Repeat until the end of either string.
> 5. If both strings end at the same length, then they are equal. Otherwise, the longer string is greater.
* In the first example above, the comparison 'Z' > 'A' gets to a result at the first step.
* The second comparison 'Glow' and 'Glee' needs more steps as strings are compared character-by-character:
> * G is the same as G.
> * l is the same as l.
> * o is greater than e. Stop here. The first string is greater.

**Strict equality**
* A regular equality check == has a problem. It cannot differentiate 0 from false:
* A strict equality operator === checks the equality without type conversion.
* In other words, if a and b are of different types, then a === b immediately returns false without an attempt to convert them.

## Conditional branching: if, '?'
* The if(...) statement evaluates a condition in parentheses and, if the result is true, executes a block of code.
* The if (…) statement evaluates the expression in its parentheses and converts the result to a boolean.
> *  A number 0, an empty string "", null, undefined, and NaN all become false. Because of that they are called “falsy” values.
> * Other values become true, so they are called “truthy”.
* The if statement may contain an optional else block. It executes when the condition is falsy.
* Sometimes, we’d like to test several variants of a condition. The else if clause lets us do that.
* The conditional operator is represented by a question mark ?. Sometimes it’s called “ternary”, because the operator has three operands. It is actually the one and only operator in JavaScript which has that many.
* A sequence of question mark operators ? can return a value that depends on more than one condition.

      let age = prompt('age?', 18);

      let message = (age < 3) ? 'Hi, baby!' :
        (age < 18) ? 'Hello!' :
        (age < 100) ? 'Greetings!' :
        'What an unusual age!';

      alert( message );

***
### Logical operators

***
### Nullish coalescing operator '??'
* The nullish coalescing operator is written as two question marks ??.
* As it treats null and undefined similarly, we’ll use a special term here, in this article. For brevity, we’ll say that a value is “defined” when it’s neither null nor undefined.
* The result of a ?? b is:
> * if a is defined, then a,
> * if a isn’t defined, then b.
* In other words, ?? returns the first argument if it’s not null/undefined. Otherwise, the second one.
* The nullish coalescing operator isn’t anything completely new. It’s just a nice syntax to get the first “defined” value of the two.
* We can rewrite result = a ?? b using the operators that we already know, like this: `result = (a !== null && a !== undefined) ? a : b;`

***
### Loops: while and for
**Labels for break/continue**
* Sometimes we need to break out from multiple nested loops at once.

      outer: for (let i = 0; i < 3; i++) {
        for (let j = 0; j < 3; j++) {
          let input = prompt(`Value at coords (${i},${j})`, '');
          // if an empty string or canceled, then break out of both loops
          if (!input) break outer; // (*)
          // do something with the value...
        }
      }
      alert('Done!');

***
### The "switch" statement
***
### Functions

* Functions are the main “building blocks” of the program. They allow the code to be called many times without repetition.

**Function Declaration**
* Functions are the main “building blocks” of the program. They allow the code to be called many times without repetition.

      function name(parameter1, parameter2, ... parameterN) {
       // body
      }

* A variable declared inside a function is only visible inside that function.
* A function can access an outer variable as well
* The function has full access to the outer variable. It can modify it as well.
* If a same-named variable is declared inside the function then it shadows the outer one. 
* Variables declared outside of any function are called global.
* Global variables are visible from any function (unless shadowed by locals).
* It’s a good practice to minimize the use of global variables. Modern code has few or no globals. Most variables reside in their functions. Sometimes though, they can be useful to store project-level data.
* We can pass arbitrary data to functions using parameters.
* When a value is passed as a function parameter, it’s also called an argument.
* In other words, to put these terms straight:
> * A parameter is the variable listed inside the parentheses in the function declaration (it’s a declaration time term).
> * An argument is the value that is passed to the function when it is called (it’s a call time term).
* We declare functions listing their parameters, then call them passing arguments.
* If a function is called, but an argument is not provided, then the corresponding value becomes undefined.
* We can specify the so-called “default” (to use if omitted) value for a parameter in the function declaration, using =:
* In JavaScript, a default parameter is evaluated every time the function is called without the respective parameter.
* Several years ago, JavaScript didn’t support the syntax for default parameters. So people used other ways to specify them.
* Sometimes it makes sense to assign default values for parameters at a later stage after the function declaration.
* We can check if the parameter is passed during the function execution, by comparing it with undefined
* Modern JavaScript engines support the nullish coalescing operator ??, it’s better when most falsy values, such as 0, should be considered “normal”

**Returning value**
* A function can return a value back into the calling code as the result.
* The directive return can be in any place of the function. When the execution reaches it, the function stops, and the value is returned to the calling code.
* There may be many occurrences of return in a single function.
* It is possible to use return without a value. That causes the function to exit immediately.
* A function with an empty return or without it returns undefined
* If a function does not return a value, it is the same as if it returns undefined
* Never add a newline between return and the value
* If we want the returned expression to wrap across multiple lines, we should start it at the same line as return. Or at least put the opening parentheses 

**Naming a function**
* Functions are actions. So their name is usually a verb. It should be brief, as accurate as possible and describe what the function does, so that someone reading the code gets an indication of what the function does.
* It is a widespread practice to start a function with a verbal prefix which vaguely describes the action. There must be an agreement within the team on the meaning of the prefixes.
* For instance, functions that start with "show" usually show something.
* Function starting with…
> * "get…" – return a value,
> * "calc…" – calculate something,
> * "create…" – create something,
> * "check…" – check something and return a boolean, etc.
* With prefixes in place, a glance at a function name gives an understanding what kind of work it does and what kind of value it returns.

**One function – one action**
* A function should do exactly what is suggested by its name, no more.
* Two independent actions usually deserve two functions, even if they are usually called together (in that case we can make a 3rd function that calls those two).
* A few examples of breaking this rule:
> * getAge – would be bad if it shows an alert with the age (should only get).
> * createForm – would be bad if it modifies the document, adding a form to it (should only create it and return).
> * checkPermission – would be bad if it displays the access granted/denied message (should only perform the check and return the result).
* These examples assume common meanings of prefixes. You and your team are free to agree on other meanings, but usually they’re not much different. In any case, you should have a firm understanding of what a prefix means, what a prefixed function can and cannot do. All same-prefixed functions should obey the rules. And the team should share the knowledge.
* Functions that are used very often sometimes have ultrashort names. eg. jQuery()
* Functions should be short and do exactly one thing. If that thing is big, maybe it’s worth it to split the function into a few smaller functions. Sometimes following this rule may not be that easy, but it’s definitely a good thing.
* A separate function is not only easier to test and debug – its very existence is a great comment!
* Functions can be created even if we don’t intend to reuse them. They structure the code and make it readable.

### Function expressions

* In JavaScript, a function is not a “magical language structure”, but a special kind of value. The syntax that we used before is called a Function Declaration:

      function sayHi() {
        alert( "Hello" );
      }

* There is another syntax for creating a function that is called a Function Expression. It allows us to create a new function in the middle of any expression.

      let sayHi = function() {
        alert( "Hello" );
      };

* As the function creation happens in the context of the assignment expression (to the right side of =), this is a Function Expression.
* Please note, there’s no name after the function keyword. Omitting a name is allowed for Function Expressions.
* Here we immediately assign it to the variable, so the meaning of these code samples is the same: "create a function and put it into the variable sayHi".
* In more advanced situations, that we’ll come across later, a function may be created and immediately called or scheduled for a later execution, not stored anywhere, thus remaining anonymous.

### Function is a value

* Let’s reiterate: no matter how the function is created, a function is a value. Both examples above store a function in the `sayHi` variable.
* We can even print out that value using alert:

      function sayHi() {   // (1) create
        alert( "Hello" );  // (2)
      }

      alert( sayHi ); // (4) shows the function code

      let func = sayHi;    // (5) copy

      func(); // Hello     // (6) run the copy (it works)!
      sayHi(); // Hello    //  (7)   this still works too (why wouldn't it)

      let sayHies = function() { // (8) create
        alert( "Hello" );    //(9)
      };                    //(10)  

      let funcs = sayHies;  //(11)
      // ...


* Please note that the 4th line does not run the function, because there are no parentheses after `sayHi`. There are programming languages where any mention of a function name causes its execution, but JavaScript is not like that.
* In JavaScript, a function is a value, so we can deal with it as a value. The code above shows its string representation, which is the source code.
* Surely, a function is a special value, in the sense that we can call it like sayHi().
* But it’s still a value. So we can work with it like with other kinds of values.
* We can copy a function to another variable like the 5th line
* Here’s what happens above in detail:
> * The Function Declaration (8) creates the function and puts it into the variable named `sayHies`.
> * Line (11) copies it into the variable funcs. Please note again: there are no parentheses after `sayHies`. If there were, then funcs = sayHies() would write the result of the call sayHies() into funcs, not the function sayHies itself.
> * Now the function can be called as both sayHies() and funcs().
* We could also have used a Function Expression to declare sayHies, in the 8th line:
* You might wonder, why do Function Expressions have a semicolon ; at the end, but Function Declarations do not:
> * The answer is simple: a Function Expression is created here as function(…) {…} inside the assignment statement: let sayHies = …;. The semicolon ; is recommended at the end of the statement, it’s not a part of the function syntax.
> * The semicolon would be there for a simpler assignment, such as let sayHies = 5;, and it’s also there for a function assignment.


***
### Callback functions

* Let’s look at more examples of passing functions as values and using function expressions.


      function ask(question, yes, no) {
        if (confirm(question)) yes()
        else no();
      }

      function showOk() {
        alert( "You agreed." );
      }

      function showCancel() {
        alert( "You canceled the execution." );
      }

      // usage: functions showOk, showCancel are passed as arguments to ask
      ask("Do you agree?", showOk, showCancel);

      ask(
        "Do you agree?",
        function() { alert("You agreed."); },
        function() { alert("You canceled the execution."); }
      );

* In practice, such functions are quite useful. The major difference between a real-life ask and the example above is that real-life functions use more complex ways to interact with the user than a simple confirm. In the browser, such functions usually draw a nice-looking question window. But that’s another story.

* The arguments `showOk` and `showCancel` of ask are called callback functions or just callbacks.

* The idea is that we pass a function and expect it to be “called back” later if necessary. In our case, `showOk` becomes the callback for “yes” answer, and `showCancel` for “no” answer.

* We can use Function Expressions to write an equivalent, shorter function:
> * Here, in the second call of `ask` functions are declared right inside the `ask(...)` call. They have no name, and so are called anonymous. > * Such functions are not accessible outside of `ask` (because they are not assigned to variables), but that’s just what we want here.


**A function is a value representing an “action”**
> * Regular values like strings or numbers represent the data.
> * A function can be perceived as an action.
> * We can pass it between variables and run when we want.
***
### Function Expression vs Function Declaration

* Function Declaration: a function, declared as a separate statement, in the main code flow:
* Function Expression: a function, created inside an expression or inside another syntax construct. Here, the function is created on the right side of the “assignment expression” =:

* The more subtle difference is when a function is created by the JavaScript engine.
> * **A Function Expression is created when the execution reaches it and is usable only from that moment.**
> * Once the execution flow passes to the right side of the assignment let sum = function… – here we go, the function is created and can be used (assigned, called, etc. ) from now on.
> * Function Expressions are created when the execution reaches them. That would happen only in the line (*). Too late.

* Function Declarations are different.
> * **A Function Declaration can be called earlier than it is defined.**
> * For example, a global Function Declaration is visible in the whole script, no matter where it is.
> * That’s due to internal algorithms. When JavaScript prepares to run the script, it first looks for global Function Declarations in it and creates the functions. We can think of it as an “initialization stage”.
> * And after all Function Declarations are processed, the code is executed. So it has access to these functions.

* Another special feature of Function Declarations is their block scope.
> * **In strict mode, when a Function Declaration is within a code block, it’s visible everywhere inside that block. But not outside of it.**

**When to choose Function Declaration versus Function Expression?**
> * As a rule of thumb, when we need to declare a function, the first thing to consider is Function Declaration syntax. It gives more freedom in how to organize our code, because we can call such functions before they are declared.
> * That’s also better for readability, as it’s easier to look up function f(…) {…} in the code than let f = function(…) {…};. Function Declarations are more “eye-catching”.
> * …But if a Function Declaration does not suit us for some reason, or we need a conditional declaration (we’ve just seen an example), then Function Expression should be used.

**Summary**
> * Functions are values. They can be assigned, copied or declared in any place of the code.
> * If the function is declared as a separate statement in the main code flow, that’s called a “Function Declaration”.
> * If the function is created as a part of an expression, it’s called a “Function Expression”.
> * Function Declarations are processed before the code block is executed. They are visible everywhere in the block.
> * Function Expressions are created when the execution flow reaches them.
* In most cases when we need to declare a function, a Function Declaration is preferable, because it is visible prior to the declaration itself. That gives us more flexibility in code organization, and is usually more readable.
* So we should use a Function Expression only when a Function Declaration is not fit for the task. We’ve seen a couple of examples of that in this chapter, and will see more in the future.
***
### Arrow functions, the basics

* There’s another very simple and concise syntax for creating functions, that’s often better than Function Expressions.
* It’s called “arrow functions”, because it looks like this: `let func = (arg1, arg2, ..., argN) => expression;`
> * This creates a function func that accepts arguments arg1..argN, then evaluates the expression on the right side with their use and returns its result.
* Let’s see a concrete example:


      let sum = (a, b) => a + b;

      /* This arrow function is a shorter form of:

      let sum = function(a, b) {
        return a + b;
      };
      */

      alert( sum(1, 2) ); // 3

* As you can see, (a, b) => a + b means a function that accepts two arguments named a and b. Upon the execution, it evaluates the expression a + b and returns the result.
* If we have only one argument, then parentheses around parameters can be omitted, making that even shorter.

      let double = n => n * 2;
      // roughly the same as: let double = function(n) { return n * 2 }

      alert( double(3) ); // 6

* If there are no arguments, parentheses are empty, but they must be present:

      let sayHi = () => alert("Hello!");
      sayHi();

* Arrow functions can be used in the same way as Function Expressions.
* For instance, to dynamically create a function:

      let age = prompt("What is your age?", 18);

      let welcome = (age < 18) ?
        () => alert('Hello!') :
        () => alert("Greetings!");

      welcome();

* Arrow functions may appear unfamiliar and not very readable at first, but that quickly changes as the eyes get used to the structure.
* They are very convenient for simple one-line actions, when we’re just too lazy to write many words.

**Multiline arrow functions**
* The arrow functions that we’ve seen so far were very simple. They took arguments from the left of =>, evaluated and returned the right-side expression with them.
* Sometimes we need a more complex function, with multiple expressions and statements. In that case, we can enclose them in curly braces. The major difference is that curly braces require a return within them to return a value (just like a regular function does).
* Like this:

      let sum = (a, b) => {  // the curly brace opens a multiline function
        let result = a + b;
        return result; // if we use curly braces, then we need an explicit "return"
      };

      alert( sum(1, 2) ); // 3


**Summary**
* Arrow functions are handy for simple actions, especially for one-liners. They come in two flavors:
* Without curly braces: (...args) => expression – the right side is an expression: the function evaluates it and returns the result. 
* Parentheses can be omitted, if there’s only a single argument, e.g. n => n*2.
* With curly braces: (...args) => { body } – brackets allow us to write multiple statements inside the function, but we need an explicit return to return something.

***
### JavaScript specials

* [Please review Summary](https://javascript.info/javascript-specials)
* [Debugging-Chrome](https://javascript.info/debugging-chrome)
* [Coding Style](https://javascript.info/coding-style)
* [Comments](https://javascript.info/comments)
* [Ninja code](https://javascript.info/ninja-code)
* [Automated testing with Mocha](https://javascript.info/testing-mocha)
* [Polyfills and transpilers](https://javascript.info/polyfills)
***

## Objects
* An object can be created with figure brackets {…} with an optional list of properties. A property is a “key: value” pair, where key is a string (also called a “property name”), and value can be anything.

      let user = new Object(); // "object constructor" syntax
      let user = {};  // "object literal" syntax

***

* External scripts
> * We can Add with absolute path to the script from the site root.
> * We can give a full URL as well.  

### Notes
* In most cases, a newline implies a semicolon. But “in most cases” does not mean “always”!
* Use hotkeys for comments  `Ctrl+/`, `Ctrl+Shift+/`,  – for multiline comments (select a piece of code and press the hotkey). 
* `"use strict"` or `'use strict'`. When it is located at the top of a script, the whole script works the “modern” way.
* Browser console use strict

      
      'use strict'; <Shift+Enter for a newline>
      //  ...your code
      <Enter to run>



# Names
* ECMAScript
* JavaScript engine
* V8 Engine
* SpiderMonkey
* AJAX,COMET
* Languages “over” JavaScript
> * [CoffeeScript](https://coffeescript.org/)
> * [TypeScript](https://www.typescriptlang.org/)
> * [Flow](https://flow.org/) 
> * [Dart](https://www.dartlang.org/) 
> * [Brython](https://brython.info/) 
> * [Kotlin](https://kotlinlang.org/docs/reference/js-overview.html) 
* Specification
> * [The ECMA-262 specification](https://www.ecma-international.org/publications/standards/Ecma-262.htm)
> * [The latest specification](https://tc39.es/ecma262/)
> * [New bleeding-edge features](https://github.com/tc39/proposals)
* Manual [**MDN (Mozilla) JavaScript Reference**](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference) is the main manual with examples and other information. 
* Compatibility tables
> * [per-feature tables of support](https://caniuse.com/)
> * [A table with language features and engines that support those or don’t support](https://kangax.github.io/compat-table)
* Code editors
> * IDE(Integrated Development Environment)
> > * [Visual Studio Code](https://code.visualstudio.com/)
> > * Netbians
> > * Eclipse 
> > * Intelli IJ 
> > * XCode (Mac), Visual Studio (Windows) or Jetbrains family (Webstorm, PHPStorm, RubyMine etc, depending on the language).
> * Lightweight editors
> > * [Sublime Text](https://www.sublimetext.com/) (cross-platform, shareware).
> > * [Notepad++](https://notepad-plus-plus.org/) (Windows, free)
> > * [Vim](https://www.vim.org/) and [Emacs](https://www.gnu.org/software/emacs/) are also cool if you know how to use them.
* Developer console
> * Google Chrome:- Press F12 or, if you’re on Mac, then Cmd+Opt+J.
> * Firefox, Edge, and others:- Most other browsers use F12 to open developer tools.
> * Safari (Mac browser, not supported by Windows/Linux) is a little bit special here. We need to enable the “Develop menu” first.
> > * Open Preferences and go to the “Advanced” pane. There’s a checkbox at the bottom:
> > * Now Cmd+Opt+C can toggle the console. Also, note that the new top menu item named “Develop” has appeared. It has many commands and options.
> * Summary:- They can be opened with F12 for most browsers on Windows. Chrome for Mac needs Cmd+Opt+J, Safari: Cmd+Opt+C (need to enable first).
* pure functional programming languages, such as Haskell

# References
* [Lodash](https://lodash.com/)


