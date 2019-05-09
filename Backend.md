# Overview
The backend consists of a series of Python scripts that run programs under a modified version of Valgrind developed by [Philip Guo](http://pgbovine.net/) for [OnlinePythonTutor](https://github.com/pgbovine/OnlinePythonTutor). When run under Valgrind, a program trace will be generated and parsed into JSON that can be used by the frontend to visualize the program's execution.

We use [WSGI](https://wsgi.readthedocs.io/en/latest/) to allow the Python scripts to process web requests. For more information, read our [server documentation](https://github.com/StanfordCS194/SeePlusPlus/wiki/Server).

# File Breakdown
* `wsgi_backend.py`: Handles web request, compiles and runs programs
* `vg_to_opt_trace.py`: Parses Valgrind program trace into JSON
* `valgrind-3.11.0`: Modified Valgrind that traces program execution 

# Program Flow
The following is a high-level overview of how the backend executes user programs and produces program traces:
1. Web request is accepted by `wsgi_backend.py`, where all parameters such as language and code are parsed
2. Program is compiled with specific flags to disable optimization, output buffering, and specific system calls
3. Compiled program is run under Valgrind and generates a trace file containing steps in its execution
4. Output is parsed and formatted into JSON by `vg_to_opt_trace.py`
5. Response is sent by `wsgi_backend.py` containing parsed program trace

# Notable Modifications
* Complete overhaul of OPT's `run_cpp_backend.py` script to work with the WSGI environment (now `wsgi_backend.py`)
* Removal of modified Valgrind's aversion to Unions. Unions are instead treated as structs by prepending `#define union struct` to every submitted program.
* Replace hard-coded stdout text file with system call to make temporary files, allowing concurrent program execution without separate VMs or containers (though we should really look into Docker...)
