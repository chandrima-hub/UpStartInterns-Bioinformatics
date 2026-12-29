# UpStartInterns-Bioinformatics
My Bioinformatics internship projects and analysis
# PROJECT REPORT
# B1 – SEQUENCE HANDLING
Internship Domain: Bioinformatics
Organisation: UpStartInterns
Project Title: Analysis of Human Mitochondrial DNA Sequence
Sequence Accession Number: NC_012920.1
Database: NCBI Nucleotide
# Software/Tools Used:
•	Google Colab
•	Python
•	Biopython 
# Submitted by: Chandrima Bhattacharyya
Course: B.Sc. Biochemistry
College: University of Burdwan
Submission Date: 29/12/2026

# 1. Objective
To retrieve a publicly available DNA sequence from the NCBI database and analyse its basic sequence properties using Python in Google Colab.
# 2. Introduction
Bioinformatics is an interdisciplinary field that combines biology, computer science and information technology to analyse biological data.
DNA sequences contain four major nitrogenous bases: adenine (A), thymine (T), guanine (G) and cytosine (C).
FASTA is a commonly used text-based format for storing nucleotide and protein sequences. It contains a description line beginning with the symbol > followed by the biological sequence.
# 3. Database and Sequence Information
The DNA sequence was obtained from the NCBI Nucleotide database.
•	Organism: Homo sapiens
•	Sequence: Human mitochondrial DNA
•	Accession number: NC_012920.1
•	Sequence length: 16,569 base pairs
•	Molecule: Mitochondrial DNA
# 4. Methodology
1.	Opened the NCBI Nucleotide database.
2.	Searched for the accession number NC_012920.1.
3.	Retrieved the human mitochondrial DNA sequence in FASTA format.
4.	Downloaded and stored the FASTA file in the Raw_Data folder.
5.	Opened Google Colab and created a Python notebook.
6.	Uploaded the FASTA file into Google Colab.
7.	Used Python to read and process the DNA sequence.
8.	Calculated the total sequence length and nucleotide composition.
9.	Calculated GC percentage and AT percentage.
10.	Performed validation of the sequence-analysis results.
# 5. Results
The following parameters were calculated using Python:
Parameter	Observed result
Total sequence length	   16569 bp
Adenine (A)	5124
Thymine (T)	4094
Guanine (G)	2169
Cytosine (C)	5181
GC percentage	44.36 %
AT percentage	55.63%
# 6. Discussion
The nucleotide composition analysis provides information about the distribution of the four DNA bases in the mitochondrial genome.
GC percentage represents the proportion of guanine and cytosine bases, whereas AT percentage represents the proportion of adenine and thymine bases.
The calculated values can be used to understand the base composition of the selected DNA sequence.
# 7. Conclusion
The human mitochondrial DNA sequence was successfully retrieved from the NCBI database in FASTA format and analysed using Python in Google Colab.
The sequence length, individual nucleotide counts, GC percentage and AT percentage were calculated. This project provided practical experience in handling biological sequence data and performing basic bioinformatics analysis.
8. References
1.	National Center for Biotechnology Information (NCBI) – Nucleotide Database: https://www.ncbi.nlm.nih.gov/nuccore/NC_012920.1
2.	Python Documentation: https://docs.python.org/3/
3.	Google Colab: https://colab.research.google.com/
