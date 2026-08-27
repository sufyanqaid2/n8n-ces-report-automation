# CES Report Automation

![n8n](https://img.shields.io/badge/n8n-0F172A?style=flat-square&logo=n8n&logoColor=white)
![Python](https://img.shields.io/badge/Python-0F172A?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0F172A?style=flat-square&logo=fastapi&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-0F172A?style=flat-square&logo=microsoftexcel&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-0F172A?style=flat-square)

An end-to-end automation that turns raw **Course Evaluation Survey (CES)** spreadsheets into
finished, department-ready Mail Merge reports — without anyone touching the data by hand.

Built during a summer internship at ITS Consultant.

---

## The problem

The company receives raw CES Excel files and processes them manually for every reporting cycle:
validate the file, reorganise thousands of survey rows, build a separate sheet per department,
export the final Mail Merge workbook, and email it out. It is slow, repetitive, and easy to get
wrong — and it has to happen again next cycle.

## The solution

A single n8n workflow that owns the whole path from upload to delivery, with a Python + FastAPI
service doing the heavy data processing.

```mermaid
flowchart LR
    A["Upload form<br/>raw CES file"] --> B{"Validate<br/>Excel structure"}
    B -- invalid --> E["Error notification<br/>+ reason"]
    B -- valid --> C["Python / FastAPI<br/>processing service"]
    C --> D["Multi-sheet<br/>Mail Merge workbook"]
    D --> F["Email delivery"]
    F --> G["Log run in<br/>Google Sheets"]
```

## What it does

- **Receives** the raw CES file through an upload form
- **Validates** the workbook before any processing starts
- **Processes** and reorganises the survey data in a Python + FastAPI service
- **Generates** the final multi-sheet Mail Merge Excel file
- **Emails** the completed workbook automatically
- **Logs** every successful run in Google Sheets
- **Handles** invalid files and processing errors gracefully instead of failing silently

## Stack

| Layer | Technology |
| :--- | :--- |
| Orchestration | n8n |
| Data processing | Python, pandas, openpyxl |
| Service layer | FastAPI |
| Storage & logging | Google Sheets |
| Delivery | Email (SMTP / Gmail) |

## Repository structure

```
.
├── workflows/          # exported n8n workflow (JSON)
├── service/            # Python + FastAPI processing service
├── docs/               # screenshots and workflow diagrams
└── README.md
```

## Notes

The exported workflow is shared for reference and learning. Credentials, internal endpoints,
and any real survey data are **not** included — sample structures are used instead.

## License

MIT
