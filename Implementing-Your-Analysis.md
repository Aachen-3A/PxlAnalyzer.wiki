It is highly recommended to create a git repository or start from an existing one (see below).
Your analysis needs to be implemented as a class which inherits from pxl:AnalysisProcess. The basic concept is to reimplement functions which are then called at certain points of the analysis run, e.g. a function +analyzeEven+t called for every event or a function +endRun+ called once after all events are processed, take a look at the (https://forge.physik.rwth-aachen.de/public/pxl/3.5/doxygen/classpxl_1_1AnalysisProcess.html)[doxygen documentation] for a full list of interfacable functions. The Validator is shipped with the repo and may serve also as an example. http://link.de[link] 

Once you implemented your Analyses, you need to tell the PxlAnalyzer which Analysis should run and add it to the fork of Analyses to process on the given file. This happens in the AnalysisComposer, which serves as the connection between the PxlAnalyzer and user Analysis code. Three functions need to be implemented by you:
* +po::options_description AnalysisComposer::getCmdArguments( )+ This function returns a options description object from the boost library program_options. Add your custom command line options here.
* void AnalysisComposer::endAnalysis(){You may add code here which should be called after the complete analysis has finished. Place e.g. merging of different ForkObject results for up and down scaled Analyses.
* pxl::AnalysisFork AnalysisComposer::addForkObjects This is the function where you need to initalize your Analysis. Create one or several implementations of pxl::AnalysisProcess and add it / them to the fork which is returned by this function. See for example the implementation for the Validator:


`pxl::AnalysisFork fork; `

`fork.setName( m_analysisName );
 `
 `// add validation to fork `

`specialAna *ana = 0; `

`ana = new specialAna( config );
`
`fork.insertObject( ana , "Validator" ); `

`return fork;  `


### Use an existing analysis
To use an already existing analysis make sure there is no SpecialAna/ folder in your PxlAnalyzer, otherwise delete it. You then need to clone the analysis you want to use in your PxlAnalyzer. For the LFV RPV analysis you need to call for example
`[source, git]`
`----`
`git clone git@github.com:Aachen-3A/RPV-LFV-Analyzer.git specialAna`
`----`