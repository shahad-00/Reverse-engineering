![Reverse Engineering Practical Labs](assets/banner.svg)

![4 Labs](https://img.shields.io/badge/4_Labs-8a5a12?style=for-the-badge) ![Kali Linux](https://img.shields.io/badge/Kali_Linux-8a5a12?style=for-the-badge&logo=kalilinux&logoColor=white) ![IDA Free](https://img.shields.io/badge/IDA_Free-8a5a12?style=for-the-badge) ![GCC](https://img.shields.io/badge/GCC-8a5a12?style=for-the-badge&logo=gnu&logoColor=white)

**Contents:** [Overview](#overview) · [Environment and Tools](#environment) · [Lab Index](#labs) · [What I Practiced](#learned) · [Repository Structure](#structure)

<a name="overview"></a>

![Overview](assets/header-overview.svg)

A collection of practical reverse engineering labs covering tool setup, program compilation and introductory binary analysis on Linux and Windows. The labs build up from writing and compiling simple programs to reading their disassembly in IDA.

**Reference:** Yurichev, D. *Reverse Engineering for Beginners*.

<a name="environment"></a>

![Environment and Tools](assets/header-environment.svg)

The labs use **Kali Linux** in **VirtualBox**, with **GCC**, the **JDK**, **NASM** and **ld** for building programs, and **IDA Free** for static analysis.

![Kali Linux](https://img.shields.io/badge/Kali_Linux-8a5a12?style=flat&logo=kalilinux&logoColor=white) ![IDA Free](https://img.shields.io/badge/IDA_Free-8a5a12?style=flat) ![GCC](https://img.shields.io/badge/GCC-8a5a12?style=flat&logo=gnu&logoColor=white) ![NASM](https://img.shields.io/badge/NASM-8a5a12?style=flat) ![Java](https://img.shields.io/badge/Java-8a5a12?style=flat&logo=openjdk&logoColor=white) ![VirtualBox](https://img.shields.io/badge/VirtualBox-8a5a12?style=flat&logo=virtualbox&logoColor=white)

<a name="labs"></a>

![Lab Index](assets/header-labs.svg)

| # | Lab | Focus | Tools |
| --- | --- | --- | --- |
| 00 | [Setting Up the Environment](labs/Lab_0_Environment.md) | VirtualBox, Kali Linux, GCC and the JDK | VirtualBox, GCC, JDK |
| 01 | [Compiling C and Java Programs](labs/Lab_1_Compiling_C_Java.md) | How source code is compiled and run in C and Java | gcc, javac, java |
| 02 | [Writing and Assembling Assembly](labs/Lab_2_Assembly.md) | Assembling and linking a Hello World program | NASM, ld, dumpbin |
| 03 | [Static Analysis with IDA](labs/Lab_3_IDA.md) | Installing IDA Free and examining an executable's functions, strings and bytes | IDA Free |

<a name="learned"></a>

![What I Practiced](assets/header-learned.svg)

- How C and Java source code becomes something the machine runs
- How Assembly code is assembled, linked and executed
- Reading a program's disassembly, function list and graph view in IDA
- Finding strings and raw bytes inside an executable without running it

<a name="structure"></a>

![Repository Structure](assets/header-structure.svg)

```text
.
├── labs/
│   ├── Lab_0_Environment.md  # Setting Up the Environment
│   ├── Lab_1_Compiling_C_Java.md# Compiling C and Java Programs
│   ├── Lab_2_Assembly.md     # Writing and Assembling Assembly
│   └── Lab_3_IDA.md          # Static Analysis with IDA
├── assets/                   # README artwork
└── README.md
```

![footer](assets/footer.svg)
