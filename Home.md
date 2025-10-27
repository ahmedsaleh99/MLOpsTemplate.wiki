# Setting Up a Secure, Self-Hosted DevOps Stack on Ubuntu

If you're a researcher working in a lab that regularly develops software, such as in computer vision, language modeling, or deep learning, having a professional development environment is essential. In this tutorial, I’ll guide you through setting up a secure, fully self-hosted development stack that enhances reproducibility and collaboration—key aspects of modern research workflows using GitLab Community Edition (CE), Jenkins, and Step CA, all on a local Ubuntu 20.04 machine with a static IP address.

One of the key pillars of modern software development is a CI/CD (Continuous Integration and Continuous Deployment) pipeline. CI/CD automates repetitive tasks like testing, building, and deploying software—freeing up time and minimizing the chances of bugs or regressions.

To enable CI/CD, we first need a Source Code Management (SCM) system. Among the many available, GitLab CE stands out for research labs and internal teams due to two key advantages:

* **Self-hosting** – GitLab CE can be installed and run entirely within your own infrastructure, offering full control over your data and integration environment.
* **Open Source** – It's free to use, highly customizable, and backed by a large community.

Below is a comparison of popular SCM platforms:

| Feature                 | **GitLab CE**             | **GitHub (Free Plan)**      | **Bitbucket (Free Plan)**   | **Gitea**                |
| ----------------------- | ------------------------- | --------------------------- | --------------------------- | ------------------------ |
| **Self-hosting**        | ✅ Yes                     | ❌ No                        | ❌ No                        | ✅ Yes                    |
| **Open Source**         | ✅ Yes                     | ❌ No                        | ❌ No                        | ✅ Yes                    |
| **CI/CD Integration**   | ✅ Built-in (GitLab CI/CD) | ⚠️ GitHub Actions (limited) | ⚠️ Bitbucket Pipelines      | ❌ Requires external tool |
| **Collaborator Limits** | ✅Unlimited                | ⚠️ Max 5 on private repos   | ⚠️ Max 5 on private repos   | ✅Unlimited               |
| **API Access**          | ✅ Full API                | ✅ Limited under rate limits | ✅ Limited under rate limits | ✅ Full API               |
| **Community Support**   | ✅ Strong                  | ✅ Strong                    | ✅ Moderate                  | ⚠️ Growing               |

As you can see, GitLab CE offers a powerful combination of self-hosting, flexibility, and CI/CD integration—all without the limitations imposed by cloud-based services.

By combining GitLab CE with Jenkins for advanced pipeline customization and Step CA for internal certificate authority and HTTPS security, you can build a professional-grade, secure development environment tailored for research work. While GitLab has its own built-in CI/CD system, we use Jenkins here because it is open source, highly extensible, and platform-agnostic, making it a valuable tool beyond GitLab. Learning Jenkins can provide transferable skills widely applicable in industry settings, where diverse platforms and hybrid setups are common.

In the following sections, we’ll walk through the installation and configuration process step by step, helping you set up each component on Ubuntu 20.04.

---

## Prerequisites

* A machine running Ubuntu with a static IP address
* Root or sudo access
* Domain or subdomain pointing to the server, in my case, it is engagesrv1.lutz.louisville.edu

---

## Step 1: Install GitLab Community Edition (CE)

