Welcome to the PTS wiki!  
This page describes some of the changes and new features introduced with PTS 7.3 (December 23, 2015).

1. New code structure
---------------------

In an effort to make the PTS code more organized, and thus make it easier for people to develop for it, the hierarchy of the PTS modules and classes has been rearranged considerably. First of all, the whole PTS project
is now placed inside a 'pts' directory, which becomes the root package level for discovery by the python environment. In practice, this means that each PTS class or module has to be imported from the 'pts' package. This results in import statements of the form `from pts.core.tools import logging` or `import pts.core.tools.archive as arch`. Absolute imports such as these are found in the PTS 'do' scripts that are invokable from the command-line by a statement of the form 'pts do_script' and have to be used in stand-alone scripts not in the PTS repository, but using it. All other internal PTS imports are now established by using 'relative imports', with dots denoting a directory level up with respect to the importing module in question.

The root 'pts' directory is now subdived into 5 subpackage directories. The first one is 'do', which contains the scripts executable from the PTS command line. Then there is the 'core' subpackage, which contains all modules and classes that implement the core PTS functionality. Next, the 'eagle' directory contains all modules used for the combined SKIRT-EAGLE project. In the new 'magic' subdirectory, we have placed the AstroMagic project, which was until now developed independently. The last subproject - which is very much in early development stages - is 'modeling', which contains the algorithms used to automatize the ongoing efforts for radiative transfer modeling of nearby galaxies with SKIRT. Most of the 5 PTS subpackages in turn have their own folder structure and organize similar classes and modules together. The PTS subpackages are dependent upon each other.

Most PTS functionality is embedded in the 'core' subpackage. This subpackage is subdivided in the directories 'basics', 'simulation', 'launch', 'prep', 'extract', 'plot', 'test' and 'tools'. A short description for each of these is given in the table below. The 'core' directory also contains the 'dat' and 'config' subdirectories, which contain data files and configuration files respectively.

| Core subpackage  | Description                                                                               |
| ---------------- |-------------------------------------------------------------------------------------------|
| Basics           | Contains basic classes not directly to SKIRT simulations                                  | 
| Simulation       | Contains classes representing SKIRT simulation related items                              |
| Launch           | Contains classes used for launching SKIRT simulations on local or remote systems          |
| Prep             | Contains utilities used to prepare the SKIRT environment or specific SKIRT simulations    |
| Extract          | Contains classes that extract high-level information from a SKIRT simulation's log files  |
| Plot             | Contains classes and functions to visualize SKIRT output                                  |
| Test             | Contains classes for testing SKIRT and measuring its performance                          |
| Tools            | Contains convenience functions for various purposes                                       |

The 'do' subdirectory of the PTS package is also subdivided into a few different folders now, which has some implications for the way the PTS command-line arguments can be invoked (see next item).

2. New installation and command-line usage
------------------------------------------

Related to the code structure changes, the new version of PTS introduces small changes in the installation procedure. Whereas before, the installation instructions would suggest to place the PTS repository in a folder called 'git', the recommended procedure now is to name this folder 'pts', so that it can be recognized by the user's python environment as a single package with the same name. As discussed in the previous item, this requires user-created scripts based on PTS functionality to use the `from pts` or `import pts` syntax for the relevant import statements.

