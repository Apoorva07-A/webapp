in azure active directory 

the roles are chosen before login unlike 

explore what we can see in each the roles

\-developer

\-admin

\-user











LAB-3

in azure there is blob storage





first create a resource 

then  in that create a storage account  allowing blob public acces and blob key public acces permissions

then from left drop down create container havin blob access (not do privatename ke baad neeche jo second cheeze poochi ja rahi h waha blob bharna h)



upload the csv file in container 

click on uploaded csv file then copy the url given 



now g to sql database

create server  

allow azure server access in server

create database 

inside database search query editor 

there first create schema 



by CREATE TABLE housing (

&#x20;   crim FLOAT,

&#x20;   zn FLOAT,

&#x20;   indus FLOAT,

&#x20;   chas INT,

&#x20;   nox FLOAT,

&#x20;   rm FLOAT,

&#x20;   age FLOAT,

&#x20;   dis FLOAT,

&#x20;   rad INT,

&#x20;   tax FLOAT,

&#x20;   ptratio FLOAT,

&#x20;   b FLOAT,

&#x20;   lstat FLOAT,

&#x20;   medv FLOAT

);





CREATE EXTERNAL DATA SOURCE myblob

WITH (

&#x20;   TYPE = BLOB\_STORAGE,

&#x20;   LOCATION = 'https://mystr1208.blob.core.windows.net/mycont1'

);



**poora file tak ka url mat dena sirf container tak ka url dena file ka naam hata dena last me se** 

&#x20;**then** 



**BULK INSERT housing**

**FROM 'BostonHousing.csv'**

**WITH (**

&#x20;   **DATA\_SOURCE = 'myblob',**

&#x20;   **FORMAT = 'CSV',**

&#x20;   **FIRSTROW = 2**

**);**



**ab query run karlo koi bhi** 








**AZURE SYNAPSE ANALYTICS**



go to synapse analytics 

synapse workspace 

in networking

Allow Azure services and resources to access this workspace

Turn it ON

networking me hi 

add client ip 

save

click create 
give username and password asked 


once made 
open synapse workspace (saamne dikh raha hoga bada baksa)

click DATA

extend workspace files--- upload csv

after deployment click 











