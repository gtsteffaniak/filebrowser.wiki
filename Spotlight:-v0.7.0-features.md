# What's new in v0.7.0?

This release contains a ton of great improvements. Here is a list showcasing some of the feature additions.

## New Preview types

The preview functionality has been reworked to allow new filetypes. In the future it can be easily extended to other file types as well. For this release, there are two new additions which require integrations to use:

1. video preview images -- requires media integration (ffmpeg) or the media docker image.
2. office file previews -- requires office integration.

### Pop-up Previews

![popuppreview](https://github.com/user-attachments/assets/40350238-4046-4b1c-80db-bb38f10ddd3b)

### Breadcrumb style change

![breadcrumbs](https://github.com/user-attachments/assets/270d0dd3-5aa0-42f5-9340-2f81508a28cf)

### Sidebar Updates With Live Sources

![live sources](https://github.com/user-attachments/assets/e5ed764c-e8b7-423c-8a67-a28f9be5b4d8)

### New Mobile-Friendly Toggles

![toggles](https://github.com/user-attachments/assets/2e2ea59a-dd1f-49fb-ab4e-1bd8cdce4081)

### Animated Multi-Button

![toggle](https://github.com/user-attachments/assets/bd191047-a514-4bbf-909e-f2fe2c2035d6)

### Smart Scrollbar

![scrollbar](https://github.com/user-attachments/assets/f1892873-5bcb-46fc-bc56-7732f8849328)

## OpenID Connect (OIDC) Authentication Support

With only OpenID Connect enabled, the user will be redirected automatically to the OIDC login. If someone tries to go to the `/login` page on filebrowser, they will see:
![image](https://github.com/user-attachments/assets/9c728ab0-dfc9-4ec9-b4d1-d0d6461a324f)

If Password is also enabled, a user will see this login screen when unauthenticated:

<img width="277" alt="image" src="https://github.com/user-attachments/assets/3f16eb47-e2be-4b2e-bdc6-001d0e4d1225" />

The login process looks like this:

![oidc](https://github.com/user-attachments/assets/5fac1b15-2ec9-4766-9330-8ef134791105)

Users in settings will show the login type for the user as well:

![image](https://github.com/user-attachments/assets/59e9d49f-548b-4d18-b895-fe674c1155d9)
