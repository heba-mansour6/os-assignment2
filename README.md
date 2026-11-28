# OS Assignment 2: Basic Forks and C Style Development

C programs for CSE233 (Operating Systems, Alamein University) covering process creation
with fork(), process control from the shell, and the roles of the linker and loader.

## Description
- `process_creation.c`: creates a child process using fork().
- `file1.c` and `file2.c`: two source files joined by the linker.
- `simple_program.c`: a simple program inspected with ldd to see the loader's shared libraries.
- `answers.txt`: written explanations, including the job of the linker and the loader.

## Installation
Requires Linux with GCC and Make:

    sudo apt install gcc make
    git clone https://github.com/heba-mansour6/os-assignment2.git
    cd os-assignment2

## Usage
    make                      # build all programs
    ./process_creation        # Exercise 1
    ./output_program          # Exercise 5
    ./simple_program          # Exercise 6
    ldd simple_program        # list shared libraries
    make clean                # remove the compiled programs

## License
This project is licensed under the MIT License. See the [LICENSE](LICENSE) file.
