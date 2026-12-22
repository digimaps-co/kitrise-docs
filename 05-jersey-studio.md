---
title: Jersey Studio
---

# Jersey Studio

Jersey Studio lets a shopper pick a jersey, add a name, number or player, choose a print color and see a live preview before adding to the cart. It is the **Jersey customizer** section of Kitrise by digimaps.co. The theme ships with the `product.jersey` template, which uses it. The `page.jersey-studio` template is a landing page for your Studio range: a hero, a product list for your jersey models, three steps and an FAQ. Pick your jersey products in its product list so shoppers open a model from there.

You can also add the Jersey customizer section to any page from the section list. Add one **Model** block per jersey product and pick the product in each block. A Model block with no product selected is filled from the store catalog (products in stock, gift cards left out), so the section is never empty while you set it up.

## What you need before you start

- One Shopify product per jersey model and category (Men, Women, Kids).
- On each product, a **Personalization** option with four values: `Plain`, `Name only`, `Name + number`, `Player`. Printing is charged through the variant price of these values.
- A **Size** option (the theme also reads a `Beden` option as size).
- Front images for each model. Back images are optional but needed for the back print preview.
- Optional for kits: the product metafields `custom.kit_shorts` and `custom.kit_socks` (type **Product**, `product_reference`, one product each) and `custom.sibling_products` (type **List of products**, `list.product_reference`) for color siblings. See Products, variants and metafields.

## 1. Assign the template

1. In Shopify admin, open the product.
2. Set the theme template to **jersey** (`templates/product.jersey.json`).
3. Optional: add the tag `custom-jersey` to the product. When **Hide jersey customizer products** is on (Theme settings > Product recommendations; default on), products on the `jersey` template and products with this tag are left out of cart and complementary recommendations; related alternatives on a product page still show them as links. The tag also hides a legacy "no patch" option row in the cart. Products on the `jersey` template and products with this tag are treated as personalised everywhere in the theme: product cards, quick add, the Kit builder, Product kit and scene rows show a link to the product page instead of adding the shirt directly, the card shows the print-ready label, and the cart line shows the print details.

Products on the `jersey` template are also detected by product cards. Where cards show quick view, these products show a **Customize** link instead, which opens the product page.

The theme also ships `product.training`, a standard product template (it uses the regular Product information section, not the customizer), so training wear does not need the `jersey` template. The template contains these sections, in order: Jersey customizer, a products section ("Find your team colors."), complementary products and related products.

## 2. Set up the variants

The section matches option names and values by text, ignoring case. The defaults are:

| Section setting | Default |
| --- | --- |
| Product option name | Personalization |
| Plain option value | Plain |
| Name only option value | Name only |
| Name and number option value | Name + number |
| Player option value | Player |

If your product uses other words, change these five settings to match exactly.

How it works:

- Each print mode resolves to the variant whose Personalization value matches. Prices come from that variant and stay the same in the cart.
- The price difference between `Plain` and the chosen mode is shown beside each print option (when **Show price beside each printing option** is on). A zero difference shows "Included".
- **Printing pricing** has two choices. *Paid printing, uses product variants* (default) needs a variant for each mode. A missing variant means the mode shows as unavailable and cannot be ordered. *Printing included at no extra charge* always uses the Plain variant price for every mode.
- If a product chosen in a Jersey model block has no Personalization option, printing is added at no extra charge for that product, even when pricing is set to paid printing. In the theme editor a setup note explains this. To charge for printing, add the option and its variants to the product.
- Sold out variants disable the matching print option.
- A legacy option named `Patch`, `Badge`, `Arma` or `Rozet` is supported. Only the variants whose value is "No patch", "None" and similar are used. When no variant of the product has such a value, the option is shown as a normal option.
- Other options (for example a second color option) appear under the size step.

Sizes come from the real product variants. Sizes and other option values are shown as buttons, and colors as a swatch with the color name. The steps are identified by their titles (for example "Find your fit" and "Make it yours"), not by numbers. Set **Size guide page** (a page you created under **Online Store > Pages**, for example with the handle `size-guide`, opened in a dialog) to show a "Size guide" link in the size step. When the section has no page chosen, it uses **Size guide page** in Theme settings > **Product cards**, the same page the Quick View uses. With neither set, no link is shown.

## 3. Add jersey model blocks

Add one **Jersey model** block per product (up to 15). Each block has:

| Setting | Purpose |
| --- | --- |
| Product | The real product. Size and color options come from its variants. |
| Matching design key | Use the same key (for example `velocity`) on the Men, Women and Kids versions of one design. The design stays selected when the shopper switches category. |
| Category | Men, Women, Kids or Adults (men and women). |
| Short name | Label on the model card. Falls back to the product title. |
| Front image | Preview image. Falls back to the product featured image. |
| Back image | The real back view. Printing is shown only on this image. When it is empty, the theme takes the back from the product's own media, following **Back image of the shirt** in Theme settings > **Jersey kit** (see "Jersey stage on product cards" below). |
| Model swatch | Color dot on the card. Also used for the contrast warning. |
| Suggested print color | Selected first for this model when a Print color block has exactly this color. Otherwise the first Print color block is selected. The shopper's own choice replaces it. |

Turn on **Show advanced settings** on the block to show all position and size fields together: **Name: distance from top**, **Number: distance from top**, **Name size**, **Number size**, **Print: distance from left** and **Print area width**. They are percentages of the image. Set them after you add your own front and back images.

On pages other than a product page, a Jersey model block without a product is filled with a different available product from your store (gift cards are skipped). On a product page, a block without a product is not shown in the builder. If no block has a product and the store has none to offer, the section shows an empty state; in the editor it says "Add a product to a Jersey model block to enable the builder." The product template is the exception: when no block has a product, the builder uses the product of the page as its only model, so the product can still be bought. The category and model steps are hidden, and the personalization step and squad order are hidden when the product has no Personalization option. The editor shows the note "Showing this product. Select a product in each Jersey model block to offer more models."

The shopper chooses a category first (Men, Women, Kids), then a model in that category. Adult blocks show for Men and Women.

## 4. Add print color blocks

Add **Print color** blocks (up to 8) with a **Color name** and **Color**. The first one is selected when the model's suggested print color does not match a block. The color name is saved on the order. If there are no color blocks, a single White option is used.

Turn on **Allow any print color** (in the **Advanced** group of the section) to add a free color picker. Use it only if your print service supports any color.

Print colors are disabled while the shopper has "No personalization" selected.

## 5. Add player blocks

Player blocks are optional. The shipped `product.jersey.json` does not include sample Player blocks, so a clean install never exposes placeholder players as orderable options. With no Player block the storefront hides the **Choose a player** mode automatically, while the theme editor displays a setup note when **Allow player selection** is on.

Add **Player** blocks (up to 20) with **Player name**, **Shirt number** and **Show for** (All categories, Men, Women, Kids). The name must fit within **Maximum name length** and the number must be digits within **Maximum number length**. Players that break these rules, and players set to another category, are left out of the list. The shopper sees them as "name · number" in a Player menu and the selected name and number print on the back.

## Print modes in the storefront

The "Make it yours" step offers up to four modes. Each can be hidden with the checkboxes **Allow name only**, **Allow name and number**, **Allow player selection**. "No personalization" is always available.

| Mode | Fields shown | Variant used |
| --- | --- | --- |
| No personalization | None | Plain |
| Name only | Name (required) | Name only |
| Name and number | Name and Number (both required) | Name + number |
| Choose a player | Player menu (required) | Player |

Limits and formatting (in the **Advanced** group of the section):

- **Maximum name length**: 6 to 24, default 14.
- **Maximum number length**: 1 to 3 digits, default 2. Only digits are accepted.
- **Name lettering**: Uppercase (default) or As entered.

Name and number placeholders are set in the Content group with **Name placeholder** (default "YOUR NAME") and **Number placeholder** (default "07").

The theme editor remembers the shopper-side preview state while you edit. When you select a Jersey model, Player or Print color block, the preview shows that block. When you clear the selection, the preview returns to the previous state.

## Squad order

Use a squad order when a shopper buys shirts for a whole team. The section settings are in the **Squad order** group of the **Jersey customizer** section:

| Setting | Default | Purpose |
| --- | --- | --- |
| Allow squad orders (`enable_squad_order`) | On | Shows an **Order type** switch with **One jersey** and **Squad order**. |
| Maximum players per squad order (`squad_max_rows`) | 25 | Number of roster rows, 2 to 30. Shown when squad orders are on. |

The switch needs JavaScript. With **Squad order** selected:

- The **Squad roster** step opens. The size, print mode and player steps of the single shirt flow are replaced by the roster. Model, audience and print color apply to the whole squad.
- The roster starts with three empty rows (fewer if the maximum is lower). Each row has a name, a number and a size. **Add player** adds a row until the maximum is reached. **Remove** deletes a row. Enter in the name field moves to the number, and Enter in the number moves to the next row or adds one.
- The number accepts digits up to **Maximum number length**. The name follows **Maximum name length** and **Name lettering**.
- The print mode of a row follows what is filled in: a name and a number use the **Name + number** variant, a name alone uses the **Name only** variant, and a row with only a size uses the **Plain** variant. A number without a name is not accepted. Rows for a print mode that is switched off in the section settings, or that has no matching variant, show an error.
- If the product has a Size option, every filled row needs a size. A size that is sold out with the chosen print shows an error on that row. Rows that are completely empty are ignored.
- Each row is one shirt, quantity 1. A row that has a name or number but no size yet is not counted as a shirt. The counter beside the add button, the button label and the total all use only the rows that are ready, and the total is the sum of their variant prices. Rows still waiting for a size are reported next to the counter, for example "3 shirts · 2 rows need a size".

### Pasting a list

**Paste a list** opens a text box. Enter one player per line in the order name, number, size, separated by a tab, comma or semicolon. Number and size are optional. **Add to roster** fills the empty rows first and then adds rows up to the maximum. A line is left in the text box, and a message lists the reason, when:

- its size is not one of the product sizes (unknown size). The theme compares sizes ignoring case;
- the roster is full;
- it has no name and no number.

If the product has no Size option, a size in the pasted line is ignored.

### Adding to the cart

The squad button reads **Add your squad to bag** while the roster is empty, and "Add 12 shirts to bag" (or "Add 1 shirt to bag") once rows are filled. It sends every filled row in one request. If any row has an error, nothing is added and the rows that need attention are marked. After a successful add the roster is cleared.

When a variant has a quantity rule (minimum, increment or maximum), the squad order is checked against it before anything is added. Shirts of the same variant already in the cart are counted. If the rule is not met, nothing is added and a message names the size and the rule.

In the cart, the lines of one squad are listed together under a **Squad order** heading with the number of shirts, for example "12 shirts". The theme groups lines that share the same `_Jersey squad` value.

## Line item properties

On add to cart the theme sends these properties with the variant:

| Property | When |
| --- | --- |
| Category | Always (Men, Women or Kids). |
| Player | Player mode. |
| Name | When a name is printed. |
| Number | When a number is printed. |
| Print color | When a name or number is printed. Custom colors read "Custom color: #HEX". |
| `_Jersey name` | When a name is printed. The cart reads the printed name from this key. |
| `_Jersey number` | When a number is printed. The cart reads the printed number from this key. |
| `_Jersey name font`, `_Jersey name size`, `_Jersey name position` | When a name is printed. Font holds the print style. |
| `_Jersey number font`, `_Jersey number size`, `_Jersey number position` | When a number is printed. |
| `_Jersey print color` | When a name or number is printed. The print color as a hex value, for example `#ffffff`. The cart uses it to draw the printed preview. |
| `_Jersey print left`, `_Jersey print width` | When a name or number is printed. Horizontal position and width of the print area, in percent of the image. |
| `_Jersey squad` | Squad orders only. One batch id shared by every line added in the same squad order. |
| `_Jersey squad row` | Squad orders only. The position of the player in the order, starting at 1 and counting only the filled rows. |

In the cart, a line of a jersey product shows a one-line summary under the product title: the size, then the printed name and number, for example "M · KAYA 10". The product type is shown above the title as the kit tag. The size is read from the option named in **Size option name**; when that setting is empty the theme looks for Size and its common translations (for example Taille, Größe, Talla, Beden), then for the single option left besides color, patch and personalization. The product title in a jersey line links back to the builder with the same model, size, printing type, name, number and print color filled in. Other options and details, such as the personalization type and print color, stay listed below it.

Squad lines carry the same properties as single shirts, except `Player`, plus the two squad keys. Properties starting with an underscore are hidden from the cart display. The label text for the visible properties comes from the theme locale strings (`property_audience`, `property_player`, `property_name`, `property_number`, `property_color`). If the theme cart script is not available, the same properties are written as hidden form fields and the form submits normally.

## Print style and fonts

**Print style** has three choices: Athletic (default), Clean and Classic.

- **Athletic print font** (default Anton) is used by Athletic.
- **Classic print font** (default Libre Baskerville) is used by Classic.
- Clean uses the theme body font.

Both fonts are font pickers in Theme settings > **Jersey kit**, so the customizer and the cart preview use the same fonts. Name and number size and position are set per model, in each Jersey model block (see "Add jersey model blocks").

## Contrast warning

When a print mode is selected, the theme compares the model swatch color to the print color. If the contrast ratio is below 1.5 it shows: "This print color may be hard to read on this jersey. Choose a contrasting color." This is a hint only and does not block the order. Set a swatch color that matches the real jersey so the check is accurate.

## Preview and galleries

- **Live preview** has a **Front** / **Back** switch and opens on the front. The name and number print is drawn on the back view only, so switch to **Back** to see it. With no name or number typed, the back shows a faint sample print. The Back button is disabled for models without a back image, and a note explains that personalization still appears in the order summary.
- **Allow enlarged preview** adds an enlarge button with a dialog.
- On a product page, the product media gallery sits below the builder when **Show product gallery below the builder** is on, and follows the selected model. The gallery shows the product media the live preview does not: a model block gets its own gallery when its product has more than two media items or any video or 3D model, and only the selected model's gallery is shown. A product with just the front and back photos gets no gallery, because the preview already shows both. The setting is on by default in the section and in the theme's `product.jersey` template. The help text reads: "Gallery under the builder with the product media the live preview does not show: extra photos, videos and 3D models. A model without such media gets no gallery."
- When **Use as the page heading** is on, a price line appears under the product title on a product page. It reads "From" followed by the lowest variant price when the variants have different prices, and shows the price alone when they all cost the same. It updates when the shopper changes the model.
- The form always shows a quantity field. On a product page the section also shows accelerated checkout (**Show accelerated checkout**, shown for plain jerseys only) and local pickup (**Show local pickup availability**).
- A model product description is shown under the price for the selected model.
- If the selected product has subscription (selling plan) options, a **Purchase option** field appears and the chosen plan is sent with the order. When the plan charges part of the price later, the amounts due now and due later appear under the field.
- On a product page, the address follows the selected variant (`?variant=`) of that page's own product, so a shopper can share a link to a specific jersey and size. When the shopper switches to another model, which is a different product, the address stays on the page product and the variant parameter is removed; the shared link then opens the page product.

## Jersey stage on product cards

Products that use the `jersey` product template can show a **Front** / **Back** switch on their product cards. The switch is part of the theme's product card.

The back image comes from the product's own media. Choose the rule in Theme settings > **Jersey kit** > **Back image of the shirt** (`jersey_back_source`):

| Option | Back image |
| --- | --- |
| No back image | Cards show no switch. |
| Second product image | The second image in the product media list. |
| Last product image (default) | The last image in the product media list. |

To make it work:

1. In Shopify admin, open the product and drag the front image to the first place in the media list. The first image is the featured image and is always the front.
2. Put the back image second, or last, to match the option you chose. With only one extra image, both options pick the same image.
3. The back must be an image (not a video or 3D model) and must not be the same picture as the front. If the product has only one media item, or the back is the same as the shown front image, the card shows no switch.

Notes:

- The product must use the `jersey` template. Other products keep their normal hover image.
- On cards the back is compared only with the product's featured (first) image. The comparison with a color variant's own front image applies only to the cart line image.
- In the Jersey customizer, a model with an empty **Back image** uses the same rule.

## Printed preview in the cart

In the cart, a line of a jersey product shows the shirt image. When the line has a printed name or number, the image shows the back of the shirt with the shopper's name and number drawn on it, in the print color, style, size and position the shopper chose.

The preview is drawn from the hidden line item properties saved when the shirt was added (see "Line item properties"). It needs the print text, `_Jersey print color` and a back image from **Back image of the shirt**. Lines added before these properties existed, lines without a name or number, and products without a back image show the front image instead.

Kit lines in the cart also show the product type as a kit tag above the title (see "Kit tag" in Products, variants and metafields).

## Saved name and number

When a shopper types a name or a number in the Jersey customizer (single shirt, not a squad row) or in the **Kit hero**, the theme keeps them as a draft for the current browser tab only (`sessionStorage`, key `kitrise:jersey-draft`). Nothing is sent to your store. The draft is deleted when the shopper closes the tab, and clearing both fields removes it sooner. Other parts of the theme read it, so the print follows the shopper around the store:

- The header kit chip shows it, for example "ROSSI · 10" (see "Kit chip and Design your kit panel" in Sections).
- The header Design your kit panel draws it on the jersey back view.
- The Jersey customizer keeps the draft for the jersey it was made for. After a reload, or when the shopper returns to that jersey by its clean product URL, the customizer does not switch to a paid print mode (**Name only** or **Name and number**) by itself: it opens as it would without a draft, at the plain price. When the shopper chooses **Name only** or **Name and number**, the saved name and number fill the fields, and the number is kept when the shopper switches between these modes. Another jersey opened from a collection or from search starts plain, at its listed price. The chip link, the panel's **Open in Studio** button and the **Kit hero** button carry the print in the link, so they open the customizer with the print already applied on any jersey, also when the browser cannot save it.
- A shopper who chooses **Plain** keeps Plain after a reload. A shopper who changes the name in the customizer keeps the new name.
- In the Kit hero, pressing Enter in the name or number field opens the Studio, the same as the button.
- The **Complete the kit** list on a personalizable jersey draws it in the small back preview.
- The **Kit hero** in Center stage opens with it and restores the kit that was used.

The saved print is a preview aid only. The name and number of an order are the ones sent from the Jersey customizer (see "Line item properties").

## Section settings reference

**Layout**: Layout (Preview on the left, Preview on the right, Stacked), Show product gallery below the builder, Allow enlarged preview. The section follows the **Page width** in Theme settings > **Layout**.

**Content**: Subheading, Heading, Use as the page heading (use only for the main section on a page; product pages use the product title), Description, Name placeholder, Number placeholder.

**Printing and pricing**: Printing pricing, Show price beside each printing option, Show jersey and printing breakdown, Allow name only, Allow name and number, Allow player selection, the five option name and value fields, Size option name, Price note, Size guide page (falls back to Theme settings > Product cards > Size guide page).

**Appearance**: Color palette (Light, Soft, Dark, Accent, Brand colors), Preview background, Preview text color, Print style, Top spacing, Bottom spacing.

**Buying options**: Show accelerated checkout, Show local pickup availability.

**Mobile**: Preview height on mobile (200 to 520 px), Top spacing on mobile, Bottom spacing on mobile.

**Squad order**: Allow squad orders, Maximum players per squad order.

**Advanced**: Maximum name length, Maximum number length, Name lettering, Allow any print color.

## Product information blocks

Four blocks hold the product information, one of each:

| Block | What it shows |
| --- | --- |
| Price | The total for the current selection, the price breakdown (when **Show jersey and printing breakdown** is on) and the price notes: printing note, unit price, taxes and shipping policy. |
| Quantity selector | The quantity stepper for a single jersey. It is hidden in squad order mode. |
| Description | The description of the selected model's product, below the form. |
| Vendor | The vendor of the selected model's product, above the heading. |

The `jersey` template and the section preset include Price, Quantity selector and Description. Add Vendor from the block list when you want it.

Order: when Quantity selector is placed before Price in the block list, the stepper sits above the selection summary and the price sits above the button. Description, app blocks and Custom Liquid follow the block order below the form.

Removing a block hides that part only. Without a Price block the sticky add to bag bar still shows the price; without a Quantity selector each add to bag adds one jersey (or the product's minimum quantity).

The section also accepts app blocks and a **Custom Liquid** block, rendered below the form.

## Setup checklist

1. Create products with `Size` and `Personalization` options and set prices per variant.
2. Assign the `jersey` template to each product.
3. In the template, add a Jersey model block for each product and set its Category, Matching design key, images and swatch.
4. Add Print color blocks and, if needed, Player blocks.
5. Check the option names and values in Printing and pricing against your products.
6. Test every mode on desktop and mobile, then add a test order and confirm the properties in the order.

## Limits

- Name and number are printed from the text the shopper enters. The preview is a guide, not a production proof; the preview note tells shoppers that final print placement and colors may vary slightly.
- The preview needs JavaScript. Without it, shoppers can order the plain jersey only.
- Variant limits differ by feature. **Jersey Studio** reads up to 250 variants per model product (see the next point). **Complete the kit** leaves out a shorts or socks product with more than 100 variants. **Kit builder** and **Product kit** do not add a personalizable jersey directly: they show a link to its product page, where the Studio handles personalization.
- A product used as a jersey model can have up to 250 variants in the customizer. Shopify gives a section the first 250 variants of a product, so on a product with more, the combinations after the 250th are not offered. Keep model products at 250 variants or fewer, for example by splitting colors into separate products and model blocks.
- A squad order holds up to 30 players. For larger teams, direct shoppers to your contact page.
