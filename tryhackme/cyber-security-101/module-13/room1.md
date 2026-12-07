# Module-13 : Build Your Cyber Security Career

## Room-1 : Security Principles

***

### What are Security Principles?

`Security Principles` are fundamental rules and guidelines used to protect information, systems, and networks from unauthorized access, modification, and destruction.

Before implementing security, we must understand what we are protecting and against whom we are protecting it.

For example:

- Protecting a normal laptop from unauthorized access requires basic security measures.
- Protecting a laptop containing confidential government information requires much stronger security measures.

It is impossible to achieve 100% security. Therefore, our objective is to improve the `Security Posture` of an organization and make it difficult for attackers to compromise its systems.

#### Important Terms

1. Asset :

Anything valuable that we want to protect.

Examples:
- Data.
- Servers.
- Computers.
- Applications.
- Network infrastructure.

2. Vulnerability :

A weakness in a system that an attacker could exploit.

Example: An outdated application running with a known security vulnerability.

3. Threat :

A potential danger that could exploit a vulnerability.

Example: An attacker trying to exploit an outdated application.

4. Risk :

The possibility of a threat exploiting a vulnerability and the damage it could cause.

5. Security Control :

Any measure implemented to reduce security risks.

Examples:
- Firewall.
- Antivirus.
- Encryption.
- Access Control.
- Multi-Factor Authentication (MFA).

***

### CIA Triad

The `CIA Triad` is one of the most important concepts in cybersecurity.

It represents three fundamental security principles:

1. Confidentiality
2. Integrity
3. Availability

These three principles help us understand what exactly we need to protect.

#### 1. Confidentiality

`Confidentiality` ensures that information is accessible only to authorized users.

In simple words, confidential information should not be accessible to unauthorized people.

Examples:

- Only authorized employees should access company records.
- Only the account owner should access their banking information.
- Medical records should only be accessible to authorized healthcare professionals.

Security Measures:
- Encryption.
- Password Protection.
- Access Control.
- Multi-Factor Authentication.

#### 2. Integrity

`Integrity` ensures that information remains accurate, complete, and unaltered by unauthorized users.

In simple words, nobody should be able to modify our data without proper authorization.

Examples:

- An attacker changes the shipping address of an online order.
- Someone modifies a patient's medical records.
- An unauthorized person changes the amount in a bank transaction.

Security Measures:
- Hashing.
- Digital Signatures.
- File Integrity Monitoring.
- Access Control.

#### 3. Availability

`Availability` ensures that systems, services, and information remain accessible whenever authorized users need them.

Examples:

- A banking website should be available when customers need to perform transactions.
- Hospital staff should be able to access patient records.
- A company server should remain operational during business hours.

Security Measures:
- Backups.
- Redundant Systems.
- Load Balancing.
- Disaster Recovery.
- DDoS Protection.

#### Quick Comparison

| Principle | Main Objective |
|---|---|
| Confidentiality | Protect information from unauthorized access |
| Integrity | Protect information from unauthorized modification |
| Availability | Keep information and services accessible |

***

### Beyond CIA

Apart from the CIA Triad, there are two additional security concepts:

#### 1. Authenticity

`Authenticity` ensures that information, files, or messages actually come from the source they claim to come from.

Example:

Suppose we receive an email claiming to be from our bank.

Authenticity helps us verify whether the email actually came from the bank or from an attacker pretending to be the bank.

#### 2. Nonrepudiation

`Nonrepudiation` ensures that the original sender cannot deny performing a particular action or sending particular information.

Example:

Suppose a person digitally signs an important document.

The digital signature provides evidence that the document was signed by that person and helps prevent them from later denying the action.

***

### Parkerian Hexad

In 1998, Donn Parker introduced the `Parkerian Hexad`.

It is an extension of the traditional CIA Triad and contains six elements of information security.

1. Availability :

Information should be accessible whenever required.

2. Utility :

Information should be in a useful and understandable form.

Example:

If a person encrypts their hard drive but loses the decryption key, the data still exists and is available physically, but it is no longer useful to them.

