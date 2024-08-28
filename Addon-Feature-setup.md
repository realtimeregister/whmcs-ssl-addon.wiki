### Finalizing the Installation/Setup Process

#### Cron Job
For more details on setting up the cron job, please refer to the [Cron Jobs](https://github.com/realtimeregister/whmcs-ssl-addon/wiki/CRON-Jobs) section.

#### Logs Settings
There is an option to forcefully stop logging any module activity.

#### Renewal Settings
For more details on renewal settings, please see the [Renewal](https://github.com/realtimeregister/whmcs-ssl-addon//wiki/Renewal-Process) section.

#### Allow To Use CSR Generator & Auto Install SSL
![CSR settings](https://realtimeregister.com/media/filer_public/d5/69/d56933e3-762a-449a-b82f-bfa298fbdee5/whmcs-csr.png)

Check the ‘Allow To Use CSR Generator’ box to enable clients to generate a CSR code using the built-in CSR generator. In this case, the private key will be stored in WHMCS with an option to download it through the client area. You can also set the default country. The "Use Profile Data for CSR" option will use most of the data for the CSR from the customer's profile. Check the "Tick this box if you want to use automatic certificate installation" for Plesk, Direct Admin and cPanel. 

#### Send Certificate Email Template
In this section, you can select an email template from the list to send the issued SSL certificate to the customer.

#### Client Area Orders Summary
* Option to show or hide the SSL order summary in the client area.
* List of pages with a visible sidebar. Enter a list of pages separated by a comma; if the sidebar field is left empty, it will be visible on each page (e.g., clientareaproducts, clientareaproductdetails, clientareainvoices).

![SSL addon summary](https://realtimeregister.com/media/filer_public/e9/00/e900ffcf-fbf4-43b3-9359-0ea8a5552f31/whmcs-order-stats.png)

#### Validation Settings
Option to disable the email domain validation method, leaving only HTTP/HTTPS and DNS CNAME validation methods available.

#### Technical Contact
Check the ‘Use Administrative Contact Details’ box to use the administrator as the technical contact. You can also enter fixed technical contact details to be added to all orders, though this is not recommended.