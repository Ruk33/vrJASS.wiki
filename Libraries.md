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

## Visibility
By default, all members of a library are private. The same goes for global variables.