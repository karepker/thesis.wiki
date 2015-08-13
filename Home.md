# How to use this code

## Run the serialization binary
Before any of network building can be done, the CICTables files must be output into intermediary boost serialized archives. Loading boost serialized archives into the C++ binaries takes much less time than loading the initial files upon every run.

1. Clone this repository. I recommend cloning it into a folder called `code/`. To do this, the command is `git clone https://github.com/karepker/thesis code`.
1. Perform some setup with cmake. In the repository, create a folder called `release/` (should be a sibling to `src/`), go into this directory, and run `cmake .. -DCMAKE_BUILD_TYPE=release`.
1. Build the serialization binary. In the `release/` directory, run `make serialize`.
1. Run the serialization binary. Use `./src/serialize --student_file="<path to file containing student information>" --enrollment_file="<path to enrollment file>" --student_archive_path="<path at which boost serialized version of student information should be saved>" --course_archive_path="<path at which boost serialized version of course information should be saved>"`. Obviously, replace the `<...>` with the appropriate text. I recommend outputting these archives into a directory called `data/` that is a sibling of the repository directory.

## Run the build binary
This binary should be run on flux or another high performance computing (HPC) environment, because it will use ~30GB of memory. To do this, some preparation is needed.

1. Clone this git repository onto the HPC environment. Again, I suggest cloning it into a folder called `code/`.
1. Make sure the appropriate modules are loaded. `cmake`, `boost` (version must be greater than or equal to 1.57), `gcc` (version greater than or equal to 4.8). On flux, modules can be loaded with the `module load` command, e.g. `module load gcc/4.8.0`). It is easier, however, to create a file called `~/privatemodules/default` and put these commands there. Then, the modules will automatically be loaded on login. [See more on flux modules.](http://arc-ts.umich.edu/software/modules/)
1. As we did when running the serialization binary, prepare cmake. Create a `release/` folder and run `cmake .. -DCMAKE_BUILD_TYPE=release`.
1. Copy the serialized student and course archives to flux. Ideally, these should be put in a `data/` directory that is a sibling of the repository directory.

Now, we are ready to build the networks.

1. From `release/`, run `make build`. This will build the `build` binary.
1. Change a few variables in the `configuration/build_student_network.pbs`.
  * Replace my email address.
  * Change the directory structure to match yours. If you have been following my recommended directory structure, you will not have to make any changes here.
1. Run the command `qsub configuration/build_student_network.pbs`. The `qsub` command submits a pbs job to the compute nodes. It can be run from any directory, obviously changing the path to the `pbs` script as necessary. When run from the root of the repository, the command is as given.
1. After the job finishes running, two files will be output in the directory from which you ran the `qsub` command. One contains text output to standard output during the job and should contain the network. The other file contains text output to standard error during the job and should be empty. If it is not, troubleshoot as necessary.
1. Move the output student network file to your data directory and name it `student_network.txt`.

> Note: Alternative weighting functions are listed in `src/weighting_function.hpp`. You can choose between these weighting functions by passing a command line option `--weighting_function=<name of weighting function>` The names of the weighting functions are simply the function names as listed in `src/weighting_function.hpp`.

## Running analysis on the network
I provide several analysis binaries with this code.

* `degree_summation` Outputs a list of student IDs along with the summation of their edges for the unweighted and weighted network.
* `individual_distances` Outputs a list of student id => list of weighted and unweighted distances to all other students in network for Musical Theatre, General Studies, and Philosophy student.
* `individual_network` Outputs one files for each Musical Theatre, General Studies, or Philosophy student  containing every other individual to which they are directly connected and the weight of the connection.
* `reduce_network` Outputs weighted and unweighted "reduced" networks, where nodes correspond to specific segments: major1, school, and ethnicity. That is, instead of students being vertices in the network, a major, e.g. Philosophy will be a vertex and includes the connections of all students who were Philosophy majors.

A single pbs file `configuration/degree_summation.pbs` is provided as an example of how one would run the `degree_summation` binary. Simply changing the `BINARY_NAME` variable should be sufficient to run the other binaries.

These binaries output data in a directory called `generated${PBS_JOBID}/` where `${PBS_JOBID}` is the job ID given by Flux. These `generated${PBS_JOBID}/` directories are created under `data/`, which is assumed to be a sibling directory of the git repository.