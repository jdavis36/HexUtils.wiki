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
* **Production_Modes** List of strings for the signal samples you want to make datacards from ex. ["ggH","VBF"]
* **Event_Types** List of strings for the Event categories to make templates out of. ex ["Untagged","VBF1jTagged"]

## On-Shell Tree Tagger
This code loops over events in a given CJLST tree and returns a given tag.
To submit this to condor to tag all of the trees in parallel submit the given condor submission script in the folder Condor_subs

## Make All Templates
To make all of the templates needed for a given analysis do.

`python3 MakeAllTemplates.py <Output Directory> <List of txt files with file paths to processed root trees>`

The structure of each txt file should be a single path on each line.
The naming of the txt file is important as well. 

Names should include one of the following strings ["signal","ew_bkg","gg4l_bkg","qq4l_bkg","ZX"] (case insensitive) and only include trees to be processed that way. Make sure the file paths include the year in the naming as well. 

## Collect All Templates

After making all of the templates one needs to combine all templates with a given tag and combine them separately.

`python3 Collect_Templates.py <Input_Directory> <Output_Directory>`

## Clean up the trees 

We then need to clean up some of the output root files because they contain artifacts that the datacard maker may not parse correctly

`python3 Clean_Trees.py <Input_Directory>` 

## Make Input Root File

Once the templates are collected, we need to combine all of them into an input root file which in this case will make a fake data observed category.

`python3 MakeInputRoot_OnShell.py <Output_Directory> <Input_Directory>`

The Input Directory in this place is the directory containing all of the Collected Templates 

## Make Datacards for Combine

