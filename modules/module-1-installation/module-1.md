# Module 1: Installation

## 1.1 Introduction to Burp Suite

### What is Burp Suite?
Burp Suite is an advanced, industry-standard platform and graphical tool used for performing security testing of web applications. Developed by PortSwigger, it acts as an interception proxy, allowing security professionals to view, intercept, modify, and drop HTTP/HTTPS requests and responses passing between their web browser and the target application. Think of it as a middleman that gives you complete visibility and control over web traffic.

### Why is it used?
Burp Suite is an essential tool in a cybersecurity professional's toolkit. It is primarily used for identifying and exploiting vulnerabilities in web applications. Here are the key reasons why it is the go-to tool for penetration testers:

1. **Traffic Interception & Manipulation**: By sitting between the browser and the server, it allows you to analyze and manipulate the exact data being sent. This is crucial for testing how a server handles unexpected or malicious input.
2. **Manual Testing Capabilities**: Tools like **Repeater** allow testers to manually tweak and re-send individual requests to analyze the server's responses, while **Intruder** is used for automated, customized attacks (like fuzzing or brute-forcing).
3. **Automated Vulnerability Scanning**: The Professional edition includes powerful, automated scanners that can quickly map an application and identify common security flaws such as SQL Injection (SQLi) and Cross-Site Scripting (XSS).
4. **Comprehensive Assessment**: It assists in mapping the application's attack surface, discovering hidden directories and endpoints, and systematically testing all application inputs and parameters.

---

## 1.2 Installation & Project Setup

### Steps to Install Burp Suite Professional

1. Clone the repository and run the install script:
   ```bash
   git clone https://github.com/xiv3r/Burpsuite-Professional
   cd Burpsuite-professional
   chmod +x install.sh
   ./install.sh
   ```
   ![Git Clone and Install](images/01_git_clone_and_install.png)
   *Note: It will take some time to download.*

2. Make sure to download the required JAR file, as it is important.

3. When the activation screen appears, choose **Manual activation**.
   ![Manual Activation](images/02_manual_activation.png)

4. Copy the license key from the activator and paste it into Burp Suite, then click **Next**.

5. Copy the request string from Burp Suite and paste it into the activator.
   ![Copy Request to Activator](images/03_copy_request_to_activator.png)

6. Copy the activation response from the activator and paste it back into Burp Suite. It is now activated!
   ![Copy Activation Response](images/04_copy_activation_response.png)

### Running Burp Suite After Installation

The `install.sh` script attempts to create a global shortcut, but this usually fails if run without `sudo` privileges. To easily run Burp Suite next time without using `sudo`, you can create a user-level shortcut:

```bash
# Run this from the directory where you executed install.sh
mkdir -p ~/.local/bin
cp Burpsuite-Professional/burpsuitepro ~/.local/bin/burpsuitepro
```

Now you can start Burp Suite from any terminal by simply typing:
```bash
burpsuitepro
```
*(Note: You may need to restart your terminal for the command to be recognized if `~/.local/bin` wasn't previously in your path).*

### Starting a Project

For testing purposes, we will be using a **Temporary project** with **Burp defaults**.
![Temporary Project](images/05_temp_project.png)

---

## 1.3 Interface Overview

### Overview of the Burp Interface

Once Burp Suite starts, you are greeted with the main interface. Here is a brief overview of the key components you will see:
![Burp Start Interface](images/06_burp_start_interface.png)

* **Dashboard**: Your central hub. It provides an overview of running tasks, vulnerabilities found, and the event log.
* **Target**: This tab builds a site map of the application you are testing, helping you define and manage the scope of your engagement.
* **Proxy**: The core interception tool. This is where you intercept, view, and modify HTTP/S traffic on the fly.
* **Intruder & Repeater**: As mentioned earlier, Intruder is used for automated, customized attacks, while Repeater allows for manual request manipulation.
