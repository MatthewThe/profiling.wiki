Source: https://stackoverflow.com/questions/132058/showing-the-stack-trace-from-a-running-python-application

```
wget http://svn.python.org/projects/python/trunk/Misc/gdbinit -O ~/.gdbinit
gdb -p <PID>
(gdb) pystack
```

N.B.: This only works if you have debug symbols compiled into your python binary, e.g. you ran your program with python3-dbg. Without those symbols, you don't seem to get much useful info.