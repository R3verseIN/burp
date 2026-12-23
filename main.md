# Module 1.1: Introduction to Burp Suite

## What is Burp Suite?
Burp Suite is an advanced, industry-standard platform and graphical tool used for performing security testing of web applications. Developed by PortSwigger, it acts as an interception proxy, allowing security professionals to view, intercept, modify, and drop HTTP/HTTPS requests and responses passing between their web browser and the target application. Think of it as a middleman that gives you complete visibility and control over web traffic.

## Why is it used?
Burp Suite is an essential tool in a cybersecurity professional's toolkit. It is primarily used for identifying and exploiting vulnerabilities in web applications. Here are the key reasons why it is the go-to tool for penetration testers:

1. **Traffic Interception & Manipulation**: By sitting between the browser and the server, it allows you to analyze and manipulate the exact data being sent. This is crucial for testing how a server handles unexpected or malicious input.
2. **Manual Testing Capabilities**: Tools like **Repeater** allow testers to manually tweak and re-send individual requests to analyze the server's responses, while **Intruder** is used for automated, customized attacks (like fuzzing or brute-forcing).
3. **Automated Vulnerability Scanning**: The Professional edition includes powerful, automated scanners that can quickly map an application and identify common security flaws such as SQL Injection (SQLi) and Cross-Site Scripting (XSS).
4. **Comprehensive Assessment**: It assists in mapping the application's attack surface, discovering hidden directories and endpoints, and systematically testing all application inputs and parameters.

---

# Module 1.2: Installation & Project Setup

## Steps to Install Burp Suite Professional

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

## Running Burp Suite After Installation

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

## Starting a Project

For testing purposes, we will be using a **Temporary project** with **Burp defaults**. 
![Temporary Project](images/05_temp_project.png)

# Module 1.3: Interface Overview

## Overview of the Burp Interface

Once Burp Suite starts, you are greeted with the main interface. Here is a brief overview of the key components you will see:
![Burp Start Interface](images/06_burp_start_interface.png)

* **Dashboard**: Your central hub. It provides an overview of running tasks, vulnerabilities found, and the event log.
* **Target**: This tab builds a site map of the application you are testing, helping you define and manage the scope of your engagement.
* **Proxy**: The core interception tool. This is where you intercept, view, and modify HTTP/S traffic on the fly.
* **Intruder & Repeater**: As mentioned earlier, Intruder is used for automated, customized attacks, while Repeater allows for manual request manipulation.

# Module 1.4: Browser Configuration & Interception

## Configuring the Browser

To capture traffic, you need a browser configured to route its traffic through Burp Suite. You have two main options:

1. **Burp's Built-in Browser (Chromium)**: This is the easiest method as it comes pre-configured. *Note: Running multiple instances of the built-in browser can occasionally cause issues, so use it carefully.*
2. **External Browser (Firefox + FoxyProxy)**: A highly recommended setup. You can use a standard Firefox installation combined with the FoxyProxy extension. This allows you to quickly toggle the proxy on and off, giving you more control over what traffic gets intercepted.

### Setting up FoxyProxy in Firefox

