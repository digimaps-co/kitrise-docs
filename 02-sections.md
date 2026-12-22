---
title: Kitrise sections
---

# Kitrise sections

Kitrise by digimaps.co has 33 sections that can be added from the theme editor. Entries are in alphabetical order by name. Most sections also have a color palette setting, and many have spacing settings. These are not repeated unless they matter. The content of every section follows **Page width** in Theme settings > Layout.

## Announcement bar

A thin message bar with a short line of text, an optional link and icon.

- Templates: Header and footer section groups only.
- Blocks: Message (up to 3)
- Key settings: Color palette, Show on mobile

## Apps

A place to add Shopify app blocks anywhere on a page.

- Templates: Any template and any section group.
- Blocks: App blocks
- Key settings: Color palette

## Blog posts

A grid or swipe row of recent articles from one blog.

- Templates: Any template. Not available in header or footer section groups.
- Blocks: None.
- Key settings: Blog, Number to show, Desktop columns, Card style

## Campaign showcase

A campaign intro with a large image panel and a product list beside it.

- Templates: Any template. Not available in header or footer section groups.
- Blocks: Product (up to 4)
- Key settings: Layout, Button link, Sale badge style, Show compare-at price

**Dark gradient behind text** (on by default) adds a dark gradient behind the campaign text so it stays readable on bright images.

## Collection list

A set of collection cards chosen by the merchant.

- Templates: Any template. Not available in the header section group.
- Blocks: Collection (up to 16)
- Key settings: Layout, Desktop columns, Card style, Show product count

Each card can link to a collection or to a custom link, so this section also covers a grid of category cards.

**Show subcollection links** (off by default) lists up to three links under each card. The links come from **Menu for subcollection links** (default: main menu): the section looks for the top-level menu item that links to the same collection and shows its child links. When the menu has no matching item, or the item has no child links, the card shows no links. The **Collection index** section on the collections list page has the same two settings.

## Collection page

The main product grid of the collection template, with filters, sorting and optional banner blocks.

- Templates: Only on the collection template.
- Blocks: Collection banner, Kit card (1), Custom Liquid (1), up to 7 in total
- Key settings: Filter layout, Desktop columns, Products per page, Show filters, Grid style

The page opens with a title band that holds the collection title, the description (**Show description**) and the product count. The collection image sits at the right of the band. This is on by default. It is controlled by **Show image** and **Show image in heading band** (`header_image`). Turn off **Show image in heading band** to hide the image from the band. The collection needs an image for it to appear.

Under the band, **Show kit type chips** (`show_type_chips`, on by default) adds quick filters by product type. They need **Show filters** on and the Product type filter active in Search & Discovery (see "Filters (Search & Discovery)" in Products, variants and metafields).

**Grid style** (`grid_style`) is **Ruled** (default, cards separated by thin lines with no gap) or **Spaced** (cards separated by a gap).

A Collection banner block adds a promo banner inside the grid.

A **Kit card** block adds a "Build the full kit" card between the products. Only one Kit card can be added, and it shows on the first page of the collection only. It is a promo card: it shows a shirt, shorts and socks together and sends the shopper to the link you set, for example the Jersey Studio page. It does not add anything to the cart by itself.

- **Position in the product list** (1 to 24, default 5): the card takes this place in the grid. When the list is shorter than the position, the card moves to the end.
- **Desktop width**: **1 column** (default) or **2 columns**.
- **Kit images** group: **Shirt image** and **Shirt product**, **Shorts image** and **Shorts product**, **Socks image** and **Socks product**. For each piece, choose an image or a product. An image wins over a product, and a product shows its featured image. With no image or product at all, the card shows text only.
- **Text** group: **Subheading** (default "Kit builder"), **Heading** (default "Build the full kit"), **Text** (default "Describe what customers can combine.") and **Button label** (default "Build your kit"). The button shows only when both **Button label** and **Button link** are filled.

## Collection tabs

Product grids with tabs, one tab per collection or hand-picked product list.

- Templates: Any template. Not available in header or footer section groups.
- Blocks: Collection tab (up to 6)
- Key settings: Style, Products per tab, Desktop layout, Show quick view

While no tab has a collection or product list, the storefront shows only the first tab, filled with the all-products collection and keeping the tab's own label. The theme editor shows all tabs with a placeholder instead, so the two views differ until you pick sources. See "What a clean install looks like" in Getting started.

## Contact form

A contact form with optional phone, topic and order number fields.

