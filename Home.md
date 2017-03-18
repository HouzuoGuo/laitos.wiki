TODO:

- Let feature self test run periodically and report failures via email.
- Keep track of most recently logged messages, and report them in system information API.
- Make a centralised log facility that buffers log for up to a second and merge repetitive messages.
- Get rid of that 2015 oauth client and write a simplified lib.
- Browse bitbucket repositories via HTTP.
- Implement IMAP folder list and mail reading.
- Can notification bridge gets the original command without any prefix removed?

DONE:
- Copy "mysock" software into the project.
- Make a DNS daemon that blocks advertising domains and forwards requests.
- Implement rate limit in SMTP/DNS daemons too.
- Make an SMTP daemon that forward incoming mails and process feature commands among them.
- Make a telegram frontend.
- Ask external services to find out server's own IP and respond in HTTP.
- Implement rate limit in HTTP APIs.
- Implement web form command runner.
- Implement override of output length and seek position in output in command processor
- Implement grep line for aes-encrypted files.