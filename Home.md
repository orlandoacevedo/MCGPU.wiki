# TODO

## Summer 2016
- [X] Update Makefile to:
    - [X] Compile with GCC without OpenACC (CPU-only/no GPU)
    - [ ] Compile with PGCC with -ta=multicore (In progress: Brandon)
    - [ ] Compile with GCC with OpenACC
- [ ] Fix CLI args and design to accommodate varying cutoff methods (brute-force, matrix, NLC, Verlet)
- [ ] Integrate Verlet support (from branch)
- [ ] Implement NLC on GPU
- [ ] Support NPT ensembles
- [ ] Support molecule flexibility
- [ ] Ewald summations

## Before June 2017
- [ ] Step parallelism
- [ ] Free energy perturbation calculations
- [ ] QM/MM