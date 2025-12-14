# 🐦 X (Twitter) List Bulk Adder

A simple, client-side JavaScript tool to bulk add users to a Twitter (X) List directly from your browser console. No API keys or paid tier required.

## 🚀 Features
- **Browser-based:** Runs directly in Chrome/Edge/Firefox DevTools.
- **Auto-handling:** Handles input clearing, searching, and button clicking.
- **Smart Detection:** Specifically targets the "Add" button to avoid accidental removals.
- **Rate-Limit Safe:** Includes delays between actions to prevent temporary bans.

## ⚠️ Disclaimer
**Use at your own risk.** This script automates user actions. Twitter/X has strict anti-bot measures. 
- Do not lower the `sleep` timer below 2-3 seconds.
- Do not add more than 50-100 users in a single session without a break.

## 📋 How to Use

### Step 1: Prepare the Script
1. Open the `script.js` file (or copy the code below).
2. Edit the `userUrls` array and paste your list of Twitter profile links.

### Step 2: Navigate to the List
1. Log in to X (Twitter).
2. Go to your **Lists**.
3. Open the specific list you want to edit.
4. Click **"Edit List"** -> **"Manage members"**.
5. Ensure you are on the screen with the **Search bar**.

### Step 3: Run the Script
1. Press `F12` or `Right Click -> Inspect` to open Developer Tools.
2. Go to the **Console** tab.
3. Paste the code and press **Enter**.
4. Watch the magic happen! 🪄

## 💻 The Code

```javascript
// CONFIGURATION: Add your user links here
const userUrls = [
    "[https://x.com/user1](https://x.com/user1)",
    "[https://x.com/user2](https://x.com/user2)",
    // ... paste your list here
];

// SETTINGS: Delay between actions (in ms). 
// 3000ms = 3 seconds. DO NOT make this too fast.
const DELAY_MS = 3000;

// HELPER: Sleep function
const sleep = (ms) => new Promise(r => setTimeout(r, ms));

async function processUsers() {
    console.log("🟢 Starting Bulk Adder...");

    // 1. Find the search box inside the modal
    const searchInput = document.querySelector('div[role="dialog"] input') || 
                        document.querySelector('input[data-testid="searchBox"]');

    if (!searchInput) {
        console.error("❌ Search box not found! Ensure the 'Manage members' popup is open.");
        return;
    }

    const nativeInputValueSetter = Object.getOwnPropertyDescriptor(window.HTMLInputElement.prototype, "value").set;

    for (let i = 0; i < userUrls.length; i++) {
        const url = userUrls[i];
        let username = url.replace("[https://x.com/](https://x.com/)", "").replace("/", ""); // Clean URL

        console.log(`🔎 [${i+1}/${userUrls.length}] Processing: ${username}`);

        // 2. Type Username
        nativeInputValueSetter.call(searchInput, username);
        searchInput.dispatchEvent(new Event('input', { bubbles: true }));

        // 3. Wait for search results
        await sleep(DELAY_MS);

        // 4. Find and Click the 'Add' button
        // Supports English ("Add") and Ukrainian ("Додати")
        let addBtn = document.querySelector('button[aria-label="Додати"]') || 
                     document.querySelector('button[aria-label="Add"]');

        // Fallback: Check text content if aria-label is missing
        if (!addBtn) {
             const allButtons = Array.from(document.querySelectorAll('div[data-testid="cellInnerDiv"] button'));
             addBtn = allButtons.find(b => b.innerText.includes("Додати") || b.innerText.includes("Add"));
        }

        if (addBtn) {
            addBtn.click();
            console.log(`✅ Added: ${username}`);
        } else {
            // Check if already in list (Look for Remove/Видалити)
            const isPresent = document.querySelector('button[aria-label="Видалити"]') || 
                              document.querySelector('button[aria-label="Remove"]');
            if (isPresent) {
                console.log(`⚠️ Already in list: ${username}`);
            } else {
                console.log(`❌ User not found or button hidden: ${username}`);
            }
        }

        // 5. Clear Search Box
        nativeInputValueSetter.call(searchInput, "");
        searchInput.dispatchEvent(new Event('input', { bubbles: true }));
        
        // Small pause before next user
        await sleep(2000); 
    }
    
    console.log("🎉 Process Complete!");
}

processUsers();
