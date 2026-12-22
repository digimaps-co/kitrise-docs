---
title: Products, variants and metafields
---

# Products, variants and metafields

Kitrise by digimaps.co. This guide covers the product page, variant images, color swatches, sibling products, pricing details, pickup, payment terms, recommendations, the gift card flow and filters.

All labels below are the exact names shown in the theme editor.

## 1. Product page blocks

The default product page template is `templates/product.json`. The theme also ships `product.training` (a second standard template, for example for training wear), `product.gallery`, `product.gift-card` and `product.jersey` (see Jersey Studio). Every standard template is edited the same way as described here. `product.json` holds two sections:

1. **Product information** (the main section). All the blocks below live here.
2. **Related products**, placed after it.

### Available blocks

| Block | Limit | What it does |
| --- | --- | --- |
| App blocks | any | Lets you add app blocks. |
| Product type | 1 | Shows the product type as a tag. |
| Vendor | 1 | Always shows the product vendor. |
| Product heading | 1 | Product title. Settings: **Show vendor** (used only when there is no Vendor block), **Show SKU** (used only when there is no SKU block). |
| SKU | 1 | Shows the SKU of the selected variant. |
| Price | 1 | Price, compare-at price, sale badge, unit price, and the taxes and shipping policy notes. |
| Variant picker | 1 | One option group per product option. |
| Quantity selector | 1 | Quantity input. |
| Buy buttons | 1 | Add to bag, accelerated checkout, purchase options (selling plans), gift card recipient form, pickup availability, payment terms, size guide. Settings: **Show accelerated checkout**, **Size guide page**, **Show gift card recipient form**, **Show local pickup availability**. |
| Classic purchase options | 1 | Older all-in-one block that combines variant picker, quantity and buy buttons. Use Variant picker, Quantity selector and Buy buttons for new setups. |
| Product features | 1 | Up to three icon, heading and short text items. |
| Complete the kit | 10 | Recommendation group. See section 8. |
| Description | 1 | Product description. Settings: **Show description as an accordion**, **Heading**, **Show accordion open by default**. |
| Text note | any | A rich text note. |
| Collapsible information | any | Accordion row. Settings: **Heading**, **Content source** (Custom text and page, Description, Selected page), **Content**, **Page content**, **Show accordion open by default**. |
| Kit specs | 1 | Up to four tiles with a label and a value, for example fabric or fit. Settings: **Heading**, and a **Label** and **Value** for each of the four tiles. See "Kit specs and Studio link blocks" below. |
| Studio link | 1 | A link to the jersey Studio. Settings: **Link text**, **Link**. |
| Custom Liquid | any | Your own Liquid code. |

Blocks Product features, Complete the kit, Text note and Collapsible information also have **Visibility** (All products / collections, or Selected collections only) and **Show for collections**. With Selected collections only, the block is hidden when no collection is selected. On the Buy buttons block, the same two settings control only where the size guide link shows. When the product has a Variant picker block and a size option with more than one value (an option named Size), the size guide link shows beside the size label instead of under the buy buttons.

### Size guide

The size guide link needs a page. First create the page in Shopify admin under **Online Store > Pages** (for example "Size guide" with the handle `size-guide`) and fill it with your size chart. Then open the **Buy buttons** block and choose that page in **Size guide page**. With no page chosen, no size guide link shows. The link opens the page in a dialog.

- **Visibility** is **All products and collections** by default. Choose **Selected collections only** and pick collections in **Show for collections** to limit the guide to those collections. An empty selection hides the guide.
- The size guide is never shown for gift cards.
- On Jersey Studio, the **Size guide page** setting of the section does the same. When it is empty, Jersey Studio uses the global **Size guide page** in Theme settings > **Product cards** (`size_guide_page`, also used by Quick View; see "Size guide page" in Colors and typography and Jersey Studio).

### Kit specs and Studio link blocks

