# Using Cash programatically

Cash provides the ability to programmatically execute Linux-style commands in your project.

```bash
$ npm install cash --save
```

```js
const $ = require('cash');
const readme = $('cat README.md');
```

All commands are executed synchronously and return the same `stdout` that the regular command execution would output.

For development-friendly stdout check out [ShellJS](https://github.com/shelljs/shelljs). This is a library that implements Linux-based commands suited for development. For instance, ShellJS's `ls` command will return you an Array of values, whereas Cash will return raw text including ASCII color codes.

## Syntax

There are three flavors of syntax available:

##### Shorthand

`cash(command);`

This version interprets the command exactly as it would have if it were typed in a Cash environment.

```js
const cash = require('cash');
const dir = cash('ls -lah');
```

##### With template literals

```js
cash `echo hello`;
```

You can make use of ES2015 [template literals](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals) for a flowing, script-like syntax:

```js
const out = require('cash') `
  cp -R ./src ./dest
  ls | grep *-spec.js | cat
  rm ./specResults.html 
  echo done!
`;
```

All commands are executed synchronously and stdout is suppressed and returned upon command completion.

##### Explicit

`cash.[command](args, options);`

This version exposes each command as a method of Cash, accepts a String or Array in the arguments column and an Object for the command's options.

As an example, [to implement `ls . ./modules -lah`](https://github.com/vorpaljs/cash/blob/master/src/help/ls.js):

```js
const cash = require('cash');
const dir = cash.ls(['.', './modules'], {l: true, all: true, humanreadable: true});
```
When an Option has a short and long method, always refer to the long method.

## Available commands

- [alias](https://github.com/vorpaljs/cash/blob/master/src/help/alias.js) 
- [cat](https://github.com/vorpaljs/cash/blob/master/src/help/cat.js)
- [cd](https://github.com/vorpaljs/cash/blob/master/src/help/cd.js)
- [cp](https://github.com/vorpaljs/cash/blob/master/src/help/cp.js)
- [echo](https://github.com/vorpaljs/cash/blob/master/src/help/echo.js)
- [grep](https://github.com/vorpaljs/cash/blob/master/src/help/grep.js)
- [kill](https://github.com/vorpaljs/cash/blob/master/src/help/kill.js)
- [less](https://github.com/vorpaljs/cash/blob/master/src/help/less.js)
- [ls](https://github.com/vorpaljs/cash/blob/master/src/help/ls.js)
- [mkdir](https://github.com/vorpaljs/cash/blob/master/src/help/mkdir.js)
- [mv](https://github.com/vorpaljs/cash/blob/master/src/help/mv.js)
- [pwd](https://github.com/vorpaljs/cash/blob/master/src/help/pwd.js)
- [rm](https://github.com/vorpaljs/cash/blob/master/src/help/rm.js)
- [sort](https://github.com/vorpaljs/cash/blob/master/src/help/sort.js)
- [touch](https://github.com/vorpaljs/cash/blob/master/src/help/touch.js)
- [unalias](https://github.com/vorpaljs/cash/blob/master/src/help/unalias.js)

## Other ways to use Cash

- [Install all commands globally](#)
- [Install a single command globally](#)
- [Use Cash interactively](#)
