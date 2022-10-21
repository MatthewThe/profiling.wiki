Source: https://stackoverflow.com/questions/132058/showing-the-stack-trace-from-a-running-python-application

```
wget http://svn.python.org/projects/python/trunk/Misc/gdbinit -O ~/.gdbinit
gdb -p <PID>
(gdb) pystack
```