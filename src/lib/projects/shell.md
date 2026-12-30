---
title: "My custom shell (RKshell)"
summary: "A custom shell built from scratch in C with support for piping, redirection, and background processes."
platform: "Desktop"
source: "https://github.com/Reptop/RKShell"
stack: "C, Unix System Programming"
date: "2024-04-25"
status: "Finished in 2024"
cover: "/projects/shell.webp"
---

### The idea
RKshell was my first real exposure to Unix system programming. I built it from scratch in C.

### What I built
RKshell runs commands like a regular shell, with support for:

- **Pipelines:** sending the output of one command into another
- **Redirection:** reading input from files and writing output to them
- **Background processes:** running a command without blocking the shell

### What I learned
I had to understand how Unix works under the hood, and how to use system calls to build each of these features.

I'm very happy with how it turned out, and I hope it's useful to anyone looking to learn more about Unix system programming.
