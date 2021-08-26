_This is still an alpha version - we're actively testing and benchmarking the new features. Please let us know (via GitHub issues is preferred) if you encounter any issues._

# Build
We now support building the latest leviosam using `make` and `cmake`. Please visit the repo README for instructions. We'll provide a conda and docker release when the software becomes stable.

# Usage
Serialize a lift-over map using a chain file:
```
leviosam serialize -c a_to_b.chain -p a_to_b
```

Lift over:
```
leviosam lift -C a_to_b.clft -a align_to_a.bam -p lifted_from_a
```

Optional features are supported for the chain-map mode, too! These include:

- `-t <num_threads>` (multi-threading)
- `-m` (additionally update NM:i and MD:z)
- `-O <sam/bam>` (output file format - the default one is SAM)

# Supported data types

We tested the program for short read alignments from both Bowtie 2 and bwa-mem, and long read alignments from minimap2.
