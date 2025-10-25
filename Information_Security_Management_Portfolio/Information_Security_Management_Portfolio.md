> **Prepared by**
>
> **Ansong George Kwame (N1268333) 22<sup>nd</sup> March, 2025**

# TABLE OF CONTENTS

0.  [Introduction 1](#introduction)

1.  [Purpose 1](#purpose)

2.  [Scope 1](#scope)

3.  [Tools Used 1](#tools-used)

4.  [System requirement Specifications 1](#system-requirement-specifications)

    1.  [External Users 1](#external-users)

    2.  [Internal Users 3](#internal-users)

5.  [Importance of Formal Specifications 4](#importance-of-formal-specifications)

<!-- -->

0.  [Wireframe of Bevo Web Application 5](#wireframe-of-bevo-web-application)

1.  [Flowchart Diagram 3](#flowchart-diagram)

2.  [UML Diagram 9](#uml-diagram)

3.  [Secure Design Principles Used 10](#secure-design-principles-used)

4.  [Security Mechanisms Considered 12](#security-mechanisms-considered)

<!-- -->

0.  [Development of Bevo Web Application 14](#development-of-bevo-web-application)

1.  [Implementation of Bevo Web Application 14](#implementation-of-bevo-web-application)

2.  [Security Standards Followed 21](#security-standards-followed)

3.  [Secure Programming Principles Used 23](#secure-programming-principles-used)

<!-- -->

0.  [Testing 24](#testing)

1.  [Static Analysis 24](#static-analysis)

2.  [Dynamic Analysis… 27](#dynamic-analysis)

3.  [Solutions To Problems Detected… 29](#solutions-to-problems-detected)

<!-- -->

0.  Model of Website With Petri Nets… 31

1.  [Abstraction level Chosen… 32](#abstraction-level-chosen)

2.  [Verification of System Properties 32](#verification-of-system-properties)

<!-- -->

6.  [References 40](#references)

7.  [Appendix 43](#appendix)

# INTRODUCTION

> Transportation has been a conduit for connecting people and places since time immemorial. However, getting access to transport has been a major problem. With the emergence of technology, it is now easier to access lots of things with a click anywhere you are (Mazur, 2022). The Bevo Car Rental System allows for easy online car booking with only a few clicks. Whether you cannot afford to own a car, are visiting away from home, or need transport services for another activity, this approach is extremely useful. This system offers a variety of cars based on consumer preferences and delivers them to their desired location.

# PURPOSE

> BevoCorp seeks to find a way to reduce operating expenses. Operating the customer portal, storing fleet data and records, renting cars to customers, and updating management on system status are all tasks that the system is intended to manage. The system does not meet any additional business requirements.

# SCOPE

> The system's functional scope is characterized by four modules: Customer Section, Web Portal, Fleet Management, and Reports and Analytics.

# TOOLS USED

- Sketch 3D – To design Bevo web application

- Snoopy – To design and animate petri net

- Charlie – To verify and validate system

- Workcraft – To design control flow graphs

# SYSTEM REQUIREMENT SPECIFICATIONS

# EXTERNAL USERS

## Customer Web

- Access information about the business and its activities

- Customer Service module to enable staff to provide information to customers.

## User Registration

## 

- Request personal details like name, address, phone number, email address, driver’s license, etc.

- Validate provided information and request multi-factor authentication (MFA)

- As an additional security measure, use CAPTCHAs to prevent spammers and bots.

- Store customer data in the system database and hash password

## User Login

- Request customer registered email and password.

- Check the system database for credentials.

- Allow the user to access and utilize the system's features if their credentials are legitimate; if not, prevent them from logging in.

## Vehicle Search

- Ask the customer for the car type, dates, and pickup and drop-off locations.

- Look through the database for vehicles that fit the customer's needs.

- Display the search results to customer

- Only show vehicles that are currently available for rent during search

## Vehicle Reservation

- Request customer to select desired vehicle, pickup and drop-off locations and payment details.

- Check the accuracy of the information entered and the availability of the chosen vehicle.

- Support block reservations for more than one car at a time.

- Confirm the reservation and pay through a secure payment gateway.

- Generate reservation confirmation when payment is verified and send copy to email.

## Vehicle Pickup

- Request customer to present reservation confirmation and a valid driver's license.

- Confirm the authenticity of the presented documents and check vehicle's condition.

- Deliver the required instructions and turn over the car to the customer.

## Vehicle Return

- Request customer to return the car at the designated location and time.

- Check vehicle's condition and verify the fuel level.

- Accept vehicle from customer and update reservation status.

## Billing and Feedback

- Generate invoice for rental charges and send it to customer

- Request customer for feedback and ratings about service experience

- Store feedback and ratings in the system database for scrutiny and improvement.

# INTERNAL USERS

## User Login

- Request to enter their username and password.

- Verify credentials against system database.

- If credentials are valid, grant access to resources and functionalities they are authorized to else deny.

## Vehicle Management

- Request to select the desired car management task (add, delete, modify).

- If task is to add a new vehicle, request to enter vehicle details (make, model, year, type, location, availability).

- If task is to delete a vehicle, request staff to select from database and confirm deletion.

- If the task is to modify a vehicle, request to select vehicle from database and update desired details.

- Fleet management module to track vehicle location at specific time by aid of GPS.

- Fleet management module to track vehicle maintenance by recording mileage or usage time.

## User Management

- Role-based access control lists for user rights.

- Ask to choose the preferred user management task (modify, add, or delete).

- If task is to add a new user, request user to enter user details (name, address, phone number, email address, designation, role).

- If task is to delete a user, request user to select user from database and confirm deletion.

- If task is to modify a user, request user to select the user from database and update desired details.

- Daily File Backup generation of all data for an external export for the purpose of data loss prevention.

- Module to tack user audit trail to know activity of usage.

## Reservation Management

## 

- Ask the user to choose the preferred reservation management task (cancel, view, or modify).

- Show information about all reservations or based on specific criteria if the task is to view reservations.

- If task is to modify a reservation, request user to select reservation from database and update the desired details.

- If the task involves canceling a reservation, ask the user to confirm the cancellation by selecting from the database.

## Payment Management

- Request admin to select desired payment management task (view, refund).

- If task is to view payment history, display payment details for all payments or based on selected criteria.

- If task is to refund a payment, request user to select the payment from database and initiate the refund process.

- Validate payment information and generate "Rental Agreement”. This ensures that the employee has actually reviewed and confirmed payment.

- Request customer signature on the "rental agreement.

## Report Management

- Report and Analytics Module to generate reports on the business's operations.

- Request user to select desired report type (car inventory, rental history, revenue, maintenance history, etc.).

- Generate report based on selected criteria and display it to the user

# IMPORTANCE OF FORMAL SPECIFICATIONS

> In developing software, accuracy and dependability are critical. Formal specification becomes an essential component of the development process. It has advantages that go well beyond appearances (Alhuwaidi, 2023). This was applied to the development of Bevo for the following reasons:

- The ambiguity of traditional natural language requirements frequently causes developers, designers, and stakeholders to misunderstand one another. By using mathematical notations and formal languages, it eliminates uncertainty and guarantees a precise and common understanding of the system's requirements.

- Early error and problem detection is a crucial cost-cutting strategy. This is where formal specification comes in handy, acting as a potent tool for identifying mistakes, discrepancies, and omissions in early phases.

- A strong foundation for rigorous verification and validation procedures is provided by formal specification. By using mathematical analyses and proofs, developers may guarantee rigorous adherence to specifications, thereby lowering the frequency of flaws and vulnerabilities.

- Formal specification also acts as thorough documentation archives that outline the needs and behavior of the software. It provides a carefully recorded point of reference for understanding the software's intended behavior, which is essential in a constantly changing development environment.

- It supports software architecture's modularity and reusability. It is quicker to integrate components and deploy them in different settings when interfaces are clearly defined and contracts are officially specified.

- As the guarantee of software systems' safety, security, and dependability, formal specifications become essential in areas that require rigorous adherence to legal and regulatory compliance norms.

- An essential component of software development is quality assurance. FS play a significant role in quality assurance by making it easier to build systems that accurately achieve their stated goals, which increases user happiness and trust.

- Despite the first appearance of increased resource and effort allocation, it has significant long-term cost-saving benefits. Issues are more economical to identify and fix early in the development process than they are after deployment, when costs always increase in response.

# WIREFRAME OF BEVO WEB APPLICATION

## Flowchart Diagram

## 

> <img src="images/media/image1.jpeg" style="width:6.25337in;height:8.155in" />
>
> *Figure 1. Customer Algorithm Flowchart*
>
> <img src="images/media/image2.png" style="width:5.87371in;height:8.575in" />
>
> *Figure 2. Staff Algorithm Flowchart*
>
> <img src="images/media/image3.jpeg" style="width:5.86559in;height:8.7325in" />
>
> *Figure 3. Overall System Algorithm Flowchart*

## UML Diagram

<img src="images/media/image4.png" style="width:5.78692in;height:8.41375in" />

> *Figure 4. UML Diagram of Bevo Car Rental System*

# SECURE DESIGN PRINCIPLES USED

> Like any other booking platform, online vehicle rental systems must be secure. Maintaining the safety of the rental car process while managing personal, financial, and vehicle-specific data presents a special challenge for car rental systems (De, 2022). The secure design guidelines used for Bevo online vehicle rental website are as follows:

## Principle of Least Privilege (PoLP)

> It is wise to restrict who has access to sensitive data stored in the system. Most likely, the person who takes phone calls and arranges meetings does not require access to all of the private data. However, a finance manager most likely needs access to that data.
>
> In the event that an account is compromised, the amount of information that an attacker can access is reduced because users are granted only the privileges required to perform their duties (Experts, 2024).

## Principle of Separation of Duties

> A user who is in charge of sales should not be able to offer discounts in a car rental system. In an attempt to increase sales, that user may be motivated to offer rental discounts and may choose to make bad choices regarding those discounts. Rather, a discount should require approval from a manager or other authority before the sale is finalized. By preventing any one person from having total control over a sensitive process, the division of important tasks among several people greatly lowers the risk of fraud, misuse, and errors. This effectively establishes a system of checks and balances to protect sensitive data and systems (Sailpoint, 2023).

## Principle of Defense in Depth

> The idea is to create a multi-layered defense system so that if one layer is bypassed or compromised, other layers still provide protection, ensuring that, no matter how sophisticated the attack, there are multiple layers of protection in place to prevent, detect, and respond to threats while minimizing the impact and ensuring business continuity (Creative Networks, 2024).

## Principle of Failing Securely

> When a system encounters an error or failure, it should default to a secure state, preventing sensitive information from being exposed and minimizing potential damage by restricting access or functionality rather than allowing unauthorized actions when things go wrong (Alphazetta, 2023).
>
> The same concept is applied to Bevo car rental design. A system that is built to fail safely only allows access to certain areas of the system after each step is successfully finished.

5.  **Principle Of Economy Of Mechanism**

> Because simple, less complicated designs have fewer parts, they operate and require fewer checks and tests, hence reducing the likelihood of errors. The interfaces between components are the most vulnerable and prone to errors in any system. Simple security systems are also simpler for administrators and end users to comprehend, which guarantees that there are fewer obstacles to effective setup and operation (Jones IT, 2024).
>
> It is crucial to make sure that, in the name of simplicity, no crucial features or security precautions are sacrificed.

## Principle of Auditing Security Event

> Any significant security-related occurrence within the system, whether a successful or failed attempt to access data, modify settings, or perform an action, should be recorded and logged as an "audit event" to enable later analysis and investigation of potential security breaches or compliance issues (ZenGRC, 2024). Because the car rental system will store sensitive data, all security-relevant actions should be captured in detail for accountability and monitoring purposes.

7.  **Principle Of Complete Mediation**

> When a user attempts to read a file on a server, a system "mediates the action" by assessing the user's authorization. If the user is allowed, the system provides the resources needed to complete the action; if not, it is denied. If the user tries to read the file again, the system must confirm that the user still has the necessary authorization. Most systems would cache the results of the first check and approve the subsequent requests based on the cached result, leading to a security lapse (Wagner, 2021).
>
> The Bevo system should prevent such incidents, which aims to stop threat actors from using social engineering methods to steal or alter private information. Applying this principle reduces security flaws caused by inconsistent or insufficient access control checks.

# SECURITY MECHANISMS CONSIDERED

## Authentication and Authorization

- Multi-factor authentication (MFA) to secure accounts for both internal and external users by adding an extra layer of security to provide multiple forms of identification to access sensitive systems significantly reducing the risk of unauthorized access even if a password is compromised, making it a vital tool for protecting critical data and code (Martinez, 2024).

- Per their roles, various users would have limited access to data and features to enable security confidentiality (Porter, 2024). For instance, pricing algorithms and fleet management of internal system details should not be accessible to a customer.

- Session timeouts, secure cookies, and token-based authentication that terminates when users log out or after a certain period of inactivity to prevent unauthorized access (Matias, 2024).

## Encryption Techniques

- Utilizing Transport Layer Security (TLS) to encrypt data as it travels between the user's browser and website. This lessens the chance of hackers intercepting private data, such as payment information, through man-in-the-middle (MITM) attacks (Keepnet, 2024).

- When stored in a database, sensitive data should be encrypted with Advanced Encryption Standard (AES), specifically AES-256, as it offers a strong balance of security and performance (Frontegg, 2025).

## Input Validation and Sanitization

- Making sure user input is cleaned and verified, particularly for reservations, search terms, and reviews to prevent SQL injection attacks (Maury, 2025).

- Employ anti-CSRF tokens to authenticate requests made on behalf of users to lower the risk of CSRF attacks (Dizdar, 2022).

## Secure Payment Processing

- Ensure payment systems are compliant with PCI-DSS standards for securely handling payment card data (Barney, 2024).

- Using tokenization, which replaces sensitive credit card details with a unique identifier (token), reduces the risk of data breaches (Stripe, 2023).

## Fraud Detection and Prevention

- Machine learning algorithms to detect suspicious behavior, such as unusual booking patterns, multiple bookings from the same IP address, or irregular credit card activity. This can help identify potential fraud and prevent it before it occurs (Stripe, 2023).

- Checking the geolocation of a customer’s IP address during the booking process to help detect anomalies (e.g., bookings from countries where the service doesn’t operate) and prevent fraudulent transactions (Scrancher, 2024).

## Data Privacy and Compliance

- Ensuring website conforms with GDPR or DPA by offering clear consent forms, data access requests and the option to remove user data and ensure misuse.

- Minimizing personal information by only gathering what is required for vehicle rentals to reduce risk of data breaches and protect user privacy.

- Ensure user consent is sought before collecting their data and let them know how it will be used, stored, and processed to build trust (Hikia, 2022).

## User Education and Awareness

- Training users to create secure passwords and to spot phishing attempts.

- Train support staff to spot and safely handle common security threats such as phishing scams, identity theft, and fraudulent reservations.

# DEVELOPMENT OF BEVO WEB APPLICATION

# IMPLEMENTATION OF BEVO WEB APPLICATION

<img src="images/media/image5.jpeg" style="width:6.32312in;height:3.55667in" />

> *Figure 5. Home webpage of Bevo Car Rental*

<img src="images/media/image6.jpeg" style="width:6.32523in;height:3.55667in" />

> *Figure 6. Sign-In Page*
>
> <img src="images/media/image7.jpeg" style="width:6.32378in;height:3.55667in" />
>
> *Figure 7. Reset Password Page*

<img src="images/media/image8.jpeg" style="width:6.32523in;height:3.55667in" />

> *Figure 8. Password Reset Sent screen*
>
> <img src="images/media/image9.jpeg" style="width:6.32378in;height:3.55667in" />
>
> *Figure 9. New password entry page*

<img src="images/media/image10.jpeg" style="width:6.32523in;height:3.55667in" />

> *Figure 10. Customer Registration page*
>
> <img src="images/media/image11.jpeg" style="width:6.32378in;height:3.55667in" />
>
> *Figure 11. 2-Factor Authentication page*

<img src="images/media/image12.jpeg" style="width:6.32557in;height:3.55667in" />

> *Figure 12. Account Registration Complete screen*
>
> <img src="images/media/image13.jpeg" style="width:6.32378in;height:3.55667in" />
>
> *Figure 13. Car Search page*

<img src="images/media/image14.jpeg" style="width:6.32557in;height:3.55667in" />

> *Figure 14. Additional services page*
>
> <img src="images/media/image15.jpeg" style="width:6.32378in;height:3.55667in" />
>
> *Figure 15. Payment page*

<img src="images/media/image16.jpeg" style="width:6.32557in;height:3.55667in" />

> *Figure 16. Booking Confirmation page*
>
> <img src="images/media/image17.jpeg" style="width:6.32312in;height:3.55667in" />
>
> *Figure 17. Edit Booking page*

<img src="images/media/image18.jpeg" style="width:6.3259in;height:3.55667in" />

> *Figure 18. Internal User Dashboard*
>
> <img src="images/media/image19.jpeg" style="width:6.32312in;height:3.55667in" />
>
> *Figure 19. Terms and Conditions page*

# SECURITY STANDARDS FOLLOWED

> While developing Bevo online car rental platform, it was crucial to implement security standards to protect sensitive data, maintain system integrity, ensure compliance with regulations, and build trust with customers. Here are the key security standards that were followed during the development:

## Payment Card Industry Data Security Standard (PCI DSS)

> Bevo online car rental platform handles payment information such as credit card details. Compliance with PCI DSS ensures that payment data is securely processed, stored, and transmitted in a secured environment by encrypting payment card information and implementing strong authentication for users making payments. Regular testing and monitoring of payment systems for vulnerabilities and restricting access to payment information only to authorized personnel (Barney, 2024).

## General Data Protection Regulation (GDPR)

> Because Bevo car rental service is available to users in the EU, GDPR compliance is mandatory. GDPR protects personal data and ensures that individuals have control over their personal information by obtaining explicit consent from customers before collecting personal data and allowing customers to access, update, and delete their data. Also implementing data encryption both at rest and in transit and conducting privacy impact assessments for data processing activities (Irwin, 2024).

## ISO/IEC 27001 (Information Security Management)

> It helps establish a framework to ensure that data on Bevo platform is protected from unauthorized access, alteration, or destruction by developing an Information Security Management System (ISMS) to oversee security controls and implementing access control policies to restrict sensitive data access. Regular conduction of risk assessments to identify and mitigate vulnerabilities. And also providing continuous monitoring of information security processes (Kirvan, 2025).

## SOC 2 (Service Organization Control 2)

> These standards are relevant for cloud service providers that handle sensitive customer data and since Bevo online car rental platform uses third-party cloud services, SOC 2 ensures that these services meet strict security, availability, and privacy requirements by monitoring and auditing third-party services for compliance with SOC 2 principles (Chipeta, 2024).

## Cybersecurity Frameworks (NIST CSF, CIS Controls)

> Bevo systems and data follow the NIST CSF’s five core functions: Identify, Protect, Detect, Respond, and Recover. The system uses CIS controls for implementing specific technical security measures, like firewalls, endpoint protection, and incident response procedures (Bresnahan, 2025).

6.  **Authentication and Authorization Standards (OAuth 2.0, OpenID Connect)** The system uses token-based authentication and authorization mechanisms to ensure that only authorized users can access the car rental platform’s services. It also ensures third-party services can access the platform on behalf of users without exposing passwords. The OpenID Connect for user authentication enables single sign-on (SSO) across multiple services and

> multi-factor authentication (MFA) for sensitive actions (e.g., account login, booking, payment processing) (Okta, 2024).

# SECURE PROGRAMMING PRINCIPLES USED

> When developing software, coding practices, strategies, and choices are guided by secure programming principles. Their goal is to make sure that written code reduces security flaws (Thurmond, 2023). There are numerous approaches and levels of complexity that can be used to solve development tasks. Below are the principles applied in the development of this application.

## Input Validation

> This principle verifies that values provided by a user match the programmer's expectations before allowing any further processing (McCarvill, 2023). Any input that violates this rule will be marked as invalid. It is a security measure that helps protect against various attacks, such
>
> as SQL injection, cross-site scripting (XSS) and buffer overflow, effectively safeguarding data integrity and application functionality.

## Error Handling and logging

> It must be made sure that, in the event of an error—expected or unexpected—the application remains secure and that users are not exposed to any internal information, including stack traces (Chauhan, 2023). This practice is crucial in ensuring the system remains secure, performs well, and provides a seamless user experience while safeguarding sensitive customer data and preventing exploitation by hackers.

## Cryptographic Practices

> Using contemporary cryptographic algorithms like Triple DES, AES, and RSA to encrypt sensitive data and adhering to secure key management best practices will boost the code's security in the case of a breach.

## Secure File Uploads

> File upload features on the Bevo car rental platform may allow users to upload identification documents or other sensitive files. These features can be exploited if not properly secured by
>
> validating file types and size limits to ensure only allowed file types (e.g., PDFs, images) can be uploaded and scanning uploaded files for malware or viruses before processing them.
>
> Additionally, to protect sensitive data and avoid direct browser access, files are kept outside of the web root directory.

## Cross-Site Scripting (XSS) Prevention

> XSS prevention is crucial because these attacks can have far-reaching consequences, including stealing sensitive user data, hijacking sessions, damaging a website’s reputation, and violating regulatory requirements (Sentinelone, 2024). By implementing strong prevention mechanisms such as input validation and output encoding and using modern security policies like CSP, web applications can significantly reduce the risk of XSS attacks and protect both their users and the integrity of their systems.

## Regular Security Testing

> Frequent security testing, such as code reviews and penetration testing, aids in locating and fixing system vulnerabilities. It helps to protect the system from the most recent threats and vulnerabilities (SDUK, 2023).

# TESTING

> The next phase of our development was testing the application to evaluate and verify that the intended functions specified in the requirement specifications are met and identify to fix defects (bugs, errors) in the software, ensuring a high-quality product is released. To accomplish this, white-box testing was used on various units if the system.

# STATIC ANALYSIS

## Login

1.  function login() {

2.  let email = document.getElementById("email").value; // Read user input

3.  let password = document.getElementById("password").value;

4.  let users = {

5.  "<user@example.com>": { password_hash: "5f4dcc3b5aa765d61d8327deb882cf99", salt: "12345" }

> 6 };

7.  if (!users\[email\]) { // Check if user exists

8.  alert("Invalid email");

9.  return;

> 10 }

11. let stored_hash = users\[email\].password_hash; // Retrieve stored password hash

12. let stored_salt = users\[email\].salt; // Retrieve stored salt

13. let hashed_password = hashPassword(password, stored_salt); // Compute hashed password

14. if (hashed_password === stored_hash) { // Compare passwords

15. alert("Login successful");

16. } else {

17. alert("Invalid password");

> 18 }
>
> 19 }

## Data Flow Analysis

<table>
<colgroup>
<col style="width: 17%" />
<col style="width: 38%" />
<col style="width: 43%" />
</colgroup>
<thead>
<tr>
<th><blockquote>
<p><strong>NO.</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>REFERENCE</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>DEFINITION</strong></p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr>
<td><blockquote>
<p>1</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr>
<td><blockquote>
<p>2</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>{email}</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>3</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>{password}</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>4</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>{users}</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>5</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>{“user@example”}</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>6</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr>
<td><blockquote>
<p>7</p>
</blockquote></td>
<td><blockquote>
<p>{(!users[email])}</p>
</blockquote></td>
<td></td>
</tr>
<tr>
<td><blockquote>
<p>8</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>{“Invalid email"}</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>9</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr>
<td><blockquote>
<p>10</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr>
<td><blockquote>
<p>11</p>
</blockquote></td>
<td><blockquote>
<p>{ users[email].password_hash}</p>
</blockquote></td>
<td><blockquote>
<p>{stored_hash}</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>12</p>
</blockquote></td>
<td><blockquote>
<p>{ users[email].salt}</p>
</blockquote></td>
<td><blockquote>
<p>{stored_salt}</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>13</p>
</blockquote></td>
<td><blockquote>
<p>{hashPassword(password,</p>
<p>stored_salt)}</p>
</blockquote></td>
<td><blockquote>
<p>{hashed_password}</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>14</p>
</blockquote></td>
<td><blockquote>
<p>{(hashed_password === stored_hash)}</p>
</blockquote></td>
<td></td>
</tr>
<tr>
<td><blockquote>
<p>15</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>{“Login successful”}</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>16</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr>
<td><blockquote>
<p>17</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>{“Invalid password”}</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>18</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr>
<td><blockquote>
<p>19</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

> *Table 1. Data Flow Analysis for Login*

## Control Flow Graph

<img src="images/media/image20.jpeg" style="width:3.61588in;height:7.10479in" />

> *Figure 20. Control Flow Graph for Login*

# DYNAMIC ANALYSIS

> **HTML CODE FOR LOGIN**

<img src="images/media/image21.jpeg" style="width:6.44849in;height:5.25937in" />

> *Figure 21. HTML code for login*

## Edge Test Cases

<table style="width:100%;">
<colgroup>
<col style="width: 9%" />
<col style="width: 17%" />
<col style="width: 28%" />
<col style="width: 19%" />
<col style="width: 24%" />
</colgroup>
<thead>
<tr>
<th><blockquote>
<p><strong>Test Case ID</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>Test Scenario</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>Input Email</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>Input Password</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>Expected Output</strong></p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr>
<td><blockquote>
<p>TC_E1</p>
</blockquote></td>
<td><blockquote>
<p>Valid email and correct password</p>
</blockquote></td>
<td><blockquote>
<p><a href="mailto:user@example.com">user@example.com</a></p>
</blockquote></td>
<td><blockquote>
<p>password123</p>
</blockquote></td>
<td><blockquote>
<p>Login successful</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>TC_E2</p>
</blockquote></td>
<td><blockquote>
<p>Valid email but</p>
<p>incorrect password</p>
</blockquote></td>
<td><blockquote>
<p><a href="mailto:user@example.com">user@example.com</a></p>
</blockquote></td>
<td><blockquote>
<p>wrongpassword</p>
</blockquote></td>
<td><blockquote>
<p>Invalid password</p>
</blockquote></td>
</tr>
</tbody>
</table>

<table style="width:100%;">
<colgroup>
<col style="width: 9%" />
<col style="width: 17%" />
<col style="width: 28%" />
<col style="width: 19%" />
<col style="width: 24%" />
</colgroup>
<thead>
<tr>
<th><blockquote>
<p><strong>Test Case ID</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>Test Scenario</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>Input Email</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>Input Password</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>Expected Output</strong></p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr>
<td><blockquote>
<p>TC_E3</p>
</blockquote></td>
<td><blockquote>
<p>Non-existent email</p>
</blockquote></td>
<td><blockquote>
<p><a href="mailto:fake@example.com">fake@example.com</a></p>
</blockquote></td>
<td><blockquote>
<p>password123</p>
</blockquote></td>
<td><blockquote>
<p>Invalid email</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>TC_E4</p>
</blockquote></td>
<td><blockquote>
<p>Empty email field</p>
</blockquote></td>
<td><blockquote>
<p>""</p>
</blockquote></td>
<td><blockquote>
<p>password123</p>
</blockquote></td>
<td><blockquote>
<p>Invalid email</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>TC_E5</p>
</blockquote></td>
<td><blockquote>
<p>Empty password field</p>
</blockquote></td>
<td><blockquote>
<p><a href="mailto:user@example.com">user@example.com</a></p>
</blockquote></td>
<td><blockquote>
<p>""</p>
</blockquote></td>
<td><blockquote>
<p>Invalid password</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>TC_E6</p>
</blockquote></td>
<td><blockquote>
<p>SQL Injection attempt in email</p>
</blockquote></td>
<td><blockquote>
<p>"admin' OR 1=1 --"</p>
</blockquote></td>
<td><blockquote>
<p>any</p>
</blockquote></td>
<td><blockquote>
<p>Invalid email</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>TC_E7</p>
</blockquote></td>
<td><blockquote>
<p>SQL Injection attempt in password</p>
</blockquote></td>
<td><blockquote>
<p><a href="mailto:user@example.com">user@example.com</a></p>
</blockquote></td>
<td><blockquote>
<p>"password' OR '1'='1"</p>
</blockquote></td>
<td><blockquote>
<p>Invalid password</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>TC_E8</p>
</blockquote></td>
<td><blockquote>
<p>Very long password input</p>
</blockquote></td>
<td><blockquote>
<p><a href="mailto:user@example.com">user@example.com</a></p>
</blockquote></td>
<td><blockquote>
<p>"A".repeat(1000)</p>
</blockquote></td>
<td><blockquote>
<p>Invalid password</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>TC_E9</p>
</blockquote></td>
<td><blockquote>
<p>Special characters in</p>
<p>email</p>
</blockquote></td>
<td><blockquote>
<p><a href="mailto:user%2Btest@example.com">"user+test@example.com</a>"</p>
</blockquote></td>
<td><blockquote>
<p>password123</p>
</blockquote></td>
<td><blockquote>
<p>Invalid</p>
<p>email (Depends on email validation rules)</p>
</blockquote></td>
</tr>
</tbody>
</table>

> *Table 2. Edge test case for login*

## Path Coverage Test Cases

> The login function has multiple execution paths:
>
> Path 1: Email exists and password matches (Successful login) Path 2: Email exists but password is incorrect (Invalid password) Path 3: Email does not exist (Invalid email)

<table style="width:86%;">
<colgroup>
<col style="width: 14%" />
<col style="width: 16%" />
<col style="width: 35%" />
<col style="width: 20%" />
</colgroup>
<thead>
<tr>
<th><blockquote>
<p><strong>Test Case ID</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>Path Covered</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>Test Scenario</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>Expected Output</strong></p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr>
<td><blockquote>
<p><strong>TC_P1</strong></p>
</blockquote></td>
<td><blockquote>
<p>Path 1</p>
</blockquote></td>
<td><blockquote>
<p>Valid email &amp; correct password</p>
</blockquote></td>
<td><blockquote>
<p><strong>Login successful</strong></p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p><strong>TC_P2</strong></p>
</blockquote></td>
<td><blockquote>
<p>Path 2</p>
</blockquote></td>
<td><blockquote>
<p>Valid email &amp; incorrect password</p>
</blockquote></td>
<td><blockquote>
<p><strong>Invalid password</strong></p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p><strong>TC_P3</strong></p>
</blockquote></td>
<td><blockquote>
<p>Path 3</p>
</blockquote></td>
<td><blockquote>
<p>Non-existent email</p>
</blockquote></td>
<td><blockquote>
<p><strong>Invalid email</strong></p>
</blockquote></td>
</tr>
</tbody>
</table>

> *Table 3. Path coverage test for login*

## Statement Coverage Test Cases

> To ensure all lines of the function execute at least once, each condition is covered

<table style="width:56%;">
<colgroup>
<col style="width: 14%" />
<col style="width: 23%" />
<col style="width: 18%" />
</colgroup>
<thead>
<tr>
<th><blockquote>
<p>Test Case ID</p>
</blockquote></th>
<th><blockquote>
<p>Executed Statements</p>
</blockquote></th>
<th><blockquote>
<p>Scenario</p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr>
<td><blockquote>
<p>TC_S1</p>
</blockquote></td>
<td><blockquote>
<p>Line 1-9</p>
</blockquote></td>
<td><blockquote>
<p>Successful login</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>TC_S2</p>
</blockquote></td>
<td><blockquote>
<p>Line 1-4</p>
</blockquote></td>
<td><blockquote>
<p>Invalid email</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>TC_S3</p>
</blockquote></td>
<td><blockquote>
<p>Line 1, 5-10</p>
</blockquote></td>
<td><blockquote>
<p>Invalid password</p>
</blockquote></td>
</tr>
</tbody>
</table>

> *Table 4. Statement coverage test for login*

# SOLUTIONS TO PROBLEMS DETECTED

## Issue 1 (Input Validation)

> Invalid data, such as phone numbers, weak passwords, or incorrect email formats, may be processed as a result of the input validation logic's inefficiency or incompleteness. This can also lead to SQL injections.

## Solution

- Make sure the email is formatted correctly, use built-in validation libraries or regex.

- Validate passwords by enforcing stringent requirements, such as minimum length, special characters, capital letters, etc.

- Verify that the phone number is formatted correctly, taking into consideration the length and country code.

- Validate the driver's license by making sure the number adheres to a certain format, which can be checked with the issuing authority or by using regex.

## Issue 2 (Inadequate Two-Factor Authentication (2FA) Handling)

> The two-factor authentication (2FA) system is critical for securing the user registration process. If the system fails to handle verification properly or if there is no timeout for verification codes, it can leave the account vulnerable.

## Solution

- Implement timeout logic for verification codes to ensure they expire after a set period (e.g., 10 minutes).

- Ensure rate-limiting for sending verification codes to avoid abuse (e.g., users cannot request codes too frequently).

## Issue 3 (Inefficient Database Operations)

> Storing all user data in the same table without normalization can lead to inefficiency and difficulty in maintaining the database schema.

## Solution

- Normalize the database schema by separating sensitive information like passwords, verification codes, and 2FA methods into separate tables with proper relationships between them.

- Consider adding indexing to columns like email and phone number to speed up queries.

# MODEL OF WEBSITE WITH PETRI NET

<img src="images/media/image22.jpeg" style="width:6.18556in;height:3.66844in" />

> *Figure 22. Petri Net of Bevo Application*

<img src="images/media/image23.jpeg" style="width:6.18452in;height:3.86104in" />

> *Figure 23. Reachability graph of Bevo application*

# ABSTRACTION LEVEL CHOSEN

> In the Bevo System, a high abstraction level was chosen. Using high abstraction models in formal methods allows for a clearer focus on the essential properties and behaviors of the system, making verification more manageable and efficient. It helps ensure that correctness is built into the system from the outset, reduces complexity, and increases the scalability of verification efforts (O., et al., 2024). Additionally, high abstraction models are easier to communicate, collaborate on, and maintain. It also offers better performance in verification tasks by reducing state space complexity and promoting reusability and flexibility. However, the level of abstraction was chosen carefully, as too much abstraction might lead to oversimplified models that omit important details for verification.
>
> To ensure the accuracy and dependability of the system, a one-big model approach was selected for the formal methods for Bevo. Using a one-big model approach guarantees that every state, interaction, and behavior of the system is represented in a single framework. This enables more consistent, thorough system representation, holistic verification, and improved reasoning about system-wide properties. It eliminates the hassle of managing several models and guaranteeing their consistency, making it easier to verify intricate behaviors and interactions. Even though large models can be difficult to manage and scale, the tools available in formal methods are made to handle this complexity, so the one big model approach is frequently more effective for thorough and trustworthy verification (Brooker, 2024).

# VERIFICATION OF SYSTEM PROPERTIES

> **Property 1**: "If a user successfully creates an account, they will eventually be able to log in."
>
> **CTL**: AG (CustomerAccountCreated → EF CustomerLoginSuccessful)
>
> <img src="images/media/image24.jpeg" style="width:6.30089in;height:1.93229in" />
>
> *Figure 24. Model checking of property1*
>
> **Interpretation**: This property proves true and asserts that once an account is created, the user will eventually log in successfully. It ensures that account creation leads to the ability to log in at some point in the future.
>
> **Property 2**: "If the user enters incorrect credentials, they will not be logged in."
>
> **CTL**: AG (InvalidCredentials → AX !CustomerLoginSuccessful)

<img src="images/media/image25.jpeg" style="width:6.31278in;height:1.93594in" />

> *Figure 25. Model checking of property2*
>
> This property proves true and ensures that if incorrect credentials are entered, the user will not be logged in in the next state (AX). It prevents any possibility of login success when the credentials are incorrect.
>
> **Property 3**: “If a car is picked up, it will eventually be returned.”
>
> **CTL:** AG (CarPickedUp → EF CarReturned)

<img src="images/media/image26.jpeg" style="width:6.31046in;height:2.35583in" />

> *Figure 26. Model checking of property3*
>
> **Interpretation**: The property proves true and ensures that in all possible execution paths, if a car is picked up**,** the car will eventually be returned at some point in the future. This ensures that a picked-up car is not left in a "never returned" state.
>
> **Property 4**: “If damage occurs**,** then it must eventually be paid for; otherwise**,** the car cannot be accepted as not rented**.”**
>
> **CTL**: AG (CarDamaged → (EF DamagePaid → EF CarAccepted))
>
> <img src="images/media/image27.jpeg" style="width:6.2038in;height:2.4675in" />
>
> *Figure 27. Model checking of property4*
>
> **Interpretation:** The property proves true and asserts that in all possible execution paths, if damage occurs, the system ensures that the damage is eventually paid for before the car can eventually be accepted; otherwise, the car will not be accepted. This ensures that any damage to a car is handled appropriately, and the system guarantees that unpaid damage prevents the car from being accepted back into the system, possibly after a rental period.
>
> **Property 5**: “User must add pickup location and time as well as drop-off location and time before the booking proceeds.”
>
> **CTL:** AG (PickupLocationSelected && PickupDateAndTimeSelected && DropoffLocationSelected && DropoffTimeSelected -\> EF CarRentalBooked)

<img src="images/media/image28.png" style="width:6.32571in;height:1.6in" />

> *Figure 28. Model checking of property5*
>
> **Interpretation:** The property proves true and asserts that in all possible execution paths, pickup location, pickup time, drop-off location, and drop-off time must be selected before the system proceeds to booking. This ensures a clearly defined rental period and guarantees accurate billing, as well as management of inventory.
>
> **Property 6**: “If payment is successful, then a booking confirmation is generated”.
>
> **CTL:** AG (PaymentSuccessful -\> EF BookingReceiptGenerated)

<img src="images/media/image29.png" style="width:5.56071in;height:2.67in" />

> *Figure 29. Model checking of property6*
>
> **Interpretation**: This property proves true and expresses that the generation of the booking receipt depends on the successful payment, ensuring that the transaction is complete, valid, and properly recorded.
>
> **Property 7**: "Selecting additional services or not does not stop the user from booking.”
>
> **CTL:** AG (AdditionalServicesSelected -\> EF booking) && AG (!AdditionalServicesSelected -\> EF booking)
>
> <img src="images/media/image30.jpeg" style="width:6.31289in;height:1.46667in" />
>
> *Figure 30. Model checking of property7*
>
> **Interpretation**: This property proves true and asserts that the choice of selecting additional services (whether true or false) has no effect on the ability to proceed with booking. The formula ensures that if the user selects or does not select any of these additional services, they are still able to complete the booking.
>
> **Property 8: "**Creating an account does not automatically log the user in.**” CTL:** AG (CustomerAccountCreated -\> AF !CustomerLoginSuccessful)
>
> <img src="images/media/image31.png" style="width:5.40556in;height:2.91562in" />
>
> *Figure 31. Model checking of property8*
>
> **Interpretation**: This property proves true and asserts that creating an account does not automatically log the user in. The user can create the account and then need to log in manually to access their personal information, bookings, etc. Automatically logging in after account creation could increase the risk of bots or malicious users abusing the system. By requiring
>
> a manual login**,** the system adds an extra layer of security by ensuring that the account was intentionally created and is being accessed by the user, not an automated system.
>
> **Property 9**: “User can always log back in after logging out.”
>
> **CTL:** AG (CustomerLoggedOut -\> EF CustomerLoginSuccessful)

<img src="images/media/image32.png" style="width:6.30332in;height:2.53125in" />

> *Figure 32. Model checking of property9*
>
> **Interpretation**: This property proves true and guarantees that if the user is logged out at any point, there will always be a future state where they can log back in, ensuring availability of their information and transaction.
>
> **Property 10:** “User cannot search for a car without logging in first.”
>
> **CTL**: AG (searchForCar -\> EF loggedIn)
>
> <img src="images/media/image33.png" style="width:6.29916in;height:2.53125in" />
>
> *Figure 33. Model checking of property10*
>
> **Interpretation**: This property proves true and guarantees that the customer cannot perform this action unless they are logged in. By requiring the customer to log in before searching for a car, the system ensures that only authenticated users can access and interact with sensitive data.
>
> This could include their personal details, rental history, payment methods, and more.

# REFERENCES

> Alhuwaidi, N., 2023. *LinkedIn.* \[Online\]
>
> Available at: <u>https://[www.linkedin.com/pulse/significance-formal-specification-software-nora-](http://www.linkedin.com/pulse/significance-formal-specification-software-nora-)</u> <u>alhuwaidi</u>
>
> \[Accessed 16 03 2025\].
>
> Alphazetta, 2023. *Alphazetta.* \[Online\]
>
> Available at: <u>https://alphazetta.ai/news/principles-of-secure-by-design/</u> \[Accessed 18 03 2025\].
>
> Barney, N., 2024. *TechTarget.* \[Online\]
>
> Available at: <u>https://[www.techtarget.com/searchsecurity/definition/PCI-DSS-Payment-Card-](http://www.techtarget.com/searchsecurity/definition/PCI-DSS-Payment-Card-)</u>
>
> <u>Industry-Data-Security-Standard</u> \[Accessed 20 03 2025\].
>
> Bresnahan, E., 2025. *Cybersaint Security.* \[Online\]
>
> Available at: <u>https://[www.cybersaint.io/blog/nist-cybersecurity-framework-core-explained](http://www.cybersaint.io/blog/nist-cybersecurity-framework-core-explained)</u> \[Accessed 22 03 2024\].
>
> Brooker, M., 2024. *Marc's Blog.* \[Online\]
>
> Available at: <u>https://brooker.co.za/blog/2024/04/17/formal.html</u> \[Accessed 23 03 2025\].
>
> Chauhan, V., 2023. *Dev.* \[Online\]
>
> Available at: <u>https://dev.to/vivekagent47/error-handling-and-logging-in-nestjs-best-practices-</u> <u>5a5k</u>
>
> \[Accessed 21 03 2025\].
>
> Chipeta, C., 2024. *Upguard.* \[Online\]
>
> Available at: <u>https://[www.upguard.com/blog/soc-2-third-party-requirements](http://www.upguard.com/blog/soc-2-third-party-requirements)</u> \[Accessed 21 03 2025\].
>
> Creative Networks, 2024. *Creative Networks.* \[Online\]
>
> Available at: <u>https://[www.creative-n.com/blog/what-is-defence-in-depth-an-introduction-to-multi-](http://www.creative-n.com/blog/what-is-defence-in-depth-an-introduction-to-multi-)</u> <u>layered-security/</u>
>
> \[Accessed 17 03 2025\]. De, S., 2022. \[Online\]
>
> Available at: <u>https://[www.allrideapps.com/online-vehicle-booking-systems-risks-and-their-](http://www.allrideapps.com/online-vehicle-booking-systems-risks-and-their-)</u> <u>mitigation/</u>
>
> \[Accessed 17 03 2025\].
>
> Dizdar, A., 2022. *Bright.* \[Online\]
>
> Available at: <u>https://brightsec.com/blog/cross-site-request-forgery-</u> <u>csrf/#:~:text=The%20most%20widely%20used%20prevention,be%20included%20in%20that%2</u> <u>0request.</u>
>
> \[Accessed 19 03 2025\].
>
> Experts, T. C. N., 2024. *Aqua.* \[Online\]
>
> Available at: <u>https://[www.aquasec.com/cloud-native-academy/application-security/the-principle-](http://www.aquasec.com/cloud-native-academy/application-security/the-principle-)</u> <u>of-least-privilege-</u> <u>polp/#:~:text=The%20principle%20of%20least%20privilege%2C%20or%20PoLP%2C%20is%2</u> <u>0an%20important,perform%20its%20function%20or%20task.</u>
>
> \[Accessed 17 03 2025\].
>
> Frontegg, 2025. *Frontegg.* \[Online\]
>
> Available at: <u>https://frontegg.com/blog/data-encryption-what-it-is-how-it-works-and-best-</u> <u>practices#:~:text=Use%20strong%20encryption%20standards,is%20recommended%20for%20</u> <u>asymmetric%20encryption.</u>
>
> \[Accessed 19 03 2025\]. Hikia, 2022. *Hikia.* \[Online\]
>
> Available at: <u>https://hakia.com/consent-management-best-practices-for-obtaining-and-</u> <u>managing-user-consent/</u>
>
> \[Accessed 20 03 2025\].
>
> Irwin, L., 2024. *IT Governance.* \[Online\]
>
> Available at: <u>https://[www.itgovernance.eu/blog/en/the-gdpr-what-exactly-is-personal-data](http://www.itgovernance.eu/blog/en/the-gdpr-what-exactly-is-personal-data)</u> \[Accessed 21 03 2025\].
>
> Jones IT, 2024. *Jones IT.* \[Online\]
>
> Available at: <u>https://[www.itjones.com/blogs/8-simple-design-principles-for-creating-effective-](http://www.itjones.com/blogs/8-simple-design-principles-for-creating-effective-)</u> <u>security-systems</u>
>
> \[Accessed 18 03 2025\].
>
> Keepnet, 2024. *Keepnet.* \[Online\]
>
> Available at: <u>https://keepnetlabs.com/blog/secure-your-data-from-mitm-threats</u> \[Accessed 19 03 2025\].
>
> Kirvan, P., 2025. *TechTarget.* \[Online\]
>
> Available at: <u>https://[www.techtarget.com/whatis/definition/information-security-management-](http://www.techtarget.com/whatis/definition/information-security-management-)</u> <u>system-ISMS</u>
>
> \[Accessed 21 03 2025\].
>
> Martinez, J., 2024. *Stongdm.* \[Online\]
>
> Available at: <u>https://[www.strongdm.com/blog/why-mfa-is-](http://www.strongdm.com/blog/why-mfa-is-)</u> <u>important#:~:text=MFA%20adds%20an%20extra%20layer,access%20to%20accounts%20and</u>
>
> <u>%20systems.</u> \[Accessed 19 03 2025\].
>
> Matias, N., 2024. *Auth0.* \[Online\]
>
> Available at: <u>https://auth0.com/blog/continuous-session-protection-now-available-for-enterprise-</u> <u>customers/</u>
>
> \[Accessed 19 03 2025\].
>
> Maury, J., 2025. *eSecurity Planet.* \[Online\]
>
> Available at: <u>https://[www.esecurityplanet.com/endpoint/prevent-web-attacks-using-input-](http://www.esecurityplanet.com/endpoint/prevent-web-attacks-using-input-)</u> <u>sanitization/</u>
>
> \[Accessed 18 03 2025\]. Mazur, S., 2022. *Digi.* \[Online\]
>
> Available at: <u>https://[www.digi.com/blog/post/new-public-transit-technology-emerging-tech](http://www.digi.com/blog/post/new-public-transit-technology-emerging-tech)</u> \[Accessed 13 03 2025\].
>
> McCarvill, A., 2023. *Bright.* \[Online\]
>
> Available at: <u>https://brightsec.com/blog/an-introduction-to-the-importance-of-input-validation-in-</u> <u>preventing-security-</u> <u>vulnerabilities/#:~:text=Input%20validation%20is%20a%20crucial,before%20allowing%20any%</u> <u>20further%20processing.</u>
>
> \[Accessed 21 03 2025\].
>
> O., S., Mahase, V. & Chopra, V., 2024. *LinkedIn.* \[Online\]
>
> Available at: <u>https://[www.linkedin.com/advice/0/how-do-you-deal-complexity-scalability-issues](http://www.linkedin.com/advice/0/how-do-you-deal-complexity-scalability-issues)</u> \[Accessed 22 03 2025\].
>
> Okta, 2024. *Okta.* \[Online\]
>
> Available at: <u>https://[www.okta.com/uk/identity-101/what-is-token-based-authentication/](http://www.okta.com/uk/identity-101/what-is-token-based-authentication/)</u> \[Accessed 21 03 2025\].
>
> Porter, A., 2024. *Bigid.* \[Online\]
>
> Available at: <u>https://bigid.com/blog/what-is-role-based-access-control-rbac/</u> \[Accessed 19 03 2025\].
>
> Sailpoint, 2023. *Sailpoint.* \[Online\]
>
> Available at: <u>https://[www.sailpoint.com/identity-library/separation-of-duties-sod-violations](http://www.sailpoint.com/identity-library/separation-of-duties-sod-violations)</u> \[Accessed 17 03 2025\].
>
> Scrancher, B., 2024. *Chargebacks911.* \[Online\] Available at: <u>https://chargebacks911.com/geolocation/</u> \[Accessed 21 03 2025\].
>
> SDUK, 2023. *SDUK.* \[Online\]
>
> Available at: <u>https://[www.softwaredevelopment.co.uk/blog/what-is-a-software-security-](http://www.softwaredevelopment.co.uk/blog/what-is-a-software-security-)</u> assessment/
>
> \[Accessed 22 03 2025\].
>
> Sentinelone, 2024. *Sentinelone.* \[Online\]
>
> Available at: https://[www.sentinelone.com/cybersecurity-101/cybersecurity/cross-site-scripting/](http://www.sentinelone.com/cybersecurity-101/cybersecurity/cross-site-scripting/) \[Accessed 21 03 2025\].
>
> Stripe, 2023. *Stripe.* \[Online\]
>
> Available at: <u>https://stripe.com/gb/resources/more/payment-tokenization-101</u> \[Accessed 20 03 2025\].
>
> Stripe, 2023. *Stripe.* \[Online\]
>
> Available at: <u>https://stripe.com/gb/resources/more/how-machine-learning-works-for-payment-</u> <u>fraud-detection-and-prevention</u>
>
> \[Accessed 20 03 2025\].
>
> Thurmond, T., 2023. *Kirkpatrickprice.* \[Online\]
>
> Available at: <u>https://kirkpatrickprice.com/blog/secure-coding-best-practices/</u> \[Accessed 22 03 2025\].
>
> Wagner, D., 2021. *CS161Spring2021.* \[Online\]
>
> Available at: <u>https://sp21.cs161.org/assets/notes/security-principles.pdf</u> \[Accessed 18 03 2025\].
>
> ZenGRC, 2024. *ZenGRC.* \[Online\]
>
> Available at: <u>https://[www.zengrc.com/blog/audit-log-best-practices-for-information-security/](http://www.zengrc.com/blog/audit-log-best-practices-for-information-security/)</u> \[Accessed 19 03 2025\].

# APPENDIX

> Sketch 3D version 99.5 <u>https://[www.sketch.com/docs/](http://www.sketch.com/docs/)</u>
>
> Snoopy <u>https://www-dssz.informatik.tu-cottbus.de/software/FPN-in-Snoopy-mini-manual.txt</u> Charlie v2.0. <u>https://www-dssz.informatik.tu-cottbus.de/DSSZ/Software/Charlie</u>
>
> Workcraft v3.5.2. <u>https://workcraft.org</u>