3. Integrity :

Information should remain accurate and should not be modified without authorization.

4. Authenticity :

Information should be genuine and should come from its claimed source.

5. Confidentiality :

Information should only be accessible to authorized individuals.

6. Possession :

Information should remain under the control of its authorized owner.

Example:

An attacker steals a company's backup drive. Even if the attacker does not modify the data, the company has lost possession of that information.

***

### DAD Triad

The `DAD Triad` represents the opposite of the CIA Triad.

It consists of three types of security attacks:

1. Disclosure
2. Alteration
3. Destruction / Denial

#### 1. Disclosure

Disclosure is the opposite of Confidentiality.

It happens when confidential information is exposed to unauthorized people.

Example:

An attacker steals customer records from a company's database and publishes them online.

This is a Disclosure attack.

#### 2. Alteration

Alteration is the opposite of Integrity.

It happens when information is modified without proper authorization.

Example:

An attacker modifies the medical records of a patient, resulting in incorrect medical information.

This is an Alteration attack.

#### 3. Destruction / Denial

Destruction / Denial is the opposite of Availability.

It happens when information or services become unavailable to authorized users.

Example:

Attackers disable both the main and backup power supplies of a company's network, causing the entire network to shut down.

This is a Destruction / Denial attack.

**Important:** CIA and DAD are closely related.

| CIA Triad | Opposite (DAD) |
|---|---|
| Confidentiality | Disclosure |
| Integrity | Alteration |
| Availability | Destruction / Denial |

Good security requires a balance between all three CIA principles.

For example, extremely restrictive access controls might protect confidentiality but make information difficult for authorized users to access.

***

### Fundamental Concepts of Security Models

`Security Models` are formal frameworks that define how security policies should be implemented and enforced within a system.

They help organizations protect confidentiality and integrity by controlling how information is accessed and modified.

There are three important security models:

1. Bell-LaPadula Model
2. Biba Model
3. Clark-Wilson Model

#### 1. Bell-LaPadula Model

The `Bell-LaPadula Model` focuses on protecting Confidentiality.

It is mainly used in environments where information is classified into different security levels.

For example:

- Public.
- Confidential.
- Secret.
- Top Secret.

It follows three important properties:

**A. Simple Security Property**

Also known as `No Read Up`.

A user with a lower security clearance cannot read information belonging to a higher security level.

Example:

A person with Confidential clearance cannot read a Top Secret document.

**B. Star (*) Security Property**

Also known as `No Write Down`.

A user with a higher security clearance cannot write information into a lower security level.

This prevents sensitive information from being transferred to a less secure level.

Example:

A user handling Top Secret information cannot write that information into a Public document.

**C. Discretionary Security Property**

This property uses an Access Control Matrix to define which users can perform operations such as reading and writing on particular objects.

**Main Concept:**

Bell-LaPadula focuses on Confidentiality.

Remember: `No Read Up, No Write Down`.

#### 2. Biba Model

The `Biba Model` focuses on protecting Integrity.

Its objective is to prevent unauthorized modification and contamination of information.

It follows two important properties:

**A. Simple Integrity Property**

Also known as `No Read Down`.

A user or process with a higher integrity level should not read information from a lower integrity level.

This prevents trusted systems from using potentially untrusted information.

**B. Star (*) Integrity Property**

Also known as `No Write Up`.

A user or process with a lower integrity level cannot modify information belonging to a higher integrity level.

This prevents less trusted users from modifying highly trusted information.

**Main Concept:**

Biba focuses on Integrity.

Remember: `No Read Down, No Write Up`.

#### 3. Clark-Wilson Model

The `Clark-Wilson Model` also focuses on protecting Integrity.

It ensures that important information can only be modified through authorized and controlled procedures.

It uses four important concepts:

**A. Constrained Data Item (CDI)**

These are the important data items whose integrity needs to be protected.

Example: Bank account balances.

**B. Unconstrained Data Item (UDI)**

These are data items that are not yet trusted or validated.

Example: Information entered by a user into a banking application.

**C. Transformation Procedures (TPs)**

