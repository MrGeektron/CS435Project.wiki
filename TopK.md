Given an input file:  
input of the type
> drugA, <state>, n1991,...,n2018  
> drugB, <state>, n1991,...,n2018  
> drugC, <state>, n1991,...,n2018  
> drugD, <state>, n1991,...,n2018  

the output of running the code with args: "input 2" will be:
"topK_input"
> drugA, <state>, n1991,...,n2018  
> drugD, <state>, n1991,...,n2018  

being drugA and drugD those drugs that summing n1991 to n2018 had the greatest results.

To simplify argument handling the directories are included in the code, so instead of doing:  
`res/output/trend_nonopioid_national 10`  
use:  
`trend_nonopioid_national 10`  
