# vrJASS
The idea of vrJASS is to fix the issues that exist in vJASS.
Why not continue vJASS? I did look at the source code, but it was really messy so I thought it will be fun to make it from scratch.

***

## Table of contents
* [Free local variable definition](#free-local-variable-definition)
* [Libraries](#libraries)

## Free local variable definition
Ever wanted to

    function foo takes nothing returns nothing
        call bar()
        local unit baz = CreateUnit()
    endfunction

Now you can.
Do keep in mind that this

    function foo takes nothing returns nothing
        call GetWidgetLife(baz)
        local unit baz = ...
    endfunction

Is going to throw an error because `baz` is not yet defined.

## Libraries
Libraries work the same as vJASS. The only thing to remember though, is that the `requires` defines the execution of the initialization code.

So for example

    library foo requires bar
        function onInit takes nothing returns nothing
        endfunction
    endlibrary

    library bar
        function onInit takes nothing returns nothing
        endfunction
    endlibrary

The `onInit` of `bar` is going to be executed first, and then `foo`.

