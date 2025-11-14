Bulk Attachment Automation Tool (Sanitized Version)
 Overview
 This project is a sanitized Python automation tool that retrieves, validates, and saves large batches of
 file attachments from a generic remote data source. All system-specific identifiers, API endpoints,
 authentication values, and folder structures have been removed or replaced with placeholders. This
 version is intended for educational and portfolio purposes only.
 Key Features
 • Processes large volumes of records and attachments automatically.
 • Resume-safe downloading that skips existing files.
 • Handles Base64-encoded or incomplete file responses.
 • Simple GUI for folder selection and progress tracking.
 • Logs skipped items and errors to plain text files.
 Security & Sanitization
 This repository contains no real system details.
 All sensitive identifiers must be supplied through environment variables.
 Basic Usage
 1. Set your environment variables:
 API_BASE_URL, INSTANCE_ID, AUTH_TOKEN, PARENT_TABLE_ID, CHILD_TABLE_ID
 2. Run the script:
 python main.py
 3. Select a destination folder when prompted.
 Disclaimer
 This is a generalized and fully sanitized demonstration of an automation concept.
 It does not include proprietary information or real-world integrations.
