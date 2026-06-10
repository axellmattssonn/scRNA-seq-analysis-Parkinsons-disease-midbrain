Single-cell mRNA sequencing data from midbrain tissue of five idiopathic PD patients and six control subjects were obtained from the Gene Expression Omnibus (GEO), accession number GSE157783. 
Analyses were performed in R version 4.4.1 using Seurat version 5.4.0, and only cells annotated as microglia were included. 
Genes expressed in fewer than three cells or cells expressing fewer than 200 genes were excluded. 
Expression counts were normalized using Seurat’s standard log-normalization workflow (NormalizeData) and scaled (ScaleData).

A predefined gene set associated with NOX2 subunits, NOX2-regulatory signaling pathways, and ROS-response genes was used to calculate a NOX2/ROS-associated transcriptional module score. 
Module scores were assigned to each cell using AddModuleScore and visualized using violin plots. 
To avoid pseudo-replication, mean module scores were calculated per patient and used for group-level analyses.

Microglial activation state was assessed by calculating separate module scores based on inflammatory activation and disease-associated microglial markers (IL1B and GPNMB), together with stress-response genes (HSP90AA1 and HSPA1A), as well as a separate module score based on homeostatic microglial genes. 
An activation index was defined as the difference between activation-associated and homeostatic module scores. Model-based clustering, using the mclust version 6.1.2, was then applied to classify microglia based on this activation index, after which the NOX2/ROS-associated module scoring procedure was applied specifically to the activated microglial population.

