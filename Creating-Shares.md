> [!NOTE]
> requires version v0.8.0 or higher

This document explains how to create and manage shareable links.

## How Sharing Works

You can create public links to files and directories. These links can be customized with various options to control access and presentation.

## Share Types

File Browser supports different types of shares:

- **Normal Share:** Standard share with full viewing capabilities (default)
- **Upload Share:** A share that only allows file uploads (without browsing existing files)
- **Max Share:** Extended share type with maximum features enabled

## Share Options

When creating or editing a share link, you can configure the following options:

### Access Control

- **Password Protection:** Set a password to restrict access to the share. Users will need to enter the password before accessing the content.
- **Expiration Time:** Set the link to expire after a certain number of seconds, minutes, hours, or days.
- **Download Limit:** Limit the number of times the content can be downloaded.
  - **Per User Download Limit:** When enabled, the download limit applies per user instead of globally. Each authenticated user gets their own download counter.
- **Disable Anonymous Access:** Require users to be logged in to access the share.
- **Allowed Usernames:** Specify a list of usernames that are allowed to access the share. This is useful for restricting access to specific users.

### File Operations

- **Allow Upload:** Enable users to upload files to the shared directory. Useful for collecting files from others.
- **Disable File Viewer:** Prevent users from viewing files directly in the browser. They will only be able to download them.
- **Quick Download:** Enable the quick download button for each file in the share, making it easier for users to download individual files without opening them.

### Interface Customization

- **Share Theme:** Choose a specific theme for the share page (e.g., light, dark, custom themes).
- **Enforce Dark/Light Mode:** Force the share to display in either dark or light mode, overriding the user's system preference. Options: `"dark"`, `"light"`, or leave empty for auto-detection.
- **Theme Color:** The primary color that will be used when viewing the share. Accepts hex color codes.
- **Banner:** Custom banner text or HTML to display at the top of the share page.
- **Title:** Custom title for the share page (including HTML page title). This appears in browser tabs and bookmarks.
- **Description:** Custom description for the share page (including link metadata description). This is used for link previews when shared on social media.
- **Favicon:** Custom favicon URL for the share page. Provide a URL to an image file.
- **View Mode:** Set the default view mode for the shared content. Options: `"list"`, `"compact"`, `"normal"`, `"gallery"`

### Interface Options

- **Hide Navigation Buttons:** Hide navigation buttons (back, forward) on the share page, simplifying the interface.
- **Disable Sidebar:** Remove the sidebar from the share page interface for a cleaner, more focused view.
- **Disable Share Card:** Hide the share information card that typically appears at the top of the share page, showing share details.

### Media & Preview Options

- **Disable Thumbnails:** Do not generate image thumbnails for the shared files. This can improve performance for large shares but reduces visual preview capabilities.
- **Extract Embedded Subtitles:** Automatically extract and enable embedded subtitles from video files. Note: This can be IO-intensive for large files and may take 10-30 seconds to process.

### OnlyOffice Integration

- **Enable OnlyOffice:** Enable OnlyOffice document viewer integration for the share, allowing users to view office documents (Word, Excel, PowerPoint) in the browser.
- **Enable OnlyOffice Editing:** Enable OnlyOffice editing capabilities for the share, allowing users to edit office documents directly in the browser. Requires OnlyOffice to be enabled.

### Performance & Bandwidth

- **Max Bandwidth:** Limit the bandwidth (in bytes per second) for downloading the shared content. Useful for controlling server load and preventing bandwidth abuse.

### Management

- **Keep After Expiration:** By default, expired links are deleted. Enable this option to keep the share link in your list even after it has expired, making it easy to renew or reference later.

## How to Create a Share

1. Navigate to the file or directory you want to share.
2. Click on the "Share" button in the actions menu.
3. Configure the desired options in the share dialog.
4. Click "Create" to generate the share link.
5. Copy the generated link and share it with others.

## Editing Shares

Share links can be edited after they are created. Users can edit their own share links, and administrators can edit any share link on the system. This allows you to change the password, expiration date, or any other share option after it has been created.

To edit a share:
1. Navigate to the Shares section in the sidebar.
2. Find the share you want to edit.
3. Click on the edit icon.
4. Modify the desired options.
5. Save your changes.

## Public Access

Shared links are accessible via the `/public/share/{hash}` URL, where `{hash}` is the unique identifier for the share.

### Downloading Files

To download files from a share, you can use the `/public/dl` endpoint with the `files` query parameter. The `files` parameter should be a `||`-separated list of file paths relative to the shared directory.

Example:
```
/public/dl/{hash}?files=file1.txt||folder/file2.pdf
```

### Password-Protected Downloads

For password-protected shares, you can use the token parameter to download files without entering the password each time:
```
/public/dl/{hash}?token={token}&files=file1.txt
```

## Share Expiration

By default, share links are permanent. However, you can set an expiration time in seconds, minutes, hours, or days. Once a share link expires, it can no longer be used to access the content.

Expired shares are automatically removed from the system during startup. If you want to keep an expired share in your list of shares (for example, to easily re-enable it later), you can enable the "Keep After Expiration" option when creating or editing the share.

## Share Types Use Cases

### Normal Share
Use this for standard file/folder sharing where users need to browse and download files. This is the most common share type.

### Upload Share
Perfect for collecting files from others without letting them see existing content. Examples:
- Collecting homework assignments
- Receiving resumes or applications
- Gathering photos from event participants
- Client file submissions

### Max Share
Extended share type with all features enabled. Use this when you need the most advanced sharing capabilities.

## Security Best Practices

1. **Use Password Protection** for sensitive content
2. **Set Expiration Dates** for temporary shares
3. **Limit Downloads** to prevent abuse
4. **Use Allowed Usernames** for controlled access within your organization
5. **Enable Per-User Download Limits** when sharing with multiple authenticated users
6. **Disable Anonymous Access** for internal company shares

## Examples

### Example 1: Time-Limited Public Share
- Set expiration to 7 days
- Enable quick download
- Set download limit to 100
- Keep after expiration enabled (to track how many times it was accessed)

### Example 2: Secure Client Delivery
- Password protected
- Allowed usernames: specific client users
- Disable file viewer (force download only)
- Download limit: 1 per user
- Per user download limit enabled

### Example 3: File Collection Point
- Share type: Upload
- Allow upload enabled
- Custom banner: "Please upload your files here"
- Custom title: "Project Submissions"
- No expiration

### Example 4: Branded Share
- Custom banner with company logo HTML
- Custom theme color matching the brand
- Custom favicon
- Custom title and description
- Hide share card for a cleaner look

