# Software Requirements Specification for Project rust-vfs

# 1. Authors

Сапронов Евгений, Батяев Кирилл, Шадрин Семён, Ярославцев Илья 

# 2. Introduction

The project is a standalone prototype of a virtual file system written in Rust, intended for subsequent integration into the [wb26-kernel-prototype](https://github.com/ylab-nsu/wb26-kernel-prototype) kernel.

The VFS provides a unified interface for working with files and directories. The first version follows an approach similar to ESP-IDF: file system implementations are registered with path prefixes, and the VFS selects the appropriate implementation and forwards operations to it.

For example, if a file system is registered with the prefix /init, a request to open /init/config.txt is forwarded to that implementation as a request to open /config.txt. Subsequent read and close operations are forwarded to the implementation that opened the file.

A file system backed by an archive loaded into memory will be used to demonstrate the system.

The MVP supports:

- initializing a file system from an archive in memory;
- looking up objects by path and listing directory contents;
- retrieving the type and size of a file system object;
- opening, reading, and closing files;
- demonstrating operation with an archive-backed file system.

# 3. Glossary

**VFS** — A subsystem that provides a common interface for accessing file system objects regardless of how their data is stored.

**Path prefix** — The path under which a file system is registered, such as `/init`.

**File system object** — An object accessible through the VFS, such as a regular file or directory.

**Directory** — An object that associates the names of its entries with file system objects.

# 4. Actors

## Initialization Program

**Role:** Prepares the standalone environment and passes it to the VFS.

**Goal:** Create a configured VFS instance that is available to clients.

**Responsibilities:**

- register file system instances;
- select their registration prefixes;
- pass the implementations to the VFS.

## VFS Client

**Role:** Uses the public VFS interface. In the MVP, the client is a demonstration program.

**Goal:** Access files and directories independently of the underlying data storage method.

**Responsibilities:**

- provide paths for opening files, listing directories, and retrieving metadata;
- provide buffers for reading;
- use the returned file descriptors;
- close files after use.

## File System Implementation

**Role:** A supporting component that handles requests forwarded by the VFS.

**Goal:** Make its files and directories available through a common interface.

**Responsibilities:**

- locate objects by their paths within the file system;
- return directory contents and metadata;
- open files;
- perform read and close operations;
- report errors in a consistent format.

# 5. Functional Requirements

## 5.1. Use Cases for the Initialization Program

### 5.1.1. Registering a File System

**Actors:** Initialization program.

**Goals:** Make a prepared file system accessible for the VFS.

**Precondition:** A file system instance has been registered and supports the required operations.

**Trigger condition:** The registration operation is called.

**Main success scenario:**

1. The program passes a file system  and a prefix to the VFS.
2. The VFS validates the prefix.
3. The VFS checks that no file system is already registered with the same prefix.
4. The VFS stores the association between the prefix and the file system.
5. The program receives confirmation of successful registration.

**Alternative scenario "Invalid prefix":**

1. The prefix does not comply with the path rules.
2. The VFS returns an error.
3. The registry remains unchanged.

**Alternative scenario "Prefix already in use":**

1. The VFS detects an existing registration with the same prefix.
2. It returns an error while preserving the existing registration.

## 5.2. Use Cases for the VFS Client

### 5.2.1. Listing a Directory

**Actors:** VFS client, file system implementation.

**Goals:**

- Client — obtain a list of the directory’s immediate entries.
- Implementation — provide the entries of the specified directory.

**Precondition:** The corresponding file system is registered.

**Main success scenario:**

1. The client provides the absolute path of a directory.
2. The VFS selects a file system based on the path prefix.
3. The VFS forwards the path within that file system to the implementation.
4. The implementation locates the directory and returns its entries.
5. The client receives the names and types of the directory’s immediate entries.

**Alternative scenario "Empty directory":**

1. The client receives an empty list without an error.

**Alternative scenario "Object does not exist or is not a directory":**

1. The implementation returns the corresponding error.
2. The VFS forwards the error to the client.

### 5.2.2. Opening a File

**Actors:** VFS client, file system implementation.

**Goals:**

- Client — obtain a file descriptor for reading.
- Implementation — prepare the file for reading.

**Main success scenario:**

1. The client provides the absolute path of a file.
2. The VFS selects a file system.
3. The VFS forwards an open request using the path within that file system.
4. The implementation opens the regular file for reading.
5. The VFS creates a descriptor associated with the opened file.
6. The client receives the descriptor. The initial read position is zero.

**Alternative scenario "File does not exist":**

1. The implementation returns a file-not-found error.
2. The VFS does not create a descriptor and forwards the error to the client.

**Alternative scenario "Path refers to a directory":**

1. The system returns an error indicating an inappropriate object type.

### 5.2.3. Reading a File

**Actors:** VFS client, file system implementation.

**Goals:**

- Client — obtain the next portion of the file’s contents.
- Implementation — read data from the current position.

**Precondition:** The file is open, and the descriptor is valid.

**Main success scenario:**

1. The client provides a descriptor and a mutable buffer.
2. The VFS identifies the opened file associated with the descriptor.
3. The VFS forwards the read request to the corresponding implementation.
4. The implementation writes data from the current position into the buffer without exceeding its capacity.
5. The read position advances by the number of bytes read.
6. The client receives the number of bytes read.

**Alternative scenario "Remaining file data is smaller than the buffer":**

1. The implementation writes the remaining data into the beginning of the buffer.
2. It returns the actual number of bytes read.
3. The rest of the buffer remains unchanged.

**Alternative scenario “End of file reached":**

1. The operation returns `0`.
2. The buffer and read position remain unchanged.

**Alternative scenario “Empty buffer":**

1. The operation returns '0' without changing the read position.

**Alternative scenario "Invalid descriptor or read error”:**

1. The operation returns the corresponding error.

# 6. Non-functional Requirements

## Environment

1. The implementation language is Rust.
2. The MVP must run as a standalone program without the kernel.
3. The demonstration program, archive loading from disk, and tests may use 'std'.

## Reliability

1. The VFS will correctly check for valid paths and available files, and will return corresponding errors.

## Extensibility

1. A new file system must be connectable by implementing the common interface and registering a prefix, without modifying VFS routing.
2. The VFS code must be separated from the demonstration program and archive-loading utilities.
3. Architecture must allow future support for asynchronous operations without changing the public API. 