Along those lines, the path referred to by the 'pts' alias (defined in the user's .profile or .bashrc) also has to accomodated. Whereas previously, 'pts' would be an alias for 'python -m do', the correct way of defining this alias is now `python -m pts.do`.

As mentioned in the previous item, the PTS 'do' scripts have been reorganized to fit in either of these 4 subdirectories: 'core', 'eagle', 'magic' or 'modeling'. The scripts in each of these subdirectories expose the functionality implemented in the corresponding PTS subpackage of the same name. 

When launching a PTS command-line statement, the name of the script file (or a part of it) is usually enough for PTS to understand what you want (e.g. `pts upgrade` launches the 'do/core/upgradeskifiles' script), but sometimes the command is ambigious. This happens when the abbreviated name is too short to differentiate between different scripts, or when a script with the same name is present in two or more 'do' subdirectories. In these cases, the ambiguity is easly resolved by stating the full name of the script and/or adding the 'do' subdirectory name (for example `pts eagle/run`). When a command is ambigious, PTS will now give you a list of matching scripts.

3. Insight in PTS dependencies
------------------------------

A PTS command has been added to provide insight in the external dependencies for a certain PTS functionality. More precisely, the `pts depends example` command gives a list of all python packages that are imported somewhere down the code path that is initiated by the corresponding 'do' script. For each package, PTS will show whether it is installed on the system or not. When the `pts depends` command is invoked without providing a 'do' script name, it will give a list of all the external dependencies of the PTS code. 

The 'depends' command has some interesting command-line flags:

| Short format | Long format | Function                                                       |
| ------------ | ----------- | -------------------------------------------------------------- |
| -v           | --version   | Show version numbers for installed packages                    |
| -m           | --modules   | Show which PTS modules import the listed packages              |
| -s           | --standard  | Also show imported packages from the Python standard library   |

4. Easily launching SKIRT simulations locally and remotely
----------------------------------------------------------

An important new feature of PTS is the 'launch' command. With this new functionality, it will become easier than ever to launch and interpret SKIRT simulations.
The basic command goes as follows:

```
pts launch example.ski
```

This command will launch SKIRT for the ski file 'example.ski', on the system on which it is invoked. To aim for the best performance, it will determine the number of parallel processes and threads itsself.
This is done by first launching SKIRT in emulation mode, so that the memory requirements for the simulation can be calculated. Then, based on the amount of free memory on the system, the maximum number of MPI processes is determined. Subsequently, from the number of processes and the CPU load of the system at the time, the optimal number of threads per process is determined. Note that this step can take a few minutes. To avoid running the ski file in emulation mode first, the parallelization scheme can also be specified as an optional command-line argument. For example, to launch the example.ski file with 4 processes and 2 threads per process, the command is as follows:

```
pts launch example.ski -p 4,2
```

Most SKIRT command-line options can also be added to the `pts launch` command. The supported options and their syntax are listed below.

| Short format | Long format  | Function                                                                        |
| ------------ | ------------ | ------------------------------------------------------------------------------- |
| -i           | --input      | The simulation input path                                                       |
| -o           | --output     | The simulation output path                                                      |
|              | --relative   | Treat the given input and output paths as being relative to the given ski file  |
|              | --brief      | Enable brief console logging                                                    |
| -v           | --verbose    | Enable verbose logging mode                                                     |
| -m           | --memory     | Enable memory logging mode                                                      |
| -a           | --allocation | Enable memory (de)allocation logging mode                                       |
| -e           | --emulate    | Run emulation mode                                                              | 


Note that the required syntax sometimes deviates from the SKIRT command-line syntax.

Besides the above command-line options, additional options have been added to conveniently process the SKIRT output when the simulation finishes. These include options for extracting high-level information from the log file(s) and options for plotting. The list of options is the following:

| Option             | Function                                                                     |
| ------------------ | ---------------------------------------------------------------------------- |
| --extractprogress  |  Extract progress information from the simulation's log file(s)              |
| --extracttimeline  |  Extract timeline information from the simulation's log file(s)              |
| --extractmemory    |  Extract memory usage information from the simulation's log files            |
| --plotseds         |  Plot the SED's                                                              |
| --plotgrids        |  Make plots of the dust grid                                                 |
| --plotprogress     |  Make plots of the progress of the different processes as a function of time |
| --plottimeline     |  Make a plot of the timeline for the different processes                     |
| --plotmemory       |  Plot the memory consumption as a function of time                           |
| --makergb          |  Make RGB images from the simulation's output images                         |
| --makewave         |  Make a wave movies from the simulation's output images                      |

The `pts launch` command can not only be used to run simulations on the 'local' system where PTS is installed, but also supports remote execution. By adding the '--remote' option, and the name of the remote host, the simulation will be launched on that host. The relevant simulation output, however, will be copied back to the local system when the simulation has finished. Moreover, the given extraction and plotting options will also be taken into account when the simulation output is retrieved from the remote host. Thus, for the user running locally or remotely should not make any difference, yet the remote capabilities enables running simulations on massively parallel systems without any effort. The only requirement on the remote host is a working (and up-to-date) SKIRT installation. Having PTS, or even a python environment, is not needed on the remote side but only on the client side.

To use a certain remote host, a configuration file has to be created that defines some properties of this host. With a fresh PTS installation, no such configuration files will exist yet. However, when for example the `pts status` command is launched for the first time, a template configuration file will be created at the appropriate place. This place is a folder called 'hosts', inside another folder called 'user' in the main PTS installation directory. Once the 'template.cfg' file has been created, it can be copied and adapted for any host that the user wants to use for launching SKIRT simulations. 

To check the status of simulations running remotely, the `pts status` command was created. This command will list, for each host defined by the user, the simulations that are launched on that host. Each simulation in the list is identified by a name containing the ski file name and a timestamp. Next to the name, the simulation status is given. This status can either be 'queued', 'running', 'crashed', 'finished', 'retrieved', 'aborted' or 'cancelled'. For a running simulation, a description of the simulation phase (and progress) will also be stated (e.g. 'running: stellar emission 15%'). Note that there is an important distinction between 'finished' and 'retreived' simulations. The former means that the simulation has finished remotely, but the results have not been copied (downloaded) back to the local filesystem yet. If the simulation is 'retrieved', the output has been copied back and the remote output has been removed. To keep this remote output, however, passing the '--keep' option to the launch command will do.

Related to the `pts status` command is the `pts clear` command. When this command is invoked, all simulations that have 'retreived', 'aborted', 'cancelled' or 'crashed' status will be removed from the list and all temporary files required to track the simulation will be erased from disk. The output of a retrieved simulation that is present on the local system is obviously not removed. If the simulation crashed or was aborted during execution, the remote output will also be removed, but the intermediate results of this simulation are not copied back to the local system (we assume these are of not much use). An optional argument to the `pts clear` command can define the name of the remote host for which the simulation list has to be cleared. The user can get even more control by passing the '--status' command, which allows passing a list of simulation statuses for which all corresponding simulations have to be 'cleared' (e.g. `pts clear --status queued,retrieved`). There is also the option to clear only specific simulations, regardless of their status. This is done by passing the '--ids' flag followed by a list of simulation ids for each remote (e.g. `pts clear --ids hpc:2030,2031;nancy:0-9`). 

5. Easily performing scaling tests
--------------------------------

Anyone can now run scaling tests for a particular ski file on a local or remote system using one simple PTS command. Similar to the launch command, the `pts scaling` command takes the name of a ski file as a first parameter. As a second argument, it takes the name of the remote host to run the scaling test on. The third argument is the parallelization mode for the scaling test. This mode can either be 'mpi', 'thread' or 'hybrid'. These respectively represent pure 'process-to-processor' mapping, pure 'thread-to-processor' mapping, or a scheme where each process contains multiple execution threads, mapped to different processors. The next argument is the maximum number of 'nodes' to use for the scaling test on the specified host. This number can well be a fractional number, for example in the case of a host with only one node with 64 processors. If we want a scaling test up to 32 processes, the maximum number of nodes argument would need to be '0.5'. The next argument is optional, and represents the minimum number of nodes to use for the test. If not specified, the scaling test will start at 1 core. If hybrid parallelization mode is used, the minimum number of cores also represents the number of threads per process. Some other optional arguments can be passed to the scaling script too. The '--cluster' option can be added to specify the cluster to run the scaling test on (otherwise this would be the default cluster for the specified host). If the '--manual' flag is used, job scripts are not launched automatically but this can be left up to the user to make time for manual inspection. The '--keep' flag disables the removal of the remote SKIRT output of a finished simulation.

6. Running AstroMagic's star extraction
---------------------------------------

As already mentioned above, the AstroMagic package has now been incorporated into PTS as one of its subpackages. Besides providing convenient classes for working with astronomical images (such as the Image, Frame, Mask and Region classes), this means that the 'magic' star subtraction can now be performed in one single PTS command. The command to extract the stars from an image file 'example.fits' is as simple as `pts extract example.fits`. The resulting, star-subtracted image will be named 'result.fits'. If an output path is specified using the `--out` option, all output will be placed there. The `--config` option allows passing a configuration file for the extraction procedure. The `--regions` and `--masks` options respectively let AstroMagic write out a region file and a masked frame for the stars and galaxies seperately. 
