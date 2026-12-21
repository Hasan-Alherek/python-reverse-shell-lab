# Overview

This project is an educational cybersecurity lab developed using Python.

It demonstrates reverse TCP communication between a Python client (`client.py`) and a listener (`server.py`).

The client establishes a TCP connection to the listener, allowing the listener to send shell commands remotely and receive their execution output.

## Command Execution

The project supports two types of command execution:

- **Remote commands:** Commands entered normally are executed on the connected client machine, and their output is returned to the server.
- **Local server commands:** Commands prefixed with the keyword `server` are executed locally on the server machine.

**Example:**

```bash
server ifconfig
```
This executes ifconfig directly on the server machine instead of forwarding it to the connected client.

**Disclaimer:** This project is intended for educational purposes and authorized testing in controlled laboratory environments only. Unauthorized access to computer systems is prohibited.
