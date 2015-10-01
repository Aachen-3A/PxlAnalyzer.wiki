This article describes the basic workflow in the PxlAnalyzer. It is intended to give users an overview what happens before and after the code they implemented for their individual Analysis has run ( see [Impementing your Analysis](https://github.com/Aachen-3A/PxlAnalyzer/wiki/Implementing-Your-Analysis) ). Please feel free to extend it !

A illustration of the workflow is added at the end of this article and the following enumeration is given in chronological w.r.t. the order in music.cc. The music.cc contains only the skeleton for the main loop over all events in all      given pxlio files. The actual implementation of most processes in the workflow is implemented as member functions for several classes for a special purpose. The name of the used class is listed in brackets at the end of the line in this case.  

* **Initialize Objects:** Initalize all used objects: EventSelector, Systematics, JetTypeWriter, EventAdaptor, ParticleMatcher, PDFTool, Reweighter, AnalysisComposer
* **Add custom command line options:** Users may have added additional command line options in [https://github.com/Aachen-3A/PxlAnalyzer/wiki/Implementing-Your-Analysis](their Implementation of the AnalysisComposer).
* **Parse command line options:** Parse command line options which contain at least a valid a config file and a list of at least one .pxlio files.
* **For each file:**
  * **For each event in the file:**
  * **For files containing data:** Perform selection on "Rec" event view and (optional) mark bJets.
  * **For files containing MC:** 
    * **(optional) Set PDF weights:** At the moment this option is only used by MUSiC. The PDFTool provides a list of weigths for different pdfsets.
    * **Reweight Event for generator weights & pileup** Add link to ParticleMatcher documentation here
    * **perform applyJETMETSmearing:** Use EventAdaptor to change event properties following official recommendations.
    * **(optional) Create shifted views** for each systematic and perform selection on shifted objects.
    * **Perform Selection on "Rec" view** TODO add link to not yet existing EventSelector article
    * **(optional) Add selected & unshifted particles to shiftViews:** The shifted views contain only shifted particles after the selection. You may want to add all unshifted particles which survived the selection in the Rec view in order to treat the shifted views exactly as the Rec view in following analysis steps.
    * **(optional) Perform selection on Gen view**
    * 
  * After MC & data specific order:
    * **(optional) Mark identified jets as bJets**
    * **Perform analyseEvent for each custom Analysis:** each Analysis added in the AnalysisComposer inherits from the PxlAnalysis class which guarantees that the function analyseEvent exists. This is the place where most of the user analysis should be performed.
    * **Perform finishEvent** each Analysis added in the AnalysisComposer inherits from the PxlAnalysis class which guarantees that the function finishEvent exists. This is the place where code should be added which is intended to be run at the end of every event.
* **Perform endRun:** Each Analysis added in the AnalysisComposer inherits from the PxlAnalysis class which guarantees that the function endRun exists. This is the place where code can be added which is intended to be run after all events in each Analysis.
* **Perform endJob:** Each Analysis added in the AnalysisComposer inherits from the PxlAnalysis class which guarantees that the function endJob exists. This is another place where code can be added which is intended to be run after all events in each Analysis.
* **Perform endAnalysis** This function is implemented in each custom AnalysisComposer. This is the place where code that runs after all processes should be added, e.g. merging results from different Analysis.


![PxlAnalyzer Workflow](https://github.com/Aachen-3A/TapasDoc/blob/gh-pages/PxlAnalyzer/wikiImages/PxlAnalyzer_general.png)