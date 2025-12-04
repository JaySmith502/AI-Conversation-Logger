# Privacy Policy for AI Chat Logger

**Last Updated:** December 4, 2025

## Overview

AI Chat Logger is committed to protecting your privacy. This extension operates on a simple principle: **Your data stays on your computer. Period.**

## What Data We Collect

**None.** We do not collect, store, transmit, or share any user data whatsoever.

## How Your Data is Stored

All conversation data captured by AI Chat Logger is stored **exclusively in your browser's local storage** using Chrome's `chrome.storage.local` API. This data:

- Never leaves your computer
- Is not transmitted to any servers
- Is not shared with any third parties
- Is not accessible to the extension developer
- Remains under your complete control

## Network Activity

AI Chat Logger makes **zero network requests**. The extension:

- Does not connect to any external servers
- Does not send analytics or telemetry
- Does not use tracking pixels or beacons
- Does not communicate with any cloud services
- Does not make API calls to external services

You can verify this by:
1. Opening Chrome DevTools (F12)
2. Going to the Network tab
3. Using the extension - you'll see zero network activity from our extension

## Data You Generate

### Conversation Logs
When you use ChatGPT, Claude, Perplexity, or Gemini, the extension captures:
- Message content (your prompts and AI responses)
- Conversation titles
- Timestamps
- Platform identification (which AI you used)
- Message metadata (role: user/assistant)

**Where it's stored:** Your browser's local storage only

### Backup Files
When you create backups (manual or automatic):
- Backup files are saved directly to your Downloads folder
- Files are in JSON format
- Files remain on your computer unless you choose to move/share them
- No copies are sent anywhere else

## Permissions Explained

AI Chat Logger requests the following Chrome permissions:

### storage & unlimitedStorage
**Purpose:** Store your conversation history locally in your browser
**Data access:** Only accesses data stored by this extension
**Network access:** None

### downloads
**Purpose:** Save backup files to your Downloads folder
**Data access:** Only the backup files created by this extension
**Network access:** None

### alarms
**Purpose:** Schedule daily backup reminders
**Data access:** None - only triggers time-based events
**Network access:** None

### activeTab
**Purpose:** Detect which AI platform (ChatGPT/Claude/Perplexity/Gemini) you're using
**Data access:** Only the URL of the active tab to determine platform
**Network access:** None

### tabs
**Purpose:** Monitor when you navigate away from AI chat pages
**Data access:** Tab URLs and navigation events only
**Network access:** None

### host_permissions (chatgpt.com, claude.ai, perplexity.ai, gemini.google.com)
**Purpose:** Access and capture conversation content from these AI platforms
**Data access:** Page content on these specific domains only
**Network access:** None - only reads existing page content

## Third-Party Access

**No third parties have access to your data.** We do not use:
- Analytics services (no Google Analytics, Mixpanel, etc.)
- Advertising networks
- Crash reporting services
- Cloud storage providers
- CDNs for runtime code
- Any external services whatsoever

## Open Source Transparency

AI Chat Logger is **fully open source**. You can review every line of code at:

**GitHub Repository:** https://github.com/JaySmith502/ai-chat-logger

This transparency allows:
- Security researchers to audit our privacy claims
- Developers to verify no network calls are made
- Users to understand exactly what the extension does
- Community to contribute improvements

## Data Deletion

You have complete control over your data:

### Delete All Data
Click the **"Clear All Data"** button in the extension popup to permanently delete all stored conversations.

### Delete Specific Conversations
Use the selective delete feature to remove individual conversations.

### Uninstall Extension
Uninstalling the extension automatically removes all stored data from Chrome's local storage.

### Delete Backup Files
Backup files in your Downloads folder are regular JSON files - delete them like any other file.

## Data Portability

Your data is yours to keep, move, or share:

- **Export:** Export all conversations as JSON files
- **Import:** Import previously exported files
- **Merge:** Import files merge intelligently with existing data
- **Standard Format:** JSON format is human-readable and portable

## Security

### Local Storage Security
- Data is stored using Chrome's secure storage API
- Storage is isolated per Chrome profile
- Other extensions cannot access this data
- Data is protected by your OS user account permissions

### No Transmission = No Interception
Since no data is transmitted, there is no risk of:
- Man-in-the-middle attacks
- Data breaches from our servers (we have none)
- Unauthorized access during transmission
- Third-party data harvesting

