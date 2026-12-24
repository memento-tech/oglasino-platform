# How to connect your WooCommerce shop to Oglasino

You have a web shop. Oglasino can show your products as listings, automatically. You set it up once, and after that your prices, photos and stock stay up to date on their own.

This guide walks you through everything, step by step. You don't need any technical knowledge. If you can use your WooCommerce admin page, you can do this.

If you get stuck at any point, write to us: **support@oglasino.com**.

## What is shop import?

Shop import connects your WooCommerce store to Oglasino. Here is the whole idea in four sentences:

1. In your shop, you put a **tag** (a small label) on every product you want on Oglasino.
2. Oglasino reads those products from your shop and creates listings from them.
3. From then on, Oglasino checks your shop regularly. If you change a price or a photo, or a product sells out, the listing updates by itself.
4. You never have to enter products by hand again.

Two important things to know before you start:

- **Oglasino can only read your store. It can never change it.** You will create a special "Read" key for us. Nothing we do can touch your shop.
- **Nothing appears on Oglasino without your permission.** New products go through a short review by our team first, and even after approval, _you_ decide when they go live.

## Before you start

You need:

- A WooCommerce (WordPress) store that is online, with an address that starts with `https://`.
- The admin login for that store.
- An Oglasino account with a **confirmed email address**.
- About 15 to 20 minutes.

Oglasino will also ask you for two things on the way, if you have not given them yet:

- **Your seller status.** Oglasino needs to know whether you sell as a trader or as a private person. If you have not declared it yet, you are asked before you connect.
- **Your default city.** Listings from your shop take your default city. If you have none, you see the notice **Set your default city**. Press **Set/Update Location**, choose your city, and continue.

## Quick start

The whole process, in one list. Every step is explained further down.

1. In WooCommerce, create a tag (for example `oglasino`).
2. Put that tag on every product you want on Oglasino.
3. In WooCommerce, create an API key with **Read** permission. Copy both keys it gives you.
4. On Oglasino, open your profile, choose **My shop** and press **Connect WooCommerce**.
5. Enter your store address and paste the two keys.
6. Enter your tag.
7. Check the category Oglasino suggests for each of your shop's categories, and check the filters.
8. Press **Submit for review** and wait. Our team checks everything.
9. When the review is done, you get a notification. Open **Ready For Sync** and publish your approved products.

From that moment your shop and Oglasino stay in sync automatically.

## Step 1: Prepare your WooCommerce store

Everything in this step happens in your **WooCommerce admin page**, not on Oglasino.

### Create the tag

A tag is just a label. It is how you tell Oglasino "I want _this_ product on Oglasino". Only tagged products are imported. Everything else in your shop is ignored.

1. In your WordPress admin menu, go to **Products → Tags**.
2. In the **Name** field, type the tag you will use for Oglasino. `oglasino` is a good, simple choice, but the name is up to you. Remember it, you will need it later.
3. Click **Add new tag**.
4. Your new tag appears in the list on the right.

![Creating the tag in WooCommerce](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/en/woo-product-tags-page.png)

### Put the tag on your products

Now mark the products you want on Oglasino. The fastest way is to tag many products at once:

1. Go to **Products → All Products**.
2. Tick the checkbox next to every product you want on Oglasino. You can tick the box at the very top to select the whole page.
3. In the **Bulk edit** dropdown above the list, choose **Edit**, then press **Apply**.

![Selecting products for bulk tagging](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/en/woo-bulk-tag-select.png)

4. A panel opens above the products. Find the **Tags** field, type your tag (`oglasino`), and press **Update**.

![Typing the tag in the bulk edit panel](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/en/woo-bulk-tag-apply.png)

Those products are now marked for Oglasino.

To tag a single product, for example a new one you add next month: open the product for editing, find the **Product tags** box on the right side, type your tag, and update the product.

![Tagging one product](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/en/woo-product-tag-single.png)

### Create the API key

An API key is like a special password. It lets Oglasino _read_ the products from your store. You will create it with **Read** permission only. That means Oglasino can look, but can never change or delete anything in your shop.