Follow these instructions based on the [official GitLab installation guide](https://about.gitlab.com/install/#ubuntu):

### 1. Install and configure the necessary dependencies

```bash
sudo apt update && sudo apt install -y ca-certificates curl openssh-server postfix
```

### 2. Add the GitLab package repository

```bash
curl https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.deb.sh | sudo bash
```

### 3. Install GitLab CE

```bash
sudo EXTERNAL_URL="http://engagesrv1.lutz.louisville.edu" apt install gitlab-ce
```

Do not forget to replace `EXTERNAL_URL="http://engagesrv1.lutz.louisville.edu"` with your own domain name if different.&#x20;
Note:  we used http, not https, for the protocol since for https\:// URLs, GitLab will automatically [request a certificate with Let's Encrypt](https://docs.gitlab.com/omnibus/settings/ssl/index.html#lets-encrypthttpsletsencryptorg-integration), which requires inbound HTTP access (which is not the case if your machine is on a private network) and a [valid hostname](https://docs.gitlab.com/omnibus/settings/dns). We are planning to [use your own certificate](https://docs.gitlab.com/omnibus/settings/nginx.html#manually-configuring-https) later with step ca. so for now we will just use http\:// (without the s ).&#x20;

By default, GitLab will run on port 8080, so make sure this port is not taken by any other service running in the background and allow the firewall to accept connections on port 8080.

You can check if port 8080 is in use with the following command:

```bash
sudo lsof -i :8080
```

If nothing is returned, the port is free. If it is in use, the output will show which service is using it.

To allow port 8080 through the firewall, run:

```bash
sudo ufw allow 8080
```

### 5. Access GitLab

Open a browser and go to `http://engagesrv1.lutz.louisville.edu`. If you are not using a domain, such as `engagesrv1.lutz.louisville.edu`, you can replace it with your static\_ip address.

A password will be randomly generated and stored for 24 hours in `/etc/gitlab/initial_root_password`. Use this password with the username `root` to log in.

To view the password, run:

```bash
sudo cat /etc/gitlab/initial_root_password
```

Do not forget to create an admin user that you will use later for adding and administering your local GitLab application. See this [GitLab guide on creating user accounts](https://docs.gitlab.com/user/profile/account/create_accounts/) for more details. 

---

---

## Step 2: Install Step CA (Smallstep Certificate Authority)

Now we have installed GitLab, but it is using HTTP, and this poses a security issue. We need to enable HTTPS to secure our GitLab server. For that, we need an SSL certificate, and [Step CA](https://smallstep.com/certificates/) will help us generate and manage these certificates securely. If you are not familiar with Certificate Authorities (CA) and why they are important, read this [beautifully written article about CA](https://smallstep.com/blog/everything-pki/) to gain a deeper understanding.

We will install Step CA via Docker based on the instructions from the [Step CA Docker Hub page](https://hub.docker.com/r/smallstep/step-ca). Make sure you install Docker first, as we will need it later anyway.

&#x20;

### 1. Install Docker

Docker is required to run Step CA in a container. To install Docker, run the following commands:

```bash
sudo apt update
sudo apt install -y apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
apt-cache policy docker-ce
sudo apt install docker-ce

```

You can verify Docker is installed correctly with:

```bash
sudo systemctl status docker
docker --version
```

If you want to avoid typing `sudo` whenever you run the `docker` command, add your username to the `docker` group:

```
sudo usermod -aG docker ${USER}
```

To apply the new group membership, log out of the server and back in, or type the following:

```
su - ${USER}
```

### 2. Once Docker is installed, initialize your PKI

To initialize your PKI, on your Docker host, run:

```
docker run --restart=always -d --name step-ca \
    -v step:/home/step \
    -p 9000:9000 \
    -e "DOCKER_STEPCA_INIT_NAME=Smallstep" \
    -e "DOCKER_STEPCA_INIT_DNS_NAMES=localhost,$(hostname -f)" \
    -e "DOCKER_STEPCA_INIT_REMOTE_MANAGEMENT=true" \
    smallstep/step-ca
```
👉 **Save** the username, password, and fingerprint in your password chain, like Apple or Google passwords, you will need them later when you create new certificates.

👉 Note the **CA fingerprint** (SHA256), the remote management super admin **username**, and the remote **management password** in the output. Make sure you save this information in a secure location. We will need it later. 

### 2. Install Step CLI on the host environment and install the root CA certificate into the host's trust store.

Refer to the [Step CLI installation guide](https://smallstep.com/docs/step-cli/installation/) for detailed instructions on installing Step CLI on your system.

Run the following as:

```
sudo apt-get update && apt-get install -y --no-install-recommends curl vim gpg ca-certificates
sudo curl -fsSL https://packages.smallstep.com/keys/apt/repo-signing-key.gpg -o /etc/apt/trusted.gpg.d/smallstep.asc && sudo  echo 'deb [signed-by=/etc/apt/trusted.gpg.d/smallstep.asc] https://packages.smallstep.com/stable/debian debs main' | sudo tee /etc/apt/sources.list.d/smallstep.list
sudo apt-get update 
sudo apt-get -y install step-cli

```

Let's bootstrap a `step` client in the host environment and install the root CA certificate into the host's trust store. In Bash, run:

```
CA_FINGERPRINT=$(docker run -v step:/home/step smallstep/step-ca step certificate fingerprint certs/root_ca.crt)
step ca bootstrap --ca-url https://localhost:9000 --fingerprint $CA_FINGERPRINT --install

```

Output:

```
The root certificate has been saved in /Users/alice/.step/certs/root_ca.crt.
Your configuration has been saved in /Users/alice/.step/config/defaults.json.
Installing the root certificate in the system truststore...
[sudo] password for alice: ....
done.

```

Your local `step` CLI is now configured to use the container instance of `step-ca`, Your root certificate is trusted by our host environment.

Run a health check:

```
curl https://localhost:9000/health
```

Output:

```
{"status":"ok"}

```

Your CA is ready for use.

### Updating Step CA Provisioner Certificate Duration
By default, certificates issued by Step CA are valid for **24 hours**. In real-world scenarios, it is often necessary to extend this validity period. The following command updates the certificate duration limits for the `admin` provisioner:


The following command updates the certificate duration limits for the `admin` provisioner in Step CA:

```bash
step ca provisioner update admin \
    --x509-default-dur=168h \
    --x509-min-dur=5m \
    --x509-max-dur=12000h
```
**Explanation of parameters:**

- `admin` → Name of the provisioner being updated.

- `--x509-default-dur=168h` → Sets the default certificate validity to 168 hours (7 days) when issuing new certificates.  

- `--x509-min-dur=5m` → Sets the minimum certificate duration to 5 minutes.

- `--x509-max-dur=12000h` → Sets the maximum certificate duration to 12,000 hours (~1.37 years). Certificates requested longer than this will be rejected.

**Notes:**
- The command will prompt for the provisioner password to decrypt the provisioner key.
- After updating, certificates issued by this provisioner can have durations within the specified range.
- Make sure Step CA is running and you are using the correct provisioner name.



### 3. Adding a certificate to Gitlab:

Now that your Step CA is running and trusted by the host environment, you can issue a TLS certificate for your GitLab domain and configure GitLab to use it.

#### a. Issue a certificate with Step CLI
👉 **Note** you will be prompted with the "Please enter the password to decrypt the provisioner key"; you should have saved the password from the first step when you run the Docker image for the first time.
Replace `engagesrv1.lutz.louisville.edu` with your own domain if different:

```
mkdir ssl
cd ssl
sudo mkdir -p /etc/gitlab/ssl
sudo chmod 755 /etc/gitlab/ssl
step ca certificate "engagesrv1.lutz.louisville.edu" gitlab.crt gitlab.key
```

This will create `gitlab.crt` and `gitlab.key` files in your working directory.

#### b. Move the certificate and key to GitLab’s configuration directory

```
sudo mv gitlab.crt gitlab.key /etc/gitlab/ssl/
sudo chmod 600 /etc/gitlab/ssl/gitlab.key
sudo chmod 644 /etc/gitlab/ssl/gitlab.crt
```

#### c. Update GitLab's external URL to use HTTPS

Open the GitLab configuration file:

```
sudo nano /etc/gitlab/gitlab.rb
```

Update the `external_url`:

```
external_url "https://engagesrv1.lutz.louisville.edu"
letsencrypt['enable'] = false
nginx['redirect_http_to_https'] = true
nginx['ssl_certificate'] = "/etc/gitlab/ssl/gitlab.crt"
nginx['ssl_certificate_key'] = "/etc/gitlab/ssl/gitlab.key"
```

#### d. Reconfigure GitLab

Apply the changes:

```
sudo gitlab-ctl reconfigure
```

Now, GitLab should be accessible over HTTPS using your Step CA-issued certificate.

Let me know if you want this inserted directly into the canvas or need help with testing the HTTPS connection.

### Testing the GitLab HTTPS Connection

To verify that GitLab is properly using HTTPS, open a browser from another machine than the host machine on the same network  and navigate to `https://engagesrv1.lutz.louisville.edu`. You should see a not secure connection icon (🚫🔓) because we need to add our Step CA root certificate as a trusted certificate on the client machine trust store. 

You will need two things from your host machine: the CA fingerprint (SHA256) and the remote management password. You should have them from the installation of  Step CA.

Assuming you are using a Windows machine as a client, you need to install Step CI on this machine also. To do so, refer to the [Step CLI installation guide](https://smallstep.com/docs/step-cli/installation/).&#x20;

In PS Install `step` via [Winget](https://learn.microsoft.com/en-us/windows/package-manager/winget/):

```
winget install Smallstep.step
```

After installing, you may need to restart your terminal for `step` to be in your path.

Now, in a new PS, use this command and make sure you have the correct fingerprint replaces `XXXXXXXXXX`.

```
step ca bootstrap --ca-url https://engagesrv1.lutz.louisville.edu:9000 --fingerprint XXXXXXXXX  --install

```

Now, restart your browser and navigate to `https://engagesrv1.lutz.louisville.edu`. You should see the GitLab login page load over a secure HTTPS connection. Most browsers will display a **lock icon (🔒)** in the address bar, indicating that the connection is encrypted.

### To check the HTTPS status from PS:

```
(Invoke-WebRequest -Uri https://engagesrv1.lutz.louisville.edu -UseBasicParsing).StatusCode
```

If the site is configured correctly, this will return:

```
200
```

## Step 3: Jenkins Installation and Enabling HTTPS

Step 1: Install Jenkins

Refer to this tutorial [https://www.jenkins.io/doc/book/installing/linux/](https://www.jenkins.io/doc/book/installing/linux/) for more details on how to install Jenkins on Ubuntu.

1.1 Install Java (Jenkins requirement)

```

sudo apt update
sudo apt install fontconfig openjdk-21-jre

```

Verify Java is installed:

```
java -version

```

#### 1.2 Add the Jenkins Repository and Key

```
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
```

#### 1.3 Install Jenkins

```
sudo apt-get update
sudo apt-get install jenkins

```

#### 1.4 Start and Enable Jenkins

```
sudo systemctl start jenkins
sudo systemctl enable jenkins

```

Jenkins will run on port 8080 by default. If you haven't already allowed this port, run:

```
sudo ufw allow 8080
```

Go to [http://engagesrv1.lutz.louisville.edu:8080](http://engagesrv1.lutz.louisville.edu:8080) to set up your Jenkins server and add the first admin user.

### Step 2: Secure Jenkins with HTTPS Using Step CA

Now that Jenkins is running, let’s secure it with HTTPS using a certificate from our Step CA.

#### 2.1 Issue a TLS certificate for Jenkins

Run the following commands and make sure you use a strong password when prompted and keep it in a safe place we will need it soon:

```
mkdir jenkins-ssl
cd jenkins-ssl
step ca certificate "engagesrv1.lutz.louisville.edu" jenkins.crt jenkins.key
step certificate p12 jenkins.p12 jenkins.crt jenkins.key
```

Replace the domain with your actual Jenkins domain or static IP.

#### 2.2 Import the *.p12* file with [*keytool*](https://www.baeldung.com/keytool-intro) and convert it into a *.jks* *keystore*:

```
keytool -importkeystore -srckeystore ./jenkins.p12 -srcstoretype pkcs12 -destkeystore jenkins.jks -deststoretype JKS
```

#### 2.3 Configure Jenkins to Use HTTPS

Add JKS File to Jenkins Path:

```
sudo cp jenkins.jks /var/lib/jenkins/
sudo chown jenkins:jenkins /var/lib/jenkins/jenkins.jks
```

**In order to set up Jenkins with SSL, we need to use an HTTPS *************keystore*************, an HTTPS port, and a password**. Let’s use the variables in the */lib/systemd/system/jenkins.service* file to set each:

Find the following variables, uncomment, and update their values to:

```
Environment="JENKINS_PORT=-1"
Environment="JENKINS_HTTPS_PORT=8443"
Environment="JENKINS_HTTPS_KEYSTORE=/var/lib/jenkins/jenkins.jks"
Environment="JENKINS_HTTPS_KEYSTORE_PASSWORD=yourpassword"
```

The password should be the one you used when you generated the .jks keystore file.

#### 2.4 Restart Jenkins and allow the firewall

```
sudo systemctl daemon-reload
sudo systemctl restart jenkins.service
sudo ufw allow 8443
```

Jenkins should now be accessible at:

```
https://engagesrv1.lutz.louisville.edu:8443
```

#### 2.5 To check the HTTPS status from PS:

```
(Invoke-WebRequest -Uri https://engagesrv1.lutz.louisville.edu:8443/login?from=%2F -UseBasicParsing).StatusCode
```

If the site is configured correctly, this will return:

```
200
```

#### 2.6 Add GitLab certificate to Java trust store:
For Jenkins to communicate Via SSL with GitLab we need to add GitLab certificate to Java trust store.
**Note:** you need to figure out where is your java trust store is in my case it is `/usr/lib/jvm/java-21-openjdk-amd64/lib/security/cacerts`

```
sudo keytool -import -trustcacerts -keystore /usr/lib/jvm/java-21-openjdk-amd64/lib/security/cacerts -storepass changeit -noprompt -alias gitlab -file /etc/gitlab/ssl/gitlab.crt  
```

## Additional Resources and Acknowledgements

### 🔗 Useful Links

- [HomeLab Series](https://youtu.be/OVr2G_OyV14?si=Yrth-7B8DNeaige6)
- [Understanding PKI and CA](https://smallstep.com/blog/everything-pki/)
- [GitLab Installation Guide (Official)](https://about.gitlab.com/install/#ubuntu)
- [Jenkins Installation Guide](https://www.jenkins.io/doc/book/installing/)
- [Step CA Documentation](https://smallstep.com/docs/step-ca/)
- [Step CLI Installation](https://smallstep.com/docs/step-cli/installation/)
- [Step CA Docker Hub](https://hub.docker.com/r/smallstep/step-ca)
- [GitLab Account Management](https://docs.gitlab.com/user/profile/account/create_accounts/)
- [Enable HTTPS in Jenkins](https://www.baeldung.com/ops/jenkins-enable-https)

### 🙏 Acknowledgements

This guide is inspired by official documentation and open-source communities around GitLab, Jenkins, and Smallstep. Special thanks to:
- [sass drew](https://www.youtube.com/@sassdrew8141) for his wonderful Youtube course about [HomeLab Series](https://youtu.be/OVr2G_OyV14?si=Yrth-7B8DNeaige6).
- [Mike Malone](https://www.linkedin.com/in/mmalone/) for his great article about [Understanding PKI and CA](https://smallstep.com/blog/everything-pki/)
- [baeldung](https://www.baeldung.com/authors) for their article about [Enable HTTPS in Jenkins](https://www.baeldung.com/ops/jenkins-enable-https)
- [GitLab team](https://about.gitlab.com/company/team/) for their excellent CE product and thorough documentation.
- [Smallstep](https://smallstep.com/about/) team for their open-source PKI tools and educational content.
- [Jenkins](https://www.jenkins.io/) contributors and maintainers for their robust CI/CD ecosystem.
- The broader DevOps and self-hosting community for sharing configurations, solutions, and best practices.

