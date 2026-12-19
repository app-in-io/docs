# WooCommerce Plugin

The **AppIn Search** plugin adds AI search to your WooCommerce store. You do not write code. Shoppers describe what they need in their own words, and the search finds the right products.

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
2. Search for **AppIn Search**, then click **Install Now** and **Activate**. WooCommerce must be active.
3. Go to **WooCommerce → AppIn Search**.

You can also download the zip: [**appinio-search.zip**](https://cdn.app-in.io/plugins/appinio-search.zip). Upload it under **Plugins → Add New Plugin → Upload Plugin**.

## Set up the plugin

The first time you open **WooCommerce → AppIn Search**, a short wizard starts. It has three steps.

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

After the wizard, the page has four tabs: **Dashboard**, **Sync settings**, **Widget** and **Plan & account**. The status line above the tabs says in one sentence whether the AI search works, with one button to fix it when it does not.

## Dashboard

The **Dashboard** opens first. It shows how the AI search does for your store.

**Search analytics** shows what visitors searched in the AI search window and on your store's results page. Choose the last 7, 30 or 90 days (30 by default). The dates of the period and what counts are shown under the choice.

- **Key figures** on top:
  - **Searches** — how many searches visitors made, with the change against the period of the same length before, for example **▲ 27% more searches than in the previous 30 days**.
  - **Click-through rate** — the share of searches in the AI search window that led to a click on a product. Only the window records clicks, so the searches on your results page are not in this rate. When the search finds nothing, it can suggest similar products: a click on one counts too. A click on **Show all results** does not. Under it: the count, for example **22 of 54 searches in the AI search window led to a product click**, and the rate of the period before.
  - **Searches with results** — the share of searches that found at least one matching product, with the count under it.

  A comparison with the period before is left out when that period had no searches. Search data is kept for 3 months, so the last 90 days have no comparison.
- **Top searches** — the 20 most frequent queries, with their searches and the **Click-through rate**: the share of the searches of a query in the AI search window that led to a click on a product. Two columns then compare the two searches of your store:
  - **Found by AI search** — the products your results page showed for the query (up to 100, so **100+** means there can be more). When nobody opened the results page for the query, the column shows the most products the AI search window showed. The window shows up to 6 products, so **6+** means there can be more.
  - **Found by WooCommerce search** — the products the standard WooCommerce search of your store finds for the same words. The plugin runs this search in WordPress and keeps each count for an hour. When that search fails, the column shows a dash.

  The AI count is bold when the WooCommerce search found nothing. A search with no products can still get clicks: the search window then suggests other products.
- **Searches with no results** — the words shoppers used when the search found no matching products. The shopper may still have seen suggested products. It can be a product your store does not sell, or one it sells under another name.
- **Searches without a click** — queries in the AI search window that showed products, but no shopper clicked one.

Each of the last two reports shows up to 10 queries, and only when it has any.

Under the analytics, two cards sit side by side:
- **Product sync** shows how many products shoppers can find in the AI search, and how many published products your store has. Below them: when the last full sync ran, and whether automatic sync is on. **Sync all products** starts a full sync; **Sync settings** opens the sync settings.
- **Usage this period** shows your plan and how many searches of your monthly allowance you used, with the date the counts start again. The AI tokens and the plan details are on the **Plan & account** tab.

Searches in the AI search window and on your store's own results page count together. Bots, for example the crawlers of search engines, are not counted. On the results page, only a new search counts: paging through the results, sorting or filtering them, searching inside a category, or opening the page with **Show all results** is not a new search. While a visitor types, the window starts a search for each pause. A search the visitor replaced while still typing does not count: the next search started while it loaded, or the visitor typed on or cleared the field within 2 seconds of its results and clicked nothing.

## Sync settings

The **Sync settings** tab controls how the plugin sends your published products to the AI search.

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

With **AI results**, the results page shows the AI products. After a search from the search field, posts and pages still come from the standard WordPress search, on the same page. "Show all results" opens the WooCommerce product results page: products only, with the price, popularity and rating sorts and the filters. When the AI search finds one product, WooCommerce opens that product. If AppIn does not answer, the page shows the standard results.

With **AI results** after "Show all results", the button shows the number of products when the search is certain of it, for example "Show all results (8)". It shows a number only on a store with WPML or Polylang, which tell the search the language. It shows no number when WooCommerce hides out-of-stock products (WooCommerce → Settings → Products → Inventory), on a category page, and with **Standard results**: those pages can list a different number.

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
- **AI provider**: by default the search uses **AppIn AI (included in the plan)**. You can use your own AI provider key instead. AppIn checks the key before it saves it, and stores it encrypted. With your own key there is no AI token limit.
- **Account & keys**: your public key, the start of your secret key, the store domain and the account email.
  - **Issue new keys** replaces both keys after a code to the account email. Use it when a key may have leaked.
  - **Disconnect store** stops sync and search on this store. Your index, plan and settings stay.

When you use 80% and again 100% of your searches or AI tokens, a notice shows in WordPress admin.

## Lost your keys?

Lost or deleted keys, or a new WordPress install? Connect again with the email address of the AppIn account that owns the store. AppIn sends a code to that email. The code gives the store new keys, and the old keys stop working. Your products, plan and settings stay.

## Support

Report bugs and ideas on [GitHub](https://github.com/app-in-io/appin-woocommerce/issues).
