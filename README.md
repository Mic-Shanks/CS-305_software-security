# CS-305: Software Security Portfolio

## Client Overview & Software Requirements
While working as a developer at Global Rain, my client was **Artemis Financial**, a financial consulting firm that builds individualized savings, retirement, investment, and insurance plans. Because Artemis Financial handles sensitive customer records through a public-facing web application, the company needed to modernize its legacy Java Spring Boot codebase by implementing **SHA-256** checksum verification for data integrity and enforcing **HTTPS/TLS** encryption for secure client-server communications.

## Vulnerability Identification & The Value of Secure Coding
During the assessment, I combined architecture reviews and manual code inspection with automated static dependency scanning to uncover unencrypted HTTP endpoints, missing checksum validation, and outdated third-party libraries containing known CVEs. Coding securely is essential because financial software is a primary target for eavesdropping and tampering. Building security directly into the codebase protects sensitive client data, prevents regulatory penalties and downtime, and preserves long-term customer trust.

## Challenges & Helpful Insights
The most challenging aspect of this project was configuring Spring Boot to enforce HTTPS over port `8443` using a locally generated X.509 self-signed certificate in a PKCS12 keystore and ensuring the browser recognized the certificate chain properly. Working through TLS handshake verification alongside **OWASP Dependency-Check** scanning was particularly valuable, as it demonstrated how cryptographic controls and automated CVE auditing work together to secure an application end to end.

## Increasing Layers of Security & Future Mitigation
I strengthened the application's security posture by generating an RSA-2048 self-signed certificate, configuring `application.properties` to enforce HTTPS/TLS traffic, and deploying a `/hash` endpoint using Java's native `MessageDigest` API to generate verifiable **SHA-256** checksums. In future projects, I will apply a defense-in-depth approach—combining OWASP secure coding guidelines, secrets management for keystore credentials, and automated dependency scanning in CI/CD pipelines—to prioritize and remediate risks early.

## Verifying Functionality & Security After Refactoring
After refactoring the codebase, I compiled and ran the application in Eclipse to verify that Tomcat initialized cleanly on port `8443 (https)` and that the `/hash` endpoint generated accurate SHA-256 digests over an encrypted TLS 1.3 connection. To verify that no new vulnerabilities were introduced, I ran a secondary static analysis with **OWASP Dependency-Check** and conducted a manual line-by-line review of the modified Java and configuration files.

## Helpful Resources, Tools, & Coding Practices
Several tools and practices from this course will carry directly into my future software engineering work:
* **OWASP Dependency-Check:** For scanning Maven dependencies (`pom.xml`) and catching critical/high-severity CVEs early.
* **Java Cryptography Architecture (`MessageDigest` / SHA-256) & `keytool`:** For implementing collision-resistant integrity checks and generating X.509 certificates for TLS.
* **Defense-in-Depth & Manual Code Auditing:** For identifying input validation, error handling, and configuration weaknesses before deployment.

## Showcasing This Work to Future Employers
From this assignment, I would showcase my **Artemis Financial Practices for Secure Software Report** alongside the refactored Spring Boot application. Together, they demonstrate my ability to audit an existing codebase, recommend and deploy industry-standard cryptographic ciphers, verify encrypted communications and data integrity, and communicate actionable remediation findings to stakeholders.
