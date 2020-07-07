## Introduction
The telemetry handler (code named "store&forward message processor") reads telemetry information fields from input
and stores them in memory according to the host name field presented in the input.

A monitored subject capable of sending telemetry information contacts laitos via any of the enabled laitos daemons,
and uses this app to report their telemetry status.

This app is rarely used in manual ways, instead:
- On a monitored subject, the [phome home daemon](https://github.com/HouzuoGuo/laitos/wiki/%5BDaemon%5D-phone-home-telemetry)
  automatically contacts a laitos server collecting telemetry information by invoking this app on that server.
- On the laitos server, the [telemetry reports web service](https://github.com/HouzuoGuo/laitos/wiki/%5BWeb-service%5D-telemetry-reports)
  offers an HTTP interface for reading telemetry reports, and sending an app command for a monitored subject to run.

## Configuration
Under JSON object `Features`, construct a JSON object called `MessageProcessor` that has the following properties:

<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Meaning</th>
    <th>Default value</th>
</tr>
<tr>
    <td>MaxReportsPerHostName</td>
    <td>positive integer</td>
    <td>Maximum number of reports retained in memory for each monitored subject, identified by their self-reported host name.</td>
    <td>864 (enough for 3 days of reports at the default interval of phone home daemon)</td>
</tr>
</table>

Here is an example:
<pre>
{
    ...

    "Features": {
        ...

         "MessageProcessor": {
             "MaxReportsPerHostName": 500
         },

        ...
    },

    ...
}
</pre>

If you wish to enable monitored subjects to execute app command on this laitos server currently collecting telemetry
information, then follow follow [command processor](https://github.com/HouzuoGuo/laitos/wiki/Command-processor) to
construct configuration for JSON key `MessageProcessorFilters`, for example:

<pre>
{
    ...

    "`MessageProcessorFilters`": {
        "PINAndShortcuts": {
            "PIN": "mypassword",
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
