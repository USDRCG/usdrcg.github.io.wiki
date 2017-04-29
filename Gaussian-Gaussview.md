[Back to the USDRCG site](http://usdrcg.github.io/index.html)

## Gaussian

Gaussian 09 is available on the HPC cluster. To run Gaussian, your account must be a member of the Gaussian group.

When you log in, type the following:

    source /share/apps/g09/g09.sh

The above line may be included in (for example) your > .bashrc file if you do not wish to type it each time you log in.

After this the g09 command should be present in your PATH environment variable, the g09root environment variable should be set, and `$g09root/g09/bsd/g09.profile` should automatically be sourced. The `g09.sh` script also sets GAUSS_SCRDIR to '/scratch/yourusername', creating it if necessary.

To run Gaussian directly, for example from a `qlogin` session, type `g09 < input-file-name`. However, it is recommended that you launch your Gaussian jobs via the job scheduler, either with the `rungaussian` command or by writing your own job submission script.

### The `rungaussian` command

The simplest way to run a Gaussian job is to use the `rungaussian` command. To run Gaussian on the file myinput.com, type the following from the directory containing 'myinput.com':

    rungaussian myinput.com

>Notes:

>* Standard output is written to the file `Gaussian-USERNAME-JOBID.out`, and errors are written to `Gaussian-USERNAME-JOBID.err`.

>* GAUSS_SCRDIR is set to '/scratch/yourusername/JOBID'.

>* Scratch disk may be requested after the input file name with -s, 'rungaussian myinput.com -s 10G'

>* If no scratch disk is specified, 1GB is used.

>* Your Gaussian input file should contain a %NProcShared line requesting a specific number of processors.

>* It should also contain a %Mem line requesting a specific amount of memory (100MB, 2GB, etc).

>* If the number of processors is not specified 1 processor is used.

>* If memory is not specified 1GB is used.

>* No more than 8 processors and 31GB memory may be requested by a single Gaussian job.

>* Scratch disk may be specified with -s

>* A Gaussian input file requesting 4 processors and 2.5 GB of memory would contain the following two lines:

>    %NProcShared=4

>    %Mem=2.5GB


