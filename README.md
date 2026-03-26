# om_processor – Real Estate PDF → Sheets pipeline

Pipeline that pulls unprocessed offer-to-market PDFs from Google Drive, turns them into Markdown with the Marker API, extracts structured real-estate data with OpenAI, and writes the results to Google Sheets. 

## Caveats (read first)
- **Python version**: Written and tested on Python **3.9**. Newer interpreters (3.11/3.12/3.13) may break `typing.Literal`/`eval` usage or dependency pins.
- **OpenAI API**: Uses `openai.beta.chat.completions.parse` with model `gpt-4o-2024-08-06`, which is likely deprecated as of 2026. Migrate to the current `openai.ChatCompletion` (or `openai.resources.chat.completions`) interface and update the model name.

## Project structure
- `om_processor.py`: Orchestrates Drive input/output, Marker conversion, OpenAI extraction, Sheets writes, and folder moves.
- `RealEstateExtraction.py`: Pydantic model defining the structured output.
- `resources/`: Lookup tables (`uscities.txt`, `usstatecodes.txt`, etc.), extraction instructions, and `requirements.txt`.
- `.env.example`: Template for all required environment variables.

## Prerequisites
- Python 3.9
- Google service account with Drive + Sheets scopes and the target Drive folder IDs
- OpenAI API key
- Marker API key

## Setup
```bash
python3.9 -m venv .venv
source .venv/bin/activate
pip install -r resources/requirements.txt
cp .env.example .env
# edit .env with your keys, Drive folder IDs, and service account path/JSON
```

### Environment variables
- `OPENAI_API_KEY`
- `MARKER_API_KEY`
- `SHARED_DRIVE_ID`
- `UNPROCESSED_FOLDER_ID`
- `PDF_W_MD_FOLDER_ID`
- `PDFS_AND_MD_IN_SHEETS_FOLDER_ID`
- `PROBLEMATIC_DOCUMENTS_FOLDER_ID`
- `SPREADSHEET_ID`
- One of `GOOGLE_SERVICE_ACCOUNT_FILE` **or** `GOOGLE_SERVICE_ACCOUNT_JSON`

## Running
```bash
python om_processor.py
```
Main runs both phases sequentially. For debugging you can comment out one call in `main()`.
