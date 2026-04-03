## Product Creation

1. **Add Products through the 'Realtime Register SSL' Addon**: It is mandatory to create products using the ‘Realtime Register SSL’ addon, rather than using the traditional "Products/Services" section in WHMCS.

2. Navigate to **‘Addons’ → ‘Realtime Register SSL’** in the WHMCS admin panel.

3. Open the **‘Products Creator’** tab.

   ![Product Configuration](https://github.com/user-attachments/assets/f1818146-1c26-4e14-b3cc-a769d689199a "Product Configuration")

4. The **Products Creator** tab contains two options:
   - **Single Product Creator**: Allows you to add a single product to a selected product group.
   - **Multiple Product Creator**: Automatically generates products for all SSL certificates available from Realtime Register within the chosen group.

   ![Product Configuration](https://github.com/user-attachments/assets/21e4cc53-a6b2-4b33-82fc-ef2322efce8f "Product Configuration")

5. After adding products, go to the **‘Products Configuration’** tab to verify settings. Ensure the status is set to ‘Enabled’ so that the products are visible in your store.

### Save All Products
You can save all product changes at once using the **"Save all products"** button, instead of saving them individually. However, when updating more than 30-40 products at once, the request may fail due to WHMCS SQL limits. In such cases, update products in smaller batches of 15-20.

![Save All](https://github.com/user-attachments/assets/758bccda-7e5c-48e6-8bb6-b4007c9ee9a7 "Save All")

### Custom Validation Messages
You can customize validation guide messages for each product. This feature helps your customers during the order validation process. HTML tags are supported to style these messages as needed.

![Validation Guide](https://github.com/user-attachments/assets/7cdbee72-11b4-4674-a9ab-7d270825043b "Validation Guide")
