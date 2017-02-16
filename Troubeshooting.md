The following list presents common error codes and gives hints how to address the errors:
 


# floats lost
-  most likely cause
This error occurs when you add a `\todo{}` or a `\marginpar{}` to a footnote
-  prototypical example
```
\footnote{John \todo{or Jim???} said this and that.}
```
-  remedy
use `\todo[inline]` instead
-  fixed example
```
\footnote[inline]{John \todo{or Jim???} said this and that.}
```

# has an extra }
-  most likely cause
-  prototypical example
-  remedy
-  fixed example

# paragraph ended before twosent was complete 

- most likely cause
You used `\gll` but  forgot to end a line with `\\`
-  prototypical example
```
\gll Das funktioniert nicht\\
     this work not 
\glt `This does not work'
``` 
-  remedy
add the missing `\\`
-  fixed example
```
\gll Das funktioniert nicht\\
     this work not\\
\glt `This does not work'
```

# no in outer par mode 
-  most likely cause
-  prototypical example
-  remedy
-  fixed example

# begin{xxx} finished by end{yyy}
-   most likely cause
-   prototypical example
-  remedy
-  fixed example

# undefined control sequence 
-   most likely cause
-   prototypical example
-   remedy
-  fixed example

# missing $ inserted 
-  most likely cause
-  prototypical example
-  remedy
-  fixed example

# there is no line here to end
