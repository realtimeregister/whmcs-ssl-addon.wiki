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
   - Add the cron job in the admin concerning automatic certificate installation. This cron should run once a day.
  

5. **Check Required Options:**
   - Ensure the necessary options are configured for the plugin to function correctly:

   ![Configuration Example](https://github.com/user-attachments/assets/073c5f0b-abbf-4416-8b42-a3d4c9b851f6)


6. **Orders and Logs:**
   - Two new tabs, **Orders** and **Logs**, have been added to the module.
   - In the **Orders** tab, you can view all SSL orders placed since the installation of the current version of the module.

   ![Orders Tab](https://github.com/user-attachments/assets/cfbb7ce8-dce8-4e6f-b007-963080f2dfb9)

   - The **Logs** tab shows logs related to certificate validation and installation in cPanel.

   ![Logs Tab](/admin_logs_ssl)

## Flow

1. **Client Login:**
   - Log in as a client to WHMCS.
   - Verify that the client account has active cPanel services.

![Client Account Services](https://github.com/user-attachments/assets/d8270234-bb0b-4a90-a4da-4688e52e32d5)

2. **SSL Certificate Order:**
   - Proceed to order an SSL certificate.

   ![Order SSL Certificate](https://github.com/user-attachments/assets/0ce3ab53-ed4d-4130-968f-bfb1aa12b2df)


3. **SSL Configuration:**
   - After the order and payment, proceed to configure the certificate.

   ![Configure Certificate](https://github.com/user-attachments/assets/d0d74b1d-8f5c-4c3c-86e8-2a181c0164db)
   ![Configure Domain](https://github.com/user-attachments/assets/76ce22bc-8494-4ab3-8c64-66a13737c96c)

4. **Select Domain:**
   - In the configuration tab, select the appropriate domain from cPanel. If no cPanel service exists, this step will be skipped.

 ![Domain Selection](/) 

5. **CSR and Data Submission:**
   - Complete the required data fields and click **"Continue"**.

  ![Data Submission](/)

   - If using the **Custom Domain** option, you can generate a CSR with any domain, but note that automatic validation and installation won't function correctly.

6. **Verification Method:**
   - Choose your verification method and click **"Continue"**.

   ![Verification Method](https://github.com/user-attachments/assets/da33c7da-9065-4b1c-80f7-5265d2bca3fc)

   - For automatic validation to work, select **HTTP**, **HTTPS**, or **DNS**. Manual validation will be required if you select **EMAIL**.

7. **Completion:**
   - Upon successful configuration, a success message will appear.

   ![Success Message](https://github.com/user-attachments/assets/aeb87d69-d04e-4507-9638-dcb05794384f)


   - If the certificate isn't validated immediately, wait a few minutes and click the **Revalidate** button.

   ![Revalidate Option](https://github.com/user-attachments/assets/38fac897-1350-4595-a3ec-97b75e592ab2)

8. **Certificate Installation:**
   - Wait for the cron job to install the certificate in cPanel. 
   - Alternatively, you can use the **Install Certificate** button if the certificate status is **Active**.

   ![Install Certificate](https://github.com/user-attachments/assets/9eee2357-5c44-4bce-9116-45a1148d9a09)


9. **Admin Panel Operations:**
   - You can manage all certificate operations via the **Orders** and **Logs** tabs in the admin panel.

   - The **Set as Installed** and **Set as Verified** buttons are used to change the status in WHMCS. These do not trigger actual installation in cPanel; they are for manual updates if certificates are installed outside of WHMCS.

   - Remember, the cron job will attempt to install certificates only with the **Pending Installation** status. If a certificate has been validated but doesn't have this status, use the **Set as Verified** button.