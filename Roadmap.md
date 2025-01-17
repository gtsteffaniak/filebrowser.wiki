
## Upcoming releases, ordered by priority:
  - More file type previews (possibly optional via integrations): 
    - more image previews: raw image, photoshop, vector
    - office previews via onlyoffice integration
    - support 3d files previews

  - Introduce jobs as replacements to runners.
    - Add Job status to the sidebar
    - index status.
    - Job-status from users
    - upload status
  - Opentelemetry metrics
    - user access,
    - file access
    - download count
    - last login
  - more sign-in support
    - LDAP
    - 2FA
    - SSO

## Available for Stable release (v1.0.0) - Planned 2025:
  - Support for multiple filesystem sources https://github.com/filebrowser/filebrowser/issues/2514
  - Onboarding process to add sources and configure them on the first run.
  - tags support
  - Once under the hood changes for things like multiple sources, jobs support, etc
  - More robust backend and frontend testing


## Unplanned feature possibilities:
  - Add tools to the sidebar
    - duplicate file detector.
    - bulk rename https://github.com/filebrowser/filebrowser/issues/2473
  - support more source types such as minio, s3, and backblaze sources https://github.com/filebrowser/filebrowser/issues/2544
  - Activity Log
  - Comments support
  - Trash Support
  - starred/pinned files
  - Event-based notifications