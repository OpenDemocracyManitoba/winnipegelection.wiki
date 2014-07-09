## Types of Monitoring Available

* Site is live.
* Specific pages with specific content (similar to Capybara testing).
* Processes. i.e. Web server, Database (expect query result).
* Restart processes in the event of failure; over n cycles.
* System resources. i.e. CPU, memory, storage. Set thresholds for alert.
* Rotate log files if too large.
* Security: Test file/directory attributes for tampering?

## Available Alerts

* Email: Configure alert only if n cycles have persisted.
* Web portal on our server.
* Manually check logs.

## Installation and Configuration

1. Install Monit (Ubuntu):
  * ```sudo aptitude install monit```
2. Configure:
  * Add configurations to /etc/monit/monitrc
  * Full documentation: http://mmonit.com/monit/documentation/monit.html
  * Example configurations in /etc/monit/monitrc (commented) and at http://mmonit.com/monit/ (follow presentation by pressing left arrow)
4. Configure Gmail by adding the following to /etc/monit/monitrc:  
  `set mailserver smtp.gmail.com port 587`  
  `    username [username@gmail.com] password [user_password]`  
  `    using tlsv1`  
  `    with timeout 30 seconds`  
6. Enable Google Apps external access:
  * Visit https://accounts.google.com/DisplayUnlockCaptcha
  * Log in as user from above configuration.
  * Click 'Continue' button
7. Reload Monit:
  * ```sudo monit reload```