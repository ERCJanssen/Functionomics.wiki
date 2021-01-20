Now you have the right equipement and software installed you just need some files that are specific to this case.

## Data file
To start of you need a dataset with 'functionomics' data.
Click here to download the .csv file with xx dummy patients, or you can use any .csv file contains the following headers:
Study_id,N_levels_fused,Surgery_type,Diagnosis_Cat,Postop_compl,Age,Sex,ASA,BMI,Smoking,MAX_pain,ODI,PCS,HADS_angst,HADS_depressie,Finger_floor_disctance,Motor_control,Sorensen,Medx_avr_diff_norm,Steep_WRpeak_kg,LOS,MILAS_0,t1_max_pain

The permitted labels are:
* Study_ID, string containing Sxxx
* Surgery_type (0,1,2) 0=PLIF, 1=TLIF, 2=spondylodesis
* Diagnosis_Cat (0,1,2) 0=degenerative with listhesis, 1=degenerative without listhesis, 2=prior spine surgery
* Postop_compl (0,1) 0=no, 1=yes 
* Sex (0,1) 0=female, 1=male
* Smoking (0,1) 0=no, 1=yes

### Example

## R2RML script
If you click here you can download the R2RML script which will transform your data into RDF triples.

## Query 
Using this query you can publish your RDF triples on the web (locally).

## Script
This example script is made using R version 3.6.2, however you could use any statistical analysis software, like SPSS, MATLAB or STATA to make such a script. In our script we do some basic summary statistics and a logistic regression analysis. 

Now you have all the files nessecary to conduct the tutorial.
Click on the next page ' ' to continue. 



