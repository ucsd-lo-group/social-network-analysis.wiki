# Purpose
The purpose of the Matlab scripts is to assist in processing raw conversation lists into a format that the .R code can utilize it as. Without the use of matrices that Matlab generates, it will require the use of Excel spreadsheets which can be extremely time consuming and inefficient, especially with large data sets.

The script(s) will assist in this process by taking your RAW lists, in .csv format, such as one column for q and another column for r, and return with .csv files with the edge lists and the corresponding weights list with the order of the edge list. It will also remove the interactions generated from the possible pairs from these final lists, making processing data much more efficient.

## Usage Instructions
1. Download the script files 'importfile.m' and 'rawdatamatrixprocessor.m' into your MATLAB working directory
2. Place the file you want to process in your MATLAB working directory as well.
3. Run the rawdatamatrixprocessor.m script in MATLAB. Follow the instructions prompted on the screen.
4. Your files will be exported as 'edge_list.csv' and 'weight_list.csv' in your working directory. Be sure to remove these files (or rename them) before re-running the script with additional data sets or they will be overwritten!

## Frequently Asked Questions
* Q: What if I don't have all of my RAW list formatted in 2 columns, but instead in one column?
A: The program will still process your list normally. It is designed to combine the conversation order and shift the matrices down to create a conversational ordered list.
* Q: MATLAB is not accepting the file format I'm directing it to import. What should I do?
A: You need to save the file format as a .csv (common-delimited) in your spreadsheet program and try again.