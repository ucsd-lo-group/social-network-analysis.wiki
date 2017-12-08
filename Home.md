# Welcome to the Social Network Analysis Project Wiki!
Prerequisites needed before running the scripts
* MATLAB 2016b or later (MATLAB files must be placed in your MATLAB Working Directory)
* R base 3.2.3
* R IDE (Recommended) such as RStudio
* igraph library package (use install.packages('igraph'))
* Edge lists in 2 columns (source to destination, first row is a header)
* Weighted list that corresponds to your edge list

## Running MATLAB Scripts
Your raw edge lists, in .csv format, along with the MATLAB script files must be placed in your MATLAB Working Directory. Once you have done that, run the rawdatamatrixprocessor.m script in MATLAB and follow the instructions displayed. 

    >> rawdatamatrixprocessor

Your files will be exported as 'edge_list.csv' and 'weight_list.csv' in your working directory. Be sure to remove these files or rename them before processing additional lists in MATLAB

## Running R Scripts
Current working script is under main_current.R. Project should be run as 'Source' with ECHO = FALSE. In R console, can be run as 
    
    source('~/path/to/main_current.R', echo = FALSE)

A summary output of your data at the end of the script or available for export. Save your workspace if you require all variables before running the script (again) else you will lose your data. Results can be copied from the console if you are using an IDE such as RStudio.