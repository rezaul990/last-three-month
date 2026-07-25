# Last 3 Month No Coll Status

A web-based reporting system for analyzing collection data from Excel files.

## Features

- 📁 Drag and drop Excel file upload
- 📊 Automatic report generation
- 📥 Download processed reports as Excel
- 📱 Responsive design for mobile and desktop
- ⚡ Fast client-side processing

## Deployment to Netlify

### Option 1: Drag and Drop (Easiest)

1. Go to [Netlify](https://app.netlify.com/)
2. Sign up or log in
3. Drag and drop this entire folder to the Netlify dashboard
4. Your site will be live instantly!

### Option 2: Git Deployment

1. Initialize a git repository:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   ```

2. Push to GitHub:
   ```bash
   git remote add origin YOUR_GITHUB_REPO_URL
   git push -u origin main
   ```

3. Connect to Netlify:
   - Go to [Netlify](https://app.netlify.com/)
   - Click "Add new site" → "Import an existing project"
   - Choose GitHub and select your repository
   - Click "Deploy site"

### Option 3: Netlify CLI

1. Install Netlify CLI:
   ```bash
   npm install -g netlify-cli
   ```

2. Deploy:
   ```bash
   netlify deploy --prod
   ```

## Usage

1. Open the deployed website
2. Upload your HireTargetAccounts Excel file
3. View the generated report
4. Download the processed report if needed

## File Format

The Excel file should contain:
- Sheet name including "HireTargetAccounts"
- Columns: Account No., Area, Plaza, Invoice Date, Achieve
- Data for Tangail Area

## Technologies Used

- HTML5
- CSS3 (with modern gradients and animations)
- JavaScript (ES6+)
- SheetJS (xlsx) for Excel processing
