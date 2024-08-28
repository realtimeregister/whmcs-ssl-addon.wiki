## Product Creation

1. **Add Products through the 'Realtime Register SSL' Addon**: It is mandatory to create products using the ‘Realtime Register SSL’ addon, rather than using the traditional "Products/Services" section in WHMCS.

2. Navigate to **‘Addons’ → ‘Realtime Register SSL’** in the WHMCS admin panel.

3. Open the **‘Products Creator’** tab.

   ![Product Configuration](https://realtimeregister.com/media/filer_public/0b/ec/0bec2796-6770-4f27-9fb7-3d6a0c7d4cb6/whmcs-product.png "Product Configuration")

4. The **Products Creator** tab contains two options:
   - **Single Product Creator**: Allows you to add a single product to a selected product group.
   - **Multiple Product Creator**: Automatically generates products for all SSL certificates available from Realtime Register within the chosen group.

   ![Product Configuration](https://realtimeregister.com/media/filer_public/58/a3/58a36639-41ee-4adc-a2c8-177fb23831f8/whmcs-product2.png "Product Configuration")

5. After adding products, go to the **‘Products Configuration’** tab to verify settings. Ensure the status is set to ‘Enabled’ so that the products are visible in your store.

### Save All Products
You can save all product changes at once using the **"Save all products"** button, instead of saving them individually. However, when updating more than 30-40 products at once, the request may fail due to WHMCS SQL limits. In such cases, update products in smaller batches of 15-20.

![Save All](https://realtimeregister.com/media/filer_public/bd/dd/bddd5469-32bf-4bcd-ae04-e0417783635b/whmcs-product3.png "Save All")

### Custom Validation Messages
You can customize validation guide messages for each product. This feature helps your customers during the order validation process. HTML tags are supported to style these messages as needed.

![Validation Guide](https://realtimeregister.com/media/filer_public/6e/2c/6e2c459a-25ec-4939-a5a0-275015a70cfa/whmcs-product4.png "Validation Guide")