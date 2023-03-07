# Adding A Cartridge To A Cartridge Path

1. In Business Manager, Go to **ADMINISTRATION > SITES > MANAGE SITES**.
2. Click the site where you want to add cartridge. In this case, Click _‘TrainingSite’_. 

![image](https://user-images.githubusercontent.com/55349500/223326944-057eb923-5d90-4e38-9c2c-4d0cd0e0b72e.png)

3. Click the **Settings Tab**.

![image](https://user-images.githubusercontent.com/55349500/223327132-2105be0e-dc17-40d4-99e1-3bcc3287c801.png)

4. On **Cartridges field**, Enter the cartridge name. To add multiple cartridges, use a colon( : ) between cartridge names.

**NOTE:** All names are case sensitive and must match your cartridge name. There should be no spaces between each item.

**Sample:** app_core_training:app_storefront_base:modules

5. Click **Apply**.

![image](https://user-images.githubusercontent.com/55349500/223327767-07383906-df0d-457e-b433-b6a7bec8b1a4.png)

# Configure Product Promotion

<ol>
  <li>Create a <b>Promotion</b>.
    <ul>
      <li>On Business Manager, Navigate to <b>MERCHANT TOOLS > ONLINE MARKETING > PROMOTIONS</b>.</li>
      <li>Click <b>NEW</b>.</li>
      <li>Configure the ff:
        <ul>
          <li><b>ID :</b> samplePromotionID (ex. percentDiscountPromotion) </li>
          <li><b>Name :</b> promotionName  (ex. Percent Discount Promotion) </li>
          <li><b>Enabled :</b> Yes </li>
          <li><b>Callout Message :</b> calloutMessage (ex. 25% Discount on this item.) </li>
          <li><b>Promotion Details :</b> samplePromotionDetails (ex. 25% Discount in all Men’s Category.)</li>
          <li><b>Exclusively :</b> No</li>
          <li><b>Promotion Class :</b> Product, Order, Shipping</li>
          <li><b>Discount:</b> (ex. Buy 300.00 or more to Get Free Shipping)</li>
          <li><b>Qualifying Products:</b> (ex. Men’s Category) </li>
          <li><b>Shipping Methods:</b> (ex. EUR005, EUR004, EUR003, EUR002, EUR001, 021, 012, 005, 004, 003, 002, 001 )</li>
          <li><b>Payment Methods</b> -</li>
        </ul>
        <li>Click <b>APPLY</b>. </li>
      </li>
    </ul>
  <li>Configure/Create a <b>Campaign</b>.
    <ul> 
      <li>On Business Manager, Navigate to <b>MERCHANT TOOLS > ONLINE MARKETING > CAMPAIGNS</b></li>
      <li>Click <b>NEW.</b></li>
      <li>Configure the ff: 
        <ul>
          <li><b>ID:</b> sampleCampaignID </li>
          <li><b>Enabled:</b> Yes</li>
          <li><b>Start Date and End Date:</b> -</li>
          <li><b>Customer Groups:</b> Everyone, Registered, Unregistered</li>
          <li><b>Add Experience:</b> Select the created Promotions.</li>
        </ul>
      </li>
      <li>Click <b>Apply</b>.</li>
    </ul>
  </li>
</ol>
