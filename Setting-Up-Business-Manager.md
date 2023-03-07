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

# Create Custom Attribute Of Product or Any

<ol>
  <li><b>Administration > Site Development > System Object Type</b></li>
  <li>Click <b>System Object Type</b>  on List (ex. Product).</li>
  <li>Click <b>Attribute Definitions Tab</b> .</li>
  <li>Click <b>New</b>.</li>
  <li>Configure <b>Attribute Definition Details</b>. Click <b>Apply</b>.</li>
  <li>Click <b>Attribute Grouping</b> Tab.</li>
  <li>Configure <b>Attribute Grouping Setting</b>.</li>
  <ol>
    <li>Add New Attribute Grouping</li>
    <ol>
      <li>On <b>New Attribute Group Section</b>, fill the <b>ID</b> and <b>Name</b> field. Click <b>Add</b>.</li>
    </ol>
    <li>Include Product on Existing Attribute Group.</li>
    <ol>
      <li>On <b>Attribute Group List</b>, Check the Attribute Group that you want to configure. Click <b>Edit</b>.</li>
      <li>On <b>Assign Attribute Definition Section</b>, Select the <b>Attribute Names</b> that you want to include on Attribute Group. Click <b>Select</b>.</li>
    </ol>
  </ol>
  <li>Click <b>Apply</b>.</li>
</ol>

### To Check the Changes:

<ol>
  <li>On Business Manager, Navigate to <b>Merchant Tools > Product and Catalogs > Products</b>.</li>
  <li>On <b>Product Search Section</b>, Enter Product ID. Click <b>Find</b>.</li>

![image](https://user-images.githubusercontent.com/55349500/223353560-73db4309-1d25-44fc-857d-de99e959289b.png)
  <li>Click <b>Product Name or Product ID</b>. </li>

![image](https://user-images.githubusercontent.com/55349500/223353848-0188334d-6364-4521-af7b-e4f453ce4e30.png)
  <li>Check if added Attribute Group is displayed. </li>

![image](https://user-images.githubusercontent.com/55349500/223354233-07f8982e-70ac-40e5-940e-f906cc7d8911.png)

</ol>

