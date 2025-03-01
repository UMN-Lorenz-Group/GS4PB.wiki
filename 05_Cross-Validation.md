# Cross Validation (CV)

### Single Trait CV
For single trait genomic prediction models, the user can perform k-fold cross validation for single trait using the 'bWGR' package. We've preselected three models including the Ridge Regression, BayesB, and Bayes LASSO out of the many available in the package. 

![ST_CV_V2](https://github.com/user-attachments/assets/44b40634-f8c0-4748-aad9-0d014953aea4)


### Multi-trait CV

For multi-trait genomic prediction models, k-fold CV is performed for three models implemented in the 'BGLR' package including BRR, RKHS, and Spikes-slab. This allows the user to evaluate the available models and select the model with the best prediction accuracy for genomic prediction. The parameters to set include the number of folds 'k' and the number of replicates. 

![MT_CV_V2](https://github.com/user-attachments/assets/30b63391-3cec-4189-a8d6-a9ee291b0341)


### Multi-environmental CV
For multi-environmental data, the user can perform five cross validation schemes to select the best model for his/her objective. Currently, the GP models implemented in the BGGE/EnvRtype packages are compared in the cross validation schemes. Three models with "Main Effect (G+E) / MM ", "Homogeneous Variance (G+E+GxE) / MDs ","Heterogeneous Variance (G+E+GxEi) / MDe " with and without enviromic covariates are compared.  

The five CV schemes include: 

1. CV1, where novel genotypes in tested environments are predicted.
2. CV2, where tested genotypes in tested environments are predicted.
3. CV0, where tested genotypes in untested novel environments are predicted.
4. CV00, where novel genotypes in novel environments are predicted.
5. CV LOFO (Leave One Factor Out), eg: Leave One Test Out/ Leave One Line Out cross validation. 

                  
![ME_CV1_V2](https://github.com/user-attachments/assets/ca80cfde-cda3-41f3-bdb8-3179286230aa)
         
 
 