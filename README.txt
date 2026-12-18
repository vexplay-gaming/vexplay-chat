# VexPlay Chat

This folder contains the VexPlay Chat page (`index.html`).

## Supabase project already connected

- Project URL: https://disfsmxaqlpcixfjuxqc.supabase.co
- Browser key: publishable key (safe for browser use with RLS)
- Existing Edge Functions: `send-message`, `moderate-chat`, `claim-chat-role`
- Chat tables: profiles, messages, user_roles, reports, mutes

Never put a Supabase secret/service-role key in this HTML file.

## Before publishing

1. In Supabase Dashboard, open Authentication -> Sign In / Providers.
2. Enable Anonymous Sign-Ins. The page uses anonymous accounts so visitors can pick a nickname without entering email addresses.
3. In Project Settings -> Edge Functions -> Secrets, confirm these two secrets exist:
   - `VEXPLAY_OWNER_CODE` (exactly 8 characters)
   - `VEXPLAY_ADMIN_CODE` (a different 8-character code)
   Do not share either code in public or paste it into the HTML file.
4. Keep your project publishable key in the HTML as-is. Do not replace it with a secret key.

## Publish using GitHub Pages

1. Create a new GitHub repository, for example `vexplay-chat`.
2. Upload `index.html` from this folder to the repository's top/root folder.
3. Open repository Settings -> Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Choose branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. Your page URL will look like:
   `https://YOUR-GITHUB-USERNAME.github.io/vexplay-chat/`

## Add the launcher to Google Sites

After publishing, replace `YOUR_CHAT_PAGE_URL` in the VexPlay launcher button with the exact GitHub Pages URL above.

## Notes

- Anonymous users may lose their nickname/account if they clear browser data or switch browsers/devices.
- The chat is publicly reachable by anyone who has the page URL. Do not share personal information.
- Moderator actions are available only to accounts that successfully claim the owner/admin role.
- The HTML uses the existing Supabase project. No secret key is included.
