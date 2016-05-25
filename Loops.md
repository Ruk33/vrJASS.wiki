## Loops

## While
    while (someCondition)
        // ...
    endwhile

## Break
The break statement is just a translated version of `exitwhen true`.

## Continue
    set i = 1
    loop
        exitwhen i > 5

        if i == 3 then
            continue
        endif

        if i == 5 then
            continue
        endif

        call BJDebugMsg(I2S(i))

        set i = i + 1
    endloop

Continue will ignore the iterations where i is equal to 3 and 5. Therefore, the message will be: 1, 2 and 4.