 ### Below is the detailed Execution Process of IEA-Attendance Project:

## 1. Extraction of Text Data
## 2. Classifcation of Data
## 3. Manual Verification
## 4. Text Classification and Standardization
## 5. Additional Variable Extraction

## 1. Extraction of Text Data

### we will use the files in python_files/extract_data folder, based on the input file type

each file at it's bottom contains the instructions to run the code. 
for example, as most of the file are PDF 2 columns files:

 Extracting Text from PDF, Images files.

 ***************************************
 Uncomment the below to start Execution:
 Uncomment the below method for Extracting data from "Single Column" text PDF file.
 ExtractOneColumnPdfData(pdf_path).run()

 Image PDF files converted to Text PDF files using Online "I love PDF" website
 ExtractTwoColumnsPDF(pdf_path, 275).run()

 Uncomment the below method for Extracting data from "Double or Triple" Column text PDF file.

 This is the gap from each person to another person, for some pdf, it is 2, for some it is 1.38, ....
 if this is not set properly, then the person details will become messy.
 observed_pdf_line_width = 2
 ExtractThreeColumnsPdfData(pdf_path, observed_pdf_line_width).run()

 1. After running this, we have to add the Group Names from the Participants column of the pdf.
 2. we have to convert it to a list of lists.
 --------------------------------------------------
 Extract from Single Column Image PDF
 SingleColumnImagePDFTextExtraction(pdf_path).run()


- manually take the output of this function(which is printed in the shell) and verify it for Entity names, as if they are correct or not and then manually correct
- something which is not correct and not handled in this below functions. Once it is ready, keep the corrected data in this list, in the below format:


 This is the Example format:
 [['Raju', 'Engineer', 'Customer Acquisition Department', 'Sugar Cosmetics'], ['Kiran', 'Professor', 'Data Science Department', 'University of Delaware']]

 manually_corrected_ip_data = []

ImageSingleColumnCorrectExtractedContents(manually_corrected_ip_data, title_match_pattern).run()

----
## 2. Classifcation of Data

from the step 1, we will have a Python list of lists data, we have to manually add the Group Types to this data, by checking the original pdf file, there are approximately 7 Groups in each  pdf.

Once we have Added the Groups, we have to copy the data and give the list of lists to classify_data function in classify_data.py file.

It will classify the data and give the output as a csv file with 7 columns and intermediate Temporary Columns.
