# Try it out

How to try out filebrowser -- no persistent database

### with docker
To try out using docker run, (changes will not be saved on exit):
1. This will run with default config and no persistent db  -- just to try it out.  You can log in with `admin/admin`:

```
docker run -it -v /path/to/your/folder/to/use:/srv -p 80:80 gtstef/filebrowser
```

### without docker

Go to [releases](https://github.com/gtsteffaniak/filebrowser/releases) and download the executable that matches your platform.

> [!NOTE]
> You may need to enable executable permissions first. And platforms like macos will block and require allowing in **security & privacy** settings 
> <img width="500" src="https://github.com/user-attachments/assets/18748696-dd85-4bed-96cb-a4db8bfcec96" title="Example Macos">

By default, without a config file, you can execute the program (via running `.\filebrowser.exe -c config.yaml` on windows or `./filebrowser -c config.yaml` on other platforms).

### What next?

Ready to configure Filebrowser more? see configuration wiki.
