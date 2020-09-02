# laitos terminal
## Introduction
The [laitos terminal](https://github.com/HouzuoGuo/laitos/blob/master/laitos-terminal.sh) offers a character-based
user interface to laitos apps. The program is written in "bash" as a shell script, and executes app commands by
contacting laitos web server.

The program also offers a "low bandwidth mode" designed for low-speed and high-latency satellite Internet connection.

## Dependencies
Required dependencies:

- bash v4.0 or newer
- dialog v1.3 or newer
- socat v1.7 or newer
- curl v7.61 or newer

Optional dependencies:

- net-snmp v5.8 or newer (only used for probing laitos SNMP server)
