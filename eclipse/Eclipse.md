This section will explore tips an tricks regarding the ever-famous Java IDE: Eclipse!


# Shortcuts

## The auto-complete

Eclipse lets you complete what you thought about with a `Ctrl-space` and some characters.

[[/eclipse/img/ctrl-space.gif|alt=ctrl-space]]

This image shows you how the shortcut helped turning `so` into `some` by triggering the auto-complete. After we pressed Enter, the first suggestion is entered. You can also choose the suggestion using the arrow keys. 

Auto complete also triggers itself after you press `.` near an object, exploring the method you can call on that object. That's why after getting `some.` the user does not need to press `Ctrl-space` to trigger auto-complete again.

# Recommended plugins

## JBoss studio

JBoss studio provides application server integration in the IDE, CDI support (producers discovery, scoped beans, beans.xml parsing and modeling, suggestion) and more.

It really makes your Java EE development easier.

## Code recommenders (default from Eclipse Mars)

Code recommenders provide fuzzy method name search in auto complete mode.
For example, if you have a method named `getVar()`, you would get the suggestion only after typing `getv`, while with recommenders you can just type `var` and only `getVar` and `setVar` will come.
If you turn the option on, you also get automatic code snippet suggestion and most frequently used method suggestion. 

## EGit (default from Eclipse Mars)

This plugin provides git support in Eclipse.

# Useful dialogs

## Display (debug session)

During debug session, while pausing, the Display dialog gives you a sort of scratchpad within the current context. You can reference variables, classes, and even execute methods. You can even force a return on the current method, if you wish.

# Useful but rarely used functions

## Favorite classes

In this list you can put your most favorite classes. This will come very useful to avoid clumsy code writing in case of static import.

For example, if you frequently write tests with EasyMock, you stumble upon the class `EasyMock.createMock()` or `EasyMock.expect()`, which does not work unless you pre-import all the class' static methods.
With favorite classes, you just type `createMock` and a `Ctrl-space` will import just the required method statically for you.

Pro tip: use it for java 8 `Collectors` class, for assertj's `Assertions`, and for `EasyMock` for maximum productivity boost.

## Templates

You can create context-sensitive snippets and have the IDE type them for you.

E.g. Find yourself writing the TODOs in a particular way? Save it as a template! All your classes have a special method you always write? Give it a name, and the next time you just have to write the few letters to trigger the template, and a `Ctrl-space` will generate the code for you.