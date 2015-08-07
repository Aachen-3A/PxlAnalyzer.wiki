### Setup
#### General setup
The easiest way to obtain and setup your PxlAnalyzer is by using the bootstrap script of [TAPAS](https://github.com/Aachen-3A/TAPAS).
This will clone the repository and set up the set_env.sh script.

## Enviroment
To have all necessary environment variables to use the PxlAnalyzer you need to call
`source set_env.sh`


### Choosing your Analysis & Compiling
The PxlAnalyzer first needs to know where your analysis is located, you can set its position using the environment variable `$MYPXLANA`:

`export MYPXLANA=MyAnalysis`
The specified path needs to contain your implementation of the AnalysisComposer class (see: [Implementing your Analysis](https://github.com/Aachen-3A/PxlAnalyzer/wiki/Implementing-Your-Analysis)
The Validator as used as the default if `MYPXLANA` is not set. 