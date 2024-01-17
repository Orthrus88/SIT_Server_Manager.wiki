# How to Install SIT Server Manager on Windows

## Introduction
This guide will walk you through the steps of installing SIT Server Manager on a Windows operating system, including the installation of Python, which is required to run the server manager.

## Prerequisites
- A PC running Windows 7 or later.
- Administrative access on your PC.
- An active internet connection.

## Step-by-Step Installation Guide

### Step 1: Install Python
SIT Server Manager requires Python to run. Follow these steps to install Python on your Windows PC:

1. **Download Python:**
   - Visit the official Python website: [https://www.python.org/downloads/windows/](https://www.python.org/downloads/release/python-3109/)
   - This link will take you to the 3.10.9 download page.
   - Download the appropriate file for your cpu architecture (Typically 64-Bit)

2. **Install Python:**
   - Once downloaded, run the installer.
   - Ensure that you check the box that says “Add Python [version] to PATH” at the bottom of the installer window.
   - Click on "Install Now."
   - Wait for the installation to complete, then click “Close.”

### Step 2: Verify Python Installation
- Open Command Prompt and type `python --version` and press Enter. If Python is successfully installed, you will see the version number displayed.

### Step 3: Download SIT Server Manager
- Download the SIT Server Manager from the official [repository](https://github.com/Orthrus88/SIT_Server_Manager).

### Step 4: Install SIT Server Manager
- Locate the downloaded 'SIT_Server_Manager-main.zip' file.
- Extract the zip.
- Copy all the files in the folder and paste them into your SIT\Server folder.
- Open Command Prompt and navigate to your SIT\server directory.
   - For example
     ```cd c:\sit\server```
- Once in the server directory, type `pip install -r requirements.txt` and press Enter.

### Step 5: Run SIT Server manager
- After installation, you can run the server manager by navigating to your server folder in command prompt and typing 'python app.py' and pressing Enter.

### Step 6: Troubleshooting
- If you encounter any issues during installation, reach out to me directly on discord @ orthrus88.

## Conclusion
Congratulations, you have successfully installed SIT Server Manager on your Windows PC.
