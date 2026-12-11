# Lab 3: Static Analysis with IDA

Reviewing a LetsDefend guide on installing IDA on Linux.

<img width="606" height="352" alt="Picture1" src="https://github.com/user-attachments/assets/c2e7e383-7619-4a29-b71f-96ffdb0fa71a" />

Opening the LetsDefend registration page to create a free account.

<img width="588" height="347" alt="Picture2" src="https://github.com/user-attachments/assets/58f1b696-2e41-4e09-be2d-6adfc86f289e" />

Receiving confirmation that an account activation link has been sent by email.

<img width="585" height="344" alt="Picture3" src="https://github.com/user-attachments/assets/aef0f19f-07ca-46e5-8d2a-0d080465606c" />

Accessing the official Hex-Rays website to request an IDA Free license.

<img width="500" height="292" alt="Picture4" src="https://github.com/user-attachments/assets/9145efb4-bb68-410e-8838-edda0e8feba8" />

Accessing the Hex-Rays sign-in page to manage the IDA license and downloads.

<img width="506" height="293" alt="Picture5" src="https://github.com/user-attachments/assets/4ceb9d0b-75a5-4d17-b799-93af43a2de80" />

Reviewing the official Hex-Rays documentation for setup and usage guidance.

<img width="499" height="292" alt="Picture6" src="https://github.com/user-attachments/assets/c454b2b0-ccf1-4c38-b1ed-58e97b96fa61" />

Checking the IDA installation instructions and minimum system requirements for Linux.

<img width="495" height="292" alt="Picture7" src="https://github.com/user-attachments/assets/382ca63a-5913-40b1-8cf2-b0ddd295b434" />

Viewing the active IDA Free license in the Hex-Rays account.

<img width="545" height="321" alt="Picture8" src="https://github.com/user-attachments/assets/5aa47456-723a-4ea1-91b5-e41c421eee5a" />

Opening the license details to review the included features and access the license download.

<img width="554" height="321" alt="Picture9" src="https://github.com/user-attachments/assets/a7cd4268-af47-429b-b3d8-568eed3490c7" />

Downloading the .hexlic license file for activating IDA Free.

<img width="618" height="360" alt="Picture10" src="https://github.com/user-attachments/assets/cc663549-fbdc-4e9b-9fb9-a87e1f17ece0" />

Opening the Hex-Rays download center. No installers are displayed in the current selection.

<img width="519" height="361" alt="Picture11" src="https://github.com/user-attachments/assets/50a62ba4-72c1-44c3-84c3-5b7914c93fe7" />

Locating the IDA Free 9.2 installers and choosing the Linux version.

<img width="532" height="372" alt="Picture12" src="https://github.com/user-attachments/assets/904f3c96-02ea-4fbd-adf9-1feb6e9bcd1c" />

Giving the installer execute permission using chmod +x, then running it to launch the IDA Free installation wizard.

<img width="519" height="341" alt="Picture13" src="https://github.com/user-attachments/assets/cc8e92c8-9a9e-425e-9110-4180066bc995" />

Opening the .hexlic license file as an analysis target instead of the executable. The displayed data belongs to the license file.

<img width="532" height="354" alt="Picture14" src="https://github.com/user-attachments/assets/404ecc40-c706-468a-94fa-14d1535393c1" />

Opening the HelloWorld executable from the Desktop and examining the disassembled main function. The instructions show a call to puts to print “Hello, World from C!” before returning zero.

<img width="596" height="421" alt="Picture15" src="https://github.com/user-attachments/assets/661b5b82-3997-42f4-8364-453a93e1e749" />

Exploring the function list and graph view while examining the Assembly instructions of the main function.

<img width="585" height="407" alt="Picture16" src="https://github.com/user-attachments/assets/4cbba61b-399d-4f67-992e-6a6858bca756" />

Viewing the executable’s raw bytes in Hex View alongside their text representation. The message “Hello, World from C!” is visible within the file.

<img width="883" height="618" alt="Picture17" src="https://github.com/user-attachments/assets/32823883-8b38-4134-b856-3836c2c617a5" />

The goal of this lab is to use IDA for basic static analysis of an executable by examining its Assembly instructions, functions, strings, and raw bytes to understand its behavior without running it.
