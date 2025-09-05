FileBrowser Quantum has multiple levels of office file support. If you want to edit documents, that is supported but requires additional configuration and services.

By default:
- image preview support for certain files.
- basic docx and epub viewer

With office integration configured:
- a wider range of image preview file types
- full office editor and collaboration features.

The later requires an "onlyoffice" service running somewhere that you have access to.

## What Office files are supported for viewing?

The following office files can be opened, edited, saved, etc from inside filebrowser quantum:

### Word Processing Documents
```
.doc, .docm, .docx, .dot, .dotm, .dotx, .epub, .fb2, .fodt, .htm, .html, .mht, .mhtml,
.odt, .ott, .rtf, .stw, .sxw, .txt, .wps, .wpt, .xml
```

### Spreadsheet Documents
```
.csv, .et, .ett, .fods, .ods, .ots, .sxc, .xls, .xlsb, .xlsm, .xlsx, .xlt, .xltm, .xltx
```

### Presentation Documents
```
.dps, .dpt, .fodp, .odp, .otp, .pot, .potm, .potx, .pps, .ppsm, .ppsx, .ppt, .pptm, .pptx, .sxi
```

### Other Office-Related Formats
```
.djvu, .docxf, .oform, .oxps, .pdf, .xps
```

## Office documents with preview support

If you have only office running and the integration added, the preview support is the same as file support.

However, if you are using the main docker image without any only office integration, the following filetypes will get previews:

   - supported native document preview types:
     - ".pdf",  // PDF
     - ".xps",  // XPS
     - ".epub", // EPUB
     - ".mobi", // MOBI
     - ".fb2",  // FB2
     - ".cbz",  // CBZ
     - ".svg",  // SVG
     - ".txt",  // any text files
     - ".docx", // DOCX
     - ".ppt",  // PPT
     - ".pptx", // PPTX
     - ".xlsx", // excel XLSX
     - ".hwp",  // HWP
     - ".hwp",  // HWPX

## Additional features available

- ✅ Open and edit office documents
- ✅ Enable/Disable which files open in onlyoffice in user settings
- ✅ Create new files from the UI.
- ✅ Office document previews.
- (planned) Share individual or collections of office files for non-authenticated users.
- (planned) rich view-only document viewer without any onlyoffice integration required.

## How To enable these Office Features?

In order to use these office features, you need 2 things:

1. A running only office server that is accessible from both the server and client.
2. Update the config.yaml to add the integration with the url and jwt secret.

### Adding Open office integration for docker