**Kit specs** shows a short grid of facts about the kit under a **Heading** (default "Kit specs"). Each of the four tiles has a **Label** and a **Value**. A tile with no value is not shown, and when all four values are empty the block shows nothing on the storefront (the theme editor shows a hint). The default product template includes a Kit specs block after Product features with its labels set (Fabric, Fit, Print, Sizes) and its values empty, so the block stays hidden until you add values. Type your own values, or connect each **Value** to a product metafield (for example `custom.kit_fabric`) after creating the definition under Settings > Custom data > Products.

Important: the values you type into a Kit specs block are block settings, so they are shown on every product that uses the same product template. If some of your products are not kits, give them a separate product template without the block, or connect each **Value** to a product metafield. In the theme editor, select the connect icon next to **Value** and choose the metafield. A tile then shows that product's own value, and shows nothing for a product where the metafield is empty. The help text in the block reads: "Connect a value to a product metafield to fill it per product."

**Visibility** limits where the block appears: **All products and collections** (default) or **Selected collections only**. With **Selected collections only**, pick the collections in **Show for collections**; the block then shows only on products in those collections, and it is hidden when no collection is selected.

**Studio link** adds a link at its place in the block order. **Link text** defaults to "Personalize in the Studio", and **Link** is where it leads, for example the page that holds your Studio. The link shows on the storefront once both **Link text** and **Link** are set. On products that use the jersey template, an empty **Link** shows a hint in the theme editor so the block is easy to find. Add one Studio link block to the template of each product type that needs it.

### Block order

Blocks render in the order they appear in the theme editor. Drag to reorder.

The default template uses this order:

1. Product type
2. Vendor
3. Product heading
4. Price
5. Variant picker
6. Quantity selector
7. Buy buttons
8. Complete the kit group with the heading "You may also like." (Shopify complementary products)
9. Product features
10. Kit specs (sample values, see above)
11. Description
12. Collapsible information: Shipping and returns (set to Selected page; it shows once you pick a page), Fit and sizing, Materials and care

Notes on how order works:

- A Quantity selector placed directly before Buy buttons sits inside the product form. In any other position it still works and is linked to the form.
- A Complete the kit group set to **Below the buy buttons** always prints right after the Buy buttons block, whatever its place in the list. Only **Custom block position** follows the block order.
- **Product details placement** (section setting, shown when Gallery position is Left or Right) can move Description, Product features, Kit specs, Studio link, Text note and Collapsible information to **Below the product images** on desktop. **Below the product images** is the default. Only blocks placed after the last purchase block (Variant picker, Quantity selector, Buy buttons) move. On mobile they follow the buying options.

### Section settings

**Layout:** Gallery position (Left, Right, Above product information), Product details placement, Desktop gallery (Classic thumbnails, One image carousel, Two-column grid, First image full width, then pairs, Gentle continuous flow), Mobile gallery (One image carousel, Two image carousel, One image per row, Gentle continuous flow), Enable image autoplay, Flow speed (shown only when Enable image autoplay is on), Show denomination card design (gift cards only), Use global product image fit, Image fit, Use global product media radius, Image corner radius, Image ratio (Square, Portrait, Landscape), Enable sticky details.

On phones the gallery frame is 10:9 for every Image ratio, so the price and the options stay in the first screen. A photo much taller than that frame (2:3 or 3:4, for example) is shown whole on the frame color instead of being cropped.

**Content:** Show breadcrumb navigation, Show compact sticky cart bar.

**Appearance:** Color palette, Top spacing, Bottom spacing.

**Advanced:** Show advanced settings (reveals Column gap).

**Enable image autoplay** is off by default. Turn it on and the Gentle continuous flow gallery moves by itself, at the speed set in **Flow speed**, which only shows when this is on. It has no effect on the other gallery layouts. It does not start for visitors who ask their device to reduce motion, or when the product media includes anything other than images.

Theme-wide product image look is set in Theme settings > Product media (Background, Image fit, Blend images into background). The gallery corner radius follows **Media corner radius** in Theme settings > **Shapes** while **Use global product media radius** is on. Turn it off to set **Image corner radius** for this section only. The **Featured product** section has the same two settings and **Enable image autoplay**.

## 2. Variant images

Each color (or any) variant can show its own image.