- Templates: Any template. Not available in header or footer section groups.
- Blocks: Extra field (label, field type Text, Number or Date, and Required). Each block adds one more field to the form, for example an organization name, a quantity or a target date.
- Key settings: Layout, Image, Show phone field, Show inquiry topic, Show optional order number

## Countdown timer

A countdown to a launch date, with an optional product, image and a message for when it ends.

- Templates: Any template. Not available in header or footer section groups.
- Blocks: None.
- Key settings: Launch date, Time zone, When it ends, Style

## Custom Liquid

A free area for custom Liquid, HTML and CSS code.

- Templates: Any template and any section group.
- Blocks: None.
- Key settings: Liquid code, Color palette

## Custom section

A flexible section with a background image that holds theme blocks (Text, Button, Image and Layout group).

- Templates: Any template. Not available in header or footer section groups.
- Blocks: Theme blocks (Text, Button, Image, Layout group)
- Key settings: Background image, Color palette, Top spacing, Bottom spacing

Color palette offers Light (default), Soft, Dark, Accent and Brand colors. **Top spacing** and **Bottom spacing** (0 to 96 px, default 40) are under the **Mobile** header. Turn on **Show advanced controls** under the **Advanced** header to set **Desktop top spacing** and **Desktop bottom spacing** (0 to 160 px, default 72).

Besides Text and the layout group, the section accepts **Button** and **Image** blocks. A Text block in the **Heading** style is read as a heading by screen readers. Button has **Label**, **Link** and **Button style** (Solid, Outline, Quiet). Image has **Image**, **Image ratio** (Natural, Square, Portrait, Landscape) and **Use rounded corners**. The section adds a **Custom section** preset and two more presets, **Rich text** (heading, text and button) and **Image with text** (image beside text and a button).

## FAQ

Frequently asked questions as an accordion.

- Templates: Any template. Not available in the header section group.
- Blocks: Question (up to 16)
- Key settings: Layout, Show first answer open, Link label, Color palette

## Featured product

One product shown with its gallery and buy box, placed on any page.

- Templates: Any template. Not available in header or footer section groups.
- Blocks: App blocks, Product heading, Price, Classic purchase options, Product features, Complete the kit, Description, Text note, Collapsible information, Custom Liquid
- Key settings: Product, Gallery position, Desktop gallery, Enable sticky details

Until a product is selected the section does not show on the storefront. The theme editor shows a placeholder with a sample price so you can place it. Under **Advanced**, **Show denomination card design** works as in the Product information section (see "Denomination card preview" in Products, variants and metafields).

## Featured products

A grid of products from a collection or a hand-picked list, with an optional feature image.

- Templates: Any template. Not available in header or footer section groups.
- Blocks: None.
- Key settings: Collection, Hand-pick products, Maximum number, Card style

For a product row from one collection, pick it in Collection and set Layout to Horizontal carousel or Grid.

## Hotspots

An image with clickable pins that open details or a product.

- Templates: Any template. Not available in header or footer section groups.
- Blocks: Detail (up to 5)
- Key settings: Image, Featured product, Enable pin animation, Show first detail open on load

## Icon benefits

A short row of icon benefits, such as shipping, returns or support.

- Templates: Any template. Not available in header or footer section groups.
- Blocks: Benefit (up to 5). Each benefit has an icon (truck, return, shield, globe, heart, star, check, ruler or No icon), a title, text and an optional link.
- Key settings: Layout, Heading, Color palette

## Image banner

A large banner with image or video, heading, text and up to two buttons.

- Templates: Any template. Not available in header or footer section groups.
- Blocks: None.
- Key settings: Media type, Layout, Desktop media height, Use as the page heading

**Use as the page heading** is off by default. Turn it on for one section per page only.

## Image comparison

A before and after image slider with a draggable handle.

- Templates: Any template. Not available in header or footer section groups.
- Blocks: None.
- Key settings: Before, After, Initial reveal position, Show handle instructions

Under Show advanced settings, **Use theme media radius** uses the Media corner radius from Theme settings > Shapes. Turn it off to set **Corner rounding** for this section.

## Jersey customizer

A personalizer for sports jerseys: name, number or player, print color and live preview.

- Templates: Any template. Not available in header or footer section groups.
- Blocks: Jersey model (up to 15), Print color (up to 8), Player (up to 20), Price, Quantity selector, Description, Vendor (one of each), App blocks, Custom Liquid, up to 50 in total
- Key settings: Printing pricing, Allow name only, Allow name and number, Allow player selection, Allow squad orders

