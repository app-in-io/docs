# WooCommerce Plugin

The **Appinio Search** plugin adds AI search to your WooCommerce store. You do not write code. Shoppers describe what they need in their own words, and the search finds the right products.

The plugin sends your products to AppIn and keeps them up to date. AppIn does the search in the cloud.

::: tip Prefer the API?
The plugin is the fastest way for a WooCommerce store. For a custom integration or a store without WooCommerce, use the [REST API](/guide/quick-start).
:::

## Requirements

- WordPress 6.3 or later
- WooCommerce 8.0 or later
- PHP 8.1 or later

You do not need an account first. The plugin creates one for you.

## Install

1. In WordPress admin, go to **Plugins → Add New Plugin**.
2. Search for **Appinio Search**, then click **Install Now** and **Activate**. WooCommerce must be active.
3. Go to **WooCommerce → Appinio Search**.

You can also download the zip: [**appinio-search.zip**](https://cdn.app-in.io/plugins/appinio-search.zip). Upload it under **Plugins → Add New Plugin → Upload Plugin**.

## Set up the plugin

The first time you open **WooCommerce → Appinio Search**, a short wizard starts. It has three steps.

### 1. Connect your store

1. Enter your **email** and your **store name**.
2. Accept the terms and click **Send code**. AppIn sends a 6-digit code to your email.
3. Enter the code and click **Verify & connect**.

The plugin now has its keys. You do not copy any key.

If the code does not arrive, click **Resend code**. To use another email, click **Change email / start over**.

::: tip You got a secret key from AppIn support?
Click **Enter the key** and paste the secret key. It starts with `sk_`. The plugin fills in the public key.
:::

### 2. First sync

The plugin sends all published products to AppIn. A bar shows the progress. You can click **Continue while it runs**.

### 3. Search widget

Choose how visitors open the AI search (see [How visitors open the AI search](#how-visitors-open-the-ai-search)) and the colours of the search window. Click **Finish**.

After the wizard, the page has three tabs: **Sync**, **Widget** and **Plan & account**.

## Sync tab

The **Sync** tab shows how many of your published products shoppers can find in the AI search.

- **Sync products automatically** (on by default). When you create, change, trash or restore a product, the plugin sends the change by itself.
- **Sync all products** sends all published products again. Use it after a large import, or when products are missing in the search. At the end, the sync also removes products that are no longer published.
- **Advanced → Remove all products** removes your products from the AI search, for example before you remove the plugin. Your store does not change.

::: tip Variable and grouped products
A variable product is one result, with its lowest and highest price and all its attributes. A grouped product includes its child products.
:::

## Widget tab

The **Widget** tab has four parts. You make the choices first and set the look last. On the right, **How the search works now** sums up your choices. Under it is a preview. When you change something, a bar at the bottom shows **You have unsaved changes.** Click **Save changes** there.

### How visitors open the AI search

Choose one:

- **Search field and AI search button** (default). A click in the search field of your store opens the AI search. The AI search button also opens it, wherever you add it.
- **Only the AI search button**. The search field of your store keeps your standard search. Visitors open the AI search only with the AI search button. Add the button to your pages, or visitors cannot open the AI search.

::: tip The AI search does not open from the search field?
Some themes hide their search field from the plugin. There are two fixes:
- The easiest: add the AI search button.
- Or open **The AI search does not open?**, choose **Custom CSS selector** and enter the CSS selector of your search field, for example `#search-input`. Ask your web developer for it.
:::

### Search results

Two choices, each with **AI results** or **Standard results**:

- **After a search from the search field (Enter)**. This is the WordPress results page (`/?s=`).
- **After "Show all results"** in the AI search window.

With **AI results**, the results page shows the same products as the AI search window. Posts and pages still come from the standard WordPress search, on the same page. If AppIn does not answer, the page shows the standard results.

Choose **Standard results** when another plugin builds the results page, or when you keep your standard search.

### Add the AI search button

The button opens the AI search. It shows only where you add it. Add it in one of these ways:

- **Pages and posts** in the block editor: click **+**, search for "AI search button" and add the block.
- **Header of a block theme**: go to **Appearance → Editor**, open the header and add the block **AI search button**.
- **Classic editor, widget areas and page builders**: paste the shortcode `[appinio_search_button]` where the button goes.

Under **Button styles and shortcode options**:

- **Icon and text** is the default. **Icon only** is a small button with the icon. In the block, choose it under **Style**. With the shortcode, add `variant="icon"`.
- One button with its own label: set **Label** in the block settings, or add `label="Find a product"` to the shortcode.

The button shows only when the store is connected.

### Look

- **Widget theme**: the colours of the search window. **Auto** follows the background of your store.
- **Button label**: the text on every AI search button. Leave it empty to show "AI search" in the language of the visitor. With Polylang or WPML, translate your own text in their string translations. A label on one block or shortcode wins over this setting.
- **Button colour** and **Button text colour**: the default is blue with white text. Clear a colour to go back to the default.
- **Button icon**: a small square image that replaces the sparkle icon. It shows at 16 × 16 pixels.

For other styles, your theme's CSS can use `semantic-search-button::part(button)`.

::: tip Open the AI search from your own code
```js
window.dispatchEvent(new CustomEvent('appin-search:open'));
```
See [Search Widget](/guide/search-widget) for all widget options.
:::

## Plan & account tab

- **Your plan**: your plan and its status. **Upgrade to Pro** opens a secure payment page. **Manage payment and invoices** opens your card, invoices and cancellation. A cancelled plan stays active until the end of the paid month.
- **Usage this period**: your **Searches** and **AI tokens** this period, and the date the counts start again. Each search counts as one. Syncing products does not count.
- **AI provider**: by default the search uses **Appinio AI (included in the plan)**. You can use your own AI provider key instead. AppIn checks the key before it saves it, and stores it encrypted. With your own key there is no AI token limit.
- **Account & keys**: your public key, the start of your secret key, the store domain and the account email.
  - **Issue new keys** replaces both keys after a code to the account email. Use it when a key may have leaked.
  - **Disconnect store** stops sync and search on this store. Your index, plan and settings stay.

When you use 80% and again 100% of your searches or AI tokens, a notice shows in WordPress admin.

## Lost your keys?

Lost or deleted keys, or a new WordPress install? Connect again with the email address of the AppIn account that owns the store. AppIn sends a code to that email. The code gives the store new keys, and the old keys stop working. Your products, plan and settings stay.

## Support

Report bugs and ideas on [GitHub](https://github.com/app-in-io/appin-woocommerce/issues).
