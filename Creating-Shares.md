# File Browser Sharing

> [!NOTE]
> requires version v0.8.0 or higher

This document explains how to create and manage shareable links in File Browser.

## How Sharing Works

You can create public links to files and directories. These links can be customized with various options to control access and presentation.

## Share Options

When creating or editing a share link, you can configure the following options:

### Access Control
-   **Password Protection:** Set a password to restrict access to the share.
-   **Expiration Time:** Set the link to expire after a certain number of seconds, minutes, hours, or days.
-   **Download Limit:** Limit the number of times the content can be downloaded.
-   **Disable Anonymous Access:** Require users to be logged in to access the share.
-   **Allowed Usernames:** Specify a list of usernames that are allowed to access the share. This is useful for restricting access to specific users.

### File Operations
-   **Allow Upload:** Enable users to upload files to the shared directory.
-   **Disable File Viewer:** Prevent users from viewing files directly in the browser. They will only be able to download them.
-   **Quick Download:** Enable quick download functionality for shared files.

### Interface Customization
-   **Share Theme:** Choose a specific theme for the share page.
-   **Theme Color:** The primary color that will be used when viewing the share.
-   **Banner:** Custom banner text or HTML to display on the share page.
-   **Title:** Custom title for the share page. (including html title)
-   **Description:** Custom description for the share page. (including link metadata description)
-   **Favicon:** Custom favicon for the share page.
-   **View Mode:** Set the default view mode for the shared content (e.g., list, mosaic).

### Interface Options
-   **Hide Navigation Buttons:** Hide navigation buttons on the share page.
-   **Disable Sidebar:** Remove the sidebar from the share page interface.
-   **Disable Share Card:** Hide the share information card on the share page.

### Performance & Display
-   **Disable Thumbnails:** Do not generate image thumbnails for the shared files.
-   **Max Bandwidth:** Limit the bandwidth (in bytes) for downloading the shared content.

### Management
-   **Keep After Expiration:** By default, expired links are deleted. Enable this option to keep the share link in your list even after it has expired.

## How to Create a Share

1.  Navigate to the file or directory you want to share.
2.  Click on the "Share" button.
3.  Configure the desired options in the share dialog.
4.  Click "Create" to generate the share link.

## Editing Shares

Share links can be edited after they are created. Users can edit their own share links, and administrators have the ability to edit any share link on the system. This allows you to change the password, expiration date, or any other share option after it has been created.

## Public Access

Shared links are accessible via the `/public/share/{hash}` URL, where `{hash}` is the unique identifier for the share.

### Downloading Files

To download files from a share, you can use the `/public/dl` endpoint with the `files` query parameter. The `files` parameter should be a `||`-separated list of file paths relative to the shared directory.

## Share Expiration

By default, share links are permanent. However, you can set an expiration time in seconds, minutes, hours, or days. Once a share link expires, it can no longer be used to access the content.

Expired shares are automatically removed from the system during startup. If you want to keep an expired share in your list of shares (for example, to easily re-enable it later), you can enable the "Keep After Expiration" option when creating or editing the share.