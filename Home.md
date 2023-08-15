# PowerAutomate C2

![logo](https://raw.githubusercontent.com/t-tani/pac2-dev/main/img/logo.png)

PowerAutomate C2 is a framework designed to emulate “Living Off the Cloud” attacks, leveraging only legitimate functions in PowerAutomate.

## Features

- Living off the cloud (client-free execution)
    - No use of PowerAutomate Desktop Flow
    - No traces in the victim user's endpoint or network devices in the target corporate environments
- Stealth
    - Traces, including the flow itself, are deleted by the payload itself
- Persistence
    - The C2 connections continue even after victim users change their passwords
- Bypass security measures
    - Not detected by Anti-Virus and EDR
    - Not blocked by network filtering rules specified in network/proxy solutions
- Flow generation via CUI
    - Attackers can generate PowerAutomate flow by using CUI instead of troublesome low-code GUI
- PAC2 control panel
    - PAC2 control panel provides easy access to exfiltrated data such as Teams messages and SharePoint files
- Supports bitwise operations in PowerAutomate such as XOR
    - The operations enable the simple encryption of payloads and outputs

More details are described in the following documents:  

- [Presentation on "Power Automate C2" @AVTokyo 2022](https://jp.security.ntt/tech_blog/102i2oc)
- [Power Automate Packing](https://jp.security.ntt/tech_blog/102id12) (Article written in Japanese)

## Manual

### [1. Home](wiki/Home)
### [2. How to Start](wiki/how-to-start)
### [3. pac2 module](wiki/pac2_module)
### [4. pac2_server module](wiki/pac2_server)
### [5. pac2_portal](wiki/pac2_portal)
