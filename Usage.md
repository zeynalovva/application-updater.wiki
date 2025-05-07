This is the documentation for BI4L 1.0 and above.

***

# Static Imports

* `com.zeynalovv.BI4L.*`

# Dependecies

* [Jackson Core](https://github.com/FasterXML/jackson-core)
* [JSch](https://github.com/mwiede/jsch)

# Usage Examples

## Initializing 

As the library includes 2 seperate parts - the one that is used by the publisher which we call it Client later on, and the one is used by the user - let's get started with

### Client

![]()
<img src="https://github.com/zeynalovva/application-updater/blob/master/resources/client_class.svg" width="600" height="600" alt="SVG Image">


### Instantiate

```java
Client SFTPClient = new Client(localPathField.getText(), fileNameField.getText(), remotePathField.getText(),
                    ipAddressField.getText(), portField.getText(), usernameField.getText(), passwordField.getText(), ignoreItemList);
```

### Configuration Fields

*   `localPathField` - The local directory path that the `Client` will scan. This path contains the files and subdirectories representing the version of the application to be analyzed or potentially updated.

*   `fileNameField` - The desired filename for the generated checksum file. This file will store the calculated checksums and other metadata for all relevant files and directories found within the `localPathField`.

*   `remotePathField` - The destination directory path on the remote server where the generated checksum file (and potentially other release artifacts) will be uploaded via SFTP. Client applications typically download update information from this location. _Note:_ The client library uses the SFTP protocol for secure file transfers. Ensure the target server is configured to accept SFTP connections on the specified port and credentials.

*   `ipAddressField` - The IP address of the remote SFTP server to which the `Client` will connect to upload the update information.

*   `portField` - The port number the SFTP server is listening on (typically 22).

*   `usernameField` -  The username for SFTP authentication.

*   `passwordField` - The password corresponding to the `usernameField` for SFTP authentication.

*   `ignoreItemList`
    *   A `Map` used to specify files or directories that should be excluded from the scanning and checksum generation process.
    *   **Key**: A `String` representing the relative path of the item to ignore (relative to `localPathField`). Use `/` as a path separator. For directories, ensure the path ends with `/`.
    *   **Value**: A `String` indicating the type of the item: `"F"` for a file, `"D"` for a directory.
    *   _Example:_ To ignore the file `test.cpp` inside the `BI4L` directory and the entire `src` directory within `BI4L`:
        ```json
        {
          "BI4L/test.cpp": "F",
          "BI4L/src/": "D"
        }
        ```
***

### Methods and attributes


#### Start

```java
public void start() throws IOException, NoSuchAlgorithmException, SftpException, JSchException {}
```

First, we scan the `localPath`, which contains the path to the new, unreleased application version on the developer's computer. During this scan, the absolute paths of all files are recorded. Concurrently, all directories within `localPath` are scanned, but only their relative paths are obtained. This distinction is made because while we compute hash values (checksums) for files, this process is not applicable to directories.

```java
this.absoluteFile = this.scanPath(localPath).files();
this.relativeDir = relativize(this.scanPath(localPath).directories());
```
Finally, the checksum for each file is calculated and stored in a `HashMap`, using the file's relative path as the value and the checksum as the key.
```java
hashTable = new HashMap<>();

for(Path x : absoluteFile){
    hashTable.put(hashOf(x), String.valueOf(localPath.relativize(x)));
}
```

#### Parser

```java
public void parser() throws IOException {}
```

Several `ObjectNode` is created for putting the data into a JSON file:

```java
ObjectNode files = json.createObjectNode();
ObjectNode folders = json.createObjectNode();
ObjectNode translated = json.createObjectNode();
ObjectNode ignoreList = json.createObjectNode();
```

*    `files`: This variable holds the Map (named `hashTable`) which stores file hashes mapped to their relative paths.

*    `folders`: This variable contains relative paths, each associated with its type ('D' for directory or 'F' for file).

*   `translated` - A data structure (node) similar in structure to `files`. However, because URLs have restrictions on allowed characters (e.g., spaces), the relative paths stored as keys in this node are percent-encoded to be URL-safe.

*   `ignoreList` - An `ObjectNode` representation derived from the `ignoreItemList` map.
    *   **Key**: The relative path (String) of an item to be ignored.
    *   **Value**: The type of the ignored item (String: 'D' for directory, 'F' for file).

*   **Final Output Generation** - Ultimately, the data from various nodes (including `translated`, `ignoreList`, `files`, and `folders`) are merged into a final `ObjectNode`. This merged node is then serialized and written to the checksum JSON file.

#### Uploader (method)

```java
Uploader uploader = new Uploader(ipAddress, port, username, password, remotePath);

uploader.openConnection();
```

Constructs the `Uploader` and initiates the connection.

```java
for(String i : relativeDir){
    if(uploader.createFolder(i))
        System.out.println("Created: " + i);
}
```

Creates necesarry folders in the remote server's folder.


```java
for (Path i : absoluteFile) {
     String filePath = String.valueOf(i);
     String serverPath = String.valueOf(remotePath.resolve(localPath.relativize(i)));
     System.out.println("Uploading: " + filePath + " - to - " + serverPath);
     uploader.uploadFile(filePath, serverPath);
}
```

Uploads all the files to the server.

```java
uploader.close();
```

#### Relativize

```java
public List<String> relativize(List<Path> absolutePath){}
```

Relativizes all the given paths and returns it as a `List`.

#### Direcotries

```java
public List<Path> directories(){}
```

Filters only directories out of all paths and returns it as a `List`.

#### Files

```java
public List<Path> files(){}
```

Filters only files out of all paths and returns it as a `List`.


#### ScanPath

```java
public Client scanPath(Path path) throws IOException {}
```

Scans the path and returns it as `Client` so that it can be used in the method chaning.

#### URLencoding

```java
public String URLEncoding(char[] filePath){}
```

Encodes the path into percent encoding.


### Uploader

![](https://github.com/zeynalovva/application-updater/blob/master/resources/uploader_class.svg)

### Instantiate

```java
Uploader uploader = new Uploader(ipAddress, port, username, password, remotePath);
```

### Configuration Fields

*   `ipAddress` - The IPv4 address or hostname of the SFTP server (e.g., `192.168.1.100` or `sftp.example.com`).

*   `port` - The port number on which the SFTP server is listening. The default port for SFTP is typically `22`.

*   `username` - The username required for authentication with the SFTP server.

*   `password` - The password associated with the provided `username` for SFTP authentication.

*   `remotePath` - The absolute path on the SFTP server that will serve as the base directory for file and folder operations (e.g., `/uploads/`, `data/files/`). Ensure this path exists and the specified user has the necessary permissions.

### Methods and attributes

#### openConnection

```java
public void openConnection() throws JSchException {}
```

This method establishes an SFTP tunnel using the provided connection properties (e.g., host, port, username, password).

#### uploadFile

```java
public void uploadFile(String localFile, String remoteFile) throws SftpException {}
```

The method uploads the file located in `localFile` to `remoteFile`.

#### createFolder

```java
public boolean createFolder(String directoryPath) throws SftpException {}
```

This method creates directories on the remote server and handles instances where they already exist without error.


#### close

```java
public void close(){}
```

Closes the established connection.