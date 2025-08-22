# Datasets

We plan to use two datasets, one for the survival rate and another for the infection risk. We are directly using the datasets using the GEO library from Python. Expecting outputs would be Survival Rate, Treatment Analysis, and Infection Risk. The Genes in the datasets work as Oncotype Genes. They increase the mutation of cells, which further leads to a high risk of getting cancer.

For Infection Analysis:
1.https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE19783

For Survival and Treatment Response:
2.https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=gse25066


GSE25066: Gene expression profiles for survival prediction (508)

GSE19783: Gene expression profiles related to infection risk (115)

Preprocessing steps included cleaning, normalization, and creation of proxy labels using KMeans clustering.

Data split: 80% training / 20% testing
