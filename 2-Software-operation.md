# Overview of the whole process
The process of reducing data is divided in  four steps:  (i) selection of reduction settings and preparation of the data; (ii) evaluation of the blank values; (iii) blank correction of the samples and standards; (iv) correction of the raw data for samples and secondary standards based on the primary standard analyses. These steps are followed by the verification of each analysis and the recalculation of all data. 

## Chronus creates 5 different sheets:
* __Start-AND-Options__: all the data reduction settings are stored here
* __SamList__: a list of all analyses and two maps (red and green areas) of analyses and the other analyses that will be used to correct them.
* __BlkCalc__: the results of all blank analyses 
* __SlpStdBlkCorr__: Samples and standards blank corrected
* __SlpStdCorr__: Samples and secondary standards corrected by the primary standard

These sheets basically store the results for each of the data reduction steps.

## Starting a new data recution
1. Open Microsfot Excel, go to the “Addins” tab, find the Chronus commands and click on
1.  "UPb Data Reduction: Option userforms"
1. If there is not a spreadsheet created by Chronus opened, the following message will appear "This is not a valid workbook." 
1. Click “Ok”
1. Then, a new message will appear: "Would you like to start a new data reduction? 
1. Click “Yes”
1. Select the folder where you wat to save the new spreadsheet, give it a name and click on the Ok button.
1. A new message will appear: "Are you reducing this data for the first time?" 
1. If this is the first time, click “Yes”
1. A select folder window will be displayed. You must select the folder the raw data files are. Remember, these files must have exported to tab delimited files. You need to repeat this step twice.

1. In the following window, you will provide information about your analysis.
1. "Basic Information"
1. "Sample Name": your choice, but Chronus automatically takes the folder name.
1. "Data Reduced by": not necessary, unless you wat to keep this information
1. "Data Reduced on": Chronus automatically fills this with the date provided by the system.
1. "Folder path": hte folder where the raw data files are stored (that one you indicated) will be presented here
1. "Standards"
1. "External Standard" (primary standard) – GJ-1 usually at UnB
1. "Internal Standard" (secondary standard) – 91500 usually at Brasília
1. "Data acquired using"
1. - Always spot
1. "Isotope detector" - Which detector was used to measure 206 intensity? "MIC" (returns cps) or "FARADAY" (returns mV)
1. "Analyses Names"
    * "Blanck Name" (name given to your blank analyses)- BCO at UnB
    * "Sample Name" (name given to your samples analyses) – Zr (zircon), Mz (monzaite) at UnB
    * "Primary Standard" (name given to your primary standard analyses) – GJ (when GJ-1 is analyzed at UnB)
1. "Cycles per Analyses"
1. "How many?" – 40 at UnB
1. "Cycle duration (ss.ms)" - 1.042 at UnB

1. Click on "Set Address"
* You will have to select the ranges for each isotope their headers, then click on Ok.

1. The message  “Would you like to start the reduction process?" 
1. Click on the “Yes” button.
1. A window with many boxes will appear, all of them will be selected. 
1. Click “Run”


## Tutorials
For further information, please check Chronus tutorials on https://goo.gl/zrFB6i.
