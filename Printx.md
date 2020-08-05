## Basic Output
Printx was designed to be an easy way to get colored output without having to utilize the logx module and create loggers. It uses ```stdout.write()``` along with ANSE codes under the hood, and can be used instead of or along side the standard ```print()``` function.

```python
from taser import printx
printx.bullet('Test default bullet function')
printx.bullet('Test custom bullet function and print yellow \"[!]\"', bullet='[!] ', bullet_fg='yellow')
printx.colored('This will print with no color')
printx.colored('This will print red', fg='red')
print(highlight('This will print blue'))

# ------ Output ------
[*] Test default bullet function
[!] Test custom bullet function and print yellow "[!]"
This will print with no color
This will print red
This will print blue
```
See the code to learn more at [printx.py](https://github.com/m8r0wn/taser/blob/master/taser/printx.py).