1. In Shopify admin, open the product.
2. In the variants list, click the variant, then the image slot, and choose the image for that variant. Do this for every color variant.
3. Save.

What the theme does:

- On first load, the gallery opens on the selected variant's image. If the variant has none, it opens on the product's featured image.
- When a customer picks another option, the gallery moves to that variant's image without a page reload.
- Product gallery shows all product media (images, video, external video, 3D models) in the layout you chose.

Tip: assign one image per color. Variants that share a color can share the same image.

## 3. Swatches

### Variant picker swatches (product page)

The Variant picker shows each option value as a button, so sizes and other options appear as buttons. A color value shows a swatch with the color name. A swatch is drawn when the option value has one:

- If you set a swatch image on the option value in Shopify, the theme shows the image.
- If you set a swatch color, the theme shows that color.
- If there is no swatch and the option is named **Color**, the theme looks the value up in a small built-in list: Forest, Olive, Ocean, Chalk, Black, White, Grey or Gray, Navy, Red (plus Turkish names Siyah, Beyaz, Gri, Lacivert, Kirmizi). Other names show text only.

To control swatch colors yourself, set swatches on the option values in Shopify admin. This is the most reliable method.

### Card swatches (collection, search and recommendation cards)

Product cards show up to **5** color dots. Theme settings > Product cards controls them:

- **Card color options:** Color swatches, Image thumbnails, None.
- **Color option action:** Preview on card (picking a dot swaps image, title, price and links on the card), or Open product.

Dot colors come from the option swatch color when set. Otherwise the theme uses its built-in color name table (for example Forest, Olive, Ocean, Cobalt, Graphite, Clay, Burgundy, Violet, Chalk, Black, White, Grey, Navy, Red, Blue, Green, Beige, Brown, Cream, Yellow, Orange, Pink, Purple, plus common Turkish names). A name that is not in the table gets an empty white ring, so set a swatch color for custom names.

### Print-ready note on product cards, kit tag on cart lines

Theme settings > **Product cards** > **Show print-ready note** (`card_show_kit_label`, on by default). Help text: "Shows a print-ready note on jersey products."

When it is on, the card of a product that uses the `jersey` template shows a short "Print-ready" note in the price row. Other products show no note. The card does not repeat the product type: the title and the collection already say what the product is.

In the cart, a kit line (a product on the `jersey` template, or a line with the hidden jersey properties) shows the product type as a small tag above the product title. The text comes from the **Product type** field of the product in Shopify admin, so fill it with the kit kind (Home kit, Away kit, Training kit and so on). This tag in the cart does not depend on **Show print-ready note**.

## 4. Sibling products (custom.sibling_products)

Use this when each color is its own product (for example "Jacket Forest" and "Jacket Olive") and you want the cards to show them as color dots of one product.

### Create the metafield

1. Shopify admin > Settings > Custom data > Products > **Add definition**.
2. Name: `Sibling products`. Namespace and key: `custom.sibling_products`.
3. Type: **Product**, with **List of products** turned on. In Shopify this is the type `list.product_reference`.
4. Save.

Full identifier: namespace `custom`, key `sibling_products`, so `custom.sibling_products`.

### Fill it

On each product in the group, open the metafield and select all products in the group, **including the product itself**. Do this on every product of the group so each card shows the same dots.

### What the theme does

- If the metafield has **more than one** product, the card shows one dot per product (max 5) and treats them as a group.
- Dot label and color: the theme reads the product's **Color** (or Colour, Renk) option value. If there is no color option, it uses the product title. The dot color comes from the built-in color table above.
- The dot for the product that owns the card is marked as current.
- On a collection page, siblings that are not in the same collection are skipped. The card's own product always stays.
- If `custom.sibling_products` is empty, the theme reads an older metafield namespace kept so existing data keeps working. New stores should use `custom.sibling_products` only.
- If neither metafield has more than one product, the card uses the product's own Color option values instead.

Sibling colors appear on product cards and in the Color row of the product page Variant picker. On the product page, the product's own color stays selected and each sibling links to its own product page with the same size (or other non-color choices) selected when that product has it.

