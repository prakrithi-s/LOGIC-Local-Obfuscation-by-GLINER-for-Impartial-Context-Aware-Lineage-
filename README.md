# LOGICAL: Local Obfuscation by GLINER for Impartial Context-Aware Lineage

A secure, locally-hosted web application designed for healthcare professionals to automatically detect and remove personally identifiable information (PII) from medical texts using [GLINER (Generalist and Lightweight model for Named Entity Recognition)](https://arxiv.org/abs/2311.08526) technology. Specially designed to handle messy, agrammatical, and misspelled clinical notes commonly found in real-world healthcare settings.

## 🏥 Purpose

This tool helps medical professionals, researchers, and healthcare organizations safely de-identify medical notes, discharge summaries, and other clinical documents for:
- Research purposes
- Data sharing with appropriate safeguards
- Quality improvement initiatives
- Training and education
- Clinical documentation analysis

**⚠️ Important Research Project Disclaimer:**
- This is a research project output and not a well-validated clinical tool
- Human supervision is essential for all de-identification activities
- This tool does not guarantee complete coverage of all PII as defined in HIPAA or GDPR regulations
- Users are responsible for compliance with applicable privacy laws and institutional policies

## 🔒 Privacy & Security

**⚠️ IMPORTANT: This application runs entirely on your local machine. No data is transmitted to external servers.**

## ⚠️ **CRITICAL SECURITY WARNING**

**🚨 THE `across_session_dict.json` FILE CONTAINS THE MASTER KEY TO ALL DE-IDENTIFICATION MAPPINGS 🚨**

**This file can reverse all anonymization and expose original PII. It must:**
- **NEVER leave your secure environment**
- **Be password protected or encrypted at rest**
- **Never be shared, uploaded, or transmitted**
- **Be treated as highly sensitive as the original medical data**
- **Be securely deleted when no longer needed**

**Exposure of this file compromises ALL previously anonymized data from your sessions.**

- **100% Local Processing**: All text processing occurs on your computer
- **No Internet Required**: After initial setup, works offline
- **No Data Logging**: Your medical texts are never stored or logged by external services
- **Secure by Design**: Built for healthcare environments requiring strict data privacy

## 🚀 Features

### 1. **GLINER-Based Entity Detection**
- Uses the specialized [GLINER](https://arxiv.org/abs/2311.08526) model: `Lekhansh/modern-gliner-large-mednotes-deidentifier`
- **Research Note**: Trained on single-center medical notes data for proof-of-concept demonstration
- **Robust Processing**: Handles messy, agrammatical, and misspelled clinical notes effectively
- Detects 9 categories of PII:
  - **Person**: Patient names, physician names, relatives
  - **Address**: Street addresses, locations
  - **Address State**: State/province information
  - **Address Country**: Country information
  - **Identification Number**: SSN, MRN, insurance IDs
  - **Dates**: Birth dates, appointment dates, admission dates
  - **Languages**: Spoken languages mentioned
  - **Groups**: Ethnic groups, organizations
  - **Company**: Hospital names, insurance companies, employers

### 2. **Intelligent Text Processing**
- **Automatic Chunking**: Handles long documents by splitting into 2000-token segments with 25-token overlap
- **Preprocessing**: Cleans text formatting, handles escaped characters and non-breaking spaces
- **Position-Aware**: Maintains accurate entity positions even in chunked documents
- **Duplicate Removal**: Eliminates overlapping detections from chunk boundaries

### 3. **Interactive Entity Management**
Users can:
- **Review all detected entities** with highlighted text
- **Delete false positives** with one click
- **Change entity categories** using dropdown menus
- **Modify entity spans** by editing the detected text boundaries
- **See processing statistics** (number of chunks, entities detected)

### 4. **Advanced Anonymization Options**

#### Relationship Preservation
- **No Relationships**: Each entity gets a unique replacement
- **Within-Note Relationships**: Same entities in one document get same replacement
- **Across-Notes Relationships**: Same entities across all documents get same replacement

#### Smart Matching
- **Fuzzy Matching**: Recognizes variations of names (e.g., "John Smith" and "J. Smith")
- **Case-Insensitive**: Handles different capitalizations
- **Partial Matching**: Matches parts of names in different contexts

### 5. **Comprehensive Output**
- **Anonymized Text**: Ready for sharing with standardized placeholders
- **Copy to Clipboard**: One-click copying of de-identified text
- **Processing Summary**: Details about entities found and replaced
- **Session Management**: Maintains replacement dictionaries across browser sessions

### 6. **Note Management**
- **Save Complete Sessions**: Store original text, entities, and anonymized versions
- **Detailed Metadata**: Processing statistics, timestamps, and settings used
- **JSON Export**: Structured data for further processing or auditing

## 💻 System Requirements

### Minimum Requirements
- **Operating System**: Windows 10+, macOS 10.14+, or Linux Ubuntu 18.04+
- **Python**: Version 3.8 or higher
- **RAM**: 8GB minimum (16GB recommended for large documents)
- **Storage**: 3GB free space (for model download and processing)
- **Internet**: Required only for initial setup and model download

### Recommended Specifications
- **RAM**: 16GB or more for optimal performance
- **CPU**: Multi-core processor for faster processing
- **SSD**: For faster model loading

## 📦 Installation & Setup

### Step 1: Download and Extract
1. Download the `pii-LOCAL-app` folder
2. Extract to your desired location (e.g., Documents, Desktop)

### Step 2: Open Command Line
- **Windows**: Press `Windows + R`, type `cmd`, press Enter
- **macOS**: Press `Cmd + Space`, type "Terminal", press Enter
- **Linux**: Press `Ctrl + Alt + T`

### Step 3: Navigate to Application
```bash
cd path/to/pii-LOCAL-app
```
Replace `path/to/pii-LOCAL-app` with the actual path where you extracted the folder.

### Step 4: Create Virtual Environment
```bash
python -m venv venv
```

**Windows Note**: If you get "Python not found" error, use `py -m venv venv` instead. The `py` launcher is the recommended way to run Python on Windows.

### Step 5: Activate Virtual Environment
**Windows:**
```bash
venv\Scripts\activate
```

**macOS/Linux:**
```bash
source venv/bin/activate
```

You should see `(venv)` appear at the beginning of your command prompt.

### Step 6: Install Dependencies
```bash
pip install -r requirements.txt
```

**⏳ This step will take 5-15 minutes** as it downloads:
- The GLiNER AI model (~1.5GB)
- PyTorch machine learning framework
- Other required Python packages

**Note**: Ensure stable internet connection during this step.

### Step 7: Run the Application
```bash
python app.py
```

### Step 8: Access the Web Interface
1. Open your web browser
2. Navigate to: `http://127.0.0.1:5000` or `http://localhost:5000`
3. The PII-Remover interface will load

** When running the first time, the model will be downloaded and it can take 2-5 minutes depending on connection speed. The model is then saved and this is a one-time delay.**
## 📋 How to Use

### Basic Workflow

1. **Input Text**: Paste your medical text into the input field
2. **Process**: Click "Process Text" to analyze for PII
3. **Review**: Examine highlighted entities and make corrections if needed
4. **Anonymize**: Choose anonymization settings and generate de-identified text
5. **Export**: Copy the anonymized text or save the complete session

### Processing Feedback
- **Single Chunk**: Text under 2000 tokens processes as one unit
- **Multiple Chunks**: Longer texts show "Text was split into X chunks"
- **Entity Count**: See total number of PII entities detected
- **Processing Time**: Monitor system resources during processing

### Entity Editing
- **Green highlighting**: Shows detected PII entities
- **Category labels**: Display entity type (Person, Address, etc.)
- **Edit buttons**: Modify, delete, or change category
- **Real-time updates**: Changes reflect immediately

### Anonymization Settings

#### Maintain Relationships
- **Off**: Each PII gets unique placeholder (e.g., [PERSON_1], [PERSON_2])
- **Within Note**: Same PII gets same placeholder in one document
- **Across Notes**: Same PII gets same placeholder across all sessions

#### Example Replacements
- Names: `[PERSON_1]`, `[PERSON_2]`
- Addresses: `[ADDRESS_1]`, `[ADDRESS_2]`
- Dates: `[DATE_1]`, `[DATE_2]`
- IDs: `[ID_1]`, `[ID_2]`

## 🔧 Troubleshooting

### Common Issues

#### "Model Loading Failed"
- **Cause**: Insufficient RAM or interrupted download
- **Solution**: Restart application, ensure 8GB+ RAM available

#### "CUDA Out of Memory"
- **Cause**: GPU memory limitation
- **Solution**: Application automatically uses CPU; performance may be slower

#### "Port Already in Use"
- **Cause**: Another application using port 5000
- **Solution**: Close other applications or modify port in `app.py`

#### "Building wheel for Levenshtein failed" (Windows)
- **Cause**: Missing Microsoft C++ Build Tools required for compiling Python packages
- **Solution**:
  1. Download **Microsoft C++ Build Tools** from https://visualstudio.microsoft.com/visual-cpp-build-tools/
  2. Run installer and select **"C++ build tools"** workload
  3. Ensure **"Windows 10/11 SDK"** is included
  4. Install and restart command prompt
  5. Run `pip install -r requirements.txt` again
- **Another Option**:
  1. Open the 'requirements.txt' included with this package and delete 'python-Levenshtein==0.21.1'.
  2. Install python-Levenshtein with this `pip install --only-binary=all python-Levenshtein`.
  3. Install the remaining requirements with `pip install -r requirements.txt`.

#### Slow Processing
- **Large Documents**: Processing time increases with document length
- **System Resources**: Close unnecessary applications to free RAM
- **Expected Times**: 30 seconds to 2 minutes for typical medical notes

### Performance Tips
- Process documents under 10,000 words for optimal speed
- Close browser tabs and applications during processing
- Use "within-note" relationships for better performance than "across-notes"

## 📁 File Structure

```
pii-LOCAL-app/
├── app.py                      # Main Flask application
├── localInference.py           # GLiNER model handling
├── requirements.txt            # Python dependencies
├── across_session_dict.json    # Persistent replacement dictionary
├── static/                     # CSS and JavaScript files
├── templates/
│   └── index.html             # Web interface
├── saved_notes/               # Saved session data (created when used)
└── venv/                      # Python virtual environment (created during setup)
```

## 🛡️ Security Considerations

### Data Handling
- **No External Transmission**: All processing occurs locally
- **Temporary Files**: Application may create temporary files during processing
- **Session Data**: Replacement dictionaries stored locally only
- **Automatic Cleanup**: Close application to clear temporary data

### Regulatory Considerations
**Important**: This tool does not guarantee regulatory compliance. Users are responsible for:
- Proper training on de-identification procedures
- Validation of results before data sharing
- Institutional review of de-identification policies
- Secure handling of both original and de-identified data
- Compliance with applicable laws (HIPAA, GDPR, local regulations)

### Recommendations
- Review all anonymized output before sharing
- Test with sample data before production use
- Maintain audit logs of de-identification activities
- Follow institutional policies for data handling

## 🔍 Technical Details

### GLINER Model Information
- **Model**: `Lekhansh/modern-gliner-large-mednotes-deidentifier`
- **Type**: Named Entity Recognition (NER) using [GLINER architecture](https://arxiv.org/abs/2311.08526)
- **Training**: Single-center medical notes data (research/proof-of-concept)
- **Confidence Threshold**: 0.2 (adjustable in code)
- **Processing**: CPU-based for maximum compatibility

### Performance Specifications
- **Token Limit**: 2000 tokens per chunk with 25-token overlap
- **Entity Types**: 9 predefined categories optimized for medical text
- **Fuzzy Matching**: 95% similarity threshold for relationship preservation
- **Memory Usage**: ~2-4GB RAM during processing

## 📞 Support

### For Technical Issues
- Check system requirements and installation steps
- Verify Python version compatibility
- Review error messages in command line output
- Ensure adequate disk space and RAM

### For Clinical Questions
- Consult your institutional policies on data de-identification
- Review HIPAA safe harbor requirements
- Consider additional validation for sensitive data types
- Test thoroughly with sample data before production use

## 📄 License & Disclaimer

This tool is provided as-is for research and educational purposes under the CC BY-NC 4.0 license. Users are responsible for:
- Compliance with applicable privacy laws and regulations
- Validation of de-identification results
- Proper training and authorization for data handling
- Following institutional policies and procedures

**Research Limitations**: The GLINER model was trained on single-center data and may not detect all PII instances. Human review of results is essential for all applications. This tool should not be used for regulatory compliance without additional validation.

---

**Version**: 1.0
**Last Updated**: December 2026
**Model**: Lekhansh/modern-gliner-large-mednotes-deidentifier
**Framework**: Flask + GLiNER + PyTorch
