Nigerian Constitution: Computational Text Analysis
A Python-based exploration of the 1999 Constitution of the Federal Republic of Nigeria, as amended, using basic text-processing and Natural Language Processing (NLP) techniques.

Overview
This project examines the textual composition of Nigeria's Constitution through text extraction, preprocessing and word frequency analysis. It demonstrates how computational methods can be applied to the analysis of a Nigerian legal document.

Dataset
- Document: Constitution of the Federal Republic of Nigeria, 1999 (as amended).
- Length: 280 pages.
- Format: PDF.
- Source: "PLAC – Constitution of the Federal Republic of Nigeria" (https://placng.org/i/documents/constitution-of-the-federal-republic-of-nigeria-1999-updated-with-the-1st-2nd-3rd-4th-and-5th-alteration/)

Methodology
The analysis was conducted using Python in Google Colab. The workflow involved:
1. Extracting text from the PDF document.
2. Examining the extracted text and measuring its size.
3. Converting text to lowercase and tokenising alphabetic words.
4. Removing English stopwords using NLTK.
5. Calculating word frequencies.
6. Examining selected constitutional terms and visualising their frequencies.

Results
The initial text extraction and preprocessing produced the following results:
Metric| Result
Pages processed| 280
Characters extracted| 496,034
Word tokens before stopword removal| 78,606
Tokens after stopword removal| 41,089

Ten Most Frequent Words After Stopword Removal
Word| Frequency
shall| 1,132
constitution| 787
federal| 761
state| 717
nigeria| 713
court| 668
national| 617
assembly| 605
house| 483
president| 470

Selected Constitutional Terms
The project also examined the frequencies of selected terms relating to governance, legal institutions and constitutional authority.
The chart below presents their frequencies in the extracted text.

"Selected Constitutional Term Frequencies" (constitutional_vocabulary.png)

Tools
- Python
- Google Colab
- NLTK
- Matplotlib
- pypdf

Project Files
- Adesoji Folake.ipynb – Jupyter Notebook containing the code, processing steps and analysis.
- constitutional_vocabulary.png – Visualisation of selected constitutional term frequencies.
- README.md – Project overview, methodology and findings.

Scope and Limitations
This is an introductory computational text analysis project. Word frequency provides an overview of recurring terms but does not, on its own, establish their legal significance or contextual meaning.

The analysis is based on extracted PDF text, and formatting or extraction errors may affect the results. The use of a general English stopword list may also remove words that carry meaning in legal contexts.

Further linguistic and contextual analysis would be required to interpret the findings in greater depth.

Author
Adesoji Folakemi
Linguistics | Computational Linguistics | African Language Technology