The key comes in two parts: a **Consumer key** and a **Consumer secret**. You will copy both and paste them into Oglasino in Step 2.

1. In your WordPress admin menu, go to **WooCommerce → Settings**.
2. Open the **Advanced** tab.
3. Click **REST API keys**.
4. Click **Add key**.

![Where to create the API key](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/en/woo-rest-api-page.png)

5. Fill in the form:
   - **Description:** type `Oglasino`, so you remember what this key is for.
   - **User:** choose your own admin account.
   - **Permissions:** choose **Read**. Not "Read/Write", just **Read**. This is what guarantees Oglasino can never change your store.
6. Click **Generate API key**.

![Filling in the key form](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/en/woo-api-key-form.png)

7. The next page shows your two keys: the **Consumer key** (starts with `ck_`) and the **Consumer secret** (starts with `cs_`). **Copy both of them now** and paste them somewhere safe, like a note on your computer.

**Important:** WooCommerce shows the secret key **only this once**. If you leave the page without copying it, you cannot get it back. You would have to delete the key and make a new one. So copy both, right away.

![Copy both keys immediately](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/en/woo-api-key-generated.png)

Your store is ready. Now over to Oglasino.

## Step 2: Connect your store on Oglasino

### Open My shop

Log in to Oglasino, open your profile and choose **My shop**. This page is home base for everything in this guide.

Press **Connect WooCommerce**. A short wizard with five steps starts.

![My shop before a store is connected](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/en/app-shop-intro.png)

You can stop and come back any time. Nothing is final until you press **Submit for review** at the end. When you come back to an unfinished draft, you can go on with it, or press **Discard draft** to start over. Oglasino asks you to confirm before it discards.

### Choose a platform

Pick **WooCommerce** and press **Continue**.

![Choosing WooCommerce](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/en/app-shop-platform.png)

### Connect your store

Three fields:

- **Store URL**: your shop's address, starting with `https://`. For example `https://yourshop.com`.
- **Consumer key**: paste the `ck_...` key you copied in Step 1.
- **Consumer secret**: paste the `cs_...` key.

The two key fields show dots in place of what you paste. Press the eye icon (**Show value**) if you want to check it.

![Entering your store address and keys](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/en/app-wizard-credentials.png)

Below the fields, the same step holds your connection's switches. You can change all of them later, so don't spend long here:

- **Auto-activate imported products**. On: products go live as they import. Off: products keep syncing but stay hidden until you activate them. This is not the same as Pause, which stops syncing entirely.
- **Auto-release after the first review** and **Auto-release after later reviews**: whether approved products go live by themselves after a review, or wait for you. Step 4 explains them.
- **Sync interval (minutes)**: how often we check your shop for changes. It starts at 360, which is every 6 hours. The minimum is 60; a smaller number is raised to 60.

![The switches and the sync interval](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/en/app-wizard-switches.png)

Press **Continue**.

### Product tags

This step is called **Sites & tags**. Enter the tag you created in Step 1 into the **Product tags** field.

Only products carrying this tag are imported. You can enter several tags, separated by commas. Any of them counts.

![Entering your tag](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/en/app-wizard-sites-tags.png)

When you press **Continue**, Oglasino connects to your store and checks everything. You see "Validating your store…". If something is wrong, you get a clear message. The two most common ones:

- "The store rejected your API keys. Check the key and secret, and that the key has Read permission."
- "We can't reach your store. Check the address and that your site is online."

A store can be connected to one Oglasino account only. If yours is already connected to another account, Oglasino tells you so.

### Category mapping

Now Oglasino reads your tagged products and groups them by _your_ shop's categories. For each of your categories, you say which **Oglasino category** those products belong to. Example: your category "Wool socks" goes to Oglasino's "Underwear & Socks".

To make it faster, Oglasino suggests a category for each of yours. For a moment you may see "AI is suggesting categories…". Then each row shows the suggested category with the label **Suggested**.

