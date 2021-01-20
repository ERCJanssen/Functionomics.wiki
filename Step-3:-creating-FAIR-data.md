Finally the moment we have been waiting for, we are going to create machine readable data.
To do this we are going to need the R2RML script and the .csv file you downloaded on the previous page.

We first need to start our H2 console, by clicking /bin/h2w.bat in the donwloaded file.
Your browser will open with a new tab called "H2 Console" with a login screen.
Select [Generic H2] and click [Connect], you are now logged in.

If you get any errors you can consult the H2 console website: http://www.h2database.com/html/quickstart.html

In the H2 console tab you can fill in a 'SQL Statement:'
We need to use this command area to upload our .csv file.
We do this by running the following SQL command line: CREATE TABLE TEST AS SELECT * FROM CSVREAD('*pathway were you stored the file on computer*\LSF set.csv')

If you did this correctly the name of the data set 'TEST' will appear in the H2 Console on the left. If you click on the '+' next to database name, a drop down menu of all variables appears.



