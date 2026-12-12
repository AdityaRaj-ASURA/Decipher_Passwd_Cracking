# Decipher_Passwd_Cracking
<img width="988" height="812" alt="image" src="https://github.com/user-attachments/assets/c5a52e5c-7a23-4815-83f1-4e0e0b0376cc" />


A high-speed password hash deciphering and permutation engine designed to crack cryptographic hashes without relying on traditional wordlists or dictionary attacks. Instead, it systematically generates and tests character combinations (`0-9`, `a-z`, `A-Z`, and special symbols) using an optimized execution pipeline.

## Key Features

* **Dictionary-Free Exhaustive Permutation:** Generates and evaluates all possible character combinations across customizable lengths and character sets rather than relying on pre-compiled wordlists.
* **Dual-Mode Execution Architecture:**
  * **Local System Mode:** Utilizes local hardware resources (CPU/GPU/RAM) to run high-speed permutation pipelines directly on the host machine.
  * **Cloud/Remote Acceleration Mode:** Supports linking to high-performance remote servers over the internet to offload heavy computation and achieve significantly faster cracking speeds.
* **Broad Hash Algorithm Support:** Effectively deciphers standard cryptographic hash formats, including **MD5**, **SHA-1**, **SHA-256**, and related fast-hash variants.
* **Real-Time Telemetry & GUI:** Built with a dark-themed interface featuring live permutation tracking, target hash configuration, and execution telemetry logs.

## Current Limitations

* **Memory-Hard & Salted Slow Hashes:** Due to their intentionally high computational and memory overhead, advanced slow-hashing algorithms such as **bcrypt** and **yescrypt** are not currently supported in this release.

## Future Roadmap

* **Support for Slow-Hashing Algorithms:** Researching and integrating optimized algorithmic pipelines to handle **bcrypt** and **yescrypt** hashes efficiently in upcoming versions.
* **Distributed Multi-Node Cracking:** Expanding the remote execution feature to distribute permutation ranges across multiple cloud nodes simultaneously.

*RESULT :-
<img width="993" height="821" alt="Screenshot 2026-12-12 200118" src="https://github.com/user-attachments/assets/9965dd31-1ac6-4180-b1d8-fdbcad9bbf42" />

