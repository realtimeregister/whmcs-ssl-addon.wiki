### Feature to "Buy More SAN items" for Multi-Domain/SAN SSL certificates
Follow the instructions to allow your customers to purchase additional SAN items. 

1. Go to Addons -> Realtime Register SSL -> Product configuration
2. Find Multi-domain/SAN product

![alt text](https://realtimeregister.com/media/filer_public/5e/c9/5ec9de99-a8dc-4088-b05d-a56bf97e3637/whmcs-product-setup.png "Buy more SAN")

3. Enable: "Enable SANs"
4. Click Configurable Options SAN -> "Generate" button (the page will reload)
5. Click Configurable Options SAN -> "Edit prices"
5. Set pricing

![alt text](https://realtimeregister.com/media/filer_public/ea/4f/ea4f5f47-8604-434c-909b-30ff5044f2c0/whmcs-san-prices.png "Buy more SAN")

6. Click "Save changes"
7. Find "Included Single SANs" field and enable a number of SAN items included in the product by default.
8. Go to the end of the page and click "Save"

Now, your clients can purchase SAN SSL certificates with additional SAN items.

![alt text](https://realtimeregister.com/media/filer_public/29/fb/29fb5a36-0d41-4d71-8abc-5097ceaff5d8/whmcs-configure.png "Buy more SAN")

## Upgrade existing order
Your customers may purchase more SAN items using the Upgrade option, please note, it is possible to purchase more SAN items when SSL is issued and active ONLY. 

![alt text](https://realtimeregister.com/media/filer_public/03/5b/035bd057-352f-45d6-9ff1-7b4c320e6379/whmcs-product-upgrade.png "Buy more SAN")

1. Click "Upgrade/Downgrade Options"
2. Select the number of SAN items to purchase

![alt text](https://realtimeregister.com/media/filer_public/13/0e/130e7649-5198-42cb-8925-f84b0d0957b9/whmcs-upgrade-san.png "Buy more SAN")

3. Click "Continue"
4. A new invoice will be generated. After the payment, the service will be modified accordingly. To add additional SAN domains, you should run the "Reissue" action of the certificate.

Here's a revised version tailored for a WHMCS addon wiki, using markdown format:

---

### Enabling "Buy More SAN Items" for Multi-Domain/SAN SSL Certificates

Follow these instructions to allow your customers to purchase additional SAN (Subject Alternative Name) items for their Multi-Domain/SAN SSL certificates.

1. Navigate to **Addons** → **Realtime Register SSL** → **Product Configuration**.
2. Locate your Multi-Domain/SAN product.

![Buy more SAN](https://realtimeregister.com/media/filer_public/5e/c9/5ec9de99-a8dc-4088-b05d-a56bf97e3637/whmcs-product-setup.png "Buy more SAN")

3. Enable the **"Enable SANs"** option.
4. Under **Configurable Options SAN**, click the **"Generate"** button (the page will reload).
5. Click **Configurable Options SAN** → **"Edit Prices"** to set up SAN pricing.

![Set SAN Pricing](https://realtimeregister.com/media/filer_public/ea/4f/ea4f5f47-8604-434c-909b-30ff5044f2c0/whmcs-san-prices.png "Buy more SAN")

6. Click **"Save Changes"**.
7. In the **"Included Single SANs"** field, specify the number of SAN items included by default with the product.
8. Scroll to the bottom of the page and click **"Save"**.

Your customers can now purchase SAN SSL certificates with additional SAN items.

![Configure SAN](https://realtimeregister.com/media/filer_public/29/fb/29fb5a36-0d41-4d71-8abc-5097ceaff5d8/whmcs-configure.png "Buy more SAN")

---

### Upgrading an Existing Order

Customers can add more SAN items to an already issued and active SSL certificate through the **Upgrade** option. Note that additional SAN items can only be purchased while the SSL certificate is still active.

![Upgrade SAN](https://realtimeregister.com/media/filer_public/03/5b/035bd057-352f-45d6-9ff1-7b4c320e6379/whmcs-product-upgrade.png "Buy more SAN")

1. Click **"Upgrade/Downgrade Options"**.
2. Select the desired number of additional SAN items.

![SAN Upgrade Options](https://realtimeregister.com/media/filer_public/13/0e/130e7649-5198-42cb-8925-f84b0d0957b9/whmcs-upgrade-san.png "Buy more SAN")

3. Click **"Continue"**.
4. A new invoice will be generated. Once paid, the service will be updated accordingly. To add the new SAN domains, use the **Reissue** action for the certificate.