## Kit builder

Lets shoppers pick a set number of products and add them to the cart together.

- Templates: Any template. Not available in header or footer section groups.
- Blocks: Product (up to 8)
- Key settings: Products to choose, Offer note, Product card layout, Desktop product columns

Sold-out products are not counted as selectable, and automatic product selection skips them. In the theme editor, a note appears when fewer than two products can be selected.

A product that is sold only with a subscription (selling plan) cannot be selected here. Its card shows a **View product** link, so the shopper picks the plan on the product page. A digital gift card is handled the same way: it is not added directly, so the recipient form cannot be skipped. Its card shows a **View product** link to the product page.

The section has the anchor `#kit-builder`. A link to `/#kit-builder` opens the home page at the Kit builder; the promo card in the default collection template uses it.

## Kit hero

A hero that shows the back of a jersey with a live name and number print. Visitors type their own name and number and watch the print change. The home page opens with this section.

- Templates: Any template. Not available in header or footer section groups.
- Blocks: Kit (up to 6)
- Key settings: Layout, Jersey product, Sample name, Sample number, Print color, Print style, Show name and number form, Primary button link

Pick a product in **Jersey product**. The product must use the jersey template and have a back image, which comes from **Back image of the shirt** in Theme settings > Jersey kit. Until such a product is chosen, the section shows a placeholder image, and the theme editor adds a note that explains what is missing.

**Sample name** (up to 12 characters) and **Sample number** (up to 2 characters) set the print shown before a visitor types anything. Leave them empty to use the defaults, "YOUR NAME" and "10". **Print color** and **Print style** (**Athletic**, **Classic** or **Clean**) set how the print looks. With **Show name and number form** on (the default), a **Name** and a **Number** field appear in the hero and the print updates as the visitor types. The form needs JavaScript and a jersey with a back image. Without them the sample print stays and the form is hidden.

The **Content** group holds **Subheading**, **Heading**, **Use as the page heading** (turn it on for the first section of the page only), **Text**, **Primary button label** (default "Go to the Studio"), **Primary button link**, **Secondary link label** and **Secondary link**. When **Primary button link** is empty, the primary button opens the product page of the jersey chosen in **Jersey product**, where the full Studio is. If no jersey is chosen either, the primary button is not shown. The secondary link needs both its label and its link.

The **Appearance** group holds **Layout** (**Split** or **Center stage**; default Split), **Color palette** (Light, Soft, Dark, Accent or Brand colors; default Dark), **Jersey position** (**Right** or **Center**), **Show media panel**, **Minimum height** (520 to 900 px, default 720), **Heading size** (80 to 280 px, default 168) and **Heading size on mobile** (32 to 96 px, default 52). **Show media panel** (on by default) fills the jersey side with a light panel that matches a jersey photo on a light backdrop. Turn it off when the back image has a transparent background, so the jersey sits straight on the hero color.

### Split layout

**Split** keeps the heading beside the jersey. **Jersey position** applies to Split only. The **Text** and the primary and secondary buttons sit in a panel under the heading.

### Center stage layout

**Center stage** puts one large jersey in the middle of the hero, with the heading and an outline of the visitor's number behind it. Under the jersey a bar holds the name and number fields and the primary button. Under the bar, a row holds the kit switcher and the secondary link. **Jersey position** does not apply, and **Text** is not shown in this layout.

Add **Kit** blocks (up to 6) to let visitors switch between jerseys. Each block is one kit and has these settings:

- **Jersey product**: the jersey of this kit. It must have a back image like the main one. A kit whose jersey has no back image is left out. A block with no product uses **Jersey product** of the section.
- **Kit name**: shown under the color dots. Leave it empty to use the product title.
- **Print color**: **Dark ink (for light jerseys)** (default) or **Light ink (for dark jerseys)**. In Center stage with Kit blocks the print follows this setting, and the section **Print color** is not used.
- **Color dot** group: **Dot color 1** (default #f8f8f5), **Dot color 2** (default #bf342b) and **Dot pattern** (**Diagonal split**, **Stripes**, **Side panel** or **Solid (color 1)**). Pick colors that look like the real kit.

The switcher shows one round color dot per kit, and the **Kit name** of the active kit beside the dots. It appears only when two or more kits can be shown. Dots work with a click and with the arrow, Home and End keys. Switching kit changes the jersey, the kit name and the destination of the primary button.

The kit that opens first is the first Kit block in the block order that has a usable jersey. Drag the blocks in the theme editor to change it. One exception: when the visitor has typed a name or number before on your store, the kit they last used opens instead, if it is one of the kits in this section. This needs **Show name and number form** to be on.

With no Kit blocks, Center stage shows one jersey, taken from **Jersey product**, and uses the section **Print color**.

**Primary button link** works as in Split with one difference. When it is empty, the button opens the product page of the active kit and follows the visitor's choice. When it is filled, the button always opens that link.

The name and number a visitor types are kept as a draft for the current browser tab only and are deleted when the tab is closed. Returning to a jersey by its clean product URL, or reloading it, does not turn on a paid print mode by itself: the saved name and number fill the fields once the visitor chooses **Name only** or **Name and number**. The Jersey customizer, the header kit chip and the Design your kit panel use the same saved print (see "Saved name and number" in Jersey Studio).

On the home page this section is the first of seven, in this order: Kit hero, Media collections, Collection tabs, Image comparison, Kit builder, Blog posts and Icon benefits. The Kit builder is a separate section lower on the page and works on its own. The theme ships with **Center stage** and five Kit blocks (Classic, Stripe, Vanguard, Shadow and Velocity). Pick your own jersey product in each Kit block, and delete the blocks you do not need, before you publish.

## Lifestyle showcase

A lifestyle image with up to three product moments.

- Templates: Any template. Not available in header or footer section groups.
- Blocks: Product moment (up to 3)
- Key settings: Image, Background shade, Mobile layout, Use custom image focus

## Logo list

A row of logos, as a grid or a carousel.

- Templates: Any template. Not available in the header section group.
- Blocks: Logo (up to 12)
- Key settings: Layout, Mobile layout, Enable muted logos until hover or focus, Show navigation arrows

## Match card

A matchday card with two jerseys facing each other, a large VS between them and a countdown to kickoff.

- Templates: Any template. Not available in header or footer section groups.
- Blocks: None.
- Key settings: Home product, Away product, Match date, Kickoff time, Time zone, Color palette

The top strip shows the **Subheading** (default "Matchday edition") on the left and the match date on the right. The date is built from **Match date**, **Kickoff time** and **Time zone**, for example "Sat 29 May · 19:45 UTC", so it always agrees with the countdown. Type your own text in **Date label** to replace it.

Each side has its own group. **Home jersey** holds **Home product** and **Home label** (default "Home"). **Away jersey** holds **Away product** and **Away label** (default "Away"). Each jersey shows the featured image of its product. Under it the card shows the product name and a **Shop home kit** or **Shop away kit** link to the product page. Without a product the side shows a placeholder jersey and no link.

The **Match date and countdown** group sets the countdown:

- **Match date** uses the format YYYY-MM-DD (default 2027-06-01).
- **Kickoff time** is a 24-hour time as HH:MM (default 12:00).
- **Time zone** is a fixed UTC offset (default UTC). It does not change for daylight saving, so pick the offset that applies on the match date.
- **Label after kickoff** (default "Kickoff") replaces the countdown once the kickoff time has passed.

The countdown shows days, hours, minutes and seconds. It appears only when both **Match date** and **Kickoff time** are filled, and it needs JavaScript. Without JavaScript the strip, jerseys, heading and text stay visible and the digits stay hidden.

The **Content** group holds **Heading** (default "More than a game."), **Use as the page heading (H1)** and **Text**. Turn on **Use as the page heading (H1)** when this is the first section of the page, so the page has one H1. Otherwise the heading is an H2. **Color palette** offers **Brand colors** (default), **Light**, **Soft** and **Dark**.

## Media collections

Large media cards that link to collections.

- Templates: Any template. Not available in header or footer section groups.
- Blocks: Collection card (up to 8)
- Key settings: Desktop columns, Mobile layout, Text placement, Show product count

## Newsletter

A newsletter signup form with optional image and consent text.

- Templates: Any template. Not available in the header section group.
- Blocks: Custom Liquid (1)
- Key settings: Layout, Image, Consent and privacy text, Color palette

## Page content

Shows the content of a Shopify page.

- Templates: Any template. Not available in header or footer section groups.
- Blocks: None.
- Key settings: Page content, Show page heading, Layout, Heading size

With the split layout, the heading column stays in view on desktop while the visitor scrolls long page content beside it.

## Product comparison

A comparison table of selected products with feature rows.

- Templates: Any template. Not available in header or footer section groups.
- Blocks: Feature row (up to 10)
- Key settings: Products, Show differences-only filter, Highlighted product, Show prices

## Product information

The main product template section: gallery, product info and buy box.

- Templates: Only on the product template.
- Blocks: App blocks, Product heading, Price, Vendor, Product type, SKU, Variant picker, Quantity selector, Buy buttons, Classic purchase options, Product features, Complete the kit, Description, Text note, Collapsible information, Kit specs, Studio link, Custom Liquid
- Key settings: Gallery position, Desktop gallery, Show breadcrumb navigation, Show compact sticky cart bar

Add Collapsible information blocks for rows of details such as shipping and returns or materials and care.

A Complete the kit or Text note block that does not match the current product is not shown on the storefront. In the theme editor a Complete the kit block shows the note "Not shown on this product" while it is selected, and a Text note block shows a note in its place.

## Product kit

A product kit: an image beside a short list of products.

- Templates: Any template. Not available in header or footer section groups.
- Blocks: Product (up to 4)
- Key settings: Layout, Image position, Image ratio, Note

A product that is sold only with a subscription (selling plan) is not added with the kit. Its row shows a **View product** link instead of a variant picker. A gift card is treated the same way, so the recipient form is never skipped.

## Related products

Product recommendations on the product page.

- Templates: Only on the product template.
- Blocks: None.
- Key settings: Recommendation type, Heading, Maximum products, Desktop columns

## Video

A video section with poster, optional text and button over or below it.

- Templates: Any template. Not available in header or footer section groups.
- Blocks: None.
- Key settings: Desktop file, Video link, Enable autoplay, Show play and pause button, Desktop ratio

To use a YouTube or Vimeo video, paste its address in **Video link**. A video uploaded to Shopify in **Desktop file** takes priority over the link. An external video loads only after the visitor selects play, so the page stays fast.

**Use as the page heading** is off by default.

## Welcome popup

A welcome popup with text, image and button.

- Templates: Any template. Not available in the header section group.
- Blocks: None.
- Key settings: Show on the online store, Open trigger, Delay before opening, Show again

## Header, search, article and 404 sections

These four sections belong to fixed places in the theme and are not part of the count above. Open the matching page in the theme editor to change them.

### Header

Open the **Header group** and select the **Header** section.

**Account menu** is a menu picker. It sets the menu shown in the signed-in account dropdown. The theme has no customer account pages of its own. Sign in, orders and addresses use Shopify's customer accounts.

**Two-level dropdown style** is hidden when the layout is the centered logo with drawer navigation. It chooses how a desktop menu item with one level of sub-links opens. The options are **Text list** and **Image tiles**. The default in the theme's own header group is **Image tiles**. A header that does not have the setting saved uses **Text list**. The help text reads: "Menu items with one level of sub-links. Tiles show the collection or product image next to each title. Up to 6 collection or product links show an image. Items with three levels keep the mega menu."

With **Image tiles**:

- Each sub-link that points to a collection or a product shows a tile with its image and title. The image is the collection or product image. If a collection has no image of its own, the first image of its first product is used.
- At most six tiles are shown. Further links with an image, and all links without an image (for example a page or a blog), are listed as plain text links below the tiles.
- Menu items with three levels keep the mega menu.
- The campaign tile appears beside the tiles for the menu item whose title you enter in **Navigation item for campaign**. To show it under several menu items, separate their titles with commas, for example "Jerseys, Teamwear". The campaign image, text and link come from the other campaign settings in the Header section (**Campaign image**, **Campaign subheading**, **Campaign heading**, **Campaign description**, **Campaign link label**, **Campaign link**).

**Enable sticky header** (on by default) keeps the header at the top of the page while the visitor scrolls.

Two settings add navigation for jersey stores:

- Under the **Kit bar** header, turn on **Show kit bar** (off by default) to add a second row of links under the header. Pick the links in **Kit bar menu**, which shows only when **Show kit bar** is on. The help text reads: "A second row under the header. Collection links show the collection image." The row is not shown when the chosen menu has no links. The current page is marked in the row.
- Under the **Region and language** header, **Enable grouped store settings menu** (off by default) puts the country selector, the language selector and the color mode toggle into one settings menu on large screens. The help text reads: "Puts country, language and color mode into one settings menu on large screens." Each selector still follows its own setting (**Show country and currency selector**, **Show language selector**, and **Enable light and dark mode** in Theme settings > Color mode). The menu drawer keeps its own copies.

The page the visitor is on is marked in the menu automatically. If a top-level link points to the current page, only that link is marked. Otherwise the top-level item that contains the current page is marked. There is no setting for this.

#### Kit chip and Design your kit panel

Both come from one header block. In the **Header** section, select Add block and choose **Kit chip and panel**. Only one can be added. Its settings are:

- **Show the kit chip** (on by default).
- **Menu item for the panel**, **Panel heading**, **Kit type 1 product** and **Kit type 1 label**, **Kit type 2 product**, **Kit type 2 label**, **Kit type 3 product**, **Kit type 3 label**, **Color dot products** (up to 5) and **Products with a light print** (up to 10).

The chip replaces the button of the featured link (**Featured navigation label** and **Featured navigation link**) with a small jersey icon and two lines, "Your kit" and "Design it". It links to the **Featured navigation link**, normally your Jersey Studio page. Both the label and the link must be filled, or no chip or featured link is shown. When a visitor has typed a name or a number in the Jersey customizer or the Kit hero, the second line shows them, for example "ROSSI · 10", and the number is also drawn inside the jersey icon. When a name or number is saved, the chip link and the **Open in Studio** button of the panel open the Studio with them filled in. Turn off **Show the kit chip** to keep the plain featured link.

The Design your kit panel is a small panel with a live jersey back view, the visitor's saved name and number, and an **Open in Studio** button. It shows in two places:

- On desktop, in the dropdown of the menu item you enter in **Menu item for the panel**, for example "Jerseys". The title must match the top level menu item, and you can enter several titles separated by commas. The panel replaces the campaign tile in that dropdown. It works only for a menu item with one level of sub-links while **Two-level dropdown style** is **Image tiles**. The panel opens and closes with the dropdown, so it follows **Desktop navigation opening** (**Hover and click** or **Click only**).
- On mobile, at the top of the menu drawer. It shows whenever **Menu item for the panel** is not empty, whatever the title. On mobile the panel (or the chip, when there is no panel) replaces the featured link. The mobile panel shows the jersey with the saved name and number and the **Open in Studio** button. The kit type buttons and color dots are on desktop only.

Leave **Menu item for the panel** empty to hide the panel. The panel also needs at least one kit type product. Without one nothing is shown.

How the panel works:

- **Panel heading** defaults to "Design your kit".
- **Kit type 1 product**, **Kit type 2 product** and **Kit type 3 product** add up to three buttons, for example Home, Away and Training. Each button label comes from its **Kit type 1 label**, **Kit type 2 label** or **Kit type 3 label**, or from the product title when the label is empty. The first kit type that has a product is selected when the panel opens.
- **Color dot products** add one round dot per product, cropped from the product image. Choosing a dot or a kit type changes the jersey picture, and the **Open in Studio** button then opens that product page.
- The jersey picture is the back image of the product, following **Back image of the shirt** in Theme settings > Jersey kit. A product without a back image shows its front image with no print on it.
- Before the visitor types anything, the panel shows "Your name" and "10". Once a name or number is saved, it shows those on the jersey, and the kit last used in the Studio opens first if it is one of the panel products.
- In **Products with a light print**, choose the dark jerseys. The name and number are printed light on them, and dark on every other jersey.

### Search results

Select the **Search results** section on the search page. See [Filters (Search & Discovery)](04-products-variants-metafields.html#10-filters-search--discovery) for the filter drawer.

- **Quick links navigation** (under the **Quick links** header) is a menu picker. The top-level links of the chosen menu, up to 8, are shown as quick links when the visitor has not searched yet and when a search has no results. Leave it empty to hide the links.

### Blog article

Select the **Blog article** section on an article page. Besides the existing date, author and tag settings it has:

- **Show share links** (on by default) shows a **Share this story** row under the article with **Copy link**, **Facebook**, **X** and **Email**. If the browser cannot copy to the clipboard, the link is shown in a text field instead.
- **Show previous and next post links** (on by default) shows **Previous story** and **Next story** links to the neighbouring articles of the same blog. The help text reads: "Links to the newer and older posts in the same blog. Works best for blogs with up to 50 posts." A link is left out when there is no story in that direction.
- **Products in this post** is a product picker (up to 4 products). The products are shown as product cards under a **Kit in this story** heading. Leave it empty to hide the list.

### 404 page

Select the **404 page** section on the 404 template. In its **Quick links** group, **Quick links navigation** is a menu picker. The top-level links of the chosen menu, up to 8, appear under the search form with the label "Browse". The default is the `main-menu` menu. Leave it blank to hide the links.
