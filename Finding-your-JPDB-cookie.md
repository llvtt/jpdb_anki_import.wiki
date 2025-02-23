This page explains how to find your JPDB session cookie, which you will need to scrape JPDB for any information you may have added personally to your cards, such as custom definitions, sentences, notes, etc.

**TLDR**: Copy the contents of the `Cookie` header from any authenticated request made to JPDB.

## Detailed Instructions

These screenshots are from Firefox, but the steps are essentially the same for Chromium.

1. Go to https://jpdb.io and log in.
1. Select "More tools" then "Web Developer Tools" in the menu in the top-right of the browser window. This opens up a new pane.
    ![2025_02_23_13-49__AMN](https://github.com/user-attachments/assets/13e19a42-47e4-4877-bb0f-9ee08fa0697f)
    ![2025_02_23_13-49__Ihx](https://github.com/user-attachments/assets/742d75d9-3c41-4bb4-9b1f-5735a5ece1b0)
2. Select the "Network" tab and refresh the page.
3. Find the row in the Network tab where the "File" column is `/` and select it. On Chromium, find the row where the "Name" is `jpdb.io`.
4. On the right hand side of the Network tab, find the section called "Request Headers," then find the row that says "Cookie".
5. The part after the colon is your session cookie. This might look like `sid=abc123def456ghi789...`. Copy and paste this part into the import window where you need the JPDB cookie.
    ![2025_02_23_13-50__5Xm](https://github.com/user-attachments/assets/c6a2b022-cb15-4ba3-943f-633ffeaec707)