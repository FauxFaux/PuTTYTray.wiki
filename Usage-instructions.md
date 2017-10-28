# Usage:

`putty.exe [--as-putty] standard-putty-options`

`putty.exe --as-gen [--ssh-keygen] standard-puttygen-options`

`putty.exe --as-agent [--startup] [--confirm] standard-pageant-options`

### Options:

&ensp;&ensp;&ensp;`--as-putty` to start in `putty.exe` mode

&ensp;&ensp;&ensp;`--as-gen` to start in `puttygen.exe` mode

&ensp;&ensp;&ensp;`--ssh-keygen` to generate new ssh key

&ensp;&ensp;&ensp;`--as-agent` to start in `pageant.exe` mode

&ensp;&ensp;&ensp;`--startup` won't open the *Pageant Key List* view, but still asks for password if necessary

&ensp;&ensp;&ensp;`--confirm` will require user interaction before loaded key is used

If you rename the executable appropriately you can omit the `--as-*` argument.
