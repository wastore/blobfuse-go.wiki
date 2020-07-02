# Blobfuse-Go

***

### Understanding FUSE
Fuse stands for **F**ilesystem in **USE**rspace. A filesystem in which data and metadata are provided by an ordinary userspace process.<br>
Typically consists of:
1. Fuse Kernel Module fuse.ko
2. User Space library
3. Mount utility (fusermount)
4. File System Driver Application: the process providing data and metadata

A FUSE filesystem driver is a program that listens on a socket for file operations and performs them. The FUSE library provides the communication with the socket and passes the requests on to your code. It accomplishes this by using a "callback" mechanism.

Two main difficulties in writing a file system.

1. large, complex API
2. file system lives in kernel space (hard to debug, easy to crash the machine)

FUSE fixes #1 by providing a simpler, more uniform API. For example, in FUSE all operations take a full, absolute path (a path is absolute if it starts with "/"). There is no notion of relative paths. FUSE fixes #2 by running your file system code in user space rather than in kernel space.

***

### Blobfuse
Blobfuse mounts Azure storage container as a directory in a virtual file system. It maintains perfect synchronization between the remote container and the local directory. Any file system call changing the state of the mounted directory also reflects the same change in the storage container.<br>
The current implementation uses old-style c fuse library libfuse and for interaction with Azure storage, it uses the CPP-lite SDK for azure. 

Implementation can be found [Here](https://github.com/Azure/azure-storage-fuse)<br>
Detailed Instruction can be found [Here](https://docs.microsoft.com/en-us/azure/storage/blobs/storage-how-to-mount-container-linux)

***

## Blobfuse-Go
This repo houses the Go implementation of the same use case as above.<br>
It uses [bazil](https://github.com/bazil/fuse) as user space FUSE library<br>
It uses [Azure-Storage-Blob-Go SDK](https://github.com/Azure/azure-storage-blob-go) for communication with the storage account
