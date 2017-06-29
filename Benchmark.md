ffuzzy++ is designed to be **fast**. It was my attempt to make clustering of malware samples faster (as it appears on [VirusShare-related archives](https://a4lg.com/downloads/vxshare/)). It is a testbed for fast fuzzy hashing and clustering techniques and I tested many optimizations on this implementation for ssdeep 2.13 and a development version which is going to be 2.14.

I admit that ssdeep(-based hashing) is a fossil. Still, this is the Helix Fossil (of fuzzy hashing).

Thanks to bit-parallel string processing algorithms and parsed digest object caching, ffuzzy++ 4.0 is an order of magnitude faster than ffuzzy++ 3.0 and ssdeep 2.13. I hope it helps your clustering-based research.

# Test Environment

* CPU  
  Intel® Xeon® CPU E5-2690 v2 (3.0GHz)
* OS  
  Fedora 25 x86_64
* Compiler  
  gcc 7.1.1 (Arch Linux `gcc-multilib` package version 7.1.1-3) with 64-bit compilation
* Compiler Flags (for optimization)  
  `-O3 -march=core-avx-i`
* Attempts  
  100 (excluded slowest 10% because of its unstable nature)

# Digest Generator

In this test, I randomly sampled 70,566 files in my malware collection (about 31GB in total; placed on a RAM disk) and generated all fuzzy hashes using single thread.

This is description of all implementations I tested.

* [01] ffuzzypp-v3.0.1  
  ffuzzy++ v3.0.1
* [02] ffuzzypp-v4.0  
  ffuzzy++ v4.0
* [03] ssdeep-2.09  
  ssdeep version 2.9
* [04] ssdeep-2.11  
  ssdeep version 2.11
* [05] ssdeep-2.12  
  ssdeep version 2.12
* [06] ssdeep-2.13  
  ssdeep version 2.13
* [07] ssdeep-master  
  Development version of ssdeep (which is going to be version 2.14)

## Results

Benchmark Implementation | Fastest  | Average  | Middle   | 90th-P
:----------------------- | -------: | -------: | -------: | -------:
[01] ffuzzypp-v3.0.1     |  351.32s |  356.76s |  357.22s |  361.24s
[02] ffuzzypp-v4.0       |  267.27s |  271.93s |  272.42s |  275.12s
[03] ssdeep-2.09         |  504.29s |  513.10s |  513.49s |  520.13s
[04] ssdeep-2.11         |  673.41s |  684.04s |  685.33s |  691.17s
[05] ssdeep-2.12         |  672.12s |  683.64s |  684.78s |  691.66s
[06] ssdeep-2.13         |  542.47s |  551.44s |  552.04s |  557.16s
[07] ssdeep-master       |  268.36s |  273.15s |  273.76s |  276.54s

(90th-P = 90th percentile)

## Speed Matrix

Benchmark Implementation  | [01]     | [02]     | [03]     | [04]     | [05]     | [06]     | [07]
:------------------------ | -------: | -------: | -------: | -------: | -------: | -------: | -------:
[01] ffuzzypp-v3.0.1      |  100.00% |   76.22% |  143.82% |  191.74% |  191.63% |  154.57% |   76.56%
[02] ffuzzypp-v4.0        |  131.20% |  100.00% |  188.69% |  251.55% |  251.41% |  202.79% |  100.45%
[03] ssdeep-2.09          |   69.53% |   53.00% |  100.00% |  133.32% |  133.24% |  107.47% |   53.24%
[04] ssdeep-2.11          |   52.15% |   39.75% |   75.01% |  100.00% |   99.94% |   80.62% |   39.93%
[05] ssdeep-2.12          |   52.18% |   39.78% |   75.05% |  100.06% |  100.00% |   80.66% |   39.95%
[06] ssdeep-2.13          |   64.70% |   49.31% |   93.05% |  124.04% |  123.97% |  100.00% |   49.53%
[07] ssdeep-master        |  130.61% |   99.55% |  187.85% |  250.43% |  250.28% |  201.88% |  100.00%

## Considerations

* ssdeep-master and ffuzzypp-v4.0 are about twice as fast as ssdeep-2.13.
* ssdeep-master is about the same speed as the latest version of ffuzzy++.

# Digest Comparator

In this test, I used libfuzzy and ffuzzy++ to benchmark digest comparison. The benchmark...

1. Loads 20,000 digests
2. Computes scores for each other (400,000,000 comparisons occur)
3. Prints all scores

This is description of all implementations I tested.

* [01] ffuzzypp-v3.0.1-0  
  ffuzzy++ v3.0.1 without `digest_t` object reuse
* [02] ffuzzypp-v3.0.1-1  
  ffuzzy++ v3.0.1 with `digest_t` object reuse
* [03] ffuzzypp-v4.0-0  
  ffuzzy++ v4.0 without `digest_t` (digest) object reuse
* [04] ffuzzypp-v4.0-1  
  ffuzzy++ v4.0 with `digest_t` (digest) object reuse
* [05] ffuzzypp-v4.0-2  
  ffuzzy++ v4.0 with `digest_ra_t` (digest) object reuse and `digest_position_array_t` (position array-based digest) object reuse
* [06] libfuzzy-2.09  
  libfuzzy version 2.9
* [07] libfuzzy-2.11  
  libfuzzy version 2.11
* [08] libfuzzy-2.12  
  libfuzzy version 2.12
* [09] libfuzzy-2.13  
  libfuzzy version 2.13
* [10] libfuzzy-master  
  Development version of libfuzzy (which is going to be version 2.14)

## Dataset 1

Dataset 1 is randomly sampled 20,000 fuzzy hashes mainly from VirusShare malware samples. It simulates workload of simple implementation.

### Results

Benchmark Implementation | Fastest  | Average  | Middle   | 90th-P
:----------------------- | -------: | -------: | -------: | -------:
[01] ffuzzypp-v3.0.1-0   |  291.93s |  298.07s |  297.77s |  305.08s
[02] ffuzzypp-v3.0.1-1   |  176.10s |  179.76s |  179.49s |  184.22s
[03] ffuzzypp-v4.0-0     |  156.74s |  159.88s |  159.90s |  163.78s
[04] ffuzzypp-v4.0-1     |   43.83s |   45.07s |   45.19s |   46.10s
[05] ffuzzypp-v4.0-2     |   31.82s |   32.68s |   32.71s |   33.32s
[06] libfuzzy-2.09       |  334.68s |  343.00s |  342.61s |  351.04s
[07] libfuzzy-2.11       |  340.68s |  348.18s |  347.61s |  357.18s
[08] libfuzzy-2.12       |  334.07s |  341.04s |  341.00s |  348.88s
[09] libfuzzy-2.13       |  319.02s |  325.98s |  325.57s |  334.11s
[10] libfuzzy-master     |  164.05s |  167.60s |  167.29s |  171.67s

(90th-P = 90th percentile)

### Speed Matrix

Benchmark Implementation  | [01]     | [02]     | [03]     | [04]     | [05]     | [06]     | [07]     | [08]     | [09]     | [10]
:------------------------ | -------: | -------: | -------: | -------: | -------: | -------: | -------: | -------: | -------: | -------:
[01] ffuzzypp-v3.0.1-0    |  100.00% |   60.31% |   53.64% |   15.12% |   10.96% |  115.07% |  116.81% |  114.41% |  109.36% |   56.23%
[02] ffuzzypp-v3.0.1-1    |  165.82% |  100.00% |   88.94% |   25.07% |   18.18% |  190.81% |  193.69% |  189.72% |  181.34% |   93.23%
[03] ffuzzypp-v4.0-0      |  186.44% |  112.44% |  100.00% |   28.19% |   20.44% |  214.54% |  217.78% |  213.31% |  203.90% |  104.83%
[04] ffuzzypp-v4.0-1      |  661.31% |  398.82% |  354.71% |  100.00% |   72.51% |  760.98% |  772.47% |  756.63% |  723.23% |  371.83%
[05] ffuzzypp-v4.0-2      |  912.00% |  550.01% |  489.17% |  137.91% |  100.00% | 1049.46% | 1065.31% | 1043.45% |  997.40% |  512.78%
[06] libfuzzy-2.09        |   86.90% |   52.41% |   46.61% |   13.14% |    9.53% |  100.00% |  101.51% |   99.43% |   95.04% |   48.86%
[07] libfuzzy-2.11        |   85.61% |   51.63% |   45.92% |   12.95% |    9.39% |   98.51% |  100.00% |   97.95% |   93.63% |   48.13%
[08] libfuzzy-2.12        |   87.40% |   52.71% |   46.88% |   13.22% |    9.58% |  100.58% |  102.09% |  100.00% |   95.59% |   49.14%
[09] libfuzzy-2.13        |   91.44% |   55.14% |   49.04% |   13.83% |   10.03% |  105.22% |  106.81% |  104.62% |  100.00% |   51.41%
[10] libfuzzy-master      |  177.85% |  107.26% |   95.39% |   26.89% |   19.50% |  204.66% |  207.75% |  203.49% |  194.51% |  100.00%

### Considerations

* ffuzzy++ v4.0 is faster than libfuzzy (even if your implementation is inefficient). I recommend to use ffuzzy++ for comparison and clustering uses.
* Reusing `digest_position_array_t` makes the program 37.91% faster (by average)

## Dataset 2

Dataset 2 is randomly sampled 20,000 fuzzy hashes (with block size 1536 or 3072) mainly from VirusShare malware samples. It simulates workload of efficient clustering implementation which is aware of block sizes.

### Results

Benchmark Implementation | Fastest  | Average  | Middle   | 90th-P
:----------------------- | -------: | -------: | -------: | -------:
[01] ffuzzypp-v3.0.1-0   |  727.38s |  744.88s |  745.00s |  757.90s
[02] ffuzzypp-v3.0.1-1   |  570.66s |  584.42s |  585.37s |  594.47s
[03] ffuzzypp-v4.0-0     |  202.66s |  206.64s |  206.32s |  211.33s
[04] ffuzzypp-v4.0-1     |   88.18s |   90.15s |   89.99s |   92.19s
[05] ffuzzypp-v4.0-2     |   45.82s |   46.99s |   47.00s |   48.19s
[06] libfuzzy-2.09       |  909.66s |  931.99s |  933.13s |  949.76s
[07] libfuzzy-2.11       |  930.34s |  955.13s |  958.61s |  975.58s
[08] libfuzzy-2.12       |  916.40s |  938.05s |  937.36s |  956.94s
[09] libfuzzy-2.13       |  865.22s |  887.31s |  886.78s |  903.37s
[10] libfuzzy-master     |  283.09s |  290.43s |  291.02s |  295.60s

(90th-P = 90th percentile)

### Speed Matrix

Benchmark Implementation  | [01]     | [02]     | [03]     | [04]     | [05]     | [06]     | [07]     | [08]     | [09]     | [10]
:------------------------ | -------: | -------: | -------: | -------: | -------: | -------: | -------: | -------: | -------: | -------:
[01] ffuzzypp-v3.0.1-0    |  100.00% |   78.46% |   27.74% |   12.10% |    6.31% |  125.12% |  128.23% |  125.93% |  119.12% |   38.99%
[02] ffuzzypp-v3.0.1-1    |  127.46% |  100.00% |   35.36% |   15.43% |    8.04% |  159.47% |  163.43% |  160.51% |  151.83% |   49.69%
[03] ffuzzypp-v4.0-0      |  360.47% |  282.82% |  100.00% |   43.63% |   22.74% |  451.02% |  462.21% |  453.95% |  429.40% |  140.55%
[04] ffuzzypp-v4.0-1      |  826.29% |  648.29% |  229.23% |  100.00% |   52.13% | 1033.85% | 1059.52% | 1040.57% |  984.29% |  322.17%
[05] ffuzzypp-v4.0-2      | 1585.19% | 1243.72% |  439.76% |  191.84% |  100.00% | 1983.38% | 2032.62% | 1996.28% | 1888.30% |  618.06%
[06] libfuzzy-2.09        |   79.92% |   62.71% |   22.17% |    9.67% |    5.04% |  100.00% |  102.48% |  100.65% |   95.21% |   31.16%
[07] libfuzzy-2.11        |   77.99% |   61.19% |   21.63% |    9.44% |    4.92% |   97.58% |  100.00% |   98.21% |   92.90% |   30.41%
[08] libfuzzy-2.12        |   79.41% |   62.30% |   22.03% |    9.61% |    5.01% |   99.35% |  101.82% |  100.00% |   94.59% |   30.96%
[09] libfuzzy-2.13        |   83.95% |   65.86% |   23.29% |   10.16% |    5.30% |  105.04% |  107.64% |  105.72% |  100.00% |   32.73%
[10] libfuzzy-master      |  256.48% |  201.23% |   71.15% |   31.04% |   16.18% |  320.90% |  328.87% |  322.99% |  305.52% |  100.00%

### Considerations

* On efficient implementations, effect of reusing `digest_position_array_t` is bigger than inefficient implementations (91.84% for this dataset).