![Your shop's categories with suggested Oglasino categories](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/en/app-wizard-mapping.png)

What to do on this step:

- **Check every suggestion.** The row shows only the last part of a category's name, and the same name exists under Women, Men and Kids. Tap the row to open it, then open the field under **Map this category to:** to see which group the category is under. Change it if it is not right.
- **Give a category to every row that has none.** Such a row says "1 without a category". A suggestion is not always found.
- Inside an open row you also see its products. The category of the row applies to **every product in it**, unless you give one product its **own** category. A product's own category always wins.

**Continue** stays grey until every product has a category.

**Not sure which category fits?** Pick your best guess and move on. Our team checks every product during the review and corrects categories where needed.

### Filters

Filters are the small details buyers use to narrow their search, like condition (new or used) and delivery. Listings with good filters are found more often.

You find the filters inside each of your shop's categories, under the category field. You set them **once per category**, and every product in it uses them.

- A filter marked **Required** must have a value. In the beginning that is **Condition**. It arrives already set to **New Unused**. If you sell used goods, change it.
- The _availability_ filter is handled automatically from your shop's stock. You never set it.

![The filters of one of your shop's categories](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/en/app-wizard-filters.png)

A single product can have its own values. In the open row, press **Edit filters** on that product and change what you need. A value you set on a product yourself shows the label **Overridden**, and **Reset to section** takes it back.

![The filters of one product](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/en/app-wizard-product-filters.png)

### Review and submit

The last step shows a summary: your store, your tag, how many categories are mapped, and your switches. One more thing to know, in plain words:

> After you submit, your products go to us for review. Nothing appears on the site until it's approved.

Happy with the summary? Press **Submit for review**.

![The final summary](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/en/app-wizard-review.png)

## Step 3: The review

After you submit, **My shop** shows **Awaiting review**. Here is what that means:

- Our team looks at every product you sent: names, photos, categories. Each one is approved, or refused with a short reason. If you picked a wrong category somewhere, we correct it.
- **While the review is open, everything you sent is locked.** You cannot edit those products, and you do not see the decisions as they happen. All decisions arrive **at once**, when the review is finished.
- Your shop keeps working normally the whole time. The review only concerns what is on Oglasino.

![While your review is running](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/en/app-pending-review.png)

When the review is done, you get a notification in the app and by email. Then:

- **Approved products** are ready to publish. See the next step.
- **Refused products**, if any, appear on your **Issues** page, each with its reason. See "When something is denied" below.

Sometimes we cannot approve a connection at all. Then **My shop** shows "Your connection was not approved" with our reason. You can correct what is needed, or press **Ask for another review**.

## Step 4: Publish your products

A listing never goes live without your say-so. Approval by our team is not publishing. _You_ publish, or you flip a switch that publishes for you.

Open **Ready For Sync**. Every approved product that is not published yet waits here.

- Press **Release** on one product, tick several and press **Release selected**, or press **Release all**. Before it releases all, Oglasino asks you to confirm.
- Oglasino then starts a sync by itself. When it ends, the released products are live listings.
- Sometimes a row is disabled with a note, for example "A category change is pending on this product." Only that row is blocked. Everything else can go.

![Publishing from Ready For Sync](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/en/app-ready-for-sync.png)

**Don't want to press every time?** Two of the switches from Step 2 handle it:

- **Auto-release after the first review**: when your first review finishes, approved products go live right away.
- **Auto-release after later reviews**: the same, for every review after the first.

With both off, everything waits for you on Ready For Sync. You find the switches on **My shop**, in the card **Sync settings**. Change what you want and press **Save settings**.

![Your sync settings](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/en/app-connection-settings.png)

## My shop, once you are connected

After your first review, your connection is active and **My shop** changes. From top to bottom it shows:

- your connection: the store address, the end of your key, your tag;
- **Last sync**: when Oglasino last checked your shop and what it did;
- five pages: **Shop Products**, **Category mappings**, **New products**, **Ready For Sync** and **Issues**. The number beside **Issues** says how many things wait for you there;
- **Product tags**, with **Edit**, where you add or change your tags;
- **Sync settings**;
- **Close connection**.

![The five pages of My shop](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/en/app-shop-hub.png)

## How syncing works

"Sync" means that Oglasino checks your shop.

**What updates automatically on your live listings:**

- Price changes.
- Name, description and photo changes.
- Stock: a product that sells out is taken offline automatically. When it is back in stock, it comes back online.
- New tagged products are _discovered_. They appear on your **New products** page, waiting for you.

**What never happens automatically:** publishing a new listing. New products always go through review, and then through Ready For Sync or your auto-release switch.

**Following a sync.** While a sync runs, **My shop** shows "Sync in progress". You can leave the page. When it ends, **Last sync** shows the result and the counts: created, updated, unchanged, deactivated, reactivated, removed, skipped and remapped. If products were skipped, a line under the counts says why.

If a sync fails, you see "The last sync failed" with the reason, for example "Your shop cannot be reached right now. The sync will be tried again later."

![The result of the last sync](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/en/app-sync-card.png)

**Timing and control:**

- How often we check is the **Sync interval** in **Sync settings**. It starts at every 6 hours. The minimum is 60 minutes.
- Don't want to wait? Press **Sync now**. You can do this once per hour.
- **Pause** stops syncing until you press **Resume**.
- While a sync runs, these buttons are off.

## Adding new products later

This is the everyday routine, and it is short:

1. In WooCommerce, put your tag on the new product. That is the only thing you do in your shop.
2. At the next sync, the product appears on your **New products** page. The products are grouped by your shop's categories.
3. Open a group. Each product usually has a category already, from your mapping. Change it if you like. A product cannot be sent without one: "Pick a category before sending."
4. Press **Edit filters** on a product if it needs its own filter values.
5. Tick the products and press **Send selected**.
6. They go to review. When it is done, you get a notification, and approved products land on **Ready For Sync** as usual.

![New products waiting for you](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/en/app-new-products.png)

You can also start using a second tag. On **My shop**, press **Edit** beside **Product tags** and add it. Products with that tag show up on **New products** after the next sync.

## Managing your listings

**Shop Products** lists every listing that came from your shop. Each card shows when it was last synced.

![Your shop's listings](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/en/app-shop-products.png)

Press a product to open **Functions**:

- **Preview product**: see the listing as buyers see it.
- **View in shop**: open the product in your own shop.
- **Request category change**: see the next section.
- **Edit filters**: set filter values for just this product.

![The functions of one product](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/en/app-product-actions.png)

Good to know:

- Listings imported from your shop are _managed by your shop_. You edit the product in WooCommerce, not on Oglasino, and the changes come in at the next sync.
- **To take one listing offline**, remove its tag in your shop. It goes offline at the next sync. Put the tag back and it returns.
- A listing can carry the label **Hidden**. That happens when you choose "Hide until decided" in a category change. Press **Unhide** on it to show it again.

## Changing a category

A category decides where buyers find your product, so our team confirms every change. There are two kinds.

**Change one product's category.** On **Shop Products**, press the product and choose **Request category change**. Pick the **New category**, set the **Filters for the new category**, and choose what happens while the request waits:

- **Leave active**: the listing stays live under its current category until we decide. This is the usual choice.
- **Hide until decided**: the listing goes offline until we decide.

Then press **Send change request**. If it is approved, the change applies by itself. If it is refused, everything stays as it was, and you find the reason on **Issues**. While the request waits, the product shows **In review**.

**Change the category of one of your shop's categories.** The **Category mappings** page lists each of your shop's categories with its **Default category**, the one new products of that category get.

- Press **Change default category**, pick the **New category**, choose **Leave active** or **Hide until decided**, and press **Send change request**.
- When the change is approved, the products that already use that default are updated too. Products you gave their own category are not touched.
- A row with no default has **Set default category**. It works the same way.
- A default our team has confirmed shows the label **Confirmed**.
- While a review that concerns a row is open, you see "Locked while the review is running" in place of the button.

![Changing the default category of one of your shop's categories](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/en/app-category-mappings.png)

## Changing filters later

You can change filters at any time. **Filter changes do not go through review.**

- **For a whole category:** on **Category mappings**, press **Section filters** on the row, change the values and press **Save filters**. They apply to every product of that category, except products that have their own values.
- **For one product:** on **Shop Products** press the product and choose **Edit filters**. On **New products** press **Edit filters** on its row.
- **Required** filters must always have a value. You can change it, but you cannot leave it empty.
- The _availability_ filter follows your shop's stock and cannot be edited.

Because filter changes skip review, there is a limit on how many you can make in a short time. You will only notice it if something on your side sends very many changes at once.

![The filters of one of your shop's categories](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/en/app-filter-popup.png)

## When something is denied

Sometimes our team refuses a product or a category change. Everything that needs your attention is on one page: **Issues**. A part of the page shows only when it has something in it.

- **Refused products**, each with the reason our team gave.
- **Rejected category changes**, with **Request the change again**.
- **Skipped products**: products a sync could not import. Each has its reason and says whose move it is: something to fix in your store, a temporary problem that is tried again by itself, or something on our side. Fix the product in your shop and press **Retry**, or wait for the next sync.

![The Issues page](https://raw.githubusercontent.com/memento-tech/oglasino-platform/refs/heads/main/assets/en/app-issues.png)

**Disagree with a decision?** Press **Ask for another review**. You can add a note for the reviewer, up to 500 characters. Use it to say what the reviewer might have missed. You are notified with the result.

While your request is open, the button is replaced by the line "You already have an open request for this. Please wait for a decision." After a second refusal of the same thing, you can ask again in a few days.

## Tags: the complete rules

The tag is your steering wheel. Here is everything a tag change does:

| You do this in your shop                       | What happens on Oglasino                                                                           |
| ---------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| Add your tag to a product                      | It appears on **New products**, waiting for you to send it to review                               |
| Remove the tag from a live product             | The listing goes offline at the next sync. Nothing is deleted                                      |
| Put the tag back                               | The listing comes back online at the next sync                                                     |
| Swap one of your tags for another of your tags | Nothing changes                                                                                    |
| A product carries several of your tags         | Fine. Any one of them counts                                                                       |
| Delete a product in WooCommerce entirely       | Its Oglasino listing is removed too. If you create it again later, it starts over as a new product |

## Pausing or closing your connection

**Pause**, on **My shop**, stops syncing entirely until you press **Resume**. Nothing updates and nothing is discovered. Your listings stay as they are. Use it for holidays or shop maintenance.

A connection can also pause by itself:

- **Your keys stopped working**, for example because the key was deleted in WooCommerce. **My shop** shows "Your shop connection stopped working". Paste the two keys again and press **Re-validate**.
- **Your seller status is missing.** You see "Syncing is paused until you declare your seller status." Declare it on your profile and syncing goes on.

**Close connection** ends the whole thing. Closing always asks what should happen to your imported listings, and you choose. The choices include:

- **Keep my listings**: they stay on Oglasino and become normal listings you edit yourself, no longer tied to your shop.
- **Deactivate my listings**: they are hidden and no longer tied to your shop. You can reactivate and edit them later.

To confirm, you type the word **CLOSE**. A connection cannot be closed while a sync is running.

## Limits and rules

Everything in one place:

- **API key permission:** always **Read**. Oglasino never writes to your store.
- **Store address:** must start with `https://`.
- **One store, one account.** A store can be connected to one Oglasino account.
- **Sync interval:** minimum 60 minutes. It starts at every 6 hours.
- **Sync now:** once per hour.
- **Retrying skipped products:** up to 10 products per hour.
- **Product limit:** normally there is none. Oglasino can set a limit on how many products a connection may import. Products over it appear under **Skipped products**.
- **Note for the reviewer:** up to 500 characters, and it is optional.
- **Names and descriptions:** very long ones are shortened to fit a listing: names to 80 characters, descriptions to 2000.
- **Filter changes:** no review, but a limit applies.
- **Store currency:** your shop's currency must be one Oglasino supports. You are told when you connect if it is not.

## Need help?

Write to **support@oglasino.com**. Tell us your store address and what you were trying to do, and we will sort it out with you.
