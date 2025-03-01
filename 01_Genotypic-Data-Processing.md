## Genotypic Data Processing

### Data Upload

Genotypic data can be loaded in VCF file format. The genotypic data file should contain both the training data set and target data set, if any. It is also possible to upload just the file with training data set. If the data contains target set data, you also need to upload target line IDs in .csv format. Once uploaded, you need to select the column containing the strain IDs for the target set.

![LoadGeno_V2](https://github.com/user-attachments/assets/03240dda-3ff0-4714-840d-d99cd3c69b2c)

### Filter Data

Once uploaded, the genotypic data can be processed further, sites (markers) in the genotype table can be filtered on minimum site fraction and minor allele frequency. Minimum site fraction corresponds to the threshold fraction of lines for which the markers can have missing values. For example, if you set it to 0.8, all the markers that have missing values in more than 80% of the lines will be removed. Taxa (lines/genotypes) can be filtered on minimum not missing, which corresponds to the fraction of markers for which the lines can have missing values. 

![FilterGeno_V2](https://github.com/user-attachments/assets/099e4acb-dffe-4c27-8598-312f44ca653f)

### Impute missing genotype scores
Missing genotypic scores can be imputed using three methods. 
1. LD-k-Nearest Neighbor Imputation (LDKNN) method, which has two parameters : number of high LD sites and number of neighboring samples. The default values are set to 30 and 10 respectively. 

![ImputeGeno_LDKnni_V2](https://github.com/user-attachments/assets/95f53ce5-4a90-4991-8713-14e79097f10b)

2. Numeric imputation method, which has two parameters: number of nearest neighbors (default value of 5) and distance method that includes 'euclidean', 'manhattan' and 'cosine'.

![Impute_Numeric_V2](https://github.com/user-attachments/assets/7a069ba4-1d7d-45d7-8546-dd8dc44d949f)


3. AlphaPlantImpute method, which is a more involved method. It has two steps that includes a haplotype library build step and imputation step. The haplotype build step requires three parameters: number of haplotypes, number of sample rounds, and non-missing threshold for high density genotypes. 
Once the haplotype library is built, the user can perform pedigree based or population based imputation. For pedigree based imputation, the user needs to upload a founders file. If no founder file is uploaded, the program implements a population based imputation method. 

The imputed genotype table can be exported for further exploratory analysis, if required.  

![Impute_API_V2](https://github.com/user-attachments/assets/34ac7837-8374-41ab-9770-fe4e0c584f3f)



Note: There are checkboxes in the filter and imputation page that allow users to select the table that must be used for the remaining steps. 










 

