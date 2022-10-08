## Invoke app commands via DNS queries
Beside offering an ad-free and safe web experience, the DNS server can also invoke app commands via `TXT` queries, this
enables users to consume basic Internet features (news, weather, mail, etc) when their network environment restricts Internet access
but does not restrict DNS usage - which is rather common in inflight-wifi and hotspots behind captive portal.

### Configuration
To enable app command execution, follow [command processor](https://github.com/HouzuoGuo/laitos/wiki/Command-processor)
to construct configuration for JSON key `DNSFilters`, for example:

<pre>
{
    ...

    "DNSDaemon": {
        "AllowQueryIPPrefixes": ["195", "35.196", "35.158.249.12"]
    },
    "DNSFilters": {
        "PINAndShortcuts": {
            "Passwords": ["mypassword"],
            "Shortcuts": {
                "watsup": ".eruntime",
                "EmergencyStop": ".estop",
                "EmergencyLock": ".elock"
            }
        },
        "TranslateSequences": {
            "Sequences": [
                ["#/", "|"]
            ]
        },
        "LintText": {
            "CompressSpaces": true,
            "CompressToSingleLine": true,
            "KeepVisible7BitCharOnly": true,
            "MaxLength": 255,
            "TrimSpaces": true
        },
        "NotifyViaEmail": {
            "Recipients": ["me@example.com"]
        }
    },

    ...
}
</pre>

### Prepare domain names
Next, designate two domain names (sub-domains do not help) under your control to participate in the next stage of
setup:
1. The first domain name is a throw-away domain name, it will offer app command execution capability, but will not
   be able to host other services such as web server and mail server.
   As an example: `my-throw-away-domain-example.net`
2. The second domain will provide name server resolution for the first domain name and can host web and mail services as
   usual. As an example: `my-home-domain-example.net`

Prepare between two and four type `A` DNS records on the second domain name, point the records to laitos DNS server,
the record names will become authoritative name server of the first domain name. For example, pretending that
`123.234.123.234` is laitos DNS server, create the following DNS records for `my-home-domain-example.net`:

<table>
    <tr>
        <th>Record</th>
        <th>Type</th>
        <th>Value</th>
    </tr>
    <tr>
        <td>ns1-for-laitos.my-home-domain-example.net</td>
        <td>A</td>
        <td>123.234.123.234</td>
    </tr>
    <tr>
        <td>ns2-for-laitos.my-home-domain-example.net</td>
        <td>A</td>
        <td>123.234.123.234</td>
    </tr>
    <tr>
        <td>ns3-for-laitos.my-home-domain-example.net</td>
        <td>A</td>
        <td>123.234.123.234</td>
    </tr>
    <tr>
        <td>ns4-for-laitos.my-home-domain-example.net</td>
        <td>A</td>
        <td>123.234.123.234</td>
    </tr>
</table>

Though technically only a single record is required to make this work (e.g. `ns1-for-laitos.my-home-domain-example.net`), most
domain registrars ask for at least two records (for redundancy reasons), therefore, create 4 of them just in case.

Next, visit the registrar of `my-throw-away-domain-example.net`, go to domain configuration and set the following name servers:
<table>
    <tr>
        <th>Domain configuration at registrar</th>
        <th>Value</th>
    </tr>
    <tr>
        <td>Name server 1 (mandatory)</td>
        <td>ns1-for-laitos.my-home-domain-example.net</td>
    </tr>
    <tr>
        <td>Name server 2 (likely mandatory)</td>
        <td>ns2-for-laitos.my-home-domain-example.net</td>
    </tr>
    <tr>
        <td>Name server 3 (likely optional)</td>
        <td>ns3-for-laitos.my-home-domain-example.net</td>
    </tr>
    <tr>
        <td>Name server 4 (likely optional)</td>
        <td>ns4-for-laitos.my-home-domain-example.net</td>
    </tr>
</table>

The DNS changes made above will take couple of hours to propagate through the Internet.

### Invoke app command
First, prepare the app command that is about to run:
1. Compose an app command, e.g. `mypassword.s echo 123`
2. Substitute all numbers and symbols with [DTMF input sequence table](https://github.com/HouzuoGuo/laitos/wiki/%5BWeb-service%5D-Twilio-telephone-SMS-hook#usage).
   e.g. `mypassword1420s0echo0110120130`
3. Prepend the app command with an underscore `_` as prefix, e.g. `_mypassword1420s0echo0110120130`
4. If the command is longer than 63 characters, split it into segments of less than 63 characters each, and concatenate
   the segments with a dot, e.g. `_mypassword.1420s0.echo0110120130`. You pay split the command even if it is already
   sufficiently short.
5. Append the throw-away domain name at the end, e.g. `_mypassword.1420s0.echo0110120130.my-throw-away-domain-example.net`.

From any computer, mobile phone, or tablet, send the name query as a TXT record query. For example via via the `dig`
command on Linux:

    dig -t TXT _mypassword.1420s0.echo0110120130.my-throw-away-domain-example.net +timeout=30
    ; <<>> DiG 9.9.4-RedHat-9.9.4-61.amzn2.1.1 <<>> -t TXT _mypassword.1420s0.echo0110120130.my-throw-away-domain-example.net
    ;; global options: +cmd
    ;; Got answer:
    ;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 33180
    ;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 0
    
    ;; QUESTION SECTION:
    ;_mypassword.1420s0.echo0110120130.my-throw-away-domain-example.net. IN TXT
    
    ;; ANSWER SECTION:
    _mypassword.1420s0.echo0110120130.my-throw-away-domain-example.net. 30 IN TXT "123"
    
    ;; Query time: 29 msec
    ;; SERVER: 10.12.0.2#53(10.12.0.2)
    ;; WHEN: Mon Feb 25 18:41:51 UTC 2019
    ;; MSG SIZE  rcvd: 167

The app command response (string `123` from our example) can be read in the `ANSWER SECTION`.

### Tips

General tips:

- Respect and comply with the terms and policies imposed by your Internet
  service provider in regards to usage of DNS queries.
- The entire DNS query - including the app command, the dedicated domain name,
  and dots in between DNS labels, may not exceed 254 characters.
  * The app command response will be truncated to a maximum length of 254
    characters as well.

Regarding timing:

- The app command response uses a TTL (time-to-live) of 30 seconds, which means
  identical app command executed within the 30 seconds time span will likely
  receive a cached response.
- By default, each app command is given 29 seconds to complete unless the
  timeout duration is overridden by `PLT` command processor mechanism.
- When an app command takes longer than ~5 seconds to complete, the recursive
  resolver issuing the query will consider it a timeout (upstream name server
  failure). Do not worry - internally, laitos patiently waits for the app
  command to complete and makes the command response ready for retrieval when
  the user makes the same query within 30 seconds.

Regarding security:

- DNS queries are not encrypted. The app command input is susceptible to
  eavesdropping on the public Internet.
  * Only use DNS for app command invocation as a last resort when all other
    encrypted channels are unavailable.
  * Consider using [one-time-password is place of password](https://github.com/HouzuoGuo/laitos/wiki/Command-processor#use-one-time-password-in-place-of-password).