1. **Install FoxyProxy Standard**: We use the FoxyProxy extension to manage proxy settings easily.
   [Download FoxyProxy Standard](https://addons.mozilla.org/en-US/firefox/addon/foxyproxy-standard/)
   ![FoxyProxy Extension](images/07_foxyproxy_extension.png)

2. **Access the Extension**: If you cannot find the FoxyProxy icon in your toolbar, click on the **Extensions button** (puzzle piece). You can pin it for quick access.
   ![Extension Button](images/08_extension_button.png)

3. **Configure the Proxy**: Open the FoxyProxy options. In the preferences, go to the **Proxies** tab and click on **Add**.
   ![Add Proxy in FoxyProxy](images/09_foxyproxy_add_proxy.png)

4. **Set Proxy Details**: Enter a Title (e.g., "Burp") and set the Proxy IP address to `127.0.0.1` and the Port to `8080`. Click **Save**.
   ![Save Burp Proxy Settings](images/10_foxyproxy_save_burp.png)

5. **Enable the Profile**: From the FoxyProxy dropdown menu in your toolbar, select the **Burp profile** you just created.

### Installing the CA Certificate

To intercept HTTPS traffic without errors, you must install PortSwigger's CA certificate in your browser.

1. **Download the Certificate**: With Burp running and FoxyProxy routing traffic to it, visit `http://burpsuite/` in Firefox. If you receive an HTTP warning, continue anyway. Click on **CA Certificate** in the top right to download it.
   ![Download CA Certificate](images/12_download_ca_cert.png)

2. **Open Certificate Manager**: Go to Firefox Settings and search for "certificates". Click on **View Certificates...**
   ![Firefox Manage Certificates](images/13_firefox_manage_certificates.png)

3. **Import the Certificate**: In the Certificate Manager, ensure you are on the **Authorities** tab and click on the **Import...** button.
   ![Import Certificate](images/14_certificate_manager_import.png)

4. **Trust the CA**: Select the certificate file you just downloaded. A prompt will appear asking you to trust the new certificate. Ensure you tick **"Trust this CA to identify websites"** and click OK.
   ![Trust CA Certificate](images/15_trust_ca_certificate.png)

### Troubleshooting HSTS Issues

Sometimes, you might encounter an **HTTP Strict Transport Security (HSTS)** error when trying to intercept traffic. HSTS is a web security policy mechanism that enforces secure (HTTPS) connections to the server, protecting against man-in-the-middle attacks.
![HSTS Error](images/16_hsts_error.png)

To bypass this issue during local testing in Firefox:
1. Type `about:config` in the Firefox URL bar and accept the risk.
2. Search for `security.cert_pinning.enforcement_level` and set its value to `1`.
   ![Cert Pinning Config](images/17_about_config_cert_pinning.png)
3. Search for `network.stricttransportsecurity.preloadlist` and set its value to `false`.
   ![Preload List Config](images/18_about_config_preloadlist.png)

### Allowing Localhost Proxying

By default, Firefox ignores proxy settings for local addresses like `localhost`. Since we will be running our test applications locally, we must force Firefox to send this traffic to Burp Suite.

1. In the `about:config` page, search for `network.proxy.allow_hijacking_localhost`.
2. Set its value to **`true`**.
   ![Allow Localhost Hijacking](images/19_allow_hijacking_localhost.png)

---

# Module 2: The Beginner (Mastering the Core Tools)

## Module 2.1: Setting up the Target (crAPI)

For this course, we will be using the **OWASP crAPI (Completely Ridiculous API)** as our main target. crAPI is modern, built on top of a microservices architecture, and is vulnerable by design to help you understand the ten most critical API security risks.

### Installing crAPI with Docker
You'll need to have Docker and Docker Compose installed and running on your host system. We will use the prebuilt images for the easiest setup.

**For Linux Machines:**
```bash
curl -L -o /tmp/crapi.zip https://github.com/OWASP/crAPI/archive/refs/heads/main.zip
unzip /tmp/crapi.zip
cd crAPI-main/deploy/docker
docker compose pull
docker compose -f docker-compose.yml --compatibility up -d
```

**For Windows Machines:**
```cmd
curl.exe -L -o crapi.zip https://github.com/OWASP/crAPI/archive/refs/heads/main.zip
tar -xf .\crapi.zip
cd crAPI-main/deploy/docker
docker compose pull
docker compose -f docker-compose.yml --compatibility up -d
```

Once the containers are running, the default application will be available at `http://localhost:8888`. All emails sent by the application are caught by a local tool called Mailhog, which you can access at `http://localhost:8025`.

> **Note for this course:** You might notice the screenshots below use port `8889` instead of `8888`. I had to manually change my local port to `8889` because I had other apps running in the background. If your port `8888` is free, stick with the default and use `8888`!

## Module 2.2: Intercepting Traffic

With crAPI running locally, let's capture our first request!

1. Navigate to the crAPI signup page (e.g., `http://localhost:8888/signup`) in your configured browser.
   ![crAPI Signup Page](images/20_crapi_signup.png)
2. Open Burp Suite, navigate to the **Proxy** tab, and ensure that **Intercept is on**.
   ![Interceptor On](images/21_interceptor_on.png)

Now, when you fill out the signup form and hit submit, your browser will freeze, and the HTTP request will be caught by Burp Suite for analysis!
