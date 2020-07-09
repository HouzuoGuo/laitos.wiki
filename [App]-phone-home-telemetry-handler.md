## Introduction
The telemetry handler (code named "store&forward message processor") reads telemetry information fields from input
parameters, and stores them in memory, associated with the host field presented in the input.

A monitored subject capable of sending telemetry information contacts laitos via any of the enabled laitos daemons,
and uses this app to report their telemetry status.

This app is not used in manual ways, instead:
- On a monitored subject, the [phome home daemon](https://github.com/HouzuoGuo/laitos/wiki/%5BDaemon%5D-phone-home-telemetry)
  automatically contacts a laitos server collecting telemetry information by invoking this app on that server.
- On the laitos server, the [telemetry reports web service](https://github.com/HouzuoGuo/laitos/wiki/%5BWeb-service%5D-telemetry-reports)
  offers an HTTP interface for operator to read telemetry reports or send an app command for a monitored subject to run.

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

When a monitored subject reports their telemetry information by contacting laitos server on this app, their telemetry message
may optionally include an app command that they would like this server to run. If you wish to enable this , then follow
[command processor](https://github.com/HouzuoGuo/laitos/wiki/Command-processor) to construct configuration for JSON key
`MessageProcessorFilters`, for example:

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

## Usage
This app is not used in manual ways, instead, the [phome home daemon](https://github.com/HouzuoGuo/laitos/wiki/%5BDaemon%5D-phone-home-telemetry)
constructs a command intended for this app and transmits it automatically.

For programming reference, the app command is invoked this way:

    .0m Field1\x1fField2\x1fField3\x1....

There are 9 fields in total, the fields are separated by the character of ASCII Unit Separator (`\x1f`). The fields are collected from the perspective
of telemetry information sender (the monitored subject), A field without information will be an empty string with the trailing unit separator.

Here are the 9 fields:

1. Host name.
2. An app command that the monitored subject would like laitos server to run (e.g. `MessageProcessorFiltersPasswordPIN .s echo 456`).
3. The app command that the monitored subject previously requested laitos server to run (e.g. `MessageProcessorFiltersPasswordPIN .s echo 123`).
4. laitos server's response to the command from the 3rd field (e.g. `123`).
5. Platform name - `GOOS-GOARCH` (e.g. `linux-amd64`).
6. Comment - program status, system load and memory usage, etc. This comment text is identical to the output of `.e info` from
   [program control app](https://github.com/HouzuoGuo/laitos/wiki/%5BApp%5D-inspect-and-control-server-environment).
7. Public IP address.
8. The Unix timestamp (in second) at which laitos server received the app command from the 3rd field.
9. The duration (in seconds) it took for laitos server to execute the app command from the 3rd field.

If due to memory/protocol constraints a monitored subject cannot transmit all 9 fields, it is OK for it to omit any number of the rightmost fields.
In fact the first field (host name) is the only mandatory field.

Therefore, the fields are ordered from most important to least important.

## Tips
In general, the app command processor universally used by all laitos apps works in a line-oriented fashion, therefore, if a line break (`\n`)shows up
in the 3rd (app command response) or 6th (comment) field, they must be substituted with ASCII Record Separator (`\x1e`), and laitos will recover line
breaks from them when decoding the fields.
