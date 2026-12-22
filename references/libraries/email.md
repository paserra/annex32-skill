<!-- Annex32 manuale 2.99.29, sezione "Email Functionality in Annex" (testo verbatim, immagini omesse) -->

Email Functionality in Annex
Overview
Annex provides built-in commands to send emails directly from your program. These commands support both synchronous (blocking) and asynchronous (non-blocking) operation, require prior SMTP server
configuration, and now support file attachments via an optional argument.

SMTP Server Setup
Before sending any email, you must configure the SMTP server parameters using EMAIL.SETUP.
This setup is essential, as it defines how Annex connects to your email provider.
Syntax:

EMAIL.SETUP server$, port, user_name$, password$ [, debug]
   -    server$: SMTP server address (e.g., "mail.smtp2go.com")
   -    port: SMTP port (commonly 465 for SSL)
   -    user_name$: SMTP account username
   -    password$: SMTP account password
   -    debug (optional): Set to 1 to enable debug mode for troubleshooting
Example:
EMAIL.SETUP "mail.smtp2go.com", 465, "my_login", "my_pass"

Note: Most SMTP providers require SSL/TLS encryption and authentication. Ensure your credentials are correct and the port is open for outbound connections.

Synchronous Sending
The EMAIL function sends an email and waits for completion before continuing program execution.
Syntax:

EMAIL(from$, to$, subject$, message$ [, filename$])
   -    from$: Sender's email address (e.g., "from_me@yahoo.com")
   -    to$: Recipient's email address (e.g., "to_you@gmail.com")
   -    subject$: Email subject line
   -    message$: Email body content
   -    filename$ (optional): Path to a file to attach
Return Value:
   -    1 if the email is sent successfully
   -    0 if an error occurs
Example:
r = EMAIL("from_me@yahoo.com", "to_you@gmail.com", "Important message " + date$, "The memory available is " + str$(ramfree), "report.pdf")

Asynchronous Sending
The EMAILASYNC function sends an email in the background, allowing the program to continue running without waiting for completion.
Syntax:

EMAILASYNC from$, to$, subject$, message$ [, filename$]
   -    from$: Sender's email address (e.g., "from_me@yahoo.com")
   -    to$: Recipient's email address (e.g., "to_you@gmail.com")
   -    subject$: Email subject line
   -    message$: Email body content
   -    filename$ (optional): Path to a file to attach
Example:
EMAILASYNC("from_me@yahoo.com", "to_you@gmail.com", "Daily Report", "See attached log file.", "log.txt")

File Attachments
Both EMAIL and EMAILASYNC accept an optional filename$ argument, allowing you to attach a file to the outgoing email. The file path must be valid and accessible by the program at the time of sending.

Requirements and Notes
   -    Both sender and recipient addresses must be valid email addresses.
   -    The SMTP server must be properly configured and reachable.
   -    For SSL/TLS connections, ensure the correct port (typically 465 or 587) is used, and your SMTP provider supports secure connections.
   -    Debug mode can assist in identifying connection or authentication issues during setup.
