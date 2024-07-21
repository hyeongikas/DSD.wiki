

**DSD - A Simple Unix-like Operating System**

Welcome to the DSD project! DSD is a simple Unix-like operating system designed for educational purposes and as a hobby project. This wiki provides documentation on the current state of development, how to build and run the OS, and guides for contributors.

---

#### Table of Contents

1. [Introduction](#introduction)
2. [Getting Started](#getting-started)
3. [Directory Structure](#directory-structure)
4. [Building DSD](#building-dsd)
5. [System Components](#system-components)
   - [Kernel](#kernel)
   - [File System](#file-system)
   - [Command Line Interface (CLI)](#command-line-interface-cli)
   - [Process Management](#process-management)
6. [Contributing](#contributing)
7. [Roadmap](#roadmap)
8. [License](#license)

---

### Introduction

DSD is an educational operating system project intended to help developers understand the fundamentals of OS development. The project is built from scratch using C and assembly, targeting the x86_64 architecture.

### Getting Started

To get started with DSD, you'll need a development environment with the following tools installed:

- GCC (with multilib support)
- NASM
- GRUB
- QEMU
- Make

Clone the repository:
```sh
git clone https://github.com/hyeongikas/dsd.git
cd dsd
```

### Directory Structure

Here's an overview of the directory structure of DSD:

```
dsd/
├── boot/
│   ├── gdt.asm
│   ├── idt.asm
│   ├── isr_stubs.asm
│   ├── kernel_entry.asm
├── kernel/
│   ├── cli.c
│   ├── cli.h
│   ├── fs.c
│   ├── fs.h
│   ├── heap.c
│   ├── heap.h
│   ├── isr.c
│   ├── isr.h
│   ├── kernel.c
│   ├── keyboard.c
│   ├── keyboard.h
│   ├── paging.c
│   ├── paging.h
│   ├── pmm.c
│   ├── pmm.h
│   ├── process.c
│   ├── process.h
│   ├── screen.c
│   ├── screen.h
├── iso/
│   ├── boot/
│   │   ├── grub/
│   │   │   ├── grub.cfg
│   │   ├── kernel.bin
├── build.sh
└── README.md
```

### Building DSD

To build DSD, simply run the build script:

```sh
chmod +x build.sh
./build.sh
```

This script assembles and compiles the kernel and creates a bootable ISO image named `dsd.iso`.

### System Components

#### Kernel

The kernel is the core of DSD, responsible for initializing the system, managing memory, handling interrupts, and facilitating basic input/output operations.

- **Initialization**: The kernel sets up the Global Descriptor Table (GDT), Interrupt Descriptor Table (IDT), and memory management structures.
- **Memory Management**: Physical memory management (PMM) and paging are implemented to handle memory allocation and virtual memory.
- **Interrupt Handling**: Basic interrupt handling is in place, including a keyboard ISR for user input.

#### File System

A simple file system is implemented to manage files and directories.

- **Structure**: The file system includes a boot sector, File Allocation Table (FAT), and root directory.
- **Operations**: Basic file operations like opening and reading files are supported.

#### Command Line Interface (CLI)

The CLI allows users to interact with DSD by executing commands.

- **Commands**: The CLI supports simple commands like `ls` (list files) and `cat` (display file contents).
- **Implementation**: The CLI is implemented in `cli.c` and is invoked during kernel initialization.

#### Process Management

Basic process management is implemented to handle multiple tasks.

- **Processes**: Processes are managed in a simple round-robin fashion.
- **Scheduler**: A basic scheduler switches between processes.

### Contributing

We welcome contributions to the DSD project! Here are some ways you can contribute:

- **Report Bugs**: If you find any bugs, please report them using the issue tracker.
- **Feature Requests**: Suggest new features or improvements.
- **Submit Pull Requests**: If you have code improvements or new features, please submit a pull request.

### Roadmap

Here are some planned features and improvements for DSD:

- Implement more file system operations (e.g., writing files).
- Enhance the CLI with additional commands.
- Improve process management with more advanced scheduling algorithms.
- Implement device drivers for additional hardware support.

### License

DSD is released under the BSD 3-Clause License. See the LICENSE file for more details.

---

This wiki serves as a living document and will be updated as the project evolves. Feel free to contribute to the wiki by suggesting improvements or adding new sections. Thank you for your interest in DSD!

---

