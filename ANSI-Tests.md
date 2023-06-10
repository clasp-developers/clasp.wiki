# ANSI tests

After building from source the complete ANSI test suite can be by executing the following:

```sh
ninja -C build ansi-test
```

A subset of tests can be run by using the `ANSI_TEST_SUBSET` environment variable. For example to run the printer tests:

```sh
ANSI_TEST_SUBSET=printer ninja -C build ansi-test
```

The following subsets are available: 

  * symbols
  * eval-and-compile
  * data-and-control-flow
  * iteration
  * objects
  * conditions
  * cons
  * arrays
  * hash-tables
  * packages
  * numbers
  * sequences
  * structures
  * types-and-classes
  * strings
  * characters
  * pathnames
  * files
  * streams
  * printer
  * reader
  * system-construction
  * environment
  * misc

# Random Tester

The random tester can be run by executing

```sh
ninja -C build test-random-integer
```

The tests can be configured with the `RANDOM_INT_SIZE`, `RANDOM_INT_VARIABLES` and 
`RANDOM_INT_ITERATIONS` environment variables. For example

```sh
RANDOM_INT_SIZE=100 RANDOM_INT_VARIABLES=4 RANDOM_INT_ITERATIONS=10000 ninja -C build test-random-integer
```