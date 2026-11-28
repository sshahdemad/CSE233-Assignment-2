# Assignment 2 - Basic forks and C Style Development

## Description
This is my Assignment 2 for the Operating Systems course (CSE233), based on Lab 5.
It has small C programs and bash scripts that show how processes work in Linux:
creating a process with `fork()`, running a process in the background, stopping,
pausing and resuming a process, and how the linker and the loader work.

## Files
- `Exercise1.c` - creates a child process using `fork()`
- `Exercise2.sh` - starts `sleep 300` in the background and shows the jobs
- `Exercise3.sh` - finds the sleep process and kills it
- `Exercise4.sh` - pauses (`-STOP`) and resumes (`-CONT`) a process
- `Exercise5_file1.c` and `Exercise5_file2.c` - two files linked together (linker example)
- `Exercise6.c` - simple program used to see the shared libraries with `ldd` (loader example)
- `Makefile` - compiles the C programs
- `answers.txt` - my answers and explanations (including the linker and the loader)
- `screenshots/` - screenshots of the code, compiling and running
- `LICENSE` - MIT License

## Installation
I used Ubuntu. You need gcc and make:

```bash
sudo apt update
sudo apt install build-essential
```

## Usage
Compile everything with the Makefile:

```bash
make
```

Run the C programs:

```bash
./process_creation
./output_program
./simple_program
```

Check the libraries used by the program:

```bash
ldd simple_program
```

Run the bash scripts:

```bash
chmod +x Exercise2.sh Exercise3.sh Exercise4.sh
./Exercise2.sh
./Exercise3.sh
./Exercise4.sh
```

Note: `Exercise3.sh` and `Exercise4.sh` have the PID of my sleep process inside them.
On another computer you must change the PID to the PID of your own sleep process
(you can see it with `ps aux | grep sleep`), if not you will get "No such process".

## License
This project uses the MIT License. See the `LICENSE` file.
