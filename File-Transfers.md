# Uploading

To transfer a file from your machine to a remote machine, use the command:

`transhift upload <peer> <password> <file>`

* `peer` - The IP address of the peer you want to connect to
* `password` - The password that you and the remote have agreed on
* `file` - The path to the file you would like to upload

# Downloading

To receive a file from a remote machine, use the command:

`transhift download <password>`

* `password` - The password that you and the remote have agreed on

**Options**

* `--destination <file>` - *(Optional)* Sets the destination of the downloaded file, e.g. `--destination path/to/file.txt`