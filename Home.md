# iRODS-Compare
`iRODS-Compare` is a command-line tool that compares data between local disks and iRODS (CyVerse DataStore).
It checks files out of sync using MD5 checksum and file size.

## Download pre-built binaries
`iRODS-Compare` can run on any OSes. We provide pre-built binaries for some OSes. If you cannot find one for your OS, you can build it from source code by yourself. In this case, please refer *Build from source* section.

Links for `iRODS-Compare` binaries `v0.1.1`:

For Linux:
- Intel 64Bit (amd64): [irods_compare_amd64_linux_v0.1.1.tar](https://github.com/cyverse/irods-compare/releases/download/v0.1.1/irods_compare_amd64_linux_v0.1.1.tar)
- Intel 32Bit (i386): [irods_compare_i386_linux_v0.1.1.tar](https://github.com/cyverse/irods-compare/releases/download/v0.1.1/irods_compare_i386_linux_v0.1.1.tar)
- ARM 64Bit: [irods_compare_arm64_linux_v0.1.1.tar](https://github.com/cyverse/irods-compare/releases/download/v0.1.1/irods_compare_arm64_linux_v0.1.1.tar)
- ARM 32Bit: [irods_compare_arm_linux_v0.1.1.tar](https://github.com/cyverse/irods-compare/releases/download/v0.1.1/irods_compare_arm_linux_v0.1.1.tar)

For Macos (OSX):
- Intel 64Bit (amd64): [irods_compare_amd64_darwin_v0.1.1.tar](https://github.com/cyverse/irods-compare/releases/download/v0.1.1/irods_compare_amd64_darwin_v0.1.1.tar)
- ARM 64Bit: [irods_compare_arm64_darwin_v0.1.1.tar](https://github.com/cyverse/irods-compare/releases/download/v0.1.1/irods_compare_arm64_darwin_v0.1.1.tar)

For Windows:
- Intel 64Bit (amd64): [irods_compare_amd64_windows_v0.1.1.tar](https://github.com/cyverse/irods-compare/releases/download/v0.1.1/irods_compare_amd64_windows_v0.1.1.tar)
- Intel 32Bit (i386): [irods_compare_i386_windows_v0.1.1.tar](https://github.com/cyverse/irods-compare/releases/download/v0.1.1/irods_compare_i386_windows_v0.1.1.tar)

To download via command-line, `curl` or `wget` can be used. For example, following command shows how to download Linux Intel 64Bit binary using `curl`.
```shell script
curl -L -o irods_compare_amd64_linux_v0.1.1.tar https://github.com/cyverse/irods-compare/releases/download/v0.1.1/irods_compare_amd64_linux_v0.1.1.tar
```

Then `untar` the downloaded file.
```shell script
tar xvf irods_compare_amd64_linux_v0.1.1.tar
```

You will get just a single file `irods-compare` (or `irods-compare.exe` for Windows).


## Build from source

### Prerequisite - Go
`iRODS-Compare` is written in `Go`. So `Go` is required to build. Note that once `iRODS-Compare` is built, it does not require `Go` for running.
To install `Go`, please refer [official installation guide](https://golang.org/doc/install).


### Prerequisite - Build essentials
To build, some common build essentials, such as `Make`, are required.

In Ubuntu,
```shell script
sudo apt-get install -y make
```

In CentOS,
```shell script
sudo yum install -y make
```

### Build
Clone the source repository using `git` or download the `zip` file of the source.

Clone the source repository using `git` and build.
```shell script
git clone https://github.com/cyverse/irods-compare
cd irods-compare
make build
```

Download the `zip` file of the source and build.
```shell script
curl -L -o irods-compare.zip https://github.com/cyverse/irods-compare/archive/refs/heads/main.zip
unzip irods-compare.zip
cd irods-compare-main
make build
```

After successful build, you will be able to find the binary in `bin` directory.