BillSplit GH 🇬🇭

A specialized utility for splitting utility bills among multiple households with different consumption patterns. This application is specifically designed for shared living or commercial spaces (like those in Ghana) where standard equal-splitting doesn't account for heavy machinery or constant business usage.

🚀 Key Features

Weighted Consumption Model: Move beyond simple division. Account for high-power appliances such as:

Tailor Shops: Industrial sewing machines and heavy-duty steam irons.

Kiosks: Constant refrigeration and beverage cooling.

Residential: Varied loads from lights and fans to electric cookers.

Intelligent Service Fee Splitting: Automatically isolates fixed service fees/taxes to be shared equally, while usage costs are divided proportionally based on calculated "Consumption Scores."

Comprehensive Ledger System: Keep a digital paper trail of every bill processed. Track which households have settled their debts and which are outstanding.

Data Persistence & Portability:

Uses browser localStorage for immediate data persistence.

Robust Export/Import feature using JSON backups to ensure your data survives browser clears or device changes.

Responsive Design: A premium, dark-themed UI built with a mobile-first approach for easy entry on the go.

🛠 Usage Instructions

Bill Entry:

Input the Total Bill Amount from your utility provider.

Input the Service Fees (fixed charges).

Select the billing month and year.

Consumption Estimates:

Adjust the sliders for each household. These represent the estimated usage of specific appliance categories for that specific billing cycle.

Calculation & Saving:

Review the real-time breakdown in the "Current Calculation Details" section.

Click Finalize & Save Bill to commit the record to the ledger.

Payment Tracking:

Navigate to the Ledger tab to see historical bills.

Click Details on any month to mark individual households as "Paid" once they settle.

🏗 Installation (Local Development)

Since this is a single-file application, you can run it directly from your browser. To clone it using SSH:

# Clone the repository
git clone git@github.com:YOUR_USERNAME/YOUR_REPO_NAME.git

# Navigate to the directory
cd YOUR_REPO_NAME

# Open the file in your browser
# (Example for Mac)
open billsplit_v7.html


📂 Project Structure

billsplit_v7.html: The core application containing all HTML structure, CSS styling, and JavaScript logic.

README.md: Detailed documentation and setup guide.

.gitignore: Prevents system clutter and local backup files from being tracked in version control.

📝 License

This project is open for personal and community management of shared utility costs.
