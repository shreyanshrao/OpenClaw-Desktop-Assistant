# 🚀 How to Run OpenClaw Desktop Assistant

## A Simple Guide for Non-Technical Users

This guide will help you get the OpenClaw Desktop Assistant running on your computer, even if you're not familiar with programming or command-line tools.

---

## 📋 What You Need First

Before running the application, you need to install a few tools on your computer:

### 1. **Node.js** (Required)
- **What it is:** A tool that lets your computer run JavaScript programs
- **How to install:**
  1. Go to [https://nodejs.org/](https://nodejs.org/)
  2. Download the "LTS" version (recommended for most users)
  3. Run the installer and follow the on-screen instructions
  4. Restart your computer after installation
- **How to check if it's installed:**
  - Open Command Prompt or PowerShell
  - Type: `node --version`
  - If you see a version number (like v18.17.0), it's installed correctly!

### 2. **Rust** (Required)
- **What it is:** A programming language needed for the desktop app
- **How to install:**
  1. Go to [https://rustup.rs/](https://rustup.rs/)
  2. Download and run the installer
  3. Follow the on-screen instructions (choose option 1 for default installation)
  4. Restart your computer after installation
- **How to check if it's installed:**
  - Open Command Prompt or PowerShell
  - Type: `rustc --version`
  - If you see a version number, it's installed correctly!

### 3. **Visual Studio Build Tools** (Windows Only)
- **What it is:** Tools needed to build Windows applications
- **How to install:**
  1. Go to [https://visualstudio.microsoft.com/downloads/](https://visualstudio.microsoft.com/downloads/)
  2. Download "Build Tools for Visual Studio"
  3. During installation, make sure to select "Desktop development with C++" workload
  4. Click Install and wait for it to finish

---

## 🎯 Step-by-Step: Running the Application

Once you have all the tools installed, follow these simple steps:

### Step 1: Open the Project Folder
1. Navigate to the folder where you downloaded or extracted the project
2. The folder should be named something like: `OpenClaw-Desktop-Assistant-for-Non-Technical-Users-main`

### Step 2: Open Command Prompt or PowerShell
- **On Windows:** 
  - Press `Windows Key + R`
  - Type `cmd` or `powershell` and press Enter
  - Or right-click on the project folder and select "Open in Terminal" or "Open PowerShell window here"

### Step 3: Navigate to the Project Folder
In the Command Prompt or PowerShell window, type:
```
cd "C:\Users\YourUsername\Desktop\OpenClaw-Desktop-Assistant-for-Non-Technical-Users-main\OpenClaw-Desktop-Assistant-for-Non-Technical-Users-main"
```
*(Replace "YourUsername" with your actual Windows username)*

**Tip:** You can also drag and drop the folder into the Command Prompt window to automatically get the path!

### Step 4: Install Dependencies (First Time Only)
Type this command and press Enter:
```
npm install
```

**What this does:** Downloads all the necessary files and tools the application needs to run.

**How long it takes:** Usually 1-3 minutes. You'll see a lot of text scrolling by - that's normal!

**When it's done:** You'll see a message like "added 75 packages" and "found 0 vulnerabilities"

### Step 5: Run the Application
Type this command and press Enter:
```
npm run tauri dev
```

**What this does:** Starts the application in development mode.

**What to expect:**
- The first time you run this, it may take 5-10 minutes because it needs to compile the Rust code
- You'll see a lot of text scrolling in the window - this is normal!
- After a few minutes, a desktop window should automatically open with the OpenClaw Assistant interface
- Keep the Command Prompt/PowerShell window open while using the app

**The application window will show:**
- A chat interface on the left
- A sidebar with options: Chat, Agents, Schedule, Logs, Settings
- A welcome message to get you started

---

## 🎮 Using the Application

### First Time Setup
1. When the app opens, you'll see a chat panel
2. Type **"Setup OpenClaw"** in the chat to begin
3. The assistant will guide you through installation step by step

### Main Features
- **Chat Panel:** Talk to the assistant to create agents and get help
- **Agents Panel:** View and manage your automation agents
- **Schedule Panel:** See when your agents will run
- **Logs Panel:** View what your agents have done
- **Settings Panel:** Configure AI settings and API keys (optional)

---

## ❓ Troubleshooting

### Problem: "npm is not recognized"
**Solution:** Node.js is not installed or not in your system path. Reinstall Node.js and restart your computer.

### Problem: "rustc is not recognized"
**Solution:** Rust is not installed. Install Rust from rustup.rs and restart your computer.

### Problem: The app window doesn't open
**Solution:** 
- Wait a few more minutes (first-time compilation takes longer)
- Check the Command Prompt window for error messages
- Make sure you have Visual Studio Build Tools installed (Windows)

### Problem: "Command failed" or build errors
**Solution:**
- Make sure all prerequisites are installed
- Try running `npm install` again
- Restart your computer and try again

### Problem: The app closes immediately
**Solution:**
- Check the Command Prompt window for error messages
- Make sure you're running `npm run tauri dev` (not just `npm run dev`)

---

## 🛑 How to Stop the Application

1. Close the application window
2. Go back to the Command Prompt/PowerShell window
3. Press `Ctrl + C` to stop the server
4. Type `Y` and press Enter if asked to confirm

---

## 📦 Building for Production (Optional)

If you want to create a standalone installer that you can share or install:

```
npm run tauri build
```

This will create an installer file in the `src-tauri/target/release/bundle/` folder that you can use to install the app on any Windows computer.

---

## 💡 Tips for Non-Technical Users

1. **Keep the terminal window open:** The app needs the terminal running to work
2. **First run is slow:** The first time you run it, it takes longer - be patient!
3. **No internet needed (initially):** The app works offline with a built-in AI model
4. **API keys are optional:** You can use the app without any API keys, though adding one improves the AI responses
5. **Read error messages:** If something goes wrong, the error message usually tells you what's missing

---

## 📞 Need More Help?

If you encounter issues:
1. Check that all prerequisites are installed correctly
2. Make sure you're in the correct folder when running commands
3. Try restarting your computer after installing prerequisites
4. Check the main README.md file for more technical details

---

## ✨ Quick Start Summary

For experienced users, here's the quick version:

```bash
# 1. Install prerequisites (Node.js, Rust, Visual Studio Build Tools)
# 2. Open terminal in project folder
npm install          # First time only
npm run tauri dev    # Run the app
```

That's it! The app should open in a few minutes. 🎉
