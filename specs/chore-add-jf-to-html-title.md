# Chore: Add "jf" to HTML Page Title

## Chore Description
Append "jf" to the existing HTML page title. The current title is "Natural Language SQL Interface" and should be modified to include "jf" appended to it.

## Relevant Files
Use these files to resolve the chore:

- **app/client/index.html** (line 7) - Contains the `<title>` tag with the current page title "Natural Language SQL Interface". This is the file that needs to be modified to append "jf" to the title.

## Step by Step Tasks
IMPORTANT: Execute every step in order, top to bottom.

### 1. Update HTML Page Title
- Open `app/client/index.html`
- Locate the `<title>` tag on line 7
- Append " jf" to the existing title text
- The title should change from: `Natural Language SQL Interface`
- To: `Natural Language SQL Interface jf`

### 2. Run Validation Commands
- Execute all validation commands listed below to ensure the chore is complete with zero regressions
- Verify that the frontend application starts successfully
- Verify that the backend tests pass

## Validation Commands
Execute every command to validate the chore is complete with zero regressions.

- `cd app/server && uv run pytest` - Run server tests to validate the chore is complete with zero regressions
- `cd app/client && npm run build` - Build the frontend application to validate no build errors occur

## Notes
- This is a simple text change to the HTML title tag
- The change only affects the browser tab/window title display
- No functional changes to the application are required
- The title will be visible in browser tabs and bookmarks
