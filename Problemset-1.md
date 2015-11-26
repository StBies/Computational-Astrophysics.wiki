# Exercise 1
## Compilation and usage
To compile the source, a shell script for bash is provided. Use
    
`$ ./compile.sh`

and GCC (if installed) will compile everything for you with an executable each for any stage of optimization and parallelization.

To measure the runtime for each optimization stage, you can run the shell script measure.sh by typing
    
`$ ./measure.sh`

in your terminal. The measure-script will run each code 10000 times and print the runtime it took in files, called like the executable ending with .dat as plain text.

## Results

### Vector optimization
Vector optimization was used in combination with all optimizations with the -O3 compilerflag. Using it offers massive improvements in performance

### openMP parallelization
OMP parallel computing is very fast, if the arrays are multiplied on the stack in the CPU's cache. When data must be accessed on the heap, it gets slower. For very big array sizes, the performance boost by parallelization overcomes the overhead through CPU task distribution and result collection and the computation gets faster again.

## Conclusion

# Exercise 2