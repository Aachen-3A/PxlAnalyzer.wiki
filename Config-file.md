The config file which you use for the run of your analysis (see [here](https://github.com/Aachen-3A/PxlAnalyzer/wiki/Running) ) should have 
`import "$PXLANA/ConfigFiles/general.cff"`
on the top. 


After that, you can modify it to your needs with e.g. 
`MET.Type.Rec = slimmedMETsnewUncert`

### User record IDpassed
Particles (e.g a muon) which match to the  
* kinematic selection (e.g. `Muon.Pt.min = 20`)
* ID (e.g. `Muon.ID.Type = "TightID"`)
* isolation (e.g. `Muon.Iso.Type = "PFIso"`)

get the user record `IDpassed` set as true. 
To get further information on the criteria for the IDs and so on, look into the config files. 