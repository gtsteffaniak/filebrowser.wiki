## Getting started

> [!NOTE]
> See [full config example](https://github.com/gtsteffaniak/filebrowser/wiki/Full-Config-Example). I recommend only configuring the settings you need.

To try out using docker run:

1. This will run with default config and no persistent db  -- just to try it out.  You can log in with `admin/admin`:

```
docker run -it -v /path/to/folder:/srv -v $(pwd)/config.yaml:/home/filebrowser/config.yaml -p 80:80 gtstef/filebrowser
```

or, optionally, as a non-root filebrowser user:

> [!NOTE]
> docker images are found at `gtstef/filebrowser` and `ghcr.io/gtsteffaniak/filebrowser` -- use `beta`, `stable` tags. Avoid all `dev` tags, which have changes that could alter your database.

```
docker run -u filebrowser -it -v $(pwd)/config.yaml:/home/filebrowser/config.yaml -v /path/to/folder:/srv -p 80:80 gtstef/filebrowser
```

> [!WARNING]
> When running as `non-root` or `filebrowser` make sure you either specify a `server.cacheDir` that points to a directory the user has permission to (creating one beforehand if necessary). By default the filebrowser attempts to create `tmp` directory in current directory.

```
docker run -u filebrowser -it -v $(pwd)/config.yaml:/home/filebrowser/config.yaml -v /path/to/folder:/srv -p 80:80 gtstef/filebrowser
```

2. I recommend using docker-compose if you want to run with a persistent database:

example `docker-compose.yaml`:

  - with local storage
```
services:
  filebrowser:
    volumes:
      - '/path/to/folder:/folder'
      # optional if you want db to persist - configure a path under "database" dir in config file.
      - 'database:/home/filebrowser/database'
      - 'config.yaml:/home/filebrowser/config.yaml'
      # optional mount a temp directory to use. Generally, there is no need for this unless your user is not root or filebrowser.
      # - './tmp/:/home/filebrowser/tmp/'
    ports:
      - '80:80'
    image: gtstef/filebrowser
    # optionally run as non-root filebrowser user
    #user: filebrowser
    restart: always
```

  - with network share

```
services:
  filebrowser:
    volumes:
      - 'share:/share'
      # optional if you want db to persist - configure a path under "database" dir in config file.
      - './database:/home/filebrowser/database'
      - './config.yaml:/home/filebrowser/config.yaml'
    ports:
      - '80:80'
    image: gtstef/filebrowser
    restart: always
volumes:
  share:
    driver_opts:
      type: cifs
      o: "username=admin,password=password,rw" # enter valid info here
      device: "//192.168.1.100/share/"         # enter valid info here

```

Alternatively, you could download your binary from [releases](https://github.com/gtsteffaniak/filebrowser/releases) and run with your custom config file:

```
./filebrowser -c <config.yaml or other /path/to/config.yaml>
```

> [!NOTE]
> You can also specify secrets and config file path via [Environment Variables](https://github.com/gtsteffaniak/filebrowser/wiki/Environment-Variables).

```
frontend:
  name: "Your custom name"
  disableDefaultLinks: true
  externalLinks:
    - text: "Your custom link text"
      url: "https://example.com"
      title: "hover over me text"
```

## Example Auth config:

`auth.method` is no longer used. instead, you can configure multiple auth methods via `auth.methods`:

```
auth:
  signup: false
  methods:
    noauth: false
    password:
      enabled: true
      minLength: 7  # set min password length requirement -- defaults to 5 if unset
    proxy:
      enabled: true
      header: "proxy-user"  # header which should container username
      createUser: true      # automatically creates user with default user properties
```

By default, the only configured Auth method will be `password` if not configured.

More Auth methods are planned for future releases, so this change allows for the flexibility to add multiple login methods.

## Source config:

Two source config:

```
server:
  port: 80
  sources:
    - path: "/path/to/source1" # defaults with name "source1"
    - path: "/path/to/source2" # defaults with name "source2"
```

### default source configuration

There are 3 `defaults` to consider when configuring a source:

1. What users get access to the source by default? This is configured via `defaultEnabled` config. There is **always** 1 source minimum configured for a user. You can specify exactly which one if you specify this, otherwise, the first source in the list will be considered `defaultEnabled: true`.
2. What is the default user scope for a source? This is configured via `defaultUserScope` config. This is the default scope a user gets when a new user is created and the scopes aren't specified. However, when creating a user via the UI, you must define scopes, which mostly apply to API and CLI user creation.
3. Should a user directory be automatically created? This is configured via the `createUserDir` config. The default is `false`; it needs to be set to `true` to automatically happen on user creation. When `true`, the defaultUserScope is the base directory.
   - if you change sources, the new source will create user directories in the scope given on startup if they don't exist.
   - the user scope gets modified to be the username directory for non-admin users. Admin users still get a directory created, but always get root scope.

Here is an example config for defaults, where source2 is the only default a user gets with a scope in a subfolder.

```
server:
  sources:
    - path: "/path/to/source1"
    - path: "/path/to/source2"
      config:
        defaultUserScope: "/subfolder" # include leading slash
        defaultEnabled: true
        createUserDir: true           # "/subfolder/username" directory will be created
```

## Example advanced source config:


with advanced config:

```
server:
  port: 80
  sources:
    - name: "mysource" # optional, otherwise the source gets named the folder name
      path: "/mnt/folder"
      config: # config is totally optional, defaults applied if not configured
        exclude:
          files:
            - "/myfile.txt" # for example, corresponds to "/mnt/folder/myfile.txt"
            - "/subfolder/another.txt"
          folders:
            - "/subfolder/ignoreMe"
          fileEndsWith:
            - ".zip" # excludes any files that end with ".zip"
            - ".tar.gz"
            - "-hidden.jpg"
```

## About each configuration

### Server configuration 

- `numImageProcessors`: This is the number of image processors available. Default: `4`
- `socket`: This is the socket configuration.
- `tlsKey`: This is the TLS key configuration.
- `tlsCert`: This is the TLS certificate configuration.
- `enableThumbnails`: This boolean value determines whether thumbnails are enabled on ui. Default: `true`
- `resizePreview`: This boolean value determines whether preview resizing is enabled. Default: `false`
- `port`: This is the port number on which the server is running. Default: `80`
- `baseURL`: This is the base URL for the server. Default: `""`
- `database`: This is the database file path + filename that will be created if it does not already exist. If it exists, it will use the existing file. Default `database.db`
- `CreateUserDir`: Boolean to create a user directory on user creation. Path will be `<scope>/<cleaned username>` and the scope will be modified to that specific directory instead of the parent directory. Default: `false`
- `UserHomeBasePath`: String to define the user home directory base path. Default: `""`
- `externalUrl`: String to define a domain and `baseURL` for shared links to use. Example `https://mydomain.com/`. If you have a baseUrl set as "/filebrowser", you'll want to include that on the external URL `https://mydomain.com/filebrowser`. Default: `""`
- `internalUrl`: String to define a domain and potentially additional `baseURL` for internal integrations to use instead for faster communication. Example "https://192.168.1.100/". Default: `""`
- `cacheDir`: If path is defined here, that directory will be used to store file cache.
- `sources`: list of sources to use, if nothing is provided it defaults to the current running directory. See example [configuration](#example-advanced-source-config) above.
- `maxArchiveSize`: the max combined total size of all files before compressing in GB. This prevents users from crashing the server by creating enormous archives that could exceed the available storage space. Default: `50`

### Auth configuration settings

- `recaptcha`:
  - `host`: This is the host for reCAPTCHA.
  - `key`: This is the reCAPTCHA key.
  - `secret`: This is the reCAPTCHA secret.
- `signup`: This boolean value indicates whether user signup is enabled on the login page. NOTE: Be mindful of `userDefaults` settings if enabled. Default: `false`
- `adminUsername`: This is the username of the admin user. Default: `admin`
- `adminPassword`: This is the password of the admin user. Default: `admin`
- `tokenExpirationHours`: this is the time in hours that the web token expires and needs renewing. Does not apply to API tokens. Default: `2`
- `methods`: see [Example auth config](#Example-Auth-config) for method configuration help.

### Frontend configuration settings

- `name`: This is the name of the frontend.
- `disableExternal`: This boolean value determines whether external access is disabled.
- `disableUsedPercentage`: This boolean value determines whether the used percentage is disabled or not.
- `theme`: This is the theme configuration.
- `color`: This is the color configuration.

### UserDefaults configuration settings

- `darkMode`: Determines whether dark mode is enabled for the user (`true` or `false`)
- `settingsAllowed`: Determines whether settings page is enabled for the user (`true` or `false`)
- `locale`: String locale configuration. Default: `en`
- `viewMode`: This is the view mode configuration. Possible values: `normal`, `compact`, `list`, and `gallery`. default: `normal`
- `singleClick`: This boolean value determines whether single-click is enabled. (`true` or `false`)
- `permissions`:
  - `admin`: This boolean value determines whether admin permissions are granted.
  - `modify`: This boolean value determines whether modify permissions are granted.
  - `share`: This boolean value determines whether share permissions are granted.
  - `api`: Ability to create and manage API keys.
- `showHidden`: true/false value. Defaults to false and can be updated in the user settings. Windows hidden file properties are only supported when running the windows executable, because it relies on windows system calls.
- `dateFormat`: This boolean value determines whether date formatting is enabled. (`true` or `false`)
- `gallerySize`: integer from 0-9 indicating smaller to larger gallery size. Defaults to 3.
- `ThemeColor`: user specified theme color, defaults to `blue`, can also be `red`,`green`,`violet`,`yellow` or `orange`
- `quickDownload`: Always show the download button on files/folders in the listing view. Default: `false`
- `disableOnlyOfficeExt`: A string of extensions to default disable onlyoffice editor for (using regular editor instead). Default: `".txt .csv .html"`

#### Default Scopes configuration

User default scopes are configured on the source, see [advanced scope configuration](#default-source-configuration)