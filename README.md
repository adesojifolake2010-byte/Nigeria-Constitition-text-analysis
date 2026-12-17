Nigerian Constitution: Computational Text Analysis

A Python-based exploration of the 1999 Constitution of the Federal Republic of Nigeria (as amended), using basic text-processing and Natural Language Processing (NLP) techniques.

Overview

This project examines the textual composition of Nigeria's Constitution through text extraction, preprocessing and word frequency analysis. It demonstrates the application of computational methods to a Nigerian legal document.

Dataset

- Document: Constitution of the Federal Republic of Nigeria, 1999 (as amended)
- Length: 280 pages
- Format: PDF

Methodology

The analysis was conducted in Python using Google Colab. The workflow included:

1. Extracting text from the PDF document.
2. Examining the extracted text and measuring its size.
3. Preprocessing the text and removing stopwords.
4. Calculating word frequencies.
5. Examining selected terms and visualising frequency patterns.

Results

Metric| Result
Pages processed| 280
Characters extracted| 496,034
Word tokens before stopword removal| 78,606
Tokens after stopword removal| 41,089

Most Frequent Words

The ten most frequent words after stopword removal were:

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

Tools

- Python
- Google Colab
- NLTK

Project Files

- "Adesoji Folake.ipynb" – Notebook containing the code, processing steps and analysis.
- "word_frequency_chart.png" – Visualisation of word frequency results.

Scope and Limitations

This project focuses on introductory computational text analysis. Word frequency provides an overview of recurring terms but does not, on its own, establish their legal significance or contextual meaning. More advanced linguistic and contextual analysis would be required for those interpretations.

Author

Adesoji Folakemi

Linguistics | Computational Linguistics | African Language Technology
