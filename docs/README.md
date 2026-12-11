# Your own online documentation using Hugo

The `docs` directory includes sources to build a documentation website using Hugo. By adding your own files you can customise the website.

The template includes a documentation on how to use Hugo and how to add your own content.

## Installing Hugo (Linux)

Hugo can be installed via Snap:

    sudo snap install hugo

## Installing Hugo (Windows)

On windows precompiled versions of Hugo can be installed via Winget:

    winget install -e --id Hugo.Hugo

## Using Hugo

When pushing changes to GitHub, the documentation is automatically built and deployed.

When working locally on a computer, the documentation can be built manually. For this go into the docs directory and execute the build.

    cd ./docs
    hugo server

The resulting output will include a local address that can be opened in any browser.

```
Built in 85 ms
Environment: "development"
Serving pages from disk
Running in Fast Render Mode. For full rebuilds on change: hugo server --disableFastRender
Web Server is available at **http://localhost:1313/** (bind address 127.0.0.1) 
Press Ctrl+C to stop
```

As long as the server command keeps running and is not terminated (e.g. by Ctrl+C), the local documentation website will update live with any changes.