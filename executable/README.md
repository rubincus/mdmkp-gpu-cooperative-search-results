# COTS for the multi-demand multidimensional knapsack problem — executable distribution

This container image runs COTS, the cooperative tabu search of the article *Isolated feasible selections and a
cooperative tabu search for the multi-demand multidimensional knapsack problem* (J. García and L. Rojas-Valdivia),
in both of its implementations:

- **COTS-GPU**: one tabu trajectory per thread block of an NVIDIA GPU (`cots gpu`);
- **COTS-CPU**: one trajectory per hardware thread of an x86-64 processor with AVX2 (`cots cpu`).

It runs every configuration of the article on any instance in the format of the benchmark, so that the results can be
reproduced and COTS can be compared with other methods on other instances and machines. The image holds compiled
programs only: the GPU kernels as machine code for compute capabilities 7.0 to 12.x, the host program of COTS-GPU and
the two COTS-CPU programs. The data of the article (solutions, logs and verification scripts) are at
<https://github.com/rubincus/mdmkp-gpu-cooperative-search-results>.

## Requirements

- Linux x86-64 with Docker, or Windows 10/11 with Docker Desktop (WSL 2 back end).
- For COTS-GPU: an NVIDIA GPU of compute capability 7.0 or higher (Volta to Blackwell), a recent NVIDIA driver and the
  NVIDIA Container Toolkit (Linux) or the WSL 2 GPU support of Docker Desktop (Windows). COTS-CPU needs no GPU.

## Loading the image

```bash
docker load -i cots-mdmkp-1.0.0.tar.gz        # the file attached to the release of the data repository
docker run --rm --gpus all cots-mdmkp:1.0.0 info
```

`info` prints the device, the kernel chosen for it and the SHA-256 digests of the kernel sources from which the
machine code was compiled; these digests are the ones recorded in every run of the article.

## Instances

`scripts/download_instances.py` of the data repository downloads the 120 benchmark instances and the 180 instances of
Scherer (2024) and checks their SHA-256 digests. The examples below mount that `instances/` folder read-only on
`/data` and a folder for the results on `/work`.

## Running

```bash
# COTS-GPU with the configuration of the article for the size of the instance (Table 2): 84 trajectories, L = 5000
# and deletion 0.5-2.5 % with n = 1000; 64 trajectories, L = 30000 and deletion 1-5 % with n <= 500;
# 600 s (60 s with n <= 100)
docker run --rm --gpus all -v "$PWD/instances:/data:ro" -v "$PWD/results:/work" cots-mdmkp:1.0.0 \
    gpu /data/1-1000-60-60-1.0-0.25-M.txt --seed 1 --output /work/gpu_1-0.25-M_s1.json

# COTS-CPU, one trajectory on one hardware thread, 1000 s with n = 1000 (Section 7.1)
docker run --rm -v "$PWD/instances:/data:ro" -v "$PWD/results:/work" cots-mdmkp:1.0.0 \
    cpu /data/1-1000-60-60-1.0-0.25-M.txt --seed 1 --output /work/cpu_1-0.25-M_s1.json

# checks the selection of a result file against the instance (feasibility of every row and profit)
docker run --rm -v "$PWD/instances:/data:ro" -v "$PWD/results:/work" cots-mdmkp:1.0.0 \
    verify /data/1-1000-60-60-1.0-0.25-M.txt /work/gpu_1-0.25-M_s1.json
```

On Windows PowerShell, write `${PWD}` instead of `$PWD`. Every result file holds the best selection
(`selected_items_0based`), its profit and cardinality, the trace of the improvements with their times, the SHA-256
digest of the instance and the digests of the kernel and of the program that produced it. The independent checker
`scripts/verify_solutions.py` of the data repository accepts the same instance files.

## Experiments of the article

| Experiment | Command |
|---|---|
| Campaign on the benchmark (seeds 1-10) | `gpu <instance> --seed k` |
| Ablation: no intensifiers | `gpu ... --int-frac 0` |
| Ablation: no above-incumbent mode | `gpu ... --variant noabove` |
| Ablation: above-incumbent mode with swaps only | `gpu ... --int-swap-only` |
| Ablation: list of 8 outgoing items | `gpu ... --variant list8` |
| Ablation: violation-first ranking (no penalty) | `gpu ... --variant nopen` |
| Ablation: no explorers; 21 trajectories | `gpu ... --int-frac 1`; `gpu ... --blocks 21` |
| Cooperation: 16, 32, 48 or 84 trajectories, with and without sharing | `gpu ... --blocks B`; `gpu ... --variant noshare --blocks B` |
| Sensitivity | `--stagnation`, `--int-frac`, `--int-dlo` and `--int-dhi`, `--variant lambda105` or `lambda120` |
| The same variants on one CPU core | `cpu ... --set rho=0`, `cpu ... --variant design2 --set above=0`, `cpu ... --set full=0`, `cpu ... --set pen=0` |
| Passages to new incumbents | `cpu ... --variant design2 --set paths=1` |
| Sixteen cooperating trajectories on the CPU | `cpu ... --threads 16` |
| Instances of Scherer (2024) | `scherer /data/scherer/MDMKP_Instances.txt --id k --seconds 60` |
| Mechanisms on instances of Scherer (2024) | `scherer ... --int-frac 0`; `--variant noabove`, `list8`, `nopen` or `noshare` |

`cots gpu --help` and `cots cpu --help` list every option. The time limits of the CPU runs default to those of the
comparison with equal resources (60, 500 and 1000 s by size), and `--cpu k` pins the threads to logical processors k,
k + 1, ... as in the article.

## What to expect on other hardware

The searches stop at a time limit, so their results depend on the speed of the device. With n = 1000 the article runs
one resident trajectory per multiprocessor of an RTX 5080 (84); on another GPU, `--blocks` sets the number of
trajectories. COTS-GPU is not deterministic: the incumbent and its value reach the trajectories between kernel
launches. COTS-CPU with one trajectory follows the same walk for a given seed, but the number of steps within the time
limit depends on the processor.

## Licence

Free of charge for research, teaching and evaluation, including the comparison with other methods; see `LICENSE.txt`.
Please cite the article when you use these programs.
