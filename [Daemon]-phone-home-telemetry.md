## Introduction
The phone home daemon collects system resource usage information and delivers them to your laitos servers via the
[simple app command execution API](https://github.com/HouzuoGuo/laitos/wiki/%5BWeb-service%5D-simple-app-command-execution-API)
and/or [DNS daemon](https://github.com/HouzuoGuo/laitos/wiki/%5BDaemon%5D-DNS-server) running on those servers.

You may also ask laitos servers to memorise an app command for this phone home daemon to execute, and view the app
execution result on the laitos servers along with telemetry records from this phone home daemon.

In this article, the term "monitored subject" refers to the telemetry record sender - the one constructing app command
with sender's system information, and quite likely running phone home daemon to send telemetry records automatically;
on the other hand "laitos server" refers to the server host of laitos software, the one running daemon programs (web
server, DNS server, etc) that are capable of executing app commands, and stores received telemetry records in memory.

## Configuration
Construct the following JSON object and place it under key `PhoneHomeDaemon` in configuration file:
<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Meaning</th>
    <th>Default value</th>
</tr>
<tr>
    <td>ReportIntervalSec</td>
    <td>integer</td>
    <td>Send telemetry reports to your laitos servers every this number of seconds.</td>
    <td>300 - every 5 minutes</td>
</tr>
<tr>
    <td>MessageProcessorServers</td>
    <td>Object array, see next table for object properties.</td>
    <td>Details for making contact with your laitos servers.</td>
    <td>This is a mandatory property without a default value.</td>
</tr>
</table>

The `MessageProcessorServers` array contains details of your laitos server that are receiving telemetry records.

<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Meaning</th>
    <th>Default value</th>
</tr>
<tr>
    <td>HTTPEndpointURL</td>
    <td>string</td>
    <td>The URL of your laitos web server's app command execution API endpoint.</td>
    <td>Either this or DNSDomainName must be present in this configuration object.</td>
</tr>
<tr>
    <td>DNSDomainName</td>
    <td>string</td>
    <td>The domain name of your laitos DNS server that is capable of executing app commands.</td>
    <td>Either this or HTTPEndpointURL must be present in this configuration object.</td>
</tr>
<tr>
    <td>Password</td>
    <td>string</td>
    <td>The password PIN expected by your laitos web server or laitos DNS server for executing app commands.</td>
    <td>This is a mandatory property without a default value.</td>
</tr>
</table>

Here is a minimal setup example:

<pre>
{
    ...

    "PhoneHomeDaemon": {
    },

    ...
}
</pre>
