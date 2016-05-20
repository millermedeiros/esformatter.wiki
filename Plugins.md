JavaScript is a very flexible language, which means people write it in many different ways, since adding support for every single kind of style would be impossible, we decided to introduce plugins; that should give enough flexibility to tailor the formatting to match the craziest needs.

## Plugin search

[@pgilad](https://github.com/pgilad) created an user interface to search all the packages on npm with the `esformatter-plugin` keyword: http://pgilad.github.io/esformatter-plugins/ so if you're creating a new plugin please add it to your `package.json`

## List of plugins curated by the community:

 - [esformatter-quotes](https://github.com/millermedeiros/esformatter-quotes)
   - enforces coding style that string literals are delimited with single or double quotes.
 - [rocambole-commafirst](https://github.com/AWinterman/rocambole-commafirst/)
   - rewrites program following the comma-first style.
 - [esformatter-braces](https://github.com/pgilad/esformatter-braces)
   - enforces braces around statements.
 - [esformatter-semicolons](https://github.com/bulyshko/esformatter-semicolons) 
   - adds missing and removes unnecessary semicolons.
 - [esformatter-semicolons-first](https://github.com/millermedeiros/esformatter-semicolon-first)
   - add semicolon before `[` and `(` if they are the first things on the line.
 - [esformatter-dot-notation](https://github.com/pgilad/esformatter-dot-notation)
   - transform `obj['property']` into `obj.property` for valid string literals.
 - [esformatter-literal-notation](https://github.com/kewah/esformatter-literal-notation)
   - transform array and object constructors to literal notations. (example: `new Object()` => `{}`)
 - [esformatter-parseint](https://github.com/kewah/esformatter-parseint)
   - adds the radix parameter to parseInt
 - [esformatter-onevar](https://github.com/brix/esformatter-onevar)
   - hoist all variables declarations to top of function scope.
 - [esformatter-var-each](https://github.com/twolfson/esformatter-var-each)
   - expand all comma-based `var` statements into multiple `var` statements
 - [esformatter-phonetic](https://github.com/twolfson/esformatter-phonetic)
   - rename variables to pronouncable names. useful for obfuscated scripts.
 - [esformatter-rename](https://github.com/twolfson/esformatter-rename)
   - rename variables, parameters, and labels to whatever you want.
 - [esformatter-eol-last](https://github.com/briandipalma/esformatter-eol-last)
   - add newline to end of formatted file if one is missing.
 - [esformatter-spaced-lined-comment](https://github.com/briandipalma/esformatter-spaced-lined-comment)
   - add space to line comments, fixes ESLint `spaced-lined-comment` rule failures.
 - [esformatter-use-strict](https://github.com/briandipalma/esformatter-use-strict)
   - makes sure there is only one 'use strict' statement in a module and it's the first statement.
 - [esformatter-quote-props](https://github.com/briandipalma/esformatter-quote-props)
   - fixes ESLint `quote-props` rule by removing quotes around props that don't need quotes.
 - [esformatter-shebang-ignore](https://www.npmjs.com/package/esformatter-shebang-ignore)
   - allows esformatter to apply its magic on files that contain shebang lines (`#!/usr/bin node` i.e.)
   - **important:** not needed after v0.6.0
 - [esformatter-jsx-ignore](https://www.npmjs.com/package/esformatter-jsx-ignore)
   - allows esformatter to format files that contain **Facebook React jsx syntax** (ignoring the blocks, but beautifying the rest of the file as defined in your esformatter configuration)
   - **important:** not needed after v0.7.0
 - [esformatter-jsx](https://www.npmjs.com/package/esformatter-jsx)
   - allows esformatter to format files that contain **Facebook React jsx syntax**, using the html beautifier from `js-beautify` to format the HTML Like jsx blocks. 
 - [esformatter-special-bangs](https://www.npmjs.com/package/esformatter-special-bangs)
   - a very simple plugin to insert a space after groups of negation operators, but not affect other unary expressions  
 - [esformatter-jquery-chain](https://www.npmjs.com/package/esformatter-jquery-chain)
   - formatting chained member expressions according to the jQuery style guide, with traversal methods like find() adding additional indent
 - [esformatter-remove-trailing-commas](https://github.com/kewah/esformatter-remove-trailing-commas)
   - remove trailing commas (object & array)
 - [esformatter-collapse-objects](https://github.com/wbinnssmith/esformatter-collapse-objects)
   - conditionally collapse object and array literals on a single line
 - [es-strip-semicolons](https://github.com/nilsboy/es-strip-semicolons)
   - Strip unnecessary semicolons from Ecmascript code
 - [esformatter-flow](https://github.com/millermedeiros/esformatter-flow)
   - format [Flow](http://flowtype.org/) type annotations.
 - [esformatter-curly](https://github.com/magicdawn/esformatter-curly)
   - keep the multiline `import`, if it was multiline
       ```js
       import {
         x as X,
         y as Y
       } from 'some module'
       ```
   - keep simple object inline, if it was inline
       ```js
       const o = { name: 'foo' };
       ```

## Wish List

List of plugins that we would like to see developed/maintained:

 - [normalize comments](https://github.com/millermedeiros/esformatter/issues/163#issuecomment-47132477) at the end/beginning of lines/blocks.
 - [hard wrap lines if over a certain length](https://github.com/millermedeiros/esformatter/issues/409).
 - [sort variables and properties](https://github.com/millermedeiros/esformatter/issues/215)

If you're interested in writing a plugin, check out the [documentation on writing plugins](https://github.com/millermedeiros/esformatter#plugins).

We are also flagging any issues that could/should be implemented as a plugin with the tag [plugins-wishlist](https://github.com/millermedeiros/esformatter/issues?labels=plugins-wishlist&state=open)