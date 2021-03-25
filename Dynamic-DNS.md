Dynamic DNS (DDNS) is used to ensure that my domain, `mleone.dev` is always pointing to my home lab.  Many services exist to manage it, but I chose to go with a lightweight option using Google Domains.

My domain is already hosted on Google Domains, so I was able to follow their [Dynamic DNS](https://support.google.com/domains/answer/6147083?hl=en) guide to prepare a DDNS record via their console.

I used [`ansible-vault`](https://docs.ansible.com/ansible/latest/user_guide/vault.html) to encrypt the Google-generated credentials and store them in this repo.  Then I used the standard [Ansible cron builtin](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/cron_module.html) to configure a scheduled `curl` command to Google's API.

I also discovered `logger`, a fairly standard utility on Linux systems that writes lines to syslog.  I can just pipe the results of the above `curl` command into `logger` and have a record of the command's result.

The one downside to this method is that the DDNS record's credentials are stored in plaintext in the root user's crontab.  This shouldn't be a major issue, though, and could be remediated by retrieving secrets from elsewhere.