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
