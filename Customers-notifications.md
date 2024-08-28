## Cron Script for Notifications and Renewal Invoices

The script responsible for:

- Sending customer notifications about expiring services
- Creating renewal invoices for services expiring within 90 days

is located at `modules/addons/realtimeregister_ssl/cron/notifier.php` in your WHMCS main directory. 

To ensure it runs properly, add it to your CRON tasks list and schedule it to run once a day:

```bash
php WHMCS_MAIN_DIR_PATH/modules/addons/realtimeregister_ssl/cron/notifier.php
```

### Notification Email Template

The email template used for sending notifications is automatically added when the module is activated or upgraded. To customize this template:

1. Go to **Setup** → **Email Templates** in the WHMCS admin panel.
2. Search for the template named **"Realtime Register - Service Expiration"**.