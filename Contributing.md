# Recommendations for adding support for more css files 

> These are just my current recommendations to add support and work on the css parser without getting sucked into the complexity of css syntax by adding little by little.

_Example with Goop.css_

Step 1. Create Test App

In the test folder create a new test app using the [Fable 2 Minimal Template](https://github.com/fable-compiler/fable2-samples/tree/master/minimal)
(Or copy from one of the other test apps in the test folder)
Add your _Goop.css_ file to that folder.
Add the type provider to that project. 
Your app should not work because the type provider fails.

Step 2. Add Unit test for that _Goop.css_ file. 
[Like this](https://github.com/Fable-Fauna/Fable.Flora/blob/1ecda37fe631e75ad4809943229e3c28bba719d5/src/UnitTests/Tests.fs#L161)

> You can submit what you have as a PR now if you would like, as I may find time to support it.

Step 3. Debug the _Goop.css_ unit test to find out what line it fails at. 

Step 4. Copy that failing block of css, into a new unit test labeling something like _GoopSample1_ 

  Step 5. Use debugger, inspection of css and current parser graph to figure out what is going on.

  Step 6. Use Css specs to figure out how it should parse. Create theory tests, etc. 
  [https://www.w3.org/TR/css-2018/](https://www.w3.org/TR/css-2018/)

  Step 7. Write Parser code

Step 8. Repeat steps 5-7 until test in step 4 succeeds without breaking other tests.

Step 9. Repeat steps 3-8 until test _Goop.css_ succeeds.

Step 10. Make sure your test app works, create a PR; show it off to the world. 

> If you end up changing the [parser output types](https://github.com/Fable-Fauna/Fable.Flora/blob/1ecda37fe631e75ad4809943229e3c28bba719d5/src/Flora.CssParser/Parser.fs#L65) significantly which you may have to do then you will need to modify the [Css Processer](https://github.com/Fable-Fauna/Fable.Flora/blob/master/src/Flora.CssParser/CssProcessor.fs) too.

# Rules

## Rule 1 - You are appreciated.

## Rule 2 - Added parser tests must not go against the css spec. 