For filtering both opioids and non-opioids (only NSAIDs type) I used distributed cache loading a table with those type of drugs so I would be able to match them with the medicaid database.

To create the opioids list I use a list from the DCD: https://www.cdc.gov/drugoverdose/resources/data.html and I save only the sheet with the opioids and deleted the usless columns (NDC, Name, Sthrengh per unit, MME conversion). This list is suposed to be a good selection for the analysis we want to do, the explanation is in the web page.

To create the NSAIDs list I looked for a list of NSAID in the official website of US Drugs and Aliments (https://www.fda.gov/Drugs/DrugSafety/ucm451800.htm). Then I looked one by one those drug name in the same webpage database (https://www.accessdata.fda.gov/scripts/cder/ndc/index.cfm) and saved the files as CSV.

The inputs are:
1. medicaid_database.csv
2. opioid/opioids_list.csv
3. nonopioid/aspirin.csv,ibuprophen.csv, etc.

As opioids and non-opioids are not databases from the same source the parsing is not the same, but I merged both into the same program. Therefore, there is an argument to tell if we are processing opioids or non-opioids.

`args: <database_path> <opioid|nonopioid> <<output_path>>  `  
`     1º arg > database_path: path for the medicaid database  `  
`     2º arg > opioid or nonopioid: the name of the folder containing all csv of each class must match these two names, and is also use for the output folder in case it is not specified`  
`     3º arg > output_path: optional argument for the output folder name/location`  
`e.g: "medicaid_2018_CO.csv opioid" will create a file under "medicaid_opioids" with all the opioids contained in the medicaid_2018_CO.`


To simplify argument handling the directories are included in the code, so instead of doing:  
`res/input/database nonopioid state`  
use:  
`database nonopioid state `  