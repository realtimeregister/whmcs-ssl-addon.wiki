## About

This module facilitates the ordering, configuration, and automatic installation of SSL certificates in cPanel via the Realtime Register WHMCS SSL addon. To enable automatic certificate validation and installation, ensure you are using cPanel services within WHMCS.

## Configuration & Installation

1. **Server Setup:**
   - Log in to the server where your WHMCS installation is located.
   - Copy all files from the package to the server (within the WHMCS directory).
   
2. **WHMCS Admin Setup:**
   - Log in to the WHMCS admin panel.
   - Navigate to **System Settings → Addon Modules**.
   - Activate the **Realtime Register WHMCS SSL** module. If it is already installed, skip this step.
   - Assign appropriate permissions to make the module available under the **Addons** tab.
   
3. **Addon Access:**
   - Go to **Addons → Realtime Register WHMCS SSL**.
   - Full documentation can be found [here](https://github.com/realtimeregister/whmcs-ssl-addon/wiki).

4. **Cron Configuration:**
   - Add the following cron job to your crontab for automatic certificate installation. This cron should run once a day:
   
   ```bash
   0 0 * * * php -q /var/www/whmcs/modules/addons/realtimeregister_ssl/cron/installCertificates.php
   ```

5. **Check Required Options:**
   - Ensure the necessary options are configured for the plugin to function correctly:

   ![Configuration Example](https://realtimeregister.com/media/filer_public/d5/69/d56933e3-762a-449a-b82f-bfa298fbdee5/whmcs-csr.png)

6. **Orders and Logs:**
   - Two new tabs, **Orders** and **Logs**, have been added to the module.
   - In the **Orders** tab, you can view all SSL orders placed since the installation of the current version of the module.

   ![Orders Tab](https://realtimeregister.com/media/filer_public/67/48/67480383-06b4-4351-8bed-2c5c8c266bc0/whmcs_admin_orders.png)

   - The **Logs** tab shows logs related to certificate validation and installation in cPanel.

   ![Logs Tab](/admin_logs_ssl)

## Flow

1. **Client Login:**
   - Log in as a client to WHMCS.
   - Verify that the client account has active cPanel services.

![Client Account Services](https://realtimeregister.com/media/filer_public/14/33/14336e0e-7d94-46b0-98c6-73a912447322/client_login.png)

2. **SSL Certificate Order:**
   - Proceed to order an SSL certificate.

   ![Order SSL Certificate](https://realtimeregister.com/media/filer_public/e5/6e/e56e9707-c98f-47bc-93ed-ebb223d8a7d4/whmcs-ssl-new.png)

3. **SSL Configuration:**
   - After the order and payment, proceed to configure the certificate.

   ![Configure Certificate](https://realtimeregister.com/media/filer_public/e7/78/e7780cdf-4192-4e8c-9623-0b2df96b7db3/configure_certificate.png)
   ![Configure Domain](https://realtimeregister.com/media/filer_public/44/76/4476d522-9b7d-4b3e-b893-dc98e68b89ab/whmcs-ssl-new2.png)

4. **Select Domain:**
   - In the configuration tab, select the appropriate domain from cPanel. If no cPanel service exists, this step will be skipped.

 ![Domain Selection](/) 

5. **CSR and Data Submission:**
   - Complete the required data fields and click **"Continue"**.

  ![Data Submission](/)

   - If using the **Custom Domain** option, you can generate a CSR with any domain, but note that automatic validation and installation won't function correctly.

6. **Verification Method:**
   - Choose your verification method and click **"Continue"**.

   ![Verification Method](https://realtimeregister.com/media/filer_public/73/a5/73a5d1d3-e61d-4c6d-b541-f593909b898a/whmcs-ssl-new5.png)

   - For automatic validation to work, select **HTTP**, **HTTPS**, or **DNS**. Manual validation will be required if you select **EMAIL**.

7. **Completion:**
   - Upon successful configuration, a success message will appear.

   ![Success Message](https://realtimeregister.com/media/filer_public/77/66/7766df82-91e9-40f2-95af-05076cbee853/succes_message.png)

   - If the certificate isn't validated immediately, wait a few minutes and click the **Revalidate** button.

   ![Revalidate Option](https://realtimeregister.com/media/filer_public/37/5d/375d30a1-42d3-417d-801b-0bb62234b299/whmcs-renew2.png)

8. **Certificate Installation:**
   - Wait for the cron job to install the certificate in cPanel. 
   - Alternatively, you can use the **Install Certificate** button if the certificate status is **Active**.

   ![Install Certificate](https://realtimeregister.com/media/filer_public/37/5d/375d30a1-42d3-417d-801b-0bb62234b299/whmcs-renew2.png)

9. **Admin Panel Operations:**
   - You can manage all certificate operations via the **Orders** and **Logs** tabs in the admin panel.

   - The **Set as Installed** and **Set as Verified** buttons are used to change the status in WHMCS. These do not trigger actual installation in cPanel; they are for manual updates if certificates are installed outside of WHMCS.

   - Remember, the cron job will attempt to install certificates only with the **Pending Installation** status. If a certificate has been validated but doesn't have this status, use the **Set as Verified** button.