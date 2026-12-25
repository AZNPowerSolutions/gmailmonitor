# Voltake Email Intelligence Dashboard

A static, GitHub Pages-ready Gmail dashboard. It connects directly from the browser to the Gmail API using Google Identity Services and the read-only `gmail.readonly` OAuth scope.

## Included
- `index.html` — complete responsive corporate dashboard.
- Live Gmail sign-in and read-only API access.
- Recent incoming messages, plus older unread incoming messages.
- Direct / CC classification based on the signed-in mailbox address.
- Rule-based Urgent / Action Required / Information classification.
- Attachment filename display (does not download attachments).
- Search, date-range filter, unread filter, and links to open original Gmail threads.

## Important limitations
- The dashboard does not send, delete, archive, mark as read, or modify email.
- Classification is rule-based, not an AI-generated interpretation. Review the original email before acting.
- It reads email metadata and snippets/body text for display and classification. It does not upload email content to an AI service.
- OAuth access tokens are held in page memory only. The public OAuth Client ID is saved in this browser's local storage; it is not a secret. Never add a client secret or API key to this repository.
- The Google OAuth consent screen may show an unverified-app warning while the app is in Testing. Add your Google account as a test user. Google may impose testing-user token expiry/re-consent limits.

## Setup Google OAuth

1. Open [Google Cloud Console](https://console.cloud.google.com/).
2. Create a project, or select an existing project.
3. Go to **APIs & Services → Library**, find **Gmail API**, and enable it.
4. Go to **Google Auth Platform** (or **APIs & Services → OAuth consent screen**) and configure the app name, support email, developer contact email, and audience. For a private dashboard, keep it in **Testing** and add the Gmail account you will use under **Test users**.
5. Go to **Google Auth Platform → Clients** (or **Credentials → Create Credentials → OAuth client ID**).
6. Choose **Web application**.
7. Under **Authorized JavaScript origins**, add the exact GitHub Pages origin, for example:
   `https://YOUR-GITHUB-USERNAME.github.io`
   Do not add a path such as `/voltake-email-dashboard/` to the origin.
8. Create the client and copy the **Client ID** (ending in `.apps.googleusercontent.com`). Do not copy or publish a client secret.
9. If you use a custom domain, add that exact HTTPS origin too.

## Publish to GitHub Pages

1. Create a new GitHub repository, e.g. `voltake-email-dashboard`.
2. Upload `index.html` and `README.md` to the repository root (same level, not inside another folder).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. Your URL will normally be:
   `https://YOUR-GITHUB-USERNAME.github.io/voltake-email-dashboard/`
7. Return to Google OAuth client settings and confirm the authorized JavaScript origin is:
   `https://YOUR-GITHUB-USERNAME.github.io`
8. Open the Pages URL, paste the OAuth Client ID into the connection field, and click **Connect Gmail**. Sign in with the intended mailbox and approve read-only access.

## Updating
Edit `index.html` in the repository and commit the changes. GitHub Pages will publish the update automatically.

## Privacy / deployment advice
Use a private repository if you prefer to limit source-code visibility; note that GitHub Pages availability for private repositories depends on your GitHub plan and repository settings. Even with a public repository, the OAuth Client ID is designed to be public. Do not add Gmail passwords, OAuth client secrets, access tokens, service-account keys, or private email exports to the repository.
