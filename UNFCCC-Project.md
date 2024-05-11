UNFCCC (pre) COP files has data in (image/text) pdf format and in (1/2/3) columns format.
we have code to do the following, for the data:
1) Extraction
2) Classification 
3) Manual Verification
4) Data Visualization

1) Extraction:
below are the detailed steps: select the uploaded project files, based on the PDF type(image/text) and column format, the output of the files will be a list or array of data.

Steps for Text PDF Single Column Text PDF Extraction: Uncomment the method ExtractOneColumnPdfData(pdf_path).run() to extract data from single-column text PDF files.

Double or Triple Column Text PDF Extraction: Uncomment the method for extracting data from double or triple-column text PDF files. Adjust the observed_pdf_line_width parameter based on the gap between each person's details.

Single Column Image PDF Extraction: Use the SingleColumnImagePDFTextExtraction(pdf_path).run() method to extract data from single-column image PDF files.

Manual Correction: After running the extraction scripts, manually verify the extracted data for entity names. If corrections are needed, update the data in the manually_corrected_ip_data list in the specified format.

Image Single Column Correction: Run the ImageSingleColumnCorrectExtractedContents(manually_corrected_ip_data, title_match_pattern).run() method to correct extracted contents from single-column image PDF files.

Once we have the data in a list or Array format, we will classify the data.

Classification:
we will use the classify_data to segreagte the data to these Group Type, Delegation, Honorific, Person Name, Job Title, Division, Affiliation columns and generate an excel file.

Manual Verification:
Once, we have the data classified into 7 columns in and in CSV files, we have manual verified the data.

Data Visualization:
we have made data Visualizations using R.
