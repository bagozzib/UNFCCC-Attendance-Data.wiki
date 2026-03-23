
# Usage
### Step-by-Step Instructions
One needs to perform 3 steps to generate and convert a UNFCCC Participants PDF file to CSV File.

- Data Extraction
- Data Classification
- Data Cleaning

## 1.Data Extraction from UNFCCC (pre-)COP PDF Documents

- The extraction process is tailored to handle various formats of PDFs encountered in UNFCCC (pre-)COP documents, extracting data into structured formats (csv) for further processing and analysis.

- Based on the type of PDF (text or image) and its column format, follow the appropriate steps:

**Installation and Setup**
- Run the ```pip install -r requirements.txt``` to install the dependencies.

**Ensure the following dependencies are installed:**
- `pdfplumber` for extracting text from PDFs.
- `pytesseract` for optical character recognition (OCR).
- `PIL` (Pillow) for image handling.
- `pdf2image` for converting PDF pages to images.

Set the Tesseract OCR executable path and the PDF file path correctly (in the [extract_pdf_data.py](https://github.com/bagozzib/UNFCCC-Attendance-Data/blob/main/python_files/extract_data/extract_pdf_data.py) file):
```
pytesseract.pytesseract.tesseract_cmd = r'C:\Program Files\Tesseract-OCR\tesseract.exe'

pdf_path = "input_pdf_path" 
```

### steps to Extract the data
- Based on the type of Input PDF file, follow the suitable process:

#### 1. Single Column Text and Image Files
##### Text PDF
- The `ExtractOneColumnPdfData` class processes single-column text PDFs. It focuses on precise extraction of text lines, categorizing and processing entities based on title patterns and character spacing.

##### Image PDF
- `SingleColumnImagePDFTextExtraction` converts single-column image PDF pages into text using OCR. This class manages the OCR process and prints the extracted text, ensuring that images are correctly interpreted as text.

#### 2. Two Columns Text and Image Files
##### Text PDF
- `ExtractTwoColumnsPDF` class handles the extraction from two-column text PDFs. This involves distinguishing text columns based on x-coordinate thresholds, ensuring accurate text extraction from each column separately.

##### Image PDF
- For image-based two-column PDFs, the text extraction first requires conversion to text using an online OCR service (i love pdf) or similar tools before using `ExtractTwoColumnsPDF`. 

#### 3. Three Columns Text and Image Files
##### Text PDF
- The `ExtractThreeColumnsPdfData` class is tailored for PDFs with complex three-column layouts. It adjusts to varying gaps between columns and ensures that text from each column is captured distinctly, supporting configurations through the observed_pdf_line_width parameter.

##### Image PDF
- Similar to two-column image files, three-column image PDFs require preliminary conversion to text PDFs via OCR services. Post-conversion, the `ExtractThreeColumnsPdfData` can be employed to manage the extraction.

#### Execution and Corrections
To initiate extraction, uncomment the above mentioned appropriate method calls in the script in the [extract_pdf_data.py](https://github.com/bagozzib/UNFCCC-Attendance-Data/blob/main/python_files/extract_data/extract_pdf_data.py) file based on the document’s layout:

```
# For single-column text PDFs
# ExtractOneColumnPdfData(pdf_path).run()

# For two-column PDFs
# ExtractTwoColumnsPDF(pdf_path, 275).run()

# For three-column PDFs
# observed_pdf_line_width = 2
# ExtractThreeColumnsPdfData(pdf_path, observed_pdf_line_width).run()
```

#### Post-processing and Manual Correction
- Post-extraction, a manual review and correction phase is critical to ensure the accuracy of extracted data, particularly for names and titles. Use the `ImageSingleColumnCorrectExtractedContents` class for further corrections after initial OCR processing.

-----
Once the appropriate function is un-commented, it will take the input PDF file as input and give the list of lists details as output.

example output format:
```
# This is the Example format:
[Entity:Parties]
[Entity:Afghanistan]
['H.E. Mr. Mostapha Zaher', 'Président de l'Agence nationale pour la', 'Protection de l'environnement']
['H.E. Mr. Omar Samad', 'Ambassador', 'Mission diplomatique d'Afghanistan à', 'Ottawa']
['Mr. Nahrooddin Neesan', 'Conseiller', 'Mission diplomatique d'Afghanistan à', 'Ottawa']
['Mr. Nadiim Qulam Chamrsi', 'Conseiller', 'Mission diplomatique d'Afghanistan à', 'Ottawa']
[Entity:Albania]
['Ms. Enira Fida', 'Manager', 'Climate Change Unit', 'Ministry of Environment']
['Ms. Odeta Zheku', 'Information Associate', 'Climate Change Unit', 'Ministry of Environment']
['H.E. Mr. Aldhurim Resuli', 'Ambassador of the Republic of Albania to', 'Canada']
```
Now, these lists have all the columns data except the Group Type column. To add it, go through the PDF and in the Participation Statistics section, one can find the Group Types names for that particular PDF. Search for these Group Type names in the original PDF, and add them Appropriately in the output list of lists data.
```
Example:
[[Group:Parties],
[Entity:Afghanistan],
['H.E. Mr. Mostapha Zaher', 'Président de l'Agence nationale pour la', 'Protection de l'environnement'],
['H.E. Mr. Omar Samad', 'Ambassador', 'Mission diplomatique d'Afghanistan à', 'Ottawa'],
['Mr. Nahrooddin Neesan', 'Conseiller', 'Mission diplomatique d'Afghanistan à', 'Ottawa'],
['Mr. Nadiim Qulam Chamrsi', 'Conseiller', 'Mission diplomatique d'Afghanistan à', 'Ottawa'],
[Entity:Albania],
['Ms. Enira Fida', 'Manager', 'Climate Change Unit', 'Ministry of Environment'],
['Ms. Odeta Zheku', 'Information Associate', 'Climate Change Unit', 'Ministry of Environment'],
['H.E. Mr. Aldhurim Resuli', 'Ambassador of the Republic of Albania to', 'Canada']]
```

- Parties had 'Entity' as key within earlier steps. We changed it to Group, manually, by seeing it from the Participation statistics in the PDF file.

Once we have all the data in Python Lists of Lists, we will pass this data to the classify_data.py file.

--------
--------

## 2. Data Classification.
- Once the data is extracted (using above steps) and stored in a list or array format, use the `classify_data.py` script to classify the data. The script segregates the data into the categories like `Group Type`, `Delegation`, `Honorific`, `Person Name`, `Job Title`, `Division`, and `Affiliation`.

- We have to store the above step 1 output, Extracted data in [inputs_file.py](https://github.com/bagozzib/UNFCCC-Attendance-Data/blob/main/python_files/inputs_file.py) file, `extracted_input_data` variable.

### Key Components

#### 1. Input Data Preparation
- Data is initially read and pre-processed for formatting and cleaning before classification. This includes the application of text normalization techniques, stop words removal, and the consolidation of fragmented text segments.

#### Manual String Correction
- Text data that has been formatted or arranged incorrectly during PDF extraction is manually corrected through the `get_manual_strings` function. This function allows for the handling of special cases where automatic text extraction fails to preserve the proper structure of the data.

#### Classification and Segregation
- The core functionality is implemented in the `SegregateData` class, which systematically classifies the cleaned data into several categories:
- ##### Group
   - Categorizes the data by group affiliation if available.
- ##### Entity: 
   - Identifies and classifies data by entity, such as the country or organization name.
- ##### Title: 
   - Extracts and assigns titles to individuals where applicable.
- ##### Name: 
   - Accurately extracts full names, applying corrections where necessary.
- ##### Job Title: 
   - Distinguishes and extracts job titles from the text.
- ##### Division: 
   - Identifies division within an organization.
- ##### Affiliation: 
   - Extracts organizational affiliations.
- ##### Extras: 
   - Catches any additional information that does not fit into other categories.

#### Output Generation
After classification, data is structured into a DataFrame and subsequently written to an Excel file. This file serves as the final output, presenting the classified data in a user-friendly format, which is especially useful for further manual checking, analysis, or reporting.

#### Debugging and Error Handling
Throughout the classification process, extensive debugging and error logging are implemented to capture and resolve issues such as misclassified names or incorrectly split data, displayed in the Console.

##### The file from step 2 contains the following fields:
- Group Type
- Delegation
- Honorific
- Person Name
- Job Title
- Division
- Affiliation

--------
--------

## 3. Data Cleaning:
- Once we have a dataset file from step 2, we manually verify the data in Job Title, Division, and Affiliation columns for any potential inaccuracies (rare), to increase the accuracy of the dataset.

    We then used the `FinalDataCleaning_COP.R` and `FinalDataCleaning_PreCOP.R` R scripts in `r_code`, to clean the data and to create updated csv files with the columns names specified further below. This is followed by `FinalDatasetFormatting.R' which was primarily used to standardize the text encoding of the csv files produced by `FinalDataCleaning_COP.R` and `FinalDataCleaning_PreCOP.R`, and to then save the final versions of our datasets. Note that these three scripts also create several additional variables.

**The Output after cleaning are [cops.cleaned.csv](https://github.com/bagozzib/UNFCCC-Attendance-Data/blob/main/master%20data/cops.cleaned.csv) and [precops.cleaned.csv](https://github.com/bagozzib/UNFCCC-Attendance-Data/blob/main/master%20data/precops.cleaned.csv) CSV files consists of the columns listed below.**

- ##### Group_Type: 
    - Specifies the classification of the group that the attendee's delegation can be categorized as, such as intergovernmental organizations, non-governmental organizations, or specialized agencies.

- ##### Delegation: 
   - Represents the specific delegation that the attendee formally attends on behalf of during the COP event.

- ##### Honorific: 
   - Contains titles or honorifics associated with the attendee, such as "Dr.", "Mr.", "Ms.", which in many cases can in turn be used to discern attendee gender.

- ##### Person_Name: 
   - The full name of the individual attending the COP event.

- ##### Job_Title: 
   - The professional title or position held by the individual attendee within their respective organization.

- ##### Division: 
   - Specifies the division or department within the organization that the individual attendee is associated with.

- ##### Affiliation: 
   - Indicates any additional or higher-level organization that the individual attendee is affiliated with, which might be different from the 'Division' if specifically noted.

- ##### Virtual: 
   - A binary indicator (0 or 1) showing whether the individual's participation was virtual.

- ##### Overflow: 
   - A binary indicator (0 or 1) showing whether the individual's participation designation was as overflow.

- ##### Relation: 
   - A string variable indicating (for applicable years, when provided) the relationship between the attendee and the attendee delegation, with categories such as "Guest of the nominating entity", "Unpaid advisor capacity", or "Partner/sponsorship of the nominating entity." 

- ##### Year: 
   - The year in which the (pre-)COP event took place.

- ##### Meeting: 
   - The specific (pre-)COP meeting and session number, formatted as a combination of the (pre-)COP number and session details.

- ##### Location: 
   - The geographic location or venue where the (pre-)COP event occurred, cleaned and standardized.

- ##### Female: 
   - A binary indicator (0 for male, 1 for female, NA for other/unknown) based on Honorific, used to infer gender.

- ##### IGO (Intergovernmental organizations): 
   - A binary indicator (0 or 1) specifying if the group is an Intergovernmental Organization.

- ##### NGO (Non-governmental organizations): 
   - A binary indicator (0 or 1) denoting if the group is a Non-governmental Organization.

- ##### Observer: 
   - A binary indicator (0 or 1) showing if the individual or group has observer status at the COP.

- ##### Party: 
   - A binary indicator (0 or 1) indicating whether the group represents a party to the convention.

- ##### IO (International Organizations): 
   - A binary indicator (0 or 1) that signifies if the group is an International Organization or a specialized agency.

- ##### Delegation_COW: 
   - A numeric identifier variable that provides COW country-codes for Party and Observer state delegations.

- ##### Delegation_ISO: 
   -  A string identifier variable that provides three letter ISO country-codes for Party and Observer state delegations.

### English Translation:
The CSV files [cops.cleaned.csv](https://github.com/bagozzib/UNFCCC-Attendance-Data/blob/main/master%20data/cops.cleaned.csv) and [precops.cleaned.csv](https://github.com/bagozzib/UNFCCC-Attendance-Data/blob/main/master%20data/precops.cleaned.csv) contain fields such as Delegation, Job_Title, Division, and Affiliation with text in Spanish and French. These fields have been converted into English using the [spanish_french_translate_to_english.py](https://github.com/bagozzib/UNFCCC-Attendance-Data/blob/main/python_files/spanish_french_translate_to_english.py) script.

The English-translated versions are available here:

- [cops.cleaned.translated.csv](https://github.com/bagozzib/UNFCCC-Attendance-Data/blob/main/master%20data/cops.cleaned.translated.csv)

- [precops.cleaned.translated.csv](https://github.com/bagozzib/UNFCCC-Attendance-Data/blob/main/master%20data/precops.cleaned.translated.csv)


The translated files alongside the original language versions are present in the [master data](https://github.com/bagozzib/UNFCCC-Attendance-Data/tree/main/master%20data) folder for reference.
