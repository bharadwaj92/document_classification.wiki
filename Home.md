###This project unsupervisedly classifies the physics documents into sub categories
* physics_corpus.py The source code contains code for preparing physics corpus. I have created the physics corpus from wikipedia taking 131 physics documents of different sub domains of physics.
* Applied stopword removal , removed punctuation marks and fed the text to TF-IDF vectorizer and prepared a dictionary of words with max document frequency of 6. Stored the dictionary in a pickle file.
* prep_data.py  contains the code for preparing the test dataset by vectorizing , stemming and converting them into dictionary.
* tagging.py contains a multi-process code of python for classifying the test data using 10 processes
* tagging1.py contains normal single process code for classification. 
* phy_corpmaxdf6 is physics corpus pickle with max document freq 6 and phy_corpmaxdf25 is physics corpus with max document freq 25. 
* result_mp is result on multi processing and result_sp is result on running single process. 
