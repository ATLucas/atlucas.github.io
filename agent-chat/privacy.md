---
title: Agent Chat privacy policy
permalink: /agent-chat/privacy.html
---

# Agent Chat privacy policy

**Review draft · November 28, 2026 · No effective date**

Agent Chat is a private service on Lucas Family Hub. Andrew Lucas operates it for invited users. This policy describes what happens when you sign in, connect an account, or ask an agent to do something for you.

## Signing in and connecting an account

Family Hub uses Cloudflare Access to authenticate you. Agent Chat uses your Hub identity and permissions to open your profile and associate your agents and conversations with you. Signing in to the Hub and connecting a service in **Settings → Connections** are separate choices.

| Service you connect | Permission and current use |
| --- | --- |
| Google Workspace | Google’s Drive permission allows broad access to files you can access, including Docs and Sheets. When you connect or verify the account, Agent Chat asks Drive for your email address and Drive account identifier to identify the connection. The check does not read your files. |
| QuickBooks Online | Intuit’s Accounting permission allows reads and writes to the company you authorize. When you connect or verify it, Agent Chat reads company information to identify the company and saves its name and company ID. The check does not retrieve your transactions or change your books. |
| ChatGPT | Connecting your subscription authorizes model requests for agents using that connection. Agent Chat stores the authorization on the Hub. OpenAI handles sign-in. |

For Google and QuickBooks, the Hub saves the account or company identifier, display label, verification status, and encrypted tokens that let it maintain access after you leave. Connecting an account alone does not grant an agent permission to use it. The current Google and QuickBooks connection checks run on the Hub and do not send their results to a model.

## Conversations, files, and computers

Agent Chat stores messages, responses, attachments, tool activity, and usage information so you can return to your work. Drafts can be saved in your browser and synced to the Hub across your devices. When you send a message, the configured model provider receives the conversation context, images, or tool results needed for the response. If you paste a spreadsheet or attach a financial document, that content becomes part of the conversation. Provider processing and retention depend on the provider and account you use. When you use dictation, your browser sends microphone audio to OpenAI for transcription.

When you enable a computer for an agent, its tools can process files and commands on that computer according to the access level you granted. Tool results returned to the conversation can enter the agent’s history and model context. Copies you save in a workspace, on a paired computer, or with another service stay there until separately removed.

## Use of connected-service data

Agent Chat uses connected-service data to provide the features you authorize and to maintain and secure your connections. Agent Chat does not sell Google or QuickBooks API data, use it for advertising, or use it to train general-purpose AI models. Agent Chat’s use and transfer of information received from Google APIs will comply with the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including its Limited Use requirements. Operator access to Google user data is limited to circumstances permitted by that policy, such as support with your explicit consent, security investigations, or legal obligations.

## Disconnecting and deleting data

Open **Settings → Connections**, select the Google account or QuickBooks company, and choose **Disconnect**. This removes its connection record and tokens from the active Hub database and asks the provider to revoke authorization. If revocation cannot be confirmed, remove access in your Google Account or Intuit connected-app settings as well. Disconnecting leaves the originals in Drive or QuickBooks and any copies you previously put into a conversation or workspace.

You can delete a chat to remove its history from the app. For help removing other stored data, contact Andrew Lucas through the private channel you use for Family Hub access. Include the Hub account and the item or connection involved. Keep passwords, tokens, and financial records out of the request. Backup copies, where present, may persist until replaced. Data already sent to an external provider follows that provider’s retention process.

[Agent Chat end-user license agreement](eula.md)
