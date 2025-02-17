The renewal process offers various options and settings. Below is a description of each function and process.

## SSL Addon Settings (Client)

### Visible "Renew" Button in Client Area
The "Renew" button will be visible in the Client Area for both "One-time" and "Recurring" orders, starting 30 days before the SSL expiration date.

![Renew Button](https://realtimeregister.com/media/filer_public/37/5d/375d30a1-42d3-417d-801b-0bb62234b299/whmcs-renew2.png "Renew Button")

## SSL Renewal Settings (Admin)

![Renew Settings Admin](https://realtimeregister.com/media/filer_public/da/c9/dac9f4a5-da17-480a-930e-1d570e65bad2/admin-renewal-settings.png "Renew Settings Admin")

### Automatic Processing of Renewal Orders

If enabled, renewal orders will be processed with the **exact** same data as the original order, with no additional configuration required from the customer. If disabled, the customer will need to configure the order again.

### Renew - New Order
When enabled, the SSL addon will create a new order for the renewal. If not selected, the existing order will be used to renew the SSL. Note that using the same order may result in losing control over the expiring SSL, as the data will be overwritten by the new order.

### One-time / Recurring Settings (NOT Recommended)
Although requested by some resellers, this feature is **not recommended** due to the potential for duplicate renewal invoices. WHMCS may generate a renewal invoice, and the SSL addon could create a duplicate one. We recommend using the standard WHMCS recurring option. For "One-time" customers, they can manually renew via the "Renew" button in the Client Area. For "Recurring" customers, WHMCS will generate the renewal invoice automatically.

- **Send Expiration Notifications**: If selected, WHMCS will send expiration notifications to customers at 30, 15, 7, 3, and 1 days before expiration.
- **Create Automatic Renewal Invoice**: If selected, WHMCS will create a renewal order X days before expiration. Once payment is made, the system will process the renewal based on the "Renew - New Order" and "Automatic Processing of Renewal Orders" settings.

### Auto Setup (Product Settings)
For optimal performance of the SSL addon, only use the following product setup options:
- Automatically set up the product as soon as the first payment is received; **OR**
- Automatically set up the product as soon as the order is placed.

Using any other options may cause issues with the SSL addon.

## Renewal Workflow Scenario

### Manual Renewal Process
- The renewal process can be initiated by clicking the **"Renew"** button in the Client Area.
- WHMCS will then generate a new renewal invoice with a **"Payment Pending"** status.
- Once the invoice is paid, the system will proceed with the renewal logic:
  - **"Renew Order via Existing Order"**:
    - If selected, WHMCS will use the original order to renew the SSL, with no duplicate order created. All data will be overwritten, and the expiring SSL will no longer be manageable.
    - If not selected, two separate orders will exist: one for the expiring certificate and another for the new one.
  - **Automatic Processing of Renewal Orders**:
    - If **not selected**, WHMCS will not use the original data for renewal. Instead, the renewal order will have a "Configuration" status, and the customer will receive an email requesting SSL configuration.
    - If **selected**, the original data will be used to renew the SSL via API. Note that if SSL requirements have changed (e.g., a blocked TLD, country restrictions, or new CSR/key requirements), the renewal may fail, requiring manual intervention. Such changes are rare but should be considered a potential risk.

### Automatic Renewal Process
The automatic renewal process follows the same steps as the manual process, with one key difference: no need to click the "Renew" button, as the module will generate the renewal invoice automatically.

- Ensure that **"Create Automatic Renewal Invoice"** is selected to enable this process.

