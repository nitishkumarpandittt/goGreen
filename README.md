# goGreen

A Node.js script that automates Git commits with backdated timestamps to populate your GitHub contribution graph.

## Description

This script creates automated Git commits with dates from the past year, allowing you to fill in your GitHub contribution calendar. It uses random date generation to create a natural-looking contribution pattern.

## Features

- Creates multiple commits with backdated timestamps
- Random date distribution across weeks and days
- Automatic Git operations (add, commit, push)
- Uses moment.js for precise date manipulation
- Configurable number of commits

## Prerequisites

- Node.js (v18 or higher)
- Git installed and configured
- A Git repository initialized with a remote origin

## Installation

1. Clone this repository:
```bash
git clone https://github.com/nitishkumarpandittt/goGreen.git
cd goGreen
```

2. Install dependencies:
```bash
npm install
```

## Usage

Run the script to create 400 commits (default):
```bash
node index.js
```

To customize the number of commits, edit the last line in `index.js`:
```javascript
makeCommits(400); // Change 400 to your desired number
```

## How It Works

1. The script generates random dates within the past year
2. For each commit:
   - Creates a date between 1 year ago and today
   - Updates `data.json` with the timestamp
   - Commits the change with the backdated timestamp
   - Pushes to the remote repository

3. The `markCommit(x, y)` function allows precise commit placement:
   - `x`: week offset (0-54)
   - `y`: day offset (0-6)

4. The `makeCommits(n)` function creates `n` commits with random dates

## Dependencies

- **jsonfile** (^6.1.0) - JSON file read/write operations
- **moment** (^2.30.1) - Date manipulation and formatting
- **random** (^4.1.0) - Random number generation
- **simple-git** (^3.30.0) - Git command execution

## Important Notes

⚠️ **Disclaimer**: This tool is for educational purposes. Using it to artificially inflate your GitHub contribution graph may violate GitHub's Terms of Service. Use responsibly and ethically.

- Ensure your Git remote is properly configured before running
- The script will push commits automatically
- Backup your repository before running if it contains important data
- The script modifies `data.json` with each commit

