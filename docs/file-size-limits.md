# File size limits for attachments and uploads

Limits as published by each service. "Aim for" is a size that leaves some room. Services change their limits, so check the source if it matters. Found a change? See [CONTRIBUTING](../CONTRIBUTING.md).

| Service | Applies to | Limit | Aim for | Source | Checked |
|---|---|---|---|---|---|
| Gmail | Personal account, all attachments in one message | 25 MB | 18 MB | [source](https://support.google.com/mail/answer/6584?hl=en) | 2026-12-29 |
| Gmail for work or school | Business, Education, Enterprise Standard | 25 MB | 18 MB | [source](https://knowledge.workspace.google.com/admin/gmail/gmail-sending-limits-in-google-workspace?hl=en) | 2026-12-31 |
| Gmail for work or school | Enterprise Plus, in a browser only | 50 MB | about a third under the limit | [source](https://knowledge.workspace.google.com/admin/gmail/gmail-sending-limits-in-google-workspace?hl=en) | 2026-12-31 |
| Outlook.com | One attachment (see the next row) | 25 MB | 14 MB | [source](https://support.microsoft.com/en-us/outlook/sending-limits-in-outlook-com) | 2026-12-29 |
| Outlook.com | Whole message, according to another Microsoft page | 20 MB | 14 MB | [source](https://support.microsoft.com/en-us/outlook/reduce-attachment-size-to-send-large-files-with-outlook) | 2026-12-30 |
| Outlook for work or school | Whole message, default; an administrator can change it | 35 MB | about a third under the limit | [source](https://learn.microsoft.com/en-us/office365/servicedescriptions/exchange-online-service-description/exchange-online-limits) | 2026-12-31 |
| Outlook for work or school | Most an administrator can allow | 150 MB | ask your IT team for your limit | [source](https://learn.microsoft.com/en-us/office365/servicedescriptions/exchange-online-service-description/exchange-online-limits) | 2026-12-31 |
| OneDrive link from Outlook.com | One shared file | 2 GB | just under the limit | [source](https://support.microsoft.com/office/sending-limits-in-outlook-com-279ee200-594c-40f0-9ec8-bb6af7735c2e) | 2026-12-31 |
| Yahoo Mail | Whole message with attachments | 25 MB | 18 MB | [source](https://help.yahoo.com/kb/SLN5673.html) | 2026-12-29 |
| iCloud Mail | Message without Mail Drop | 20 MB | 14 MB | [source](https://support.apple.com/en-us/102198) | 2026-12-29 |
| iCloud Mail with Mail Drop | Large attachments; recipients have 30 days to download | 5 GB | just under the limit | [source](https://support.apple.com/en-us/102198) | 2026-12-29 |
| WhatsApp | Video on a faster connection | 100 MB | just under the limit | [source](https://faq.whatsapp.com/453914586839706/) | 2026-12-31 |
| WhatsApp | Video on a slower connection | 64 MB | just under the limit | [source](https://faq.whatsapp.com/453914586839706/) | 2026-12-31 |
| WhatsApp | File sent as a document | 2 GB | just under the limit | [source](https://faq.whatsapp.com/453914586839706/) | 2026-12-31 |
| Slack | One file | 1 GB | just under the limit | [source](https://slack.com/help/articles/201330736-Add-files-to-Slack) | 2026-12-30 |
| Discord | One file, without Nitro; Discord is testing other limits, so trust the one shown when you upload | 20 MB | just under the limit | [source](https://support.discord.com/hc/en-us/articles/25444343291031-File-Attachments-FAQ) | 2026-12-29 |
| Discord Nitro Basic | One file | 50 MB | just under the limit | [source](https://support.discord.com/hc/en-us/articles/25444343291031-File-Attachments-FAQ) | 2026-12-29 |
| Discord Nitro | One file | 1 GB | just under the limit | [source](https://support.discord.com/hc/en-us/articles/25444343291031-File-Attachments-FAQ) | 2026-12-29 |
| LinkedIn | One video (from a computer, up to 15 minutes) | 5 GB | just under the limit | [source](https://www.linkedin.com/help/linkedin/answer/a548372) | 2026-12-30 |
| Canvas | One uploaded file | 5 GB | just under the limit | [source](https://community.canvaslms.com/t5/Canvas-Resource-Documents/Canvas-File-Quotas/ta-p/387061) | 2026-12-31 |
| Claude | One file in a chat; some Enterprise accounts have a lower limit | 500 MB | just under the limit | [source](https://support.claude.com/en/articles/8241126-uploading-files) | 2026-12-31 |
| Claude | One file in a classic project | 30 MB | just under the limit | [source](https://support.claude.com/en/articles/8241126-uploading-files) | 2026-12-31 |

The same rows as data: [file-size-limits.json](../data/file-size-limits.json).

## Why an email attachment should be smaller than the limit

Email encodes attachments as text, which makes them bigger on the way. The usual encoding, Base64, adds about a third ([RFC 2045](https://www.rfc-editor.org/rfc/rfc2045.txt)). Google says encoding adds about 37% ([source](https://knowledge.workspace.google.com/admin/gmail/gmail-receiving-limits-in-google-workspace?hl=en)).

Our numbers for email are our own estimate, the limit divided by 1.35 and rounded down: 18 MB for a 25 MB message, 14 MB for a 20 MB message. The other person's mail service has its own limit. If you do not know it, use 14 MB or send a link.

[Back to the start](../README.md) · [How to do it on a Mac](mac-how-to.md)

## Useful links

- [Send a PDF that is too large for email](https://mooltu.com/pdf-too-large-to-email-mac/)
- [Make a video fit Discord](https://mooltu.com/compress-video-for-discord/)
- [Apple: Mail Drop limits](https://support.apple.com/en-us/102198)