### Code Integrity
- Extension code is signed by Chrome Web Store
- No remote code execution
- All code is packaged with the extension
- No dynamic script loading

## Children's Privacy

AI Chat Logger does not collect any personal information from anyone, including children under 13. The extension operates entirely locally and makes no distinction between users of any age.

## Changes to This Policy

If we make changes to this privacy policy, we will:
1. Update the "Last Updated" date at the top
2. Publish the new policy to our GitHub repository
3. Notify users via extension update notes (if significant changes)

## Your Rights

Under this privacy policy, you have the right to:

- **Access:** View all your stored data via the extension interface
- **Export:** Download all your data at any time
- **Delete:** Remove all or specific data at any time
- **Portability:** Transfer your data to other tools via JSON export
- **Control:** Complete control over what gets saved and backed up

## No Sale or Transfer of Data

We do **not** sell, rent, trade, or transfer your data to third parties for any purpose, including:
- Marketing purposes
- Analytics purposes
- Monetization purposes
- Research purposes
- Any other purpose

This is impossible by design - we never have access to your data.

## Contact & Support

### Report Privacy Concerns
If you have privacy-related questions or concerns:
- Open an issue on GitHub: https://github.com/JaySmith502/ai-chat-logger/issues
- Tag it with the "privacy" label

### Report Security Vulnerabilities
If you discover a security issue:
- Open a GitHub issue with the "security" label
- Email: [Your email if you want to provide one]
- We will respond within 48 hours

### General Support
For general questions or support:
- GitHub Issues: https://github.com/JaySmith502/ai-chat-logger/issues
- GitHub Discussions: https://github.com/JaySmith502/ai-chat-logger/discussions

## Compliance

### GDPR Compliance (EU)
AI Chat Logger complies with GDPR because:
- We do not collect personal data
- All data processing occurs locally on your device
- You have complete control over your data
- Data can be deleted at any time
- No data is transferred to third parties

### CCPA Compliance (California)
AI Chat Logger complies with CCPA because:
- We do not sell personal information
- We do not collect personal information
- All data remains on your device

### Other Jurisdictions
Since we collect no data and make no network requests, AI Chat Logger complies with privacy regulations worldwide by default.

## Technical Implementation

For developers and security researchers, here's how privacy is implemented:

### Storage Layer
```javascript
// All storage operations use chrome.storage.local
chrome.storage.local.set({ conversations: data });
chrome.storage.local.get(['conversations']);
```

### No Network Layer
The extension manifest explicitly requests **zero** network-related permissions:
- No `webRequest` permission
- No `proxy` permission
- No `declarativeNetRequest` permission
- Host permissions are for content script injection only, not network requests

### Content Script Isolation
Content scripts can access page DOM but:
- Cannot make cross-origin requests
- Cannot access cookies or auth tokens
- Only extract visible conversation content
- Do not capture passwords or sensitive form data

### Backup Implementation
```javascript
// Backups use data URLs (no server upload)
const dataUrl = `data:application/json;base64,${base64Data}`;
chrome.downloads.download({ url: dataUrl, filename: 'backup.json' });
```

## Verification

You can verify our privacy claims by:

1. **Reviewing the source code** on GitHub
2. **Inspecting network activity** in Chrome DevTools while using the extension
3. **Checking Chrome's storage viewer** at chrome://extensions/ → AI Chat Logger → Storage
4. **Auditing the manifest.json** permissions in the GitHub repository
5. **Running the extension locally** from source to verify it matches the published version

## Summary

**What we collect:** Nothing
**Where your data goes:** Nowhere (stays on your computer)
**Who has access:** Only you
**Can you delete it:** Yes, anytime
**Can you export it:** Yes, anytime
**Do we use analytics:** No
**Do we use ads:** No
**Do we make money from your data:** No (extension is free forever)

---

## Questions?

If anything in this privacy policy is unclear or you have questions, please:
- Open a GitHub issue: https://github.com/JaySmith502/ai-chat-logger/issues
- Label it "privacy" for priority response

We're committed to transparency and will respond promptly to all privacy-related inquiries.

---

**AI Chat Logger** - Your conversations, your data, your control.

© 2025 AI Chat Logger. Open source under MIT License.
