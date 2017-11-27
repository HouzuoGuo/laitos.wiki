# 2017-11-27
- Add tcpdump and whois into system maintenance tips.
- Alter PerIPLimit description and examples in every daemon to clarify that interval is 1 second now.
- Change BaseRateLimit into PerIPLimit in HTTP daemon doc.
- Change RateLimit into PerUserLimit in Telegram bot doc.
- Remove mention of self tests in HTTP info handler doc.
- Mention that HTTP handlers are also tested during the maintenance routine.
- Remove DNS forwarder configuration from DNS daemon doc (forwarders are now built-in).
- Mention that 2FA and aes-decrypt commands will be concealed from log output.
- Mention personal info settings in send-mail feature.