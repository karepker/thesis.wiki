## Overview and Motivation
While C++ is extremely useful for running memory- and CPU-intensive tasks on the networks, it is often far easier to do more detailed analysis and visualization in python.

All python code is included in the root of the git repository.

## Input data
In general, all python scripts expect data in one of two formats, which we'll call the "vertex" format and the "edge" format. The C++ binaries will usually output data in one of these two formats.

### The vertex format

```tsv
student_id_1\tvalue_11[\tvalue_12\t...\tvalue_1n]
student_id_2\tvalue_21[\tvalue_22\t...\tvalue_2n]
...
```

That is, the vertex format consists of a student ID followed by one or more values pertaining to that ID. In some cases, it is useful to analyze networks with vertices that are not student IDs. Some python scripts will allow a vertex format as follows:

```
name_1\tvalue_11[\tvalue_12\t...\tvalue_1n]
name_2\tvalue_21[\tvalue_22\t...\tvalue_2n]
...
```

Where `name_n` need not be a student ID.

The `degree_summation` binary, for example, outputs data in the vertex format.

### The edge format

```tsv
name_1,1\tname_1,2\tvalue
name_2,1\tname_2,2\tvalue
...

That is, the edge format consists of pairs of vertices with an associated value. The vertices need not be student IDs.

The `reduce_network` binary, for example, outputs data in the edge format.

## Hooking into C++ code with swig

In many of my analyses I "segmented" the data, i.e. assigned students to specific sets. It's inconvenient to output sets of students with every segmenting stream from Flux, so many of the python binaries can segment students on the fly.

In order to do this, I used [swig](http://www.swig.org/) to allow the python code to interface with the C++ code, in which I had already written all the functions to load students and courses. Therefore, swig is a prerequisite for many of the python scripts to run. Unfortunately, swig is not available on flux, so   these python scripts must be run locally.

### Building swig modules

Because the swig modules are compiled from C++, they must be built through cmake.

1. Make sure swig is installed on your system.
1. In your build directory, run `cmake .. -Dswig_hooks=BOOL:ON`. CMake should be able to find the swig libraries.
1. To build the modules, run `make _student`, `make _course`, `make _student_container`, and `make _course_container`.

### Finding the swig modules with python

The python scripts have to be able to find the swig modules to use them. Any python module that requires the swig modules takes two arguments:

* `--student-archive-path` The path on disk to the student archive the serialization binary output. The swig modules load this archive which contains all the information about the students.
* `--swig-module-path` The directory where the swig modules were built. This is probably something like `release/src/`. Look for the files `_student.so`, `_course.so`, `_student_container.so`, and `_course_container.so`.

## Using the python scripts

I'll give a brief overview of what each of the scripts does here. More information about the specific arguments each script takes can be found by running `<script name> --help`.

* `histogram.py`: Takes input values and makes a histogram. This does not require any swig modules.
* `multi_histogram.py`: Reads the value of the first column as a student ID and performs segmentation on it, then plots several histograms according to segment using the value found in the second column. This is how I made degree summation plots for various segments.
* `chord.py`: Given a URL such as `localhost:8080/major1/unweighted`, creates a chord diagram for the specific segmentation scheme and weightedness. Note that this requires reduced networks as created by the `reduce_network` binary. These networks are expected to be in `data/reduced/`, where `data/` is a sibling of the git repository.
* `actual_vs_expected_rpd.py`: Computes the statistic I presented as measuring the isolation of a specific student. Expects an input file of the student's individual network, a string specifying whether to use the weighted or unweighted connections of the student, the segmentation scheme on which to measure isolation (major1, ethnicity, ...), and the segment to which that student belongs (e.g. "Musical Theatre"). Will output a single number.
* `actual_vs_expected_rpd_network.py`: Computes actual vs. expected interaction of specific segments. Expects a reduced network and will output a heatmap if there are fewer than 50 segments, or the RPD for a segment and itself if there are more than 50 segments.
* `simpson_diversity_index.py` Calculates the simpson diversity index for a given student. Expects an input file of the student's individual network, a string specifying whether to use the weighted or unweighted connections of a student, a segmentation scheme (major1, ethnicity, ...), and a string specifying to which input segment the student belongs. Outputs a single number between 0 and 1.
* `simpson_diversity_index_network.py` Calculates the simpson diversity index for a reduced network; analogous to the `actual_vs_expected_rpd_network.py` script.
* `segment.py` A script expecting a vertex format input file and a scheme by which to segment it.
* `query_students.py` A script that is most useful when run interactively. Given a student ID, it will dump all the information about that student, including courses that the student took.

Most of the other python files in the repository are libraries used by the scripts and should not be invoked directly.