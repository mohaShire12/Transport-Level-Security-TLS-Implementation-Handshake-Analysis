# Transport-Level Security (TLS) Implementation & Handshake Analysis

## Objective

The Transport-Level Security (TLS) project aimed to provide hands-on experience with secure communications over the internet by analyzing TLS handshake processes and implementing a local Public Key Infrastructure (PKI). The primary focus was to understand how encryption, authentication, and certificate-based trust are established between clients and servers. Through packet analysis, certificate generation, and HTTPS deployment, this project strengthened knowledge of network security, cryptography, and secure web server configuration.

### Skills Learned

* Understanding of TLS/SSL protocols and secure communication principles.
* Proficiency in analyzing TLS handshakes using Wireshark.
* Experience creating and managing a local Certificate Authority (CA).
* Ability to generate and sign X.509 certificates using OpenSSL.
* Knowledge of Public Key Infrastructure (PKI) concepts and certificate trust chains.
* Experience configuring Apache2 to support HTTPS connections.
* Understanding browser trust validation and certificate verification processes.
* Development of Linux system administration and troubleshooting skills.

### Tools Used

* **Wireshark** – Capturing and analyzing TLS network traffic.
* **OpenSSL** – Generating private keys, CSRs, and digital certificates.
* **Apache2** – Hosting a secure HTTPS-enabled web server.
* **Linux (Kali/Ubuntu)** – Operating environment for all security and administration tasks.

## Steps

### Step 1: Packet Analysis of a TLS Handshake

Wireshark was used to capture and analyze a live TLS session between a web browser and a secure website. The objective was to identify the key stages of the TLS handshake and understand how encryption parameters are negotiated.

**Ref 1: TLS Client Hello Packet**

<img width="875" height="437" alt="client helo" src="https://github.com/user-attachments/assets/97d57464-2341-4192-b643-bab5c5d5b0c6" />

The Client Hello packet was analyzed to observe the browser presenting supported TLS versions, cipher suites, and security extensions to the destination server.

**Ref 2: TLS Server Hello Packet**

<img width="851" height="389" alt="server helo" src="https://github.com/user-attachments/assets/c3234eac-37bb-4243-a3cb-9e2c0fbf6096" />

The Server Hello packet was examined to verify the selected cipher suite and review the server's certificate exchange process that initiates secure communication.

---

### Step 2: Creating a Local Certificate Authority (CA)

A private Certificate Authority was created using OpenSSL to simulate real-world PKI operations. This enabled the signing and validation of certificates within a controlled lab environment.

**Ref 3: Generating the Root CA Certificate**

<img width="596" height="385" alt="open ssl" src="https://github.com/user-attachments/assets/62cfecdf-bf53-4d59-9e77-ed5b139be9f6" />

OpenSSL was used to generate a Root CA private key and create a self-signed Root Certificate that would serve as the trusted authority within the lab.

**Ref 4: Verifying Certificate Files**

<img width="285" height="62" alt="ls" src="https://github.com/user-attachments/assets/8c8dd855-0464-483d-a811-3c3c153c4c60" />

The working directory was reviewed to confirm successful creation of the CA private key, certificate, and supporting PKI files.

---

### Step 3: Generating and Signing a Server Certificate

A dedicated certificate was created for the Apache web server. The server generated a Certificate Signing Request (CSR), which was then signed by the local Certificate Authority.

**Ref 5: Creating the Server Key and CSR**

<img width="643" height="260" alt="cert" src="https://github.com/user-attachments/assets/9acfbd76-4ab9-4471-b191-3a5c52f37558" />

A server private key and Certificate Signing Request (CSR) were generated to request a trusted certificate for the localhost web service.

**Ref 6: Signing the Server Certificate**

<img width="877" height="420" alt="certificate" src="https://github.com/user-attachments/assets/c8680536-cc2a-44b2-910b-a144e50b5312" />

The Root CA signed the CSR, producing a valid server certificate that could be deployed to secure HTTPS communications.

---

### Step 4: Configuring Apache2 for HTTPS

Apache2 was configured to use the newly created TLS certificate and private key, enabling encrypted communication over HTTPS.

**Ref 7: Initial Browser Trust Warning**

<img width="577" height="248" alt="local host" src="https://github.com/user-attachments/assets/b07b10eb-582b-483d-b061-0332ba05eb9e" />

When accessing the site through HTTPS, the browser displayed a trust warning because the custom Root CA was not yet recognized by the system trust store.

**Ref 8: Successful Secure Connection**

<img width="477" height="170" alt="confirm" src="https://github.com/user-attachments/assets/7b89a49d-6fa9-43b3-8f9f-c8273d776abe" />

After importing the custom Root CA certificate into the browser or operating system trust store, the HTTPS connection was successfully established and verified as secure.

---

### Project Outcome

This lab demonstrated the complete lifecycle of TLS implementation, from handshake analysis and certificate creation to secure web server deployment. Through practical application of cryptographic principles, PKI management, and HTTPS configuration, the project provided valuable experience in securing network communications and understanding the trust mechanisms used throughout modern web infrastructure.
