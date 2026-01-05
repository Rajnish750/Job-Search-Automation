# Job Search Automation Workflow

## Project Description

Job searching is incredibly time-consuming in today's competitive market [web:11]. Reading through countless job descriptions, researching companies, checking locations, and evaluating fit can take hours every day [web:11]. 

This n8n workflow automates the entire job discovery and evaluation process, transforming hours of manual work into a 1-minute automated operation [web:11]. The system intelligently filters LinkedIn jobs posted within the last 24 hours, analyzes your resume against each position, and organizes everything in a Google Sheet with actionable insights [web:11][web:16].

## Key Features

- **Automated Job Extraction**: Pulls fresh job postings from LinkedIn within 24 hours
- **Smart Resume Matching**: Calculates a compatibility score (0-100) showing how well your resume matches each role
- **Gap Analysis**: Identifies your strengths and gaps for each specific position
- **Auto-Generated Cover Letters**: Creates customized cover letters stored directly in Google Sheets
- **Instant Organization**: Appends all data to Google Sheets with columns for job title, company name, location, job page link, match score, strengths, gaps, and cover letter
- **Lightning Fast**: Complete extraction and analysis in approximately 1 minute

## Technologies Used

- **n8n**: Workflow automation platform
- **Hostinger**: Self-hosting infrastructure
- **Google Sheets**: Data organization and storage
- **Google Drive**: Resume storage and access
- **Google Chat Model**: AI-powered resume analysis and cover letter generation
- **JSON**: Data processing and workflow configuration
- **Telegram**: Notifications (optional)

## Setup Instructions

### Prerequisites
- Active n8n instance (self-hosted or cloud)
- Google account with Drive and Sheets access
- LinkedIn account
- Your resume uploaded to Google Drive

### Step 1: Import the Workflow
1. Download the workflow JSON file from this repository
2. Open your n8n instance
3. Click on **"Workflows"** in the left sidebar
4. Click **"Import from File"** or use the three dots (⋮) menu [web:11]
5. Select the downloaded JSON file
6. The workflow will appear in your n8n editor

### Step 2: Connect Your Google Drive
1. Locate the Google Drive node in the workflow
2. Click on the node to open settings
3. Create or select your Google Drive credentials
4. Grant necessary permissions for file access
5. Configure the node to point to your resume file location in Drive
6. Save the credential connection

### Step 3: Set Up Google Sheets
1. Create a new Google Sheet with these columns:
   - Job Title
   - Company Name
   - Location
   - Job Link
   - Match Score (0-100)
   - Strengths
   - Gaps
   - Cover Letter
2. In the Google Sheets node within n8n, connect your Google account
3. Select your newly created spreadsheet
4. Map the workflow output fields to corresponding sheet columns

### Step 4: Configure Google Chat Model
1. Open the Google Chat Model node
2. Add your Google AI/Gemini API credentials
3. Ensure the prompt includes resume analysis and cover letter generation instructions
4. Test the connection

### Step 5: Set Job Filtering Preferences
1. Locate the filter nodes in the workflow
2. Customize filters based on your preferences:
   - Job titles/keywords you're interested in
   - Preferred locations
   - Experience level
   - Remote/hybrid/onsite preferences
   - Company size or industry
3. Adjust the time filter (currently set to 24 hours)

### Step 6: Connect Telegram (Optional)
1. If using Telegram notifications, create a bot via BotFather
2. Get your bot token and chat ID
3. Add credentials to the Telegram node
4. Configure notification message format

### Step 7: Test and Activate
1. Click **"Execute Workflow"** to test
2. Verify data appears correctly in your Google Sheet
3. Check that scores, strengths, gaps, and cover letters generate properly
4. Once confirmed, activate the workflow with the toggle switch
5. Set up a schedule (e.g., daily at 9 AM) using the Cron node

## Usage

Once configured, the workflow runs automatically based on your schedule. It will:
1. Scan LinkedIn for jobs posted in the last 24 hours
2. Extract job details automatically
3. Analyze your resume against each position
4. Generate compatibility scores and gap analysis
5. Create customized cover letters
6. Append everything to your Google Sheet

You can then review your sheet daily to find the best-matched opportunities with ready-to-use cover letters.

## Output Format

Each row in your Google Sheet contains:
- **Job Title**: Position name
- **Company Name**: Employer
- **Location**: Job location
- **Job Link**: Direct URL to apply
- **Match Score**: 0-100 rating of resume fit
- **Strengths**: What makes you a strong candidate
- **Gaps**: Skills or experience to highlight or develop
- **Cover Letter**: AI-generated, role-specific cover letter

## Contributing

Feel free to fork this project and customize it for your needs. Suggestions and improvements are welcome!

## License

Open source - free to use and modify for personal job search automation.

## Author

Created to streamline the job search process and help professionals focus on applications that truly match their skills.

---

**Note**: This workflow is for personal use. Please respect LinkedIn's terms of service and rate limits when using automation tools.
