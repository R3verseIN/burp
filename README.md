# Burp Suite Course

A hands-on course covering Burp Suite installation, browser and proxy configuration, and intercepting traffic against OWASP crAPI.

## Modules

| Module | Topics | Link |
| --- | --- | --- |
| **Module 1 — Installation** | Introduction, installation, activation, running Burp Suite, interface overview | [module-1.md](modules/module-1-installation/module-1.md) |
| **Module 2 — Configuration** | Browser setup, FoxyProxy, CA certificate, HSTS, localhost proxying | [module-2.md](modules/module-2-configuration/module-2.md) |
| **Module 3 — Target Setup & Interception** | crAPI with Docker, first intercepted request | [module-3.md](modules/module-3-target-and-interception/module-3.md) |

## Detailed Index

### Module 1 — Installation
File: [modules/module-1-installation/module-1.md](modules/module-1-installation/module-1.md)

- [1.1 Introduction to Burp Suite](modules/module-1-installation/module-1.md#11-introduction-to-burp-suite)
- [1.2 Installation & Project Setup](modules/module-1-installation/module-1.md#12-installation--project-setup)
- [1.3 Interface Overview](modules/module-1-installation/module-1.md#13-interface-overview)

### Module 2 — Configuration
File: [modules/module-2-configuration/module-2.md](modules/module-2-configuration/module-2.md)

- [2.1 Configuring the Browser](modules/module-2-configuration/module-2.md#21-configuring-the-browser)
- [2.2 Setting up FoxyProxy in Firefox](modules/module-2-configuration/module-2.md#22-setting-up-foxyproxy-in-firefox)
- [2.3 Installing the CA Certificate](modules/module-2-configuration/module-2.md#23-installing-the-ca-certificate)
- [2.4 Troubleshooting HSTS Issues](modules/module-2-configuration/module-2.md#24-troubleshooting-hsts-issues)
- [2.5 Allowing Localhost Proxying](modules/module-2-configuration/module-2.md#25-allowing-localhost-proxying)

### Module 3 — Target Setup & Interception
File: [modules/module-3-target-and-interception/module-3.md](modules/module-3-target-and-interception/module-3.md)

- [3.1 Setting up the Target (crAPI)](modules/module-3-target-and-interception/module-3.md#31-setting-up-the-target-crapi)
- [3.2 Intercepting Traffic](modules/module-3-target-and-interception/module-3.md#32-intercepting-traffic)

## Repository Structure

```text
.
├── README.md
└── modules/
    ├── module-1-installation/
    │   ├── module-1.md
    │   └── images/
    ├── module-2-configuration/
    │   ├── module-2.md
    │   └── images/
    └── module-3-target-and-interception/
        ├── module-3.md
        └── images/
```

Each module folder is self-contained, with its own screenshots under `images/`.
