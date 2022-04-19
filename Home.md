# On-Shell Analysis Tutorial
## Analysis Config 
The analysis config is how most of the parameters for a specific analysis are stored. One can easily add a new analysis configuration to AnalysisTools/Utils/Config.py and the scripts will pull parameters from this based off of the information added there. You will have to add specifically named reweighting and tagging functions in their respective Analysis tools scripts. Below is a list of parameters in the config and their use.

* **name** Name of the Analysis ex. OnShell_HVV_Photons_2021
* **useVHMETTagged** experimental tagging method (set to false)
* **useQGTagging** experimental tagging method (set to false)
* **TaggingProcess** String for the Tagging process name in OnShell_Category
* **ReweightProcess** String for the Reweighting process name in Reweight_Sample
* **TreeFile** String of the CJLST trees you are pulling from ex. "200205_CutBased"
* **Save_Failed** Boolean for if the tree tagger saves failed event information
* **Save_p** Decide if tree tagger will save all CJLST probabilities (recommended true)
* **Coupling_Name** Name of couplings being scanned in the analysis ex. (a2a3L1) This only effects template names.
* **Hypothesis_List** List of strings of hypothesis to make templates for ex. ['SM','g4','fa30.5-interf']
* **Discriminants_To_Calculate** List of Discriminant Strings to calculate and save to Trees ex. ["D_0minus_decay","D_CP_decay"]
* **lumi** Dictionary of Lumi per year ex. {'2016':35.9,'2017':41.5,'2018':59.7}
* **\<TagName\>_Discriminants** Dictionary of Discriminant names to associate with a given event tag. Including a list of bin boundaries associated with the name. ex. {"D_bkg":[0,.33,.66,1],"D_CP_decay":[-1,0,.66,1]}
* **Signal_Types** List of strings for the signal samples you want to make datacards from ex. ["ggH","VBF"]
* **Event_Types** List of strings for the Event categories to make templates out of. ex ["Untagged","VBF1jTagged"]

 
 