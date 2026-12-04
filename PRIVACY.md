# Privacy Policy — Five Star Clips YouTube Shorts Uploader

**Last updated:** December 4, 2026

## 1. Overview
Five Star Clips YouTube Shorts Uploader ("the App") is a personal automation tool operated solely by the repository owner (`michaelprabhu`) to upload and schedule YouTube Shorts from the owner's own Google Drive folder to the owner's own YouTube channel (`@FiveStarClip-GTA`).

## 2. Data Accessed
The App uses Google OAuth 2.0 solely to access the owner's own account with the following scopes:
- `https://www.googleapis.com/auth/drive` — to list, download, and move video and metadata files between the owner's designated `Ready-to-Post` and `Posted` Google Drive folders.
- `https://www.googleapis.com/auth/youtube.upload` — to upload video files and attach metadata (title, description, tags, privacy status, and scheduled publish time) to the owner's YouTube channel.

## 3. Data Storage & Sharing
- The App does **not** collect, store, sell, or share personal data from third-party users.
- Video files downloaded during execution are processed strictly in ephemeral GitHub Actions temporary directories and deleted automatically when each workflow run completes.
- OAuth credentials are stored exclusively in the owner's private GitHub Actions Secrets.

## 4. Google API Services User Data Policy
The App's use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## 5. Contact
For questions or data deletion/revocation inquiries, contact the owner via the GitHub repository: https://github.com/michaelprabhu/youtube-shorts-uploader.
