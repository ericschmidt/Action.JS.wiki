The source files of Action.JS are conveniently split up and organized to make them easier to follow and manage. When it comes to using the library, however, we'd like one final file which contains everything. This can be done in a couple of ways.

### Manual Concatenation

I don't know why you'd want to do this, but if you have no other means of putting all the source files together, you could always make a main `action.js` file and then copy and paste the contents of all of the source files into it. I don't recommend this, it'll be tedious and annoying.

### Automatic Concatenation

This is the way to go. You could use something like Google's [Closure Compiler](https://developers.google.com/closure/compiler/) to do this, or [Jester](http://www.eschmidt.co/?jester) which is what I made for this project and works nicely (and explains the weird `.jester` files in the repo).

**Building with Jester**

If you decide to use Jester, once you have it up and running, all you need to do is go to your main Action.JS folder and run:
```
>jester build build/action.js
```
from a Windows command prompt, or
```bash
$ python jester.pyc build build/action.js
```
from a Linux/Mac terminal (provided you've put the `jester.pyc` file that comes with Jester in your main Action.JS folder).

This will concatenate all the source files (specified in `source.jester`) and create the build at `build/action.js`.