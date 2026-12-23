# Module 3: Target Setup & Interception

## 3.1 Setting up the Target (crAPI)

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

## 3.2 Intercepting Traffic

With crAPI running locally, let's capture our first request!

1. Navigate to the crAPI signup page (e.g., `http://localhost:8888/signup`) in your configured browser.
   ![crAPI Signup Page](images/20_crapi_signup.png)
2. Open Burp Suite, navigate to the **Proxy** tab, and ensure that **Intercept is on**.
   ![Interceptor On](images/21_interceptor_on.png)

Now, when you fill out the signup form and hit submit, your browser will freeze, and the HTTP request will be caught by Burp Suite for analysis!

After clicking on signup, the intercepted request appears in Burp Suite:
![After Clicking on Signup](images/afterclickingonsignup.png)
