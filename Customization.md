## Custom Icon for Product Details

To display a custom icon for product details on the Client Area product details page, follow these steps:

1. Open the following file:
   ```
   your_whmcs/templates/your_template/clientareaproductdetails.tpl
   ```
2. Locate the line:
   ```html
   <i class="fas fa-{if $type eq "hostingaccount" || $type == "reselleraccount"}hdd{elseif $type eq "server"}database{else}archive{/if} fa-stack-1x fa-inverse"></i>
   ```
3. Replace it with:
   ```html
   {if $customProductDetailsIcon }
   <i class="fab fa-customexpeditedssl fa-stack-1x fa-inverse"></i>
   {else}
   <i class="fas fa-{if $type eq "hostingaccount" || $type == "reselleraccount"}hdd{elseif $type eq "server"}database{else}archive{/if} fa-stack-1x fa-inverse"></i>
   {/if}
   ```
4. Add the following code at the top of the file:
   ```html
   {if $customSSLCenterAssetsURL}
   <link rel="stylesheet" href="{$customSSLCenterAssetsURL}/css/all2.min.css">
   {/if}
   ```

5. The file should resemble the example below:

   ![Custom Icon Example](https://realtimeregister.com/media/filer_public/c9/ac/c9acda41-75ee-4cd8-a6af-c6c163f2d1f6/whmcs_additional_01.png)

As a result, a custom icon will be displayed on the product details page:

![Custom Icon Result](https://realtimeregister.com/media/filer_public/d0/6c/d06ca185-fb82-4c4d-9797-f7fccbf421d9/whmcs_additional_02.png)

## Custom "Back" Button

To replace the "Back to Client Area" button on the SSL certificate configuration page with a "Back to Service Details" button, follow these steps:

![Custom Back Button Example](https://realtimeregister.com/media/filer_public/78/88/78885b2c-fd5c-4032-a30a-44a63b0587bd/whmcs_additional_03.png)

1. Open the following file:
   ```
   your_whmcs/templates/your_template/configuressl-stepone.tpl
   ```
2. Find the lines:
   ```html
   <form method="post" action="clientarea.php?action=productdetails">
   <input type="hidden" name="id" value="{$serviceid}" />
   <p><input type="submit" value="{$LANG.invoicesbacktoclientarea}" class="btn btn-default" /></p>
   </form>
   ```
3. Replace them with:
   ```html
   {if $customBackToServiceButton}
   <a href="clientarea.php?action=productdetails&id={$serviceid}" class="btn btn-default" role="button"> {$customBackToServiceButtonLang} </a>
   {else}
   <form method="post" action="clientarea.php?action=productdetails">
   <input type="hidden" name="id" value="{$serviceid}" />
   <p><input type="submit" value="{$LANG.invoicesbacktoclientarea}" class="btn btn-default" /></p>
   </form>
   {/if}
   ```

## Renewal Invoices: Changing Status from "Overdue" to "Payment Pending"

To change the status from "Overdue" to "Payment Pending" for unpaid renewal invoices:

1. Open the following file:
   ```
   your_whmcs/templates/your_template/viewinvoice.tpl
   ```
2. Find the line:
   ```html
   {if $status eq "Unpaid" && $allowchangegateway}
   ```
3. Replace it with:
   ```html
   {if ($status eq "Unpaid" || $status eq "Payment Pending") && $allowchangegateway}
   ```