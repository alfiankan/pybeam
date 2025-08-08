# PyBEAM

pybeam is frontend for python to be compiled to .beam so it can be loaded and run by beam vm, aim to create million fault tolerant process in python style syntax
by using official cpython code compiler for lexer parser with new AST for pybeam


## CLI Usages

- [ ] pybeam run <file_name.py> : run desired file will compile and run directly
- [ ] pybeam compile <file_name.py> : compile to .beam format
- [ ] pybeam compile <file_name.py> --human : compile to format human readable beam instruction



## Example Usage: sleeping process

```python
import time

def small_process():
    time.sleep(10)
    stdbeam.p_info()


stdbeam.p_spawn(small_process)

time.sleep(20)

```


## TBD and RoadMap

- [ ] Fork Cpython lexer and compiler to generate Beam AST
- [ ] Compiler for AST to Beam file bytecode
