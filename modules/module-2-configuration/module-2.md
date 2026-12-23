# Module 2: Configuration

## 2.1 Configuring the Browser

To capture traffic, you need a browser configured to route its traffic through Burp Suite. You have two main options:

1. **Burp's Built-in Browser (Chromium)**: This is the easiest method as it comes pre-configured. *Note: Running multiple instances of the built-in browser can occasionally cause issues, so use it carefully.*
2. **External Browser (Firefox + FoxyProxy)**: A highly recommended setup. You can use a standard Firefox installation combined with the FoxyProxy extension. This allows you to quickly toggle the proxy on and off, giving you more control over what traffic gets intercepted.

## 2.2 Setting up FoxyProxy in Firefox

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

## 2.3 Installing the CA Certificate

To intercept HTTPS traffic without errors, you must install PortSwigger's CA certificate in your browser.

1. **Download the Certificate**: With Burp running and FoxyProxy routing traffic to it, visit `http://burpsuite/` in Firefox. If you receive an HTTP warning, continue anyway. Click on **CA Certificate** in the top right to download it.
   ![Download CA Certificate](images/12_download_ca_cert.png)

2. **Open Certificate Manager**: Go to Firefox Settings and search for "certificates". Click on **View Certificates...**
   ![Firefox Manage Certificates](images/13_firefox_manage_certificates.png)

3. **Import the Certificate**: In the Certificate Manager, ensure you are on the **Authorities** tab and click on the **Import...** button.
   ![Import Certificate](images/14_certificate_manager_import.png)

4. **Trust the CA**: Select the certificate file you just downloaded. A prompt will appear asking you to trust the new certificate. Ensure you tick **"Trust this CA to identify websites"** and click OK.
   ![Trust CA Certificate](images/15_trust_ca_certificate.png)

## 2.4 Troubleshooting HSTS Issues

Sometimes, you might encounter an **HTTP Strict Transport Security (HSTS)** error when trying to intercept traffic. HSTS is a web security policy mechanism that enforces secure (HTTPS) connections to the server, protecting against man-in-the-middle attacks.
![HSTS Error](images/16_hsts_error.png)

To bypass this issue during local testing in Firefox:
1. Type `about:config` in the Firefox URL bar and accept the risk.
2. Search for `security.cert_pinning.enforcement_level` and set its value to `1`.
   ![Cert Pinning Config](images/17_about_config_cert_pinning.png)
3. Search for `network.stricttransportsecurity.preloadlist` and set its value to `false`.
   ![Preload List Config](images/18_about_config_preloadlist.png)

## 2.5 Allowing Localhost Proxying

By default, Firefox ignores proxy settings for local addresses like `localhost`. Since we will be running our test applications locally, we must force Firefox to send this traffic to Burp Suite.

1. In the `about:config` page, search for `network.proxy.allow_hijacking_localhost`.
2. Set its value to **`true`**.
   ![Allow Localhost Hijacking](images/19_allow_hijacking_localhost.png)
