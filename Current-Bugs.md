## Bugs in main_current.R script
* [FIXED]1-100917-0100: Method to show Strong/Weak Interactions in Network Plot Graph not determined 
* [FIXED]2-100917-0145: Error in variable 'gadj' graph adjacent production matrix. Matrix does not match original with weight.  [comment]- variable replaced with 'graphadj'
* [FIXED]3-100917-1602: Diameter and density results do not correlate correct values with weight
* 4-101217-1500: Errors in processing data with individuals that do not interact with the network in any capacity
* 5-101217-1814: Errors with undirected data set, all weighted values are doubled for all sets.

## Bugs in MATLAB scripts
* 5-101517-1608: Need data indexing functions [WIP]

## Branches of Script
* [DISCONTINUED BRANCH]*** NEW BRANCH created: autoweightgen - produces stats and weights automatically from RAW edge list. Multiple errors include density, degree, and average path length. All scales >1