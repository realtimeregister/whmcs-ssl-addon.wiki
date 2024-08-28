## Integrating Realtime Register SSL Orders Summary with the Client Area

To display the Realtime Register SSL Orders Summary on the Client Area homepage, follow these steps:

1. Open the file: `your_whmcs/templates/your_template/clientareahome.tpl`.
2. Locate the following line of code: `{foreach from=$addons_html item=addon_html}`.
3. Insert the following code directly above that line:  
   ```php
   {$sslSummaryIntegrationCode}
   ```

### Important:
To ensure the current SSL order status is loaded, set up the following cron job to run every 4 hours (recommended):
```bash
1 */4 * * * php -q /var/www/whmcs/modules/addons/realtimeregister_ssl/cron/certificateStatsLoader.php
```

Below is an example of the `clientareahome.tpl` file with the integration code correctly placed:

![Orders summary](https://realtimeregister.com/media/filer_public/40/97/40975b1e-1211-4cb3-95fe-4a4b0d690ba1/whmcs_dash_01.png "Orders summary")

### Cron Job Configuration:
To keep statistics up to date, you need to configure the Cron task for the SSL Orders Summary. Follow these steps:
- Go to **WHMCS** → **Addons** → **Realtime Register SSL** → **Configuration**.

Once this is completed, the Realtime Register Orders Summary should be visible in the Client Area:

![Orders summary](https://realtimeregister.com/media/filer_public/25/20/2520ee35-b96c-4888-9f83-14a45dbcf151/whmcs_dash_02.png "Orders summary")