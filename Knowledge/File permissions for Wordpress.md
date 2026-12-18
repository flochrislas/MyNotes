

Typically, website content on a server is there:
`/var/www/html/`

```bash
# Check httpd's grou name, apache, or www-data
ps aux | grep httpd

# Set ownership and permissions
cd /var/www/html/
sudo chown apache:apache -R *
sudo find . -type d -exec chmod 755 {} \;
sudo find . -type f -exec chmod 644 {} \;
sudo chmod 640 wp-config.php

# Restart Apache
sudo service httpd restart

# Check error messages
sudo tail -f /var/log/httpd/error_log

# Check SELinux
sestatus
sudo setenforce 0
sudo service httpd restart
```

If despite proper file permissions, Wordpress cannot create a directory or write somewhere is should, then it could be because of SELinux, and you can try disabling it: [[Disable SELinux]].

In httpd error_log, we can see something like that:
 `[core:notice] [pid 1366] SELinux policy enabled; httpd running as context system_u:system_r:httpd_t:s0`

It means that apache will not be able to write on things even if `apache:apache` owns it.

In Wordpress, it can also block smtp and emails will not be sent.
"Journal d’envoi de Postman SMTP" -> "Etat: Permission denied"

# How to configure SELinux to allow Wordpress to update and send emails ?

## GPT

To configure SELinux to allow WordPress to update itself in /var/www/html/ and to send emails using SMTP, you need to adjust the SELinux context and policies appropriately. SELinux is designed to enhance security by enforcing strict access control policies, so the steps involve allowing WordPress to perform the specific actions it needs without compromising security.

Here are the steps to configure SELinux correctly:

### 1. Check SELinux Status

Firstly, ensure that SELinux is enabled and enforcing. You can check the status by running:

bash

```bash
sestatus
```

### 2. Set SELinux Booleans for WordPress

WordPress needs some specific SELinux booleans to be set. You can enable these booleans to allow HTTPD (the web server) to make network connections and manage files:

bash

```bash
# Allow HTTPD to connect to the network (for SMTP)
sudo setsebool -P httpd_can_network_connect on

# Allow HTTPD scripts to run
sudo setsebool -P httpd_execmem on

# Allow HTTPD to write to files in /var/www/html
sudo setsebool -P httpd_read_user_content on
```

### 3. Make Sure the File Context is Correct

Ensure that the correct SELinux context is set for the /var/www/html directory:

bash

```bash
sudo chcon -R -t httpd_sys_rw_content_t /var/www/html
```

This command sets the SELinux context to allow web server processes to read and write content in that directory.

### 4. Allow HTTPD to Manage Temporary Files

If your WordPress installation needs to write temporary files, you should also allow HTTPD to manage those:

bash

```bash
sudo setsebool -P httpd_use_nfs on
```

### 5. Install Required Packages for Email (Postfix/Mail)

Make sure a mail-transfer agent such as Postfix is installed, and properly configured to send emails. Adjust any settings in the MTA according to your SMTP provider requirements.

### 6. Check SELinux Logs

After making these configurations, if you run into issues, or if WordPress still cannot update, check SELinux logs for any denied actions:

bash

```bash
sudo ausearch -m avc -ts recent
```

Look for any denials that could provide insight into permissions that need to be adjusted.

### 7. Use semanage (if necessary)

If any specific files or directories are causing issues, you can use semanage to modify contexts accordingly:

bash

```bash
# For example, to change the context of wp-content directory
sudo semanage fcontext -a -t httpd_sys_rw_content_t "/var/www/html/wp-content(/.*)?"
```

Then apply your changes by running:

bash

```bash
sudo restorecon -Rv /var/www/html/wp-content
```

### 8. Testing

After making these changes, it is advisable to test WordPress updates and SMTP functionality to ensure everything is working properly.

### 9. Reverting Changes

If you had to temporarily set SELinux to permissive mode to troubleshoot, remember to switch it back to enforcing:

bash

```bash
sudo setenforce 1
```

### Conclusion

By following these steps, SELinux should allow your WordPress installation to perform updates and send SMTP emails correctly while keeping the system secure. Always keep security in mind when changing SELinux configurations, and only allow the minimum permissions necessary for your applications to function properly.

## Claude

Here's how to configure SELinux to allow WordPress to update itself and send emails:

1. **Allow WordPress to update itself**:

bash

```bash
# Allow WordPress to write to its directory
semanage fcontext -a -t httpd_sys_rw_content_t "/var/www/html(/.*)?"
restorecon -Rv /var/www/html

# Allow WordPress to connect to itself for updates
setsebool -P httpd_can_network_connect 1
setsebool -P httpd_can_network_relay 1

# Allow WordPress to write to wp-content directory
chcon -R -t httpd_sys_rw_content_t /var/www/html/wp-content
```

2. **Allow WordPress to send emails via SMTP**:

bash

```bash
# Allow Apache to send mail
setsebool -P httpd_can_sendmail 1

# Allow network connections for SMTP
setsebool -P httpd_can_network_connect 1
```

1. **Verify the settings**:

bash

```bash
# Check the SELinux booleans
getsebool -a | grep httpd

# Check the context of WordPress directory
ls -lZ /var/www/html
```

2. **Additional security considerations**:

bash

```bash
# If using FTP for updates
setsebool -P allow_ftpd_full_access 1

# If using rsync for updates
setsebool -P httpd_use_cifs 1
```

3. **If you're still having issues**, check SELinux logs:

bash

```bash
# Check SELinux denials
ausearch -m AVC -ts recent

# Or
grep "denied" /var/log/audit/audit.log
```

4. **Troubleshooting commands**:

bash

```bash
# Temporarily disable SELinux (for testing)
setenforce 0

# Re-enable SELinux
setenforce 1

# Generate SELinux policy module from denials
audit2allow -a -M mywordpress
semodule -i mywordpress.pp
```

Remember to:

- Keep your system updated
- Make regular backups
- Monitor SELinux logs for any denied actions
- Test functionality after making changes
- Only enable the minimum required permissions

If you're using a different directory than /var/www/html, adjust the paths accordingly in the commands above.

Also, if you're using PHP-FPM, you might need additional settings:

bash

```bash
# For PHP-FPM
setsebool -P httpd_unified 1
setsebool -P httpd_can_network_connect_db 1
```

These settings should allow WordPress to:

5. Update core files
6. Install/update plugins
7. Install/update themes
8. Send emails via SMTP
9. Upload media files

Always follow the principle of least privilege and only enable what's necessary for your specific setup.

***
#webapp #blog #wordpress