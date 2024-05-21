
## Usage
### Step-by-Step Instructions

#### 1. Data Extraction
Based on the type of PDF (text or image) and its column format, follow the appropriate steps:

**Single Column Text PDF Extraction:**
Uncomment and run the method `ExtractOneColumnPdfData(pdf_path).run()` to extract data from single-column text PDF files.

**Double or Triple Column Text PDF Extraction:**
Uncomment and run the method designed for extracting data from double or triple-column text PDF files. Adjust the `observed_pdf_line_width` parameter based on the gap between each person's details.

**Single Column Image PDF Extraction:**
Use the `SingleColumnImagePDFTextExtraction(pdf_path).run()` method to extract data from single-column image PDF files.

**Manual Correction:**
After running the extraction scripts, manually verify the extracted data for entity names. If corrections are needed, update the data in the `manually_corrected_ip_data` list in the specified format.

**Image Single Column Correction:**
Run the `ImageSingleColumnCorrectExtractedContents(manually_corrected_ip_data, title_match_pattern).run()` method to correct extracted contents from single-column image PDF files.

#### 2. Data Classification
Once the data is extracted and in a list or array format, use the `classify_data.py` script to classify the data. The script segregates the data into the following categories:

- Group Type
- Delegation
- Honorific
- Person Name
- Job Title
- Division
- Affiliation

The output will be an Excel file with the classified data.

## Data
### Data Sources
The primary data sources are COP and pre-COP PDF documents from the UNFCCC.

### Preprocessing Steps
- Text extraction for text-based PDFs.
- OCR conversion for image-based PDFs.

### Data Format
The data is provided in PDF format, containing attendee information in various layouts.

## Code Structure
- `extract_pdf_data`: Extracts data from PDF files with multiple columns.
- `single_column_extract_text_data`: Manages data extraction from single-column text PDFs.
- `image_pdf_extract_pdf_data`: Extracts data from image-based PDFs.
- `inputs_file`: Contains input lists, file paths, data dictionaries, and necessary inputs for other functions.
- `post_processing_of_tesseract_file`: Preprocesses data before classification from image files.
- `classify_data`: Classifies the extracted data into predefined categories and generates an Excel file.

## Results
The project successfully extracted and categorized 310,202 attendee entries from 43 COP and 12 pre-COP PDFs into categories such as:

- Group Type
- Delegation
- Honorific
- Person Name
- Job Title
- Division
- Affiliation

Additionally, two R scripts, `FinalDataCleaning_COP.R` and `FinalDataCleaning_PreCOP.R`, added the following variables:

- Virtual: Indicates physical (0) or virtual (1) attendance.
- Year: Extracted from the file name of the original document.
- Meeting: Unique identifier for the (pre-)COP session.
- Location: Standardized and corrected geographic location.
- Female: Binary variable for gender classification.
- Group Affiliations: Binary indicators for organizational affiliations.

## Conclusion
This project effectively addressed the challenges of extracting and categorizing attendee information from (pre-)COP PDF documents. By leveraging OCR technology, NLP packages, heuristics, and manual verification processes, the project achieved accurate classification of attendee details into predefined categories.
