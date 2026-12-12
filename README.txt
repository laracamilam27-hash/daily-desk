DAILY DESK — WEBSITE

This folder contains the corrected Daily Desk website built from daily-desk-google.html.

LOCAL PREVIEW
- Open index.html in a browser for the local version.
- Google sign-in for the Sheets connection requires HTTPS or localhost.

PUBLISH WITH GITHUB PAGES
1. Create a GitHub repository.
2. Upload index.html to the repository root.
3. In Settings > Pages, choose Deploy from a branch.
4. Select the main branch and root folder, then save.
5. Open the published URL after GitHub Pages finishes deploying.

GOOGLE SHEETS
- The page includes its own Google Identity Services sign-in flow for Sheets.
- Configure a Google OAuth client ID and paste the spreadsheet link in the dashboard's Google Sheets setup.
- Add the published website domain (and localhost for testing) to the OAuth client's authorised JavaScript origins.
- The connected Google account must have access to the spreadsheet.

NOT INCLUDED
- Google Calendar integration is not present in this HTML file.
- Dashboard entries other than the Google Sheets data are stored in this browser's local storage, not synced between devices.
