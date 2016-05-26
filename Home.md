# TODO

## Summer 2016
### Chemistry/Major Functionality
- [ ] Implement/find code for NLC on CPU
- [ ] Integrate Verlet on CPU (from branch)
- [ ] Support NPT ensembles
- [ ] Support molecule flexibility
- [ ] Ewald summations
- [ ] Parallelize NLC on GPU
- [ ] Parallelize Verlet on GPU

### Design, Cleanup, and Documentation
- [X] Update Makefile to compile with GCC without OpenACC (CPU-only/no GPU)
- [ ] Add tests from Orlando's 5/26 e-mail
- [ ] Refactor Simulation/SimBox/etc. design per 5/26 discussion
  - [ ] Fix CLI args and design to accommodate varying cutoff methods (brute-force, matrix, NLC, Verlet)
- [ ] Update Makefile to compile with PGCC with -ta=multicore (In progress: Brandon)
- [ ] Update Makefile to compile with GCC with OpenACC

## Before June 2017
- [ ] Step parallelism
- [ ] Free energy perturbation calculations
- [ ] QM/MM