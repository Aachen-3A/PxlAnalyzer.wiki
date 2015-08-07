This page collects some general guidelines for contributions to the PxlAnalyzer repo. The guidlines in the [TAPAS](https://github.com/Aachen-3A/TAPAS) readme file should be kept in mind.

## Changing variable names in configs
Changes to config file variable names should be discussed in an issue and announced in a message to the mailing list. 
When you change variable names, please make sure to adjust all occurrences of the old name in the PxlAnalyzer repo. They can be easily listed using:

    grep -nr variablename $PXLANA


## Coding conventions
..