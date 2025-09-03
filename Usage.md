# Usage
![Usage](_content/user_interface.png)

1.  Update Baldrick
    -  NOTE:  Baldrick automatically checks for updates on startup and either downloads a new release or verifies the latest release and local copy share identical SHA256 checksums.  Updates may take a while.
2.  Select Data Source
    - Local
        - Opens a file browser window to select a Baldrick compatible CSV file stored on your local machine
    - Google Sheets
        - Prompts you to input:
            - A valid Google Sheets URL to the tab containing Baldrick compatible data
            - The cell in which the Baldrick compatible data Begins (e.g. E2)
    - **WARNING!**:  BaldrickGUI does not validate data before executing Baldrick.
3.  Run Baldrick
    - Extracts Baldrick to a temporary directory
    - Copies the source data to the correct location 
    - Executes Baldrick
    - Moves result bundle to the BaldrickGUI root directory
    - Deletes temporary directory
4.  Retrieve results
    - The bundle which Baldrick creates will be located in the directory containing `BaldrickGUI.exe`

