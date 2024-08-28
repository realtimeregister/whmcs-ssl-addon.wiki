The SSL Addon provides multiple options for controlling the renewal process. By default, the addon sends expiration notifications starting 30 days before the SSL expiration date. You can, however, customize this period to fit your needs.

![SSL Renewal Settings](https://realtimeregister.com/media/filer_public/4d/ad/4dada972-f402-4eae-b90d-bfd5b817cb82/whmcs-renew.png "SSL Renewal settings")

### Renewal Options:
- **Visible "Renew" Button in Client Area**: Toggle the renewal button for end customers in the Client Area. This allows them to manually renew their SSL certificate.
  
- **Renew Order via Existing Order**: When enabled, WHMCS will renew the SSL using the existing order. This will overwrite the original expiring order. When disabled, WHMCS will create a new order, allowing the end customer to have both the expiring and renewed orders available.

- **Create Automatic Renewal Invoice**: Automatically generate a renewal invoice at specified intervals (e.g., 30, 21, 14, 7, 3, 1, or 0 days) before the SSL expiration date.

- **Send Expiration Notifications**: Configure the system to send expiration notifications to customers at regular intervals before the SSL expires.

- **Automatic Processing of Renewal Orders**: When enabled, WHMCS will automatically initiate the renewal process. If disabled, the customer will need to manually renew their SSL certificate by clicking the "Renew" button in the Client Area.

- **Set Status of Renewal Invoices**: Define the status for renewal invoices. The default is "Payment Pending," but you can configure it to "Unpaid."
