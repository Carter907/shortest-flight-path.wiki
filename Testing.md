Testing requires running the `test.cpp` file with catch2 library.

If you have a C++ compiler, then you can run the following in the command-line

```
g++ -std=c++17 tests/test.cpp src/Graph.cpp src/fileio.cpp external/catch2/catch_amalgamated.cpp -o flight_test
```
then run the test:
```
./flight_test
```

You will see the output as tests passing or failing. Try to make all tests pass.