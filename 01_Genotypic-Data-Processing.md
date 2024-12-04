## Genotypic Data Processing

### Data Upload

Genotypic data can be loaded in VCF file format. The genotypic data file should contain both the training data set and target data set, if any. It is also possible to upload just the file with training data set. If the data contains target set data, you also need to upload target line IDs in .csv format. Once uploaded, you need to select the column containing the strain IDs for the target set.

![GS4PB_GenoLoad_Ex_V2](https://github.com/user-attachments/assets/661c3538-7a0f-43b6-840d-6657de775614)


### Filter Data

Once uploaded, the genotypic data can be processed further, sites (markers) in the genotype table can be filtered on minimum site fraction and minor allele frequency. Minimum site fraction corresponds to the threshold fraction of lines for which the markers can have missing values. For example, if you set it to 0.8, all the markers that have missing values in more than 80% of the lines will be removed. Taxa (lines/genotypes) can be filtered on minimum not missing, which corresponds to the fraction of markers for which the lines can have missing values. 

![GS4PB_FiltGeno_Ex_v2](https://github.com/user-attachments/assets/409a8395-2681-4d21-bd68-b7381c63f1cf)

### Impute missing genotype scores
Missing genotypic scores can be imputed using three methods. 
1. LD-k-Nearest Neighbor Imputation (LDKNN) method, which has two parameters : number of high LD sites and number of neighboring samples. The default values are set to 30 and 10 respectively. 

![GS4PB_Imp_LDKNII_Ex_V2](https://github.com/user-attachments/assets/21c43fb7-b23a-4bf7-b8ef-2894a50ddbcf)

2. Numeric imputation method, which has two parameters: number of nearest neighbors (default value of 5) and distance method that includes 'euclidean', 'manhattan' and 'cosine'.


3. AlphaPlantImpute method, which is a more involved method. It has two steps that includes a haplotype library build step and imputation step. The haplotype build step requires three parameters: number of haplotypes, number of sample rounds, and non-missing threshold for high density genotypes. 
Once the haplotype library is built, the user can perform pedigree based or population based imputation. For pedigree based imputation, the user needs to upload a founders file. If no founder file is uploaded, the program implements a population based imputation method. 

The imputed genotype table can be exported for further exploratory analysis, if required.  

![GS4PB_Imputation](https://github.com/user-attachments/assets/3b92f43c-9fc4-4f1a-b40e-0a154c319e15)


Note: There are checkboxes in the filter and imputation page that allow users to select the table that must be used for the remaining steps. 










 