## 5. Unit price display

Set it up in Shopify admin:

1. Open the variant, and under pricing turn on **Show unit price** (wording can vary by admin version).
2. Enter the **Total quantity** and **Unit** (for example 750 ml).
3. Save.

On the product page, the Price block prints a small line under the price: `unit price / reference unit` (for example `$4.00 / 100ml`). The reference quantity is hidden when it is 1. The line follows the selected variant and the selected purchase option. It appears only when the variant has a unit price measurement.

## 6. Pickup availability

Turn on local pickup in Shopify admin (Settings > Shipping and delivery > Local pickup) and enable pickup on the locations that offer it.

In the theme editor, open the Buy buttons block and check **Show local pickup availability** (on by default).

What shows:

- A summary line under the buttons: **Pickup available at** the first location that has the selected variant, with the pickup time, or **Pickup currently unavailable at** the location when none has it.
- A disclosure under the summary, labeled **View store information** (one location) or **Check availability at other stores** (several), listing each pickup location with its name, whether it is **Available for pickup** (with the pickup time) or not, and its address.
- Both update when the customer changes variant.
- Nothing shows when no pickup location stocks the selected variant.

In the product gallery, thumbnails of videos and 3D models carry a small play or 3D mark so shoppers can tell them from images.
- It is never shown for gift cards.

## 7. Payment terms

The theme prints Shopify's payment terms banner (Shop Pay Installments) inside the product form, below the buttons. It appears only when Shop Pay Installments is available for your store and the product. There is no theme setting for it. It refreshes when the variant changes.

Accelerated checkout buttons use the Buy buttons setting **Show accelerated checkout** (on by default). They show only for available variants, and not on gift card products while **Show gift card recipient form** is on.

### Purchase options with a deposit

Subscription and pre-order apps can add purchase options (selling plans) to a product. When an option charges part of the price later, the theme shows both amounts without any setting:

- Under the purchase option on the product page: `$10.00 due now, $10.00 due later`.
- In the cart page and the cart drawer: **Due now** and **Due later** rows under the estimated total. When the cart has a discount, one row shows **Due now, before discounts**, and checkout shows the final amount.

## 8. Complementary and related recommendations (Search & Discovery)

### Install and configure the app

1. Install **Shopify Search & Discovery** from the Shopify App Store.
2. Open it and go to **Recommendations**.
3. For complementary products, open **Complementary products**, pick a product, and add its complements. Save.
4. For related products, Shopify generates them automatically. You can use the app to exclude products.

### Complete the kit block (complementary)

Add or edit a **Complete the kit** block in Product information. You can add up to 10 groups.

Settings:

- **Visibility** and **Show for collections**: the first group whose collections match the product is used. A group set to All products is the fallback. Groups with an empty source are skipped. Reorder groups to change priority.
- **Heading**
- **Layout:** **Product carousel** (default) or **Complete the kit (jersey, shorts, socks)**. See "Kit layout" below. This setting is in the Product information section only.
- **Source:** Selected products, Collection, Shopify complementary products, Selected + Shopify complementary.
  - Shopify complementary products uses what you set in Search & Discovery.
  - Selected + Shopify complementary keeps your selected products first, then adds the Shopify ones.
  - The collection is used in Collection mode. In the two Shopify modes, only your selected products and Shopify's suggestions are shown; if none remain, the group hides.
- **Products:** choose up to 12. The current product is excluded.
- **Collection**
- **Position on product page:** Below the buy buttons, Full width below product, Custom block position.
- **Cards visible on desktop:** 3 columns or 4 columns. Use 3 beside the photos and 4 for full width.
- **Photo shape:** Square, Portrait, Landscape.
- **Option spacing:** Compact, Comfortable.

Only the first Complete the kit block that matches the product is shown. A block that does not match is not shown on the storefront. In the theme editor it shows the note "Not shown on this product" while it is selected. A Text note block limited to selected collections is also hidden on the storefront and shows a note in its place in the theme editor.