These are authorized procedures used to modify important data.

Example: A banking transaction that transfers money from one account to another.

**D. Integrity Verification Procedures (IVPs)**

These procedures verify whether the data maintains its integrity.

Example: Checking whether account balances and transaction records are consistent.

**Main Concept:**

Clark-Wilson ensures that important data can only be modified through authorized procedures and that its integrity is verified.

#### Quick Comparison of Security Models

| Model | Main Focus | Important Rule |
|---|---|---|
| Bell-LaPadula | Confidentiality | No Read Up, No Write Down |
| Biba | Integrity | No Read Down, No Write Up |
| Clark-Wilson | Integrity | Controlled Data Modification |

***

### Defence-in-Depth

`Defence-in-Depth` is a security principle in which multiple layers of security are implemented to protect an organization's systems and information.

It is also known as `Multi-Level Security`.

The main idea is that we should never depend on a single security mechanism.

Example:

Imagine keeping valuable documents inside a drawer.

Would you depend only on the drawer's lock to protect those documents?

Instead, we can implement multiple security layers:

1. Lock the drawer.
2. Lock the room.
3. Lock the main entrance.
4. Secure the building gate.
5. Install CCTV cameras.
6. Employ security guards.

Even if an attacker bypasses one security layer, other layers can still prevent unauthorized access.

#### Defence-in-Depth in Cybersecurity

An organization can implement multiple security layers:

1. Firewall :

Filters incoming and outgoing network traffic.

2. Antivirus / EDR :

Detects and prevents malicious activities on endpoints.

3. Authentication :

Verifies the identity of users before granting access.

4. Access Control :

Ensures users can only access resources they are authorized to use.

5. Encryption :

Protects sensitive information from unauthorized access.

6. Monitoring :

Continuously monitors systems and detects suspicious activities.

**Main Concept:**

Never depend on a single security mechanism. Implement multiple security layers so that if one layer fails, other layers can still provide protection.

***

### ISO/IEC 19249

`ISO/IEC 19249:2017` is an international standard that provides architectural and design principles for creating secure products, systems, and applications.

It was developed by ISO (International Organization for Standardization) and IEC (International Electrotechnical Commission).

It contains two major categories:

1. Five Architectural Principles.
2. Five Design Principles.

#### A. Architectural Principles

**1. Domain Separation**

Domain Separation means dividing related components into separate security domains and assigning appropriate security permissions to each domain.

Example:

In an operating system:

- Kernel Mode operates with higher privileges.
- User Mode operates with lower privileges.

This separation prevents ordinary applications from directly accessing sensitive kernel resources.

**2. Layering**

Layering means dividing a system into multiple layers, where each layer performs a specific function.

Example:

The OSI Model has seven layers, and each layer performs a particular networking function.

Similarly, a secure application can have separate layers for:

- Presentation.
- Application Logic.
- Database.

This makes security policies easier to implement and manage.

**3. Encapsulation**

Encapsulation means hiding internal implementation details and allowing access through controlled methods or interfaces.

Example:

In Object-Oriented Programming, instead of allowing direct modification of a variable, we provide specific methods to modify it.

Similarly, applications can access databases through controlled APIs instead of allowing unrestricted direct access.

**4. Redundancy**

Redundancy means having additional components or resources available so that a system can continue functioning if one component fails.

Example:

A server with two power supplies.

If one power supply fails, the second one can keep the server running.

Other examples:
- RAID configurations.
- Backup servers.
- Multiple network connections.

Redundancy mainly improves Availability and can also help maintain Integrity.

**5. Virtualization**

Virtualization allows multiple virtual systems to operate using the same physical hardware.

Example:

Using VirtualBox to run Ubuntu and Kali Linux on the same physical computer.

Virtualization also provides isolation between environments.

It is useful for:
- Malware analysis.
- Testing suspicious files.
- Creating isolated lab environments.
- Running multiple operating systems.

#### B. Design Principles

**1. Least Privilege**

The `Principle of Least Privilege` states that users should receive only the minimum permissions required to perform their tasks.

Example:

A sales representative only needs access to company products and prices.

Therefore, they should not receive administrative access to the company's database.

**2. Attack Surface Minimisation**

An `Attack Surface` refers to all the possible entry points through which an attacker could attempt to compromise a system.

Attack Surface Minimisation means reducing these entry points.

Example:

- Disabling unnecessary services.
- Closing unused ports.
- Removing unused applications.
- Disabling unnecessary accounts.
- Removing outdated software.

The smaller the attack surface, the fewer opportunities an attacker has to exploit the system.

**3. Centralized Parameter Validation**

Parameter Validation means checking user input before processing it.

Centralized Parameter Validation means performing these checks through a common validation mechanism instead of implementing separate validation logic everywhere.

Example:

A web application has multiple forms.

Instead of validating every form independently, the application uses one common validation library.

This helps prevent vulnerabilities caused by malicious or invalid input.

**4. Centralized General Security Services**

This principle suggests managing common security services from a centralized location.

Example:

In a Windows network, Active Directory can be used to centrally manage user authentication.

Instead of maintaining separate user accounts on every computer, users can authenticate through a centralized system.

Other examples:
- Centralized authentication.
- Centralized access management.
- Centralized security monitoring.

**5. Preparing for Error and Exception Handling**

This principle means designing systems to handle unexpected situations safely.

Examples:

- Network disconnection.
- Power failure.
- Database failure.
- Invalid user input.
- Application crashes.

A system should fail safely instead of exposing sensitive information or allowing unauthorized access.

Example:

If a firewall crashes, it should block traffic rather than automatically allow all traffic.

This is known as `Fail-Safe Defaults`.

#### Quick Revision: ISO/IEC 19249

Architectural Principles:

1. Domain Separation.
2. Layering.
3. Encapsulation.
4. Redundancy.
5. Virtualization.

Design Principles:

1. Least Privilege.
2. Attack Surface Minimisation.
3. Centralized Parameter Validation.
4. Centralized General Security Services.
5. Preparing for Error and Exception Handling.

***

### Zero Trust vs Trust but Verify

Trust is an important concept in cybersecurity.

However, trusting every user or device without verification can create serious security problems.

Two important security principles are:

1. Trust but Verify.
2. Zero Trust.

#### 1. Trust but Verify

`Trust but Verify` means that even if we trust a user or system, we should still monitor and verify its activities.

Example:

An employee is authorized to access company resources.

However, the security team continuously monitors their activities through logs and security monitoring tools.

Important mechanisms:

- Logging.
- Security Monitoring.
- Proxy.
- IDS (Intrusion Detection System).
- IPS (Intrusion Prevention System).

The objective is to identify unusual activities even when they come from trusted users.

#### 2. Zero Trust

`Zero Trust` follows the principle:

**Never Trust, Always Verify.**

It means that no user or device should automatically be trusted, even if it belongs to the organization or is connected to its internal network.

Every access request must be verified before access is granted.

Important concepts:

1. Authentication :

Verifying who the user or device is.

2. Authorization :

Determining what resources the verified user or device can access.

3. Continuous Verification :

Access should be evaluated based on identity, device condition, context, and security policies.

4. Microsegmentation :

Dividing a network into smaller isolated segments to restrict unnecessary communication between systems.

Example:

An employee's laptop should only access the specific server required for their work, rather than having unrestricted access to the entire company network.

#### Difference Between Zero Trust and Trust but Verify

| Trust but Verify | Zero Trust |
|---|---|
| Trust is initially established | Trust is never automatically granted |
| Activities are monitored and verified | Every access request is verified |
| Focuses on monitoring trusted entities | Focuses on eliminating implicit trust |
| Uses logging and monitoring | Uses authentication, authorization and microsegmentation |

***

### Threat vs Risk

Three important terms that are often confused in cybersecurity are:

1. Vulnerability.
2. Threat.
3. Risk.

#### 1. Vulnerability

A vulnerability is a weakness in a system that can be exploited by an attacker.

Example:

A web server is running outdated software containing a known vulnerability.

#### 2. Threat