> [!WARNING]
> Never expose an HTTP service like onlyoffice to the internet. Always secure with HTTPS if it is internet-facing.
> See [onlyoffice docs](https://helpcenter.onlyoffice.com/installation/groups-https-docker.aspx) for instructions.

If you are already using docker-compose, the easiest way to run with office support is to add the following next to filebrowser on your docker-compose.yaml

first, you'll need to generate an only office secret:

```
docker run -d -p 8080:80 --rm --name onlyoffice onlyoffice/documentserver
```

Wait for the service to come up after a few seconds, then run the following to get a secret

```
$ docker exec onlyoffice /var/www/onlyoffice/documentserver/npm/json -f /etc/onlyoffice/documentserver/local.json 'services.CoAuthoring.secret.session.string'
TevrjpRNMmKC0JxAwY7iZ2VXLrvG1gue << This is your secret!
```

Example docker-compose.yaml:

```
services:
  filebrowser: # your existing service
    volumes:
      - '/path/to/your/files:/srv'
      - './database:/home/filebrowser/database'
      - './config.yaml:/home/filebrowser/config.yaml'
    ports:
      - '80:80'
    image: gtstef/filebrowser
    restart: unless-stopped
  onlyoffice:
    image: onlyoffice/documentserver
    environment:
      JWT_SECRET: TevrjpRNMmKC0JxAwY7iZ2VXLrvG1gue # value from the above steps
    ports:
      - '8080:80' # note this is HTTP, insecure, do not expose to internet
```

With the above configuration you would have a filebrowser server running at port 80 and an onlyoffice server running at port 8080.

Now we need to update the configuration of file so filebrowser can talk to the only office server:

In your config.yaml:

```
server:
  sources:
    - path: "path/to/files"              # this is your file path, see configuration wiki
  #internalUrl: "http://192.168.1.100/"  # filebrowser internal URL (optional) Gives integrations local network address for faster communication.
integrations:
  office:
    url: "http://<your external IP or FQDN for OpenOffice service>:80"   # eg. a public internet IP/domain
    secret: TevrjpRNMmKC0JxAwY7iZ2VXLrvG1gue      # same secret from above
```

Ok - this is the tricky part, so be careful! The `integrations.office.url` needs to be externally accessible. `localhost` will not work! Also, if you plan to use office features from the Internet or external location, the office URL needs to be accessible from the internet.

So, remember the big HTTP warning? You can have this work on your local network or when connected to VPN... but to have your onlyoffice URL available from anywhere, you will need to change this to HTTPS using the guide provided by onlyoffice and expose it to the internet. But I recommend testing this with HTTP endpoint over a local network to make sure it works how you want, then you can update everything to HTTPS with some work.

Now when you do `docker compose up -d` to start both your services in the background, you should be able to open and edit office files in FileBrowser Quantum!

### Adding Open office integration without docker

You can use the docker steps above as a general guide, the process is almost the same. To have this working without docker, you just need to run only office community edition somewhere -- anywhere (could be on the internet), and get the `secret` and `url` and set it in the `config.yaml`.

See only office docs for more help : https://github.com/ONLYOFFICE/DocumentServer

## Troubleshooting

If you get an empty preview screen opening a document in FileBrowser Quantum, that likely means the URL was inaccessible or incorrectly set. This might happen if the only office service just started up and is not ready or if you're trying to access filebrowser quantum from some location where you don't have access to the only office URL, you can always try going to the only office URL you gave in your browser, you should see a welcome page!

If you set `internalUrl`, make sure it is both reachable and includes the base url prefix if you have that set as well.

By checking the onlyoffice server logs, you should see errors related to this if it is the issue.
# OnlyOffice Integration Troubleshooting Guide

## Configuration

### Required Settings

```yaml
integrations:
  onlyoffice:
    url: "http://onlyoffice-server:8000"  # OnlyOffice Document Server URL
    secret: "your-secret-key"             # Optional JWT secret for security
```

### Server Settings

```yaml
server:
  baseURL: "/filebrowser"                 # Base URL for external access
  internalUrl: "http://filebrowser:8080"  # Internal URL for OnlyOffice server communication
```

**Important**: `internalUrl` should be accessible from the OnlyOffice server. This is typically a Docker network internal address.

## Troubleshooting

### Common Issues

#### 1. OnlyOffice Integration Not Configured
**Error**: `only-office integration must be configured in settings`

**Solution**:
- Ensure `integrations.onlyoffice.url` is set in configuration
- Verify OnlyOffice server is running and accessible

#### 2. Missing Parameters
**Error**: `missing required parameters: source and path are required`

**Cause**: Frontend not sending required parameters

**Debug Steps**:
1. Check browser dev tools network tab
2. Verify URL parameters: `source` and `path` must be present
3. For shares, `hash` parameter should also be included

#### 3. Source Not Available
**Error**: `source X is not available for user Y`

**Cause**: User doesn't have access to the specified source

**Debug Steps**:
1. Check user permissions and scopes
2. Verify source name is correct
3. Check if source is properly configured

#### 4. File Not Found
**Error**: File info retrieval fails

**Debug Steps**:
1. Verify file exists at the specified path
2. Check file permissions
3. Ensure source index is available

#### 5. Document ID Generation Failed
**Error**: `failed to generate document ID`

**Cause**: OnlyOffice document key cache miss or index issues

**Debug Steps**:
1. Check if source index is healthy
2. Verify file path resolution
3. Look for cache-related issues in logs

#### 6. OnlyOffice Server Can't Download File
**Symptoms**: 
- OnlyOffice editor shows loading indefinitely
- OnlyOffice server logs show download failures

**Debug Steps**:
1. Check if `internalUrl` is configured correctly
2. Verify OnlyOffice server can reach FileBrowser on the internal URL
3. Check authentication token validity
4. Test download URL manually

#### 7. Document Save Failures
**Error**: Callback handler errors during save

**Debug Steps**:
1. Check user modify permissions
2. Verify file system write permissions
3. Check callback URL accessibility from OnlyOffice server
4. Look for network connectivity issues

### Debugging Tips

#### Enable OnlyOffice Debug Mode

The easiest way to troubleshoot OnlyOffice issues is to enable the built-in debug mode:

1. **Navigate to Profile Settings** → **File Viewer Options** → **Enable OnlyOffice Debug Mode**
2. **Toggle "Debug OnlyOffice Editor"** to ON
3. **Open any document** with OnlyOffice editor
4. **View the debug tooltip** that appears automatically

<img width="500" alt="image" src="https://github.com/user-attachments/assets/5c26b33d-1483-462f-8ad1-529cbbeac21d" />

The debug mode provides:
- **Real-time trace** of the integration process
- **Network flow analysis** showing communication between components  
- **Configuration details** including document URLs and callback URLs
- **Domain information** for download and callback endpoints
- **Specific error detection** with targeted troubleshooting advice
- **Connectivity testing** to the OnlyOffice Document Server

#### Debug Information Includes

**Basic Configuration:**
- OnlyOffice server URL and internal URL usage
- File source, path, and share information  
- Base URL and authentication context

**Network Flow:**
- Browser ↔ OnlyOffice server communication
- OnlyOffice → FileBrowser download URL (with domain)
- OnlyOffice → FileBrowser callback URL (with domain)

![officediagram](https://github.com/user-attachments/assets/dd22561d-c26e-4b20-9a84-18310596d625)

**Process Steps:**
- Configuration URL building and validation
- API request status and config retrieval
- OnlyOffice server connection status
- Document download progress  
- Editor initialization results
- Real-time error detection and classification

#### Key Log Messages to Look For

You can see some logs in the console that could help. First, open your browser console via developer options.

**Successful Config Generation**:
```
OnlyOffice config request: source=downloads, path=/doc.docx, isShare=false
OnlyOffice: built download URL=http://localhost:8080/api/raw?files=downloads%3A%3A%2Fdoc.docx&auth=token123
OnlyOffice: successfully generated config for file=doc.docx
```

**Successful Callback Processing**:
```
OnlyOffice callback: source=downloads, path=/doc.docx, isShare=false, status=2
OnlyOffice: successfully saved updated document for source=downloads, path=/path/to/doc.docx
```

#### Network Testing

Test download URL manually:
```bash
curl -H "Authorization: Bearer YOUR_TOKEN" "http://your-server/api/raw?files=source%3A%3Apath"
```

Test from OnlyOffice server perspective:
```bash
# From OnlyOffice server container/machine
curl "http://filebrowser:8080/api/raw?files=source%3A%3Apath&auth=token"
```

### Common Configuration Issues

#### 1. Docker Network Setup

If using Docker, ensure services can communicate:

```yaml
# docker-compose.yml
version: '3.8'
services:
  filebrowser:
    image: filebrowser/filebrowser
    container_name: filebrowser
    networks:
      - onlyoffice-network
    environment:
      - INTERNAL_URL=http://filebrowser:8080

  onlyoffice:
    image: onlyoffice/documentserver
    container_name: onlyoffice
    networks:
      - onlyoffice-network

networks:
  onlyoffice-network:
    driver: bridge
```

#### 2. Reverse Proxy Configuration

When using a reverse proxy, ensure proper headers:

```nginx
# nginx.conf
location /onlyoffice/ {
    proxy_pass http://onlyoffice:8000/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

## Status Codes Reference

### OnlyOffice Callback Status Codes
- `1`: Document being edited
- `2`: Document ready for saving (closed with changes)
- `3`: Document saving error
- `4`: Document closed without changes
- `6`: Document being edited, but force save requested
- `7`: Document error

### HTTP Response Codes
- `200`: Success
- `400`: Bad request (missing parameters, invalid format)
- `403`: Forbidden (no access to source, no modify permissions)
- `404`: Not found (file not found, document ID generation failed)
- `500`: Internal server error (configuration issues, system errors)

