## Phenotypic Data Processing

### Data Upload

Phenotypic data from single and multi-environmental trials can be uploaded in CSV format. Tick the checkbox to load data from multi-environmental trials. Once you upload the file, the input tabs in the sidebar will be filled with information. The user needs to select the trait columns and columns with 'uniqID' and 'StrainIDs' column in the data table. The unique ID column is generally a combination of multiple factors such as Strain, Location and others such as Test, etc.. Once you set it, you can check if the unique ID column has as many unique IDs as the number of unique entries. The 'StrainIDs' must match the 'StrainIDs' in the VCF file and this doesn't have to match the total number of entries, if 'StrainID' is not the unique ID. 

After that, the user must select one or more traits for further analysis including cross validation and genomic prediction. A summary range of trait values are printed in the message box. For multi-env trial data, a plot with distribution of trait values across all the locations in the data is generated. 

![Pheno_Processing_V2](https://github.com/user-attachments/assets/59fc2759-ed30-445a-a308-d828144c7c89)

### Enviromics Data 
This is an optional step for users who want to use enviromics covariates in their GP models that include GxE effects.  
In this panel, the user can extract several environmental variables for temperature, precipitation, radiation and also soil variables from public databases. The current version uses the pipeline implemented in the 'EnvRtype' package to extract this data from NASA POWER database and altitude is extracted from SRTM. 

The user needs to upload the coordinates file for the locations in the following format: 


<html xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=PowerPoint.Slide>
<meta name=Generator content="Microsoft PowerPoint 15">
<!--tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
td
	{padding-top:1.0px;
	padding-right:1.0px;
	padding-left:1.0px;
	mso-ignore:padding;
	color:windowtext;
	font-size:18.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;}
.oa1
	{border-top:1.0pt solid white;
	border-right:1.0pt solid white;
	border-bottom:3.0pt solid white;
	border-left:1.0pt solid white;
	background:#156082;
	mso-pattern:auto none;
	text-align:center;
	padding-left:.5pt;
	padding-top:.5pt;
	padding-right:.5pt;}
.oa2
	{border-top:3.0pt solid white;
	border-right:1.0pt solid white;
	border-bottom:1.0pt solid white;
	border-left:1.0pt solid white;
	background:#CCD2D8;
	mso-pattern:auto none;
	text-align:center;
	padding-left:.5pt;
	padding-top:.5pt;
	padding-right:.5pt;}
.oa3
	{border:1.0pt solid white;
	background:#E7EAED;
	mso-pattern:auto none;
	text-align:center;
	padding-left:.5pt;
	padding-top:.5pt;
	padding-right:.5pt;}
-->
</head>

<body>
<!--StartFragment-->


Location | Country | Lat | Long | OtherLocName | LocName
-- | -- | -- | -- | -- | --
Becker-MN | USA1 | 45.393 | -93.878 | BE | Becker
Crookston-MN | USA1 | 47.775 | -96.606 | CR | Crookston



<!--EndFragment-->
</body>

</html>

The user also needs to set the start and end date for daily weather data collection. In addition, the user can choose to get processed weather data and choose the kernel (linear or gaussian) for environmental relationship. If the user wants to use the location names in the OtherLocName column in the environmental relationship heatmap, check the use otherlocnames checkbox. 


![Enviromics_1_V2](https://github.com/user-attachments/assets/60d2aaf2-05ca-4afa-8735-68ee1bdf6e31)

![Enviromics_2_V2](https://github.com/user-attachments/assets/526e30c7-31ac-416f-b3e0-b9e9e250ba6f)

















































