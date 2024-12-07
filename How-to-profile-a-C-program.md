## Memory profiling vs time

The python [memory profile package](https://pypi.org/project/memory-profiler/) can record the memory usage for any program:

```
pip install memory_profiler
```

```
mprof run --include-children --backend psutil_pss <command> <flags>
```

* To show the memory-vs-time plot of the last profiled run, simply call `mprof plot`.
* You can compare multiple traces in one plot with `mprof plot mprofile<xxx>.dat mprofile<yyy>.dat`
* To save the plot to a file, call `mprof plot -o image.png --backend agg`.

For Python programs, you can run the memory profiler in line-by-line mode. Add the `@profile` decorator function to each function you want to profile and run

```
python -m memory_profiler <python_script.py> <flags>
```

## Memory profiling in logs

```
/**
 * Returns the current resident set size (physical memory use) measured
 * in bytes, or zero if the value cannot be determined on this OS.
 */
size_t getCurrentRSS( )
{
    /* Linux ---------------------------------------------------- */
    long rss = 0L;
    FILE* fp = NULL;
    if ( (fp = fopen( "/proc/self/statm", "r" )) == NULL )
        return (size_t)0L;      /* Can't open? */
    if ( fscanf( fp, "%*s%ld", &rss ) != 1 )
    {
        fclose( fp );
        return (size_t)0L;      /* Can't read? */
    }
    fclose( fp );
    return (size_t)rss * (size_t)sysconf( _SC_PAGESIZE);
}
```

## CPU profiling by function

Compile with `-pg` flag and use the `perf` tool:

```
sudo perf record -g <command> <flags>
```

We can also profile a running program:

```
sudo perf record -F <frequency in Hz, e.g. 99> -p <process_id> -g -- sleep <duration in seconds, e.g. 30>
sudo perf record -F 99 -p <pid> -g -- sleep 30
```

We can then see the time spent per function/subfunction

```
sudo perf report -g fractal
```

Alternatively, to get a flat text report:

```
perf report -n --stdio
```

Another useful visualization using `perf` output: [Flame Graph](http://www.brendangregg.com/FlameGraphs/cpuflamegraphs.html)

```
git clone https://github.com/brendangregg/FlameGraph
```

```
perf record -g <command> <flags>
perf script > out.perf
../FlameGraph/stackcollapse-perf.pl out.perf > out.perf.folded
../FlameGraph/flamegraph.pl out.perf.folded > out.svg
```

## Timestamp profiling

```
<command> <flags> 2>&1 | ts '[%H:%M:%.S]'
```

N.B.: on Ubuntu, you need to have the `moreutils` package installed (`sudo apt install moreutils`).