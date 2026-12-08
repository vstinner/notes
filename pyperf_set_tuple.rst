+++++++++++++++++++++++++++++++++++++++++++
Microbenchmark on set(tuple) in Python 3.16
+++++++++++++++++++++++++++++++++++++++++++

The performance of running the exact same function in the same process with the
same parameters in a loop can evolve over time. This is a concrete example
running the same benchmark 1,000 benchmarks in the same process.

Benchmark run on an idle Fedora 45 laptop, Gnome Terminal is the only running
application on GNOME, plugged power cable. Hands off the keyboard (and the
mouse).

Python built with ``./configure`` (``gcc -O3``), without LTO, without PGO.

Fedora 45: Linux kernel 7.3.4-300.fc45.x86_64, gcc 16.2.1, glibc 2.44-2.

Benchmark script::

    import pyperf
    runner = pyperf.Runner()
    runner.timeit('set(tuple)',
        setup='s=set; t=tuple(range(100))',
        stmt='s(t)',
        duplicate=1024)

Compute 1000 values in the same process with 128 loops. Example of command::

    ./python bench.py -o json_loops_isolated --loops=128 -p1 -w1 -n1000 --affinity=4,10

``python -m pyperf system`` (with Turbo Boost disabled)::

    CPU: use 2 logical CPUs: 5,11
    Perf event: Maximum sample rate: 1 per second
    ASLR: Full randomization
    Linux scheduler: Isolated CPUs (2/12): 5,11
    Linux scheduler: RCU disabled on CPUs (2/12): 5,11
    CPU Frequency: 0-4,6-10=min=800 MHz, max=2300 MHz; 5,11=min=max=2300 MHz
    IRQ affinity: Default IRQ affinity: CPU 0-4,6-10
    IRQ affinity: IRQ affinity: IRQ 0-1,3-16,120-125,141,146-149,171,173-187,196=CPU 0-4,6-10; ...
    Power supply: the power cable is plugged
    CPU scaling governor: 0-11=performance
    Turbo Boost (intel_pstate): Turbo Boost disabled


Results with CPU isolation
==========================

CPU Frequency of the two isolated CPUs: ``min=max=2300 MHz``.

With Turbo Boost (default), 1000 values in the same process:

.. image:: pyperf_set_isolated.png

pyperf stats::

    Minimum:         1.54 us
    Median +- MAD:   1.75 us +- 0.02 us
    Mean +- std dev: 1.73 us +- 0.05 us
    Maximum:         1.82 us

      0th percentile: 1.54 us (-11% of the mean) -- minimum
      5th percentile: 1.62 us (-6% of the mean)
     25th percentile: 1.71 us (-1% of the mean) -- Q1
     50th percentile: 1.75 us (+1% of the mean) -- median
     75th percentile: 1.76 us (+2% of the mean) -- Q3
     95th percentile: 1.78 us (+3% of the mean)
    100th percentile: 1.82 us (+5% of the mean) -- maximum

    Number of outlier (out of 1.63 us..1.85 us): 64

Without Turbo Boost, 1000 values in the same process:

.. image:: pyperf_set_isolated_noturbo.png

pyperf stats::

    Minimum:         3.09 us
    Median +- MAD:   3.13 us +- 0.02 us
    Mean +- std dev: 3.14 us +- 0.04 us
    Maximum:         3.23 us

      0th percentile: 3.09 us (-2% of the mean) -- minimum
      5th percentile: 3.10 us (-1% of the mean)
     25th percentile: 3.11 us (-1% of the mean) -- Q1
     50th percentile: 3.13 us (-0% of the mean) -- median
     75th percentile: 3.17 us (+1% of the mean) -- Q3
     95th percentile: 3.21 us (+2% of the mean)
    100th percentile: 3.23 us (+3% of the mean) -- maximum

    Number of outlier (out of 3.02 us..3.26 us): 0

Without Turbo Boost, the median is 1.8x slower (1.75 us => 3.13 us).

With Turbo Boost (default), run 250 processes (``-p250``) with 3 values per
process:

.. image:: pyperf_set_isolated_p250.png

pyperf stats::

    Minimum:         1.53 us
    Median +- MAD:   1.70 us +- 0.03 us
    Mean +- std dev: 1.70 us +- 0.04 us
    Maximum:         1.77 us

      0th percentile: 1.53 us (-10% of the mean) -- minimum
      5th percentile: 1.60 us (-5% of the mean)
     25th percentile: 1.68 us (-1% of the mean) -- Q1
     50th percentile: 1.70 us (+0% of the mean) -- median
     75th percentile: 1.73 us (+2% of the mean) -- Q3
     95th percentile: 1.74 us (+3% of the mean)
    100th percentile: 1.77 us (+4% of the mean) -- maximum

    Number of outlier (out of 1.59 us..1.82 us): 27

Results without CPU isolation
=============================

``python -m pyperf system``::

    CPU Frequency: 0-4,6-10=min=800 MHz, max=2300 MHz
    CPU scaling governor: 0-11=performance

With Turbo Boost (default), 1000 values in the same process:

.. image:: pyperf_set_affinity.png

pyperf stats::

    Minimum:         1.59 us
    Median +- MAD:   1.74 us +- 0.02 us
    Mean +- std dev: 1.74 us +- 0.04 us
    Maximum:         2.11 us

      0th percentile: 1.59 us (-8% of the mean) -- minimum
      5th percentile: 1.69 us (-3% of the mean)
     25th percentile: 1.72 us (-1% of the mean) -- Q1
     50th percentile: 1.74 us (+0% of the mean) -- median
     75th percentile: 1.75 us (+1% of the mean) -- Q3
     95th percentile: 1.78 us (+2% of the mean)
    100th percentile: 2.11 us (+21% of the mean) -- maximum

    Number of outlier (out of 1.66 us..1.81 us): 26


Without Turbo Boost, 1000 values in the same process:

.. image:: pyperf_set_affinity_noturbo.png

pyperf stats::

    Minimum:         3.10 us
    Median +- MAD:   3.19 us +- 0.02 us
    Mean +- std dev: 3.18 us +- 0.03 us
    Maximum:         3.30 us

      0th percentile: 3.10 us (-3% of the mean) -- minimum
      5th percentile: 3.12 us (-2% of the mean)
     25th percentile: 3.17 us (-0% of the mean) -- Q1
     50th percentile: 3.19 us (+0% of the mean) -- median
     75th percentile: 3.20 us (+1% of the mean) -- Q3
     95th percentile: 3.22 us (+1% of the mean)
    100th percentile: 3.30 us (+4% of the mean) -- maximum

    Number of outlier (out of 3.11 us..3.26 us): 49

