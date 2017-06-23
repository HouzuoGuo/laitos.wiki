- On Elastic Beanstalk, the nginx running on host OS proxies all HTTP requests arriving at the insecure HTTP daemon, masking all clients as 127.0.0.1. This causes two issues:
  * Rendered HTML documents do not display the correct IP address.
  * Rate limiter is activated by a very small number of visitors, this is a DoS risk.
- Implement UDP handling in Sockd.
- Implement 2FA code generator, check out [this project](https://github.com/pcarrier/gauth).
- Avoid opening a new TCP connection per each TCP DNS request.
- Use Chromium instead of PhantomJS in server side web browser.
- Document how to use the features.