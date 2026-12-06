# Aegis Recovery Desk

A single-page workspace for NPA and SMA recovery: dashboards, follow-up registry, notices, empanelled panel and fee ledger, recovery norms, OTS and seizure tracking. It is one static file (`index.html`) with no build step and no embedded data.

## Publish on GitHub Pages
1. Create a new repository on GitHub.
2. Upload everything in this folder to the repository root (`index.html`, `.nojekyll`, `README.md`, `sample-data/`).
3. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
4. After a minute the site is live at `https://<your-user>.github.io/<repository>/`.

The page loads Chart.js and SheetJS from cdnjs and the Roboto font from Google Fonts. Without internet access the page still works. Charts are replaced by a notice, and you upload CSV files instead of Excel files.

## First use
1. Open the site. You are asked to create the **Admin passcode** (User ID `ADMIN`). There are no default passwords.
2. Go to **Data management** and upload your NPA details file and your SMA account-wise file (`.xlsx`, `.xls` or `.csv`). The type is detected from the column headings. `sample-data/` has synthetic files you can try first.
3. Go to **Assignment desk** to add staff users (Branch Head, Employee) and **Empanelled panel** to add advocates, valuers and recovery agents. Each new user gets a temporary passcode, shown once, and must change it at first sign-in.

## Who can do what
| Role | Sees | Add, delete or upload data | Assign work |
|---|---|---|---|
| Branch Admin | Everything, including recovery norms | Yes | Yes |
| Branch Head | Everything | Yes | Yes |
| Employee | Only accounts assigned to them | No | No |
| Empanelled associate | Only their own assigned tasks | No | No |

Employees can log follow-ups, send messages and notices, and update suit, CGTMSE, OTS and seizure details on their assigned accounts.

## Uploading new lists
Records merge by account number. Existing accounts are updated, new accounts are added, and nothing else is touched. Follow-ups, notices, suit, CGTMSE, OTS, seizure details and assignments are stored by account number and are never changed by an upload. You can preview the changes first, optionally remove accounts missing from the file (they stay restorable), and undo the last upload.

## Important: data and security
- All data lives **in the browser** (localStorage) of the person using the site. Nothing is sent to GitHub or any server. Clearing browser data erases it.
- **Do not commit real borrower data to the repository.** A public repository and its Pages site are public.
- The sign-in, roles and scoping here run in the browser. They keep honest users on their own screens, but they are not a substitute for server-side security: someone with browser tools can bypass them. For production use with real data, use the full Aegis project, which enforces roles in Firestore security rules.
- Sessions end after 15 minutes of inactivity or 8 hours, and close with the tab.

## Keyboard shortcuts
`Ctrl+K` or `/` search · `J` / `K` next and previous case · `Esc` close · `?` guide.

## Google Workspace links
Each case can open a pre-filled Google Calendar event, a Gmail draft and a Google Meet, and any case list can be copied for pasting into Google Sheets. These are links and clipboard actions only. No Google sign-in or API is used.
