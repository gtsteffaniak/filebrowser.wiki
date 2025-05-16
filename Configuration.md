## Getting started

> [!NOTE]
> See [full config example](https://github.com/gtsteffaniak/filebrowser/wiki/Full-Config-Example). I recommend only configuring the settings you need.

To try out using docker run, (changes will not be saved on exit):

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

Then, make sure to mount a modified config file that points to the database file you want to use:

```
server:
  port: 80
  database: "database/database.db" # placing in the database directory so it shows up on the host with that volume mounted in `docker-compose.yaml`.
  sources:
    - path: /folder # corresponds to the folder mounted above in docker-compose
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

### Example Media integration

```
integrations:
  media:
    ffmpegPath: "/usr/local/bin" # wherever you have both ffmpeg and ffprobe installed at
```

## Example OpenID Connect configuration (OIDC)

```
auth:
  methods:
    password:
      enabled: false # set to false if you only want to allow OIDC
    oidc:
      enabled: true
      clientId: "vyBrzOmcrU3OokiWEZoObdGBscw0eYPNJauBtOJr"
      clientSecret: "gIMKbkEcckUhlGrnE2Vxi8eZhEcfxQqfwFgM0ATzk4DciHGrW2YRtQfqcpRTsmzrxEETkKvZ8yeK3sfoXnUV1IQTzqK7wxw3lEMtmeXi5clj0h7nH1rVGFq2Q3HL8zUe"
      issuerUrl: http://localhost/application/
      scopes: "email openid profile"
```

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
   - the user scope gets modified to be the username sub directory.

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

#### Default Scopes configuration

User default scopes are configured on the source, see [advanced scope configuration](#default-source-configuration)