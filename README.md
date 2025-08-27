# Session Checklist and Alerts

## Overview
This app generates PDF checklists for MRI sessions and sends Slack notifications. It can optionally archive session data to Flywheel.

## Setup
Install dependencies using:

```bash
pip install -r requirements.txt
```

Run the development server with:

```bash
uvicorn app.main:app --reload
```

## Test Data
A sample dataset is provided in the `data` folder to help you get started with input formats. You can replace it with your own data.