Rules the theme always applies: sold-out products and products excluded in Theme settings > Product recommendations are skipped, duplicates are removed, and the list is capped at 12. On mobile, customers swipe one card at a time. Option values on these cards are shown as buttons, and colors as a swatch with the color name. The cards do not use dropdowns.

#### Kit layout (jersey, shorts, socks)

Set **Layout** to **Complete the kit (jersey, shorts, socks)** to turn the block into a kit list. It shows the current product with matching shorts and socks, a size choice for each, a kit total and one button that adds the whole kit to the cart. The **Position on product page** setting still places the block.

Kit-only settings (they show when the layout is the kit list):

- **Kit heading**: the title of the list. Leave it empty to use "Complete the kit".
- **Matching shorts** and **Socks**: one product each.
- **Studio link**: used on personalizable jerseys only. Leave it empty to use the product page for Studio products, otherwise the Jersey Studio page.

Per product, you can also fill two product metafields. Create the definitions under Settings > Custom data > Products > **Add definition**:

| Name | Namespace and key | Type |
| --- | --- | --- |
| Kit shorts | `custom.kit_shorts` | **Product** (`product_reference`), one product |
| Kit socks | `custom.kit_socks` | **Product** (`product_reference`), one product |

Use the **Product** type without **List of products**. A list type is not read for these two. A filled metafield wins over **Matching shorts** and **Socks**, so each jersey can have its own shorts and socks. If neither the block nor the metafield gives a shorts or socks product, the block shows the normal product carousel instead.

How the list works:

- It has up to three rows: **This jersey** (**This item** for other products), **Matching shorts** and **Socks**. Each row shows a photo, the name with a link to the product, the price and one button per size.
- The first row follows the size chosen in the main Variant picker. For shorts and socks, the same size is preselected when it is in stock, otherwise the first size in stock. The shopper can change the size of any row. The price and photo of the row follow the chosen size.
- A sold-out size is disabled. A product with no size options (only the default variant) shows no size buttons.
- The shorts or socks row is left out when the product is sold out, is the current product, needs a selling plan, has more than 100 variants, is a gift card, is a personalizable jersey (jersey template or tag `custom-jersey`), or is excluded from recommendations (see "Excluding products from recommendations"). A gift card is never added with the kit, so the recipient form cannot be skipped. When no shorts or socks row remains, the carousel is shown.
- A shorts or socks product whose other options (for example color or material) have more than one value cannot be fixed by the size alone. The theme never adds a hidden variant for it. Its row shows a **Choose options** link to the product page instead of size buttons, and the product is not added by the kit button.
- **Kit total** is the sum of the chosen sizes. **Add kit to bag** stays disabled until every row has an available size. One click adds one of each chosen variant to the cart, and the message "Kit added to your bag." appears under the button.
- On a personalizable jersey, an **Add name & number** row shows a small back preview with the shopper's saved name and number and a **Personalize in Studio** link. The kit list adds the jersey without a print, so shoppers who want a name or number use that link.

### Related products section

The **Related products** section sits below Product information. It loads Shopify's related recommendations. Settings: **Recommendation type**, **Heading**, **Maximum products** (2 to 10, default 6), **Desktop columns** (2 to 4).

**Recommendation type** is **Related products** (default) or **Complementary products**. Complementary products are the ones you pick for each product in Search & Discovery. The jersey product template ships with one section of each type, so a product on the `jersey` template shows its complementary products above "You may also like". If Shopify returns nothing, the section hides itself and the theme does not fill it from other collections.

### Excluding products from recommendations

In Theme settings > Product recommendations:

- **Hide jersey customizer products** (on by default). Keeps products that use the jersey template or have the tag `custom-jersey` out of cart and complementary recommendations. Related alternatives ("You may also like") on a product page still show them, linked to their product page, so a jersey page can suggest other jerseys.
- **Collection to exclude.** Products in this collection never appear in recommendations.

Also, any product with the tag `exclude-recommendations` is always excluded. These rules apply to Complete the kit, Related products and cart recommendations.

### Cart recommendations

