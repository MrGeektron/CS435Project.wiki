For the correlation I used the cartesian product code from [here](https://github.com/geftimov/hadoop-map-reduce-patterns/blob/master/src/main/java/com/eftimoff/mapreduce/joins/cartesianproduct/CartesianCommentComparison.java) (I asked Prof. Sangmi if it was Ok), and I added the math formula for computing the correlation of temporal series.

Given both input files:  
input1 of the type
> drugA, <state>, n1991,...,n2018  
> drugB, <state>, n1991,...,n2018  

input2 of the type
> drugC, <state>, n1991,...,n2018  
> drugD, <state>, n1991,...,n2018  

the output of running the code with args: "input1 input2 output" will be:
output
> drugA,drugC,corr  
> drugA,drugD,corr  
> drugB,drugC,corr  
> drugB,drugD,corr  

To simplify argument handling the directories are included in the code, so instead of doing:  
`res/output/trend_nonopioid_national res/output/trend_opioid_national res/output/corr_output`  
use:  
`trend_nonopioid_national trend_opioid_national corr_output`  