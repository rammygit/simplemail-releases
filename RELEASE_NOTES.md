# SimpleMail release notes

What changed in each version, newest first, written for people who use SimpleMail. Each entry is drawn from the project's worklog for the period since the previous release.

Downloads: [github.com/rammygit/simplemail-releases/releases](https://github.com/rammygit/simplemail-releases/releases)

---

## 0.1.2 · 2026-11-27

Signed with a Developer ID and notarized by Apple.

### New
- **Formatted HTML mail.** Newsletters and HTML messages now show headings, bold and italic text, links, lists, quotes, buttons, and embedded images, instead of plain text. Text stays in a comfortable reading column, and everything follows your Light or Dark Mode.
- **Load Images, only when you ask.** Remote images stay blocked by default, so senders can't tell you opened their email. To see them for one message, click **Load Images** on the message, press **⇧⌘I**, or use the toolbar. Tracking pixels stay blocked even then. Images are never saved, and they're blocked again the next time you open the message.
- **Toolbar.** One-click buttons for Get Mail, New Message, Archive, Delete, Junk, Reply, Reply All, Forward, and Load Images. Hover over a button to see its keyboard shortcut. To change the toolbar, right-click it and choose Customize Toolbar.
- **Older mail on demand.** Scroll to the end of the message list to download the 30 days before the oldest message shown, and keep going back as far as you like.
- **Image descriptions.** Images that aren't loaded show their description instead, for example `[Image: 50% off everything]`.
- **See who it's really from.** Hover over a sender in the message list to see their full email address.

### Fixes
- HTML emails no longer show every line centered.

### Privacy and security
- Load Images uses secure connections only, never contacts devices on your local network, sends no cookies, and checks that every download really is an image.

## 0.1.1 · 2026-11-26

The first version signed with a Developer ID and notarized by Apple. It opens without the "Apple could not verify" warning.

### Improved
- **Sign in with Google** is the default for new Gmail accounts. "Gmail (app password)" remains available.
- **Clearer Gmail sign-in error:** if Gmail asks for an app-specific password, SimpleMail explains what to do instead of showing Gmail's raw message.

### Fixes
- Opening an unread message now works on the first click. Before, it showed "No message selected" until you clicked again.

### Notes
- "Gmail (sign in with Google)" works only for invited testers until Google verifies the app. Everyone else can use "Gmail (app password)".
- If you used 0.1.0, macOS asks once whether SimpleMail can use your saved password in the Keychain. Click **Always Allow**.

## 0.1.0 · 2026-11-23

First release. Unsigned; macOS asks you to allow it once in System Settings → Privacy & Security.

### Features
- Read, reply, reply all, forward, and send mail, with attachments.
- Drafts saved to your server's Drafts mailbox, with autosave every 30 seconds.
- Instant push for new mail (IMAP IDLE).
- Mark as Read/Unread, Archive, Delete, and **Mark as Junk / Not Junk** (⇧⌘J). Junk moves train Gmail's and Outlook's spam filters.
- **Tracking protection:** remote images are never loaded, spy pixels are counted, and tracking parameters are removed from links.
- Accounts: Gmail with an app password or Sign in with Google (invited testers), Outlook with Sign in with Microsoft, and any IMAP/SMTP server with a password.
- Passwords and sign-in tokens are stored only in the macOS Keychain.
