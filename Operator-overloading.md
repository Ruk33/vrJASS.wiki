## Operator overloading

Operator overload works similar to vJASS with a few exceptions.

- Only brackets are supported (`[]` and `[]=`)
- The keyword `method` is omitted

A few examples:

    struct foo
        integer number

        public operator [] takes integer index returns integer
            return 42
        end
    
        public operator []= takes integer index, integer value
            set this.number = value
        end
    end

    function bar
        local foo f = // ...
        
        set f[1] = 42
        call BJDebugMsg(I2S(f[1]))
    end
