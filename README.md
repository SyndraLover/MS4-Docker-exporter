# MuseScore inside Docker 
**This Repository is only meant for Artists and Humans who appreciate Art by Artists.** 
See [Declaration](Declaration.md) for more.


## Webtop 
Musescore inside a browser fully hardware accelerated with file uploads and more.

[AMD/Intel](musescore_Webtop/docker-compose.yaml)

[Nvidia](musescore_Webtop/nvidia_docker-compose.yaml)

## Exporter
Takes a SHA256-Hash of every .mscz File in the import directory and only re-renders them to the export directory if changed. 
- Run as specific user (Recommended)
    ```sh
    docker run -it --rm --user 1000:1000 -v /dir/to/import:/app/import:ro -v /dir/to/export:/app/export -e MS4_PDF=True -e MS4_MP3=True -e MS4_MXL=True ghcr.io/syndralover/musescore4_exporter:latest
    ```

Change `--user uid:gid` find your uid and gid by running `id`, alternatively just use your username for both `--user username:username`
if u wish to render everything again. Delete MS4_Export.json in the export directory

## Known Issues
When Exporter is run as non root user, does not impact function
- You will get a 
    ```sh
     _XSERVTransmkdir: ERROR: euid != 0,directory /tmp/.X11-unix will not be created.
    ```

## License
[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)