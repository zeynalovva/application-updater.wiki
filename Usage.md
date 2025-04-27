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

```java
Client SFTPClient = new Client(localPathField.getText(), fileNameField.getText(), remotePathField.getText(),
                    ipAddressField.getText(), portField.getText(), usernameField.getText(), passwordField.getText(), ignoreItemList);
```

`localPathField` - is the path which the original and new version of the files are stored. `Client`- is going to scan the files and directories within the path.

`fileNameField` - is the custom name for the checksum file. Files and folders in the `localPathField` are scanned to obtain the checksum of each file; thereby, we supply a new name for the data-containing file.

`remotePathField` - is the path in which the new release of the application is going to be stored in the server so that it can be downloaded. Note: The client uses the SFTP protocol to safely transfer the data to a server; make sure that SFTP is configured.

`ipAddressField` - as it was explained in the previous text, the library uses the SFTP protocol, so the IP address is supplied to `Client`.

`portField`, `usernameField`, `passwordField` - the port, username, and the password for the SFTP connection.

`ignoreItemList` - is a `Map` in which the path is stored as a key, and the type of the path, whether it is a directory or a file is kept as a value which are going to be ignored in the process of updating. Here is an example:

```json
"/home/zeynalovv/Desktop/BI4L/test.cpp": "F"
"/home/zeynalovv/Desktop/BI4L/src/": "D"
```

After it got initialized, the connection ought to be started

```java
SFTPClient.start();
```

Note: `start()` throws `IOException, NoSuchAlgorithmException, SftpException, JSchException`


***

![](https://github.com/zeynalovva/application-updater/blob/master/sources/client_class.svg)

Once a new object has been initialized via the `Client` constructor, it will be in a usable state. However, let's have a look what happens under the hood.

### Methods and attributes


`start` - is a method in which all processes occur. 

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
Subsequently, `parser()` is called.



