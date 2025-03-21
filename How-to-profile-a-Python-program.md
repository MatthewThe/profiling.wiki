# Using cProfile and snakeviz

## Create a trace

```bash
python -m cProfile -o program.prof <python_script>
```

If your code is a module, write a wrapper that calls the main function of your module:

```python
from my_module import main

if __name__ == "__main__":
    argv = f"--my_arg whatever --my_second_arg hello"
    main(argv)
```


## Visualize with snakeviz

```bash
pip install snakeviz
```

```bash
snakeviz -H 0.0.0.0 -s program.prof
```

# Using line_profiler

```bash
pip install line-profiler
```

Add the `@profile` as a decorator to the function you want to profile. Then run:
```
kernprof -lv <python_script>
```

You can also run the line profiler [inside a jupyter notebook](https://jakevdp.github.io/PythonDataScienceHandbook/01.07-timing-and-profiling.html#Line-By-Line-Profiling-with-%lprun):
```
%load_ext line_profiler
%lprun -f function_to_profile -f subfunction_to_profile function_to_profile(argument1)
```

# Using memory_profiler

## Memory profiling vs time

The python [memory profile package](https://pypi.org/project/memory-profiler/) can record the memory usage for any program:

```
pip install memory_profiler
```

```
mprof run --include-children --backend psutil_pss --python python <script.py> <flags>
```

* To show the memory-vs-time plot of the last profiled run, simply call `mprof plot`.
* You can compare multiple traces in one plot with `mprof plot mprofile<xxx>.dat mprofile<yyy>.dat`
* To save the plot to a file, call `mprof plot -o image.png --backend agg`.

You can run the memory profiler in line-by-line mode. Add the `@profile` decorator function to each function you want to profile and run

```
python -m memory_profiler <script.py> <flags>
```

# Using memray

Haven't tested this yet, but I've heard good things: https://github.com/bloomberg/memray