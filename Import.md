## Import

## Import
You can include external files in your script by using the import statement:

    // file_1.j
    function foo
        call BJDebugMsg("file_1.j")
    endfunction

    // file_2.j
    import "path/to/file_1.j"
    function bar
        call foo()
    end

If the file could not be found, it will throw an error.
If the file being imported contain errors, it will let you know.

Right now, there is a bug where imports are going to fail on relative path when used in maps (w3m or w3x), so please use absolute path. Remember, this bug only affects maps (on plain .j files it works fine).