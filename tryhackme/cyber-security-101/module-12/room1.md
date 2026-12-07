# Module-12 : Defensive Security Tooling

## Room-1 : CyberChef - The Basics

***

### What is CyberChef?

`CyberChef` is a web-based tool developed by GCHQ (Government Communications Headquarters).

It is also known as the **Cyber Swiss Army Knife** because it provides multiple operations for manipulating and analyzing data.

It is mainly used for:
1. Encoding and Decoding.
2. Encryption and Decryption.
3. Hashing.
4. Data Extraction.
5. Data Conversion.
6. Data Analysis.

CyberChef works on the concept of `Recipes`.

A Recipe is a sequence of operations performed on the given input to produce the desired output.

For example:

If we have a Base64 encoded string, we can use the `From Base64` operation to decode it into readable text.

***

### Accessing CyberChef

There are two ways to access CyberChef:

1. Online Access :

We can directly use CyberChef through a web browser without installing anything.

Website: https://gchq.github.io/CyberChef/

2. Offline / Local Copy :

We can download CyberChef and run it locally on our system.

This is useful when working without an internet connection or when analyzing sensitive data that should not be uploaded to an online service.

***

### Navigating the Interface

CyberChef consists of four main areas:

1. Operations
2. Recipe
3. Input
4. Output

#### 1. Operations Area

This area contains all the available operations that CyberChef can perform.

We can search for a particular operation using the search bar.

Some important operations:

- From Morse Code : Converts Morse code into readable text.

Example:
`- .... .-. . .- - ...` → `THREATS`

- URL Encode : Converts special characters into URL-compatible encoded characters.

Example:
`https://tryhackme.com` → `https%3A%2F%2Ftryhackme%2Ecom`

- To Base64 : Converts normal text into Base64 encoded format.

Example:
`This is fun!` → `VGhpcyBpcyBmdW4h`

- To Hex : Converts text into hexadecimal representation.

Example:
`ABC` → `41 42 43`

- To Decimal : Converts characters into their decimal ASCII values.

Example:
`ABC` → `65 66 67`

- ROT13 : A substitution cipher that rotates each alphabetic character by 13 positions.

Example:
`HELLO` → `URYYB`

#### 2. Recipe Area

This is considered the **heart of CyberChef**.

It is where we arrange the operations that we want to perform on our input.

We can add multiple operations to create a sequence called a `Recipe`.

Example:

Input: `Hello World`

Recipe:
1. To Base64
2. From Base64

Output: `Hello World`

Important Features:

- Save Recipe : Saves the selected operations for future use.
- Load Recipe : Loads a previously saved recipe.
- Clear Recipe : Removes all selected operations.
- BAKE! : Executes the selected recipe.
- Auto Bake : Automatically executes the recipe whenever input or operations are changed.

#### 3. Input Area

This is where we provide the data that we want to process.

We can:
- Type text manually.
- Paste encoded strings.
- Drag and drop files.
- Upload files directly.

Important Features:

- Add a New Input Tab : Allows us to work with multiple inputs.
- Open Folder as Input : Allows us to provide a folder as input.
- Open File as Input : Allows us to upload a file.
- Clear Input and Output : Clears the current input and output.
- Reset Pane Layout : Restores the default interface layout.

#### 4. Output Area

This area displays the result after processing the input using the selected recipe.

Important Features:

- Save Output to File : Saves the processed result into a `.dat` file.
- Copy Raw Output : Copies the output directly to the clipboard.
- Replace Input with Output : Replaces the existing input with the processed output.
- Maximise Output Pane : Expands the output area.

***

### Before Anything Else

Before using CyberChef, we should understand the correct thought process.

There are four steps involved:

1. Set an Objective :

First, identify what we want to accomplish.

Example: During an investigation, we find a suspicious encoded string and want to discover what information it contains.

2. Input :

Place the suspicious string or file into the Input area.

3. Select Operations :

Choose the appropriate operations according to the type of data.

For example:
- Base64 : If the data appears to be Base64 encoded.
- ROT13 : If the data might be using ROT13.
- URL Decode : If the data contains URL-encoded characters.
- From Hex : If the data is represented in hexadecimal.

4. Check Output :

Examine the output and verify whether we achieved our objective.

If the output is still unreadable, we may need to try different operations or combine multiple operations.

***

### Commonly Used Operations

CyberChef contains many operations, but some categories are particularly useful in cybersecurity.

#### 1. Extractors

Extractors are used to identify and extract specific information from a given input.

Some important operations:

- Extract IP Addresses :

Extracts IPv4 and IPv6 addresses from the given input.

Example:
`Server connected to 192.168.1.10`

Output:
`192.168.1.10`

- Extract URLs :

Extracts URLs from the given input.

Example:
`Visit https://tryhackme.com`

Output:
`https://tryhackme.com`

- Extract Email Addresses :

Extracts email addresses from the given input.

Example:
`Contact admin@gmail.com`

Output:
`admin@gmail.com`

These operations are useful during log analysis and digital forensics.

#### 2. Date and Time

This category is used to convert timestamps into readable date and time formats and vice versa.

Two important operations:

1. From UNIX Timestamp :

Converts a UNIX timestamp into a human-readable date and time.

Example:
`1725151258`

Output:
`Sun 1 September 2024 00:40:58 UTC`

2. To UNIX Timestamp :

Converts a date and time into a UNIX timestamp.

A `UNIX Timestamp` represents the number of seconds elapsed since January 1, 1970, at 00:00:00 UTC.

This starting point is known as the `UNIX Epoch`.

#### 3. Data Format

This category contains operations used to convert data between different formats.

Some important operations:

1. From Base64 :

Decodes Base64 encoded data into its original format.

Example:
`V2VsY29tZSB0byB0cnloYWNrbWUh`

Output:
`Welcome to tryhackme!`

2. To Base64 :

Converts normal text into Base64 format.

Example:
`Hello`

Output:
`SGVsbG8=`

3. URL Decode :

Converts URL-encoded characters back into their original format.

Example:
`https%3A%2F%2Ftryhackme%2Ecom`

Output:
`https://tryhackme.com`

4. URL Encode :

Converts special characters into percent-encoded representations.

Example:
`https://tryhackme.com`

Output:
`https%3A%2F%2Ftryhackme%2Ecom`

5. From Base85 :

Decodes Base85 encoded data into its original form.

Base85 is another encoding method similar to Base64, but it generally represents data using fewer characters.

#### 4. Number System Conversion

CyberChef can also convert data into different number systems.

Some commonly used number systems:

- Binary : Base 2 (0 and 1).
- Decimal : Base 10 (0-9).
- Hexadecimal : Base 16 (0-9 and A-F).

Example:

Decimal: `78`

Binary: `01001110`

Hexadecimal: `4E`

These conversions are useful when analyzing encoded data, memory dumps, and binary files.

***

### Your First Official Cook

In CyberChef, the term `Cook` refers to processing the input using a selected recipe.

For example, suppose we have the following input:

`Nice Room!`

If we want to convert it into Base64:

1. Enter `Nice Room!` in the Input area.
2. Search for `To Base64` in the Operations area.
3. Drag the operation into the Recipe area.
4. Click `BAKE!` or enable Auto Bake.
5. Check the result in the Output area.

Output:

`TmljZSBSb29tIQ==`

Similarly, we can use other operations to decode strings, extract information, and convert data.

We can also combine multiple operations into one recipe.

***

### Practical Applications of CyberChef in Cybersecurity

CyberChef is useful in different areas of cybersecurity.

1. SOC Analysis :

SOC analysts can extract IP addresses, URLs, and email addresses from suspicious logs.

2. Digital Forensics :

It helps investigators analyze encoded data and extract useful information from digital evidence.

3. Malware Analysis :

Analysts can decode suspicious strings and examine encoded commands or payloads.

4. Incident Response :

It helps security analysts quickly process suspicious data during an investigation.

5. Threat Intelligence :

It can extract Indicators of Compromise (IOCs), such as IP addresses, domains, and URLs.

***

### Conclusion

In this room, we learned about CyberChef and how it helps cybersecurity professionals process and analyze different types of data.

Important concepts covered:

1. Introduction to CyberChef.
2. Online and Offline access.
3. Four main interface areas.
4. Operations and Recipes.
5. The four-step thought process.
6. Extractors.
7. UNIX Timestamp conversion.
8. Base64 and Base85 encoding/decoding.
9. URL Encoding and Decoding.
10. Binary, Decimal, and Hexadecimal conversion.
11. Practical use of CyberChef in cybersecurity.

**Main Takeaway:**

CyberChef is a powerful data manipulation tool that allows cybersecurity professionals to encode, decode, extract, and analyze information without writing scripts for every task.

It is especially useful during SOC investigations, digital forensics, malware analysis, and incident response.