A threat is a potential danger that could exploit a vulnerability and cause damage.

Example:

An attacker scanning the internet for servers running the vulnerable software.

#### 3. Risk

Risk refers to the likelihood of a threat exploiting a vulnerability and the potential impact on the organization.

Example:

An outdated web server contains a known vulnerability.

Attackers are actively scanning for that vulnerability, and the server stores confidential customer information.

Therefore, the risk is high because:
- The vulnerability exists.
- Attackers are actively looking for it.
- Successful exploitation could expose customer information.

#### Practical Example

Imagine a showroom with glass doors.

1. Vulnerability :

The glass doors can easily break.

2. Threat :

A thief could break the glass and enter the showroom.

3. Risk :

The possibility of the thief breaking the glass and the financial damage that could result.

#### Quick Comparison

| Term | Meaning |
|---|---|
| Vulnerability | A weakness |
| Threat | A potential danger |
| Risk | Likelihood and impact of exploitation |

**Remember:**

Vulnerability = Weakness.

Threat = Potential Danger.

Risk = Likelihood × Impact (a simplified way of thinking about risk).

***

### Shared Responsibility Model

The `Shared Responsibility Model` explains how security responsibilities are divided between a Cloud Service Provider (CSP) and its customer.

When using cloud services, the provider does not necessarily handle every aspect of security.

The customer's responsibilities depend on the type of cloud service being used.

There are three common cloud service models:

#### 1. IaaS (Infrastructure as a Service)

In IaaS, the cloud provider manages the physical infrastructure, while the customer manages much of the software environment.

Example: Amazon EC2.

Cloud Provider Responsibilities:
- Physical Data Centres.
- Physical Servers.
- Networking Infrastructure.
- Virtualization Layer.

Customer Responsibilities:
- Operating System.
- Applications.
- Data.
- Access Permissions.
- OS Security Configuration.

#### 2. PaaS (Platform as a Service)

In PaaS, the cloud provider manages the infrastructure, operating system, and runtime environment.

The customer mainly focuses on application development and data security.

Example: Azure App Service.

Cloud Provider Responsibilities:
- Physical Infrastructure.
- Operating System.
- Runtime Environment.
- Platform Maintenance.

Customer Responsibilities:
- Application Code.
- Application Configuration.
- Data.
- User Access.

#### 3. SaaS (Software as a Service)

In SaaS, the cloud provider manages the complete application infrastructure and software.

Customers mainly manage their accounts, access permissions, and the data they use.

Example: Microsoft 365.

Cloud Provider Responsibilities:
- Physical Infrastructure.
- Operating System.
- Application.
- Platform Maintenance.

Customer Responsibilities:
- Account Security.
- Access Permissions.
- Data Management.
- Secure Usage.

#### Quick Comparison

| Service | Provider Manages | Customer Manages |
|---|---|---|
| IaaS | Physical infrastructure and virtualization | OS, applications and data |
| PaaS | Infrastructure, OS and platform | Applications and data |
| SaaS | Complete application infrastructure | Accounts, access and data |

**Main Concept:**

The more managed the cloud service is, the more responsibilities the provider takes over.

However, customers always retain responsibility for their data and who can access it.

***

### Conclusion

In this room, we learned the fundamental principles of information security and how organizations protect their systems and information.

Important concepts covered:

1. Introduction to Security Principles.
2. CIA Triad.
3. Authenticity and Nonrepudiation.
4. Parkerian Hexad.
5. DAD Triad.
6. Bell-LaPadula Model.
7. Biba Model.
8. Clark-Wilson Model.
9. Defence-in-Depth.
10. ISO/IEC 19249 Architectural Principles.
11. ISO/IEC 19249 Design Principles.
12. Zero Trust vs Trust but Verify.
13. Vulnerability vs Threat vs Risk.
14. Shared Responsibility Model.
15. IaaS, PaaS and SaaS.

**Main Takeaway:**

Cybersecurity is not about implementing a single security tool. It is about protecting Confidentiality, Integrity, and Availability through multiple security layers, proper access control, continuous verification, and effective risk management.
