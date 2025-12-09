# 📧 Email Analyzer AI Agent

An intelligent n8n workflow automation that automatically analyzes weekend emails using OpenAI's GPT-4o-mini and delivers a comprehensive summary with action items and priorities every Monday morning.

## ✨ Features

- **Automated Email Retrieval**: Automatically fetches all emails received during the weekend (Saturday and Sunday)
- **AI-Powered Analysis**: Uses GPT-4o-mini to intelligently analyze email content and extract:
  - Sender information
  - Subject lines
  - Key action items
  - Priority levels (High/Medium/Low)
  - Deadlines and time sensitivity
- **Structured Summaries**: Generates well-formatted, easy-to-read email summaries
- **Scheduled Execution**: Runs automatically every Monday at 9:00 AM
- **Batch Processing**: Efficiently processes multiple emails in batches
- **Smart Aggregation**: Combines individual email analyses into a comprehensive summary

## 🎯 Use Case

Perfect for professionals who want to:
- Stay on top of weekend emails without checking them manually
- Get a quick overview of action items and priorities at the start of the week
- Never miss important deadlines or time-sensitive requests
- Maintain better email management and productivity

## 🏗️ Workflow Architecture

The workflow consists of the following nodes:

1. **Monday Morning Trigger** - Scheduled trigger that runs every Monday at 9:00 AM
2. **Workflow Configuration** - Sets up workflow parameters
3. **Get Weekend Emails** - Retrieves all emails from Saturday and Sunday using Gmail API
4. **Loop Over Items** - Processes emails in batches for efficient handling
5. **Analyze Emails with GPT** - Uses OpenAI GPT-4o-mini to analyze each email
6. **Code Tool** - Stores individual email summaries in global storage
7. **Code in JavaScript** - Aggregates all summaries into a final formatted report
8. **Send Summary Email** - Delivers the comprehensive summary via email

## 📋 Prerequisites

- **n8n Instance**: A running n8n instance (self-hosted or cloud)
- **Gmail Account**: Access to a Gmail account with OAuth2 credentials configured
- **OpenAI API Key**: Valid OpenAI API key with access to GPT-4o-mini model
- **Email Address**: Recipient email address for receiving summaries

## 🚀 Installation

### Step 1: Import the Workflow

1. Open your n8n instance
2. Click on "Workflows" → "Import from File"
3. Select the `Email Analyzer AI Agent.json` file from this repository
4. The workflow will be imported with all nodes configured

### Step 2: Configure Gmail Credentials

1. In the workflow, click on the "Get Weekend Emails" node
2. Click on "Credential to connect with" → "Create New Credential"
3. Select "Gmail OAuth2 API"
4. Follow the OAuth2 authentication flow to connect your Gmail account
5. Repeat the same process for the "Send Summary Email" node

### Step 3: Configure OpenAI Credentials

1. Click on the "Analyze Emails with GPT" node
2. Click on "Credential to connect with" → "Create New Credential"
3. Select "OpenAI API"
4. Enter your OpenAI API key
5. Save the credential

### Step 4: Update Email Recipient

1. Click on the "Send Summary Email" node
2. Update the `sendTo` parameter with your desired recipient email address
3. Optionally customize the email subject line

### Step 5: Activate the Workflow

1. Toggle the "Active" switch in the top-right corner of the workflow
2. Click "Save" to persist your changes

## ⚙️ Configuration Options

### Schedule Customization

To change when the workflow runs:

1. Click on the "Monday Morning Trigger" node
2. Modify the schedule settings:
   - `triggerAtDay`: Day of the week (1 = Monday, 2 = Tuesday, etc.)
   - `triggerAtHour`: Hour of the day (0-23)

### Email Filter Customization

To adjust which emails are retrieved:

1. Click on the "Get Weekend Emails" node
2. Modify the filter parameters:
   - `receivedAfter`: Start date/time for email retrieval
   - `receivedBefore`: End date/time for email retrieval
   - `readStatus`: Filter by read/unread status

### AI Analysis Customization

To customize the AI analysis prompt:

1. Click on the "Analyze Emails with GPT" node
2. Modify the system message in the `responses` section
3. Adjust the model if needed (currently set to `gpt-4o-mini`)

## 📊 Workflow Execution Flow

```
Monday Morning Trigger (9:00 AM)
    ↓
Workflow Configuration
    ↓
Get Weekend Emails (Saturday & Sunday)
    ↓
Loop Over Items (Batch Processing)
    ↓
Analyze Emails with GPT (AI Analysis)
    ↓
Code Tool (Store Summary)
    ↓
Code in JavaScript (Aggregate Summaries)
    ↓
Send Summary Email (Deliver Report)
```

## 🔧 Technical Details

### Technologies Used

- **n8n**: Workflow automation platform
- **Gmail API**: Email retrieval and sending
- **OpenAI GPT-4o-mini**: AI-powered email analysis
- **JavaScript**: Data processing and aggregation

### Node Versions

- Schedule Trigger: v1.3
- Set Node: v3.4
- Gmail Node: v2.2
- OpenAI Node: v2.1
- Split in Batches: v3
- Code Node: v2
- Tool Code Node: v1.3

## 📝 Example Output

The summary email will contain:

```
📬 WEEKEND EMAIL SUMMARY

🔹 Email 1:
[AI-generated analysis with sender, subject, action items, priority, and deadlines]

🔹 Email 2:
[AI-generated analysis...]

...
```

## 🛠️ Troubleshooting

### Workflow Not Triggering

- Verify the workflow is set to "Active"
- Check the schedule trigger configuration
- Ensure your n8n instance is running

### Gmail Authentication Issues

- Re-authenticate your Gmail OAuth2 credentials
- Ensure proper Gmail API permissions are granted
- Check that the Gmail account has access to the mailbox

### OpenAI API Errors

- Verify your OpenAI API key is valid and has sufficient credits
- Check API rate limits
- Ensure the model `gpt-4o-mini` is accessible with your API key

### No Emails Retrieved

- Verify the date range in the "Get Weekend Emails" node
- Check that emails exist in the specified time period
- Review Gmail API permissions

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

**Tech-Anshika**

- GitHub: [@Tech-Anshika](https://github.com/Tech-Anshika)

## 🙏 Acknowledgments

- Built with [n8n](https://n8n.io/) - Powerful workflow automation
- Powered by [OpenAI](https://openai.com/) - Advanced AI capabilities
- Integrated with [Gmail API](https://developers.google.com/gmail) - Email management

## 📞 Support

If you encounter any issues or have questions, please open an issue on the GitHub repository.

---

⭐ If you find this project useful, please consider giving it a star!