Theme settings > Cart recommendations has its own settings (**Show cart recommendations**, **Heading**, **Source**, **Products**, **Collection**, **Desktop layout**, **Mobile layout**, **Product photo size**, **Option spacing**). The **Source** options are the same as in Complete the kit, and the default is **Selected and complementary products**, which shows your selected products first. The recommendation cards show option values as buttons, and colors as a swatch with the color name.

## 9. Gift card product and recipient form

### Create the product

1. In Shopify admin, add a product of type gift card (Products > Add product, then turn on **This is a gift card**), and set the denominations as variants.
2. Under Theme template, choose **product.gift-card**.

### Template

`templates/product.gift-card.json` holds: Vendor, Product heading, Price, Variant picker, Quantity selector, Buy buttons, Description, a Collapsible information block called **Digital delivery**, then the Related products section.

### Recipient form

In the Buy buttons block, **Show gift card recipient form** (on by default) adds a checkbox **Send this gift card to someone**. When ticked, the form shows:

- Recipient email
- Recipient name
- Message (up to 200 characters)
- Send on (optional date; leave empty to send now)

Email and date errors show inline. When the recipient form is on, accelerated checkout buttons are not shown. The pickup disclosure and size guide are never shown for gift cards.

### Denomination card preview

In Product information, under **Layout** (in Featured product, under **Advanced**), turn on **Show denomination card design**. The card shows your store name, the words "Digital gift card" and the amount of the selected variant. It is added above the product gallery. When the product has no media, the card replaces the gallery. The preset template has this on. Turn it off to use product media only.

### Gift card page

`templates/gift_card.liquid` is the page the customer opens from the email. It shows the shop name, the current balance, the original amount when the balance differs, the expiry date and scheduled send date when set, the code (with a **Copy code** button), a QR code, a **Print gift card** button, a link back to the store and an Add to Apple Wallet link when one exists. Statuses for disabled and expired cards are shown. The page does not use the store header or footer.

## 10. Filters (Search & Discovery)

Filters on collection and search pages come from Shopify Search & Discovery.

### Set up

1. Open **Search & Discovery** > **Filters**.
2. Click **Add filter** and pick from: Availability, Price, Product type, Vendor, Tag, product options such as Color and Size, and product metafields that you have enabled as filters.
3. Reorder them and save. They appear on collection and search pages straight away.

### What the theme shows

On the **Collection page** section:

- **Show filters** (on by default) turns filters on or off.
- **Filter layout:** Sidebar or Drawer.
- Types handled: list and boolean (checkboxes with counts, values with no matches are disabled) and price range (From and To fields).
- A filter named Color, Colour, Renk, Couleur, Farbe or Colore (or with a color parameter), or any value with a swatch, shows a color chip next to the label.
- Active filters show as removable chips and a count on the filter title. The Availability filter and any filter with active values open by default.
- **Show kit type chips** (`show_type_chips`, on by default, shown when Show filters is on) adds a row of quick filter chips above the product grid, one per product type, plus an **All** chip. It is built from the **Product type** storefront filter, so add Product type under Search & Discovery > Filters first. The row is shown only when the collection has more than one product type.
- **Show sorting** controls the sort menu. **Products per page** (8 to 48) and **Desktop columns** control the grid.

On the **Search results** section: **Show search filters** (on by default). Filters open in the same drawer as on collection pages: a **Filter** button above the results opens it, with the same list, boolean and price range types. Active filters show as removable chips above the results. The sort menu is next to the button. Filters and sorting are shown once a search has results or an active filter.

Tip: create swatches for Color option values in Shopify so filter chips show the right color.

## Quick checklist

- Each color variant has its own image.
- Color option values have swatch colors or use a name from the built-in list.
- `custom.sibling_products` is a list of products, set on every product of the group (when you sell colors as separate products).
- Unit price measurement set on variants that need it.
- Local pickup enabled on locations and on the Buy buttons block.
- Shop Pay Installments enabled in Shopify, if you want the payment terms banner.
- Complementary products configured in Search & Discovery, and a Complete the kit group set to Shopify complementary products.
- Gift card product uses the `product.gift-card` template.
- Filters configured in Search & Discovery.
