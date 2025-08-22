# DATA SOURCE
For our project we took the 2 datasets from NBCI _GEO_(Gene Expression omnibus).

one is(Genomic predictor of response and survival following neoadjuvant taxane-anthracycline chemotherapy in breast cancer).

another one is(Molecular Characterization of Breast Cancer Subtypes from Joint Analysis of High Throughput miRNA and mRNA Data (II)).

Below are the datasource.


**Source**: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=gse25066

**Source**: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE19783
            

GSE25066 is for gene expression and survival data

GSE19783 is for gene expression related to infection responses

# Research Papers

These are the Research paper Links

https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-021-04215-3

https://pmc.ncbi.nlm.nih.gov/articles/PMC7391974/

https://peerj.com/articles/9621/

https://www.nature.com/articles/s41523-021-00350-5

https://xenabrowser.net

https://www.nationalbreastcancer.org/other-breast-cancer-genes/


# TERMINOLOGY

**MASTECTOMY**:
This is the removal of the entire breast. Variants include:

**Simple (Total) Mastectomy**: Removal of all breast tissue without axillary (underarm) lymph node dissection.

**Modified Radical Mastectomy**: Removal of the entire breast along with some of the axillary lymph nodes.

**Nipple-Sparing Mastectomy:**
A mastectomy procedure where nearly all the breast tissue is removed but the nipple and areola are preserved, which can improve the cosmetic outcome in reconstruction.

This is image of Mastectomy

![image](https://github.com/user-attachments/assets/b8ca5602-719b-4826-9b47-11d8bcfcc27e)

**Source:**https://www.mayoclinic.org/tests-procedures/mastectomy/about/pac-20394670

**Lumpectomy (Breast-Conserving Surgery):**

This procedure removes the tumor (the “lump”) along with a small margin of surrounding healthy tissue while preserving most of the breast. It’s typically used for early-stage breast cancers.

**Source**: https://en.wikipedia.org/wiki/Breast-conserving_surgery

This is image of Lumpectomy (Breast-Conserving Surgery):

![image](https://github.com/user-attachments/assets/acfb546c-7808-43f0-9c1d-8ab3d830d809)

### How it's gonna work
So basically we are using two datasets ra one for survival rate and the other for infection risk and we are finding three things.
Survival rate, 
Treatment analysis,
Infection risk.
We will directly use the datasets using GEO library from python. 
We have to use other techniques like SHAP and hyper parameter tuning for feature selection.

_**mRNA Profiling:**_:**(Messenger RNA Profiling)**

_**What it is:**_
mRNA profiling measures the levels of messenger RNA in a cell or tissue.

_**Why it's important:**_
mRNA is the intermediate molecule between DNA and proteins. So, if a gene is "active," it produces mRNA, which then helps make proteins. By measuring mRNA levels, researchers can tell which genes are turned on or off.

_**Use in research:**_
Helps understand how gene expression changes in diseases (like cancer), in response to treatments, or across different tissues or conditions.

_**miRNA Profiling (MicroRNA Profiling)**_:

**What it is:**
miRNA profiling measures levels of microRNAs—small non-coding RNAs (about 20–24 nucleotides long).

**Why it's important:**
miRNAs don’t make proteins themselves. Instead, they regulate gene expression—usually by binding to mRNAs and preventing them from making proteins or causing their degradation.

**Use in research:**
Helps identify how genes are being controlled post-transcriptionally. miRNAs often play roles in cancer, development, and immune responses.

_**Analogy to Understand Both:**_

Think of your DNA as the recipe book.

mRNA is like copies of specific recipes being used in the kitchen (cell).

miRNAs are like chefs who block or destroy certain recipe copies so those dishes (proteins) don’t get made.

_**In Cancer Research:**_
mRNA profiling tells you what genes are active.

miRNA profiling helps reveal which miRNAs might be turning off key genes that suppress or promote tumors.

**Here is the diagram of mRNA and miRNA:**

![image](https://github.com/user-attachments/assets/d49140ae-c667-4e46-9edb-602b64fb6d04)

### **Pathologic Complete Response (pCR)**

 **What it means:**  
After treatment (like chemotherapy), when the tumor is surgically removed and examined under a microscope, **no cancer cells are found** in the breast or lymph nodes.

**Why it's important:**  
pCR is a very good sign—it usually means the treatment worked extremely well.

Patients who achieve pCR often have a better prognosis, especially in aggressive breast cancer types like triple-negative or HER2-positive.

### **Residual Disease (RD)**

**What it means:**
  
After treatment, there are still cancer cells present in the breast or lymph nodes when examined after surgery.

**Why it's important:**  

RD indicates that the tumor didn’t fully respond to the therapy.

It might mean the patient needs additional treatments or a closer follow-up.

### In Studies Like GSE25066:

Researchers use **pCR vs. RD** to:
Evaluate how effective a chemotherapy regimen is.

Find **biomarkers** or **gene expression patterns** that predict whether a patient will respond well to treatment.

Here is Visual Representation:

![image](https://github.com/user-attachments/assets/75e5f3c8-760c-4ebb-bdb4-bb854437ce9e)

What is neoadjuvant taxane-anthracycline chemotherapy?

Neoadjuvant taxane-anthracycline chemotherapy is a treatment given **before surgery** in breast cancer patients to shrink tumors and improve surgical outcomes. It combines two powerful drug types: **taxanes**, which block cancer cell division, and **anthracyclines**, which damage DNA and prevent cancer growth. This combination is particularly effective in aggressive breast cancer subtypes. By using this therapy before surgery, doctors can assess how well the tumor responds—often aiming for a **pathologic complete response (pCR)**, which is linked to better long-term outcomes.

Here is the visual representation:

![image](https://github.com/user-attachments/assets/d2b86322-2206-4f03-8e47-750d021c9ca8)
 


