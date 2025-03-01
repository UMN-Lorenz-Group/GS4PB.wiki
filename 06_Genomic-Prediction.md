## Genomic Prediction 

## Single trait genomic prediction

Single trait genomic prediction is performed using methods implemented in the 'bWGR' package. rrBLUP method is implemented using the 'rrBLUP' (Endelman 2011) package. Expectation maximization based Ridge Regression, BayesB and BayesLASSO methods are implemented using the bWGR package (Xavier et al. 2020). The output table contains sorted predicted values and an upper bound of reliability (Yu et al., 2016).  

![ST_GP_V2](https://github.com/user-attachments/assets/7612ff0e-074b-4799-9a62-8b3c0ac7182d)

## Multi-trait genomic prediction 

Currently, multi-trait genomic prediction is performed using methods implemented in the 'BGLR' package. The Multitrait function in BGLR implements Bayesian Ridge Regression, RKHS, and Spike-Slab methods (Perez-Rodriguez P and de Los Campos G, 2022). Multi-trait GBLUP is implemented using the 'mmer' function in 'sommer' package (Covarrubias-Pazaran G 2016). 

![MT_GP_V2](https://github.com/user-attachments/assets/b2df5f94-d77a-41c5-a421-bdaac72ff675)


## Multi-environmental genomic prediction 

Environments are defined as combinations of year and locations in which phenotypic data are collected.                                                 Multi-environmental models are implemented using the EnvRType/BGGE pipeline as well as 'mmer' function in 'sommer' package.
Fit genomic prediction models taking into account only the main effects or the main effects + GxE effects. The user needs to select one or many years and locations and the type of variance-covariance structure for fitting the model.

![ME_GP_V2](https://github.com/user-attachments/assets/9641527b-b690-4eb6-b19b-9d5906607290)




