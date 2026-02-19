# 🧪 QA Test Case Reviewer

AI-Powered Test Case Review Tool with Missing Scenario Detection and TFS CSV Export.

## Features

- **Step 1:** AI reviews your test cases, finds missing scenarios & improvements
- **Checkbox selection:** Choose which missing scenarios to include
- **Step 2:** Generates corrected CSV with only your selected scenarios
- **TFS Compatible:** CSV ready for direct import/update in Azure DevOps
- **Cross-check logic:** AI reads every step across all test cases before flagging missing scenarios

## 🚀 Deploy to GitHub Pages (Step-by-Step)

### Prerequisites
- A GitHub account (free): [github.com](https://github.com)
- An Anthropic API key: [console.anthropic.com](https://console.anthropic.com/settings/keys)

### Step 1: Create a GitHub Repository

1. Go to [github.com/new](https://github.com/new)
2. Repository name: `qa-review-tool` (or any name you like)
3. Set it to **Public** (required for free GitHub Pages)
4. Check **"Add a README file"**
5. Click **"Create repository"**

### Step 2: Upload the Files

1. In your new repository, click **"Add file"** → **"Upload files"**
2. Drag and drop the `index.html` file (and this `README.md` if you want)
3. Click **"Commit changes"**

### Step 3: Enable GitHub Pages

1. Go to your repository **Settings** tab
2. In the left sidebar, click **"Pages"**
3. Under **"Source"**, select **"Deploy from a branch"**
4. Under **"Branch"**, select **"main"** and folder **"/ (root)"**
5. Click **"Save"**

### Step 4: Access Your Site

1. Wait 1-2 minutes for deployment
2. Your site will be live at: `https://YOUR-USERNAME.github.io/qa-review-tool/`
3. The URL will also appear on the Pages settings page

## 🔑 API Key Setup

1. Open your deployed site
2. Click **"🔑 Set API Key"** in the header
3. Enter your Anthropic API key
4. The key stays in your browser session only — it's never stored on any server

## 📖 How to Use

1. **Set your API key** (header button)
2. **Fill in** Feature Name, User Story, and paste/upload your CSV
3. **Click** "🔍 Step 1: Review Test Cases"
4. **Review** the missing scenarios — check/uncheck as needed
5. **Click** "📄 Step 2: Generate Updated CSV"
6. **Download** the corrected CSV and import into TFS

## ⚠️ Notes

- API key is stored in browser memory only (cleared on page refresh)
- The tool calls the Anthropic API directly from your browser
- No backend server needed — 100% static site
- Works on any modern browser (Chrome, Firefox, Edge, Safari)

## License

MIT — use freely for your QA workflow.
