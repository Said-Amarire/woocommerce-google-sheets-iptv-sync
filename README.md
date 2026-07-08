# 🔄 WooCommerce & Google Sheets Bi-Directional Real-Time Sync
### 🚀 The Ultimate No-Hassle Solution for IPTV & Digital Product Merchants

Are you looking for a super easy, fast, and automated way to sync your order statuses? This project connects your **WooCommerce store** and **Google Sheets** so they talk to each other instantly. 

If you change the status in WooCommerce, it updates in Google Sheets. If you (or anyone else) change it in Google Sheets, it updates in WooCommerce immediately—even if the sheet is closed! **Simple, lightweight, and 100% reliable.**

---

## ✨ Why Use This Script? (Benefits)
- **Real-Time Mirroring:** Instant two-way synchronization.
- **Multi-User Friendly:** Works perfectly even if another team member updates the sheet or if you close the spreadsheet.
- **Tailored for IPTV/Digital Goods:** Automatically extracts custom inputs like WhatsApp numbers (formats them correctly), device types, and subscription details.
- **Infinite Loop Protection:** Smart filters ensure the scripts don't get stuck updating each other forever.
- **Completely Free:** No need for expensive third-party tools like Zapier or Make.

---

## 🛠️ Step-by-Step Setup Guide (Super Easy & Simple)

You don't need to be a professional developer to use this. Just follow these **3 simple steps**:

### 1️⃣ Step 1: Create WooCommerce REST API Keys
First, we need to give Google Sheets permission to talk to your WooCommerce store.
1. Log in to your WordPress Dashboard.
2. Go to **WooCommerce** ➡️ **Settings** ➡️ **Advanced** ➡️ **REST API**.
3. Click the **Add Key** button.
4. Fill in the details:
   - **Description:** Google Sheets Sync
   - **User:** Select your admin account.
   - **Permissions:** Change this to **Read/Write** (Crucial!).
5. Click **Generate API Key**.
6. **Copy** the `Consumer Key` (starts with `ck_...`) and `Consumer Secret` (starts with `cs_...`). Keep them safe!

---

### 2️⃣ Step 2: Google Sheets & Apps Script Configuration
Now, let's set up your spreadsheet.
1. Open your Google Sheet.
2. Click on **Extensions** ➡️ **Apps Script**.
3. Delete any code inside the editor and paste the entire code from `GoogleAppsScript.js` (found in this repository).
4. Scroll to the top of the code and edit only these default placeholders:
   ```javascript
   var consumerKey = 'PASTE_YOUR_WOOCOMMERCE_CONSUMER_KEY_HERE';
   var consumerSecret = 'PASTE_YOUR_WOOCOMMERCE_CONSUMER_SECRET_HERE';
   var siteUrl = '[https://yourwebsite.com/](https://yourwebsite.com/)'; // Put your website URL here
   var SECRET_TOKEN = 'CREATE_ANY_PASSWORD_HERE'; // e.g., 'MySecretToken123'
   ```
5. Click the Save icon (the small floppy disk) or press Ctrl + S.
6. Click the Deploy button (top right) ➡️ New Deployment.
  * Click the gear icon next to "Select type" and choose Web App.
  * Set Execute as: to Me.
  * Set Who has access: to Anyone (Crucial!).
  * Click Deploy.
7. Google will ask for authorization. Click Authorize Access, choose your Google account, click Advanced, click Go to Untitled Project (unsafe), and finally click Allow.
8. Copy the Web App URL given at the end. You will need it for WordPress.

---

## ⏱️ Crucial: Set up the Google Script Trigger
To make sure it works when anyone modifies the sheet or when it's closed:
1. In the Apps Script dashboard, look at the left sidebar and click the Clock Icon (Triggers).
2. Click + Add Trigger (bottom right).
3. Configure it exactly like this:
   * Choose which function to run: onEdit
   * Choose which deployment should run: Head
   * Select event source: From spreadsheet
   * Select event type: On edit
4. Click Save and accept any Google permission prompts.

---

### 3️⃣ Step 3: Add PHP Code to WordPress (functions.php)
Finally, we tell WordPress to send updates to Google Sheets.
1. Go to your WordPress Dashboard ➡️ Appearance ➡️ Theme File Editor (or use a plugin like Code Snippets).
2. On the right side, find and click on your functions.php file (Preferably inside a Child Theme).
3. Scroll down to the very end/bottom of the file.
4. Paste the entire code from WooCommerce_Sync.php (found in this repository) right at the end.
5. Go to the top of the pasted PHP code and modify only these variables:
```php
  $google_web_app_url = 'PASTE_YOUR_GOOGLE_WEB_APP_URL_HERE';
  $secret_token       = 'PASTE_THE_SAME_SECRET_TOKEN_HERE';
```
6. Click Update File.

---

## 🎉 That's It! You Are Ready!
Test your system:
  * Try changing an order status in WooCommerce. Check your Google Sheet; it will update automatically!
  * Try changing a status dropdown in Google Sheet. Check WooCommerce; it will reflect the change instantly!
No complications, no paid plugins, pure automation.

---

## 📄 License
This project is open-source and available under the MIT License.

---

## 🛠️ Customization & Support

Need to customize this script for your specific website workflow? Want to add new custom fields, integrate a different payment gateway log, or suggest a new feature?

Feel free to reach out! I am available for custom developments, modifications, and professional setups.

📧 **Contact Email:** [contact@amarire.dev](mailto:contact@amarire.dev)

---
 
   
