Polypropylene is a pure CMake project.
It does not depend on any third-party software.
Building follows the straightforward CMake workflow.
When you are in the project's root directory, run the following commands to build:
```
mkdir build
cd build
cmake ..
make
```

## Options
Building Polypropylene can be customised.
The following CMake options configure Polypropylene's build.
By default, all options are activated, i.e., set to ON.

- `POLYPROPYLENE_WITH_JSON`: Includes the [nlohmann::json library][1] for loading and writing `EntityPrefabs` from and to json files.
- `POLYPROPYLENE_WITH_EXAMPLES`: Specifies if examples should be built or not.

[1]: https://github.com/nlohmann/json