---
title: Getting started with Kitrise
---

# Getting started with Kitrise

Kitrise 1.0.0 by digimaps.co is a Shopify Online Store 2.0 theme. This page covers install, first setup and where each template lives.

## Install

1. In Shopify admin, open **Online Store > Themes**.
2. Add the Kitrise theme (from the Theme Store, or upload the theme zip).
3. Click **Customize** to open the theme editor. Publish when you are ready.

## What a clean install looks like

A clean install has the theme layout and sections, but no store content.

- No products, collections, blog posts, pages, images or videos are preselected in any template. Sections that need them stay empty until you pick them. Three sections fill themselves from the store catalog while nothing is picked, so you can see them working: the Kit builder, the Jersey customizer when it is added to a page, and the first tab of Collection tabs.
- **Collection tabs.** While no tab has a collection or product list, the storefront shows only the first tab, filled with your all-products collection (the tab keeps its own label, for example "Home kits"). The other tabs stay hidden until you pick a collection or products in them. The theme editor behaves differently: it shows every tab with a "select a collection" placeholder, so the editor preview and the live store do not match until you pick sources. Pick a collection or products in each tab, or delete the tabs you do not need, before you publish. If the store has no products at all, the section is hidden on the storefront.
- The Kit builder and the Jersey customizer also pick up catalog products on the storefront while no product is chosen. Choose your own products before you publish.
- The templates carry placeholder text only (headings, button labels, captions). Replace it with your own copy.
- The header uses the menu handle `main-menu` for **Main menu** and **Search shortcuts**. The footer ships with three **Footer menu** blocks: Shop uses `main-menu`, Support uses `footer`, and About has no menu selected. If your store has no menu with those handles, create them under **Content > Menus**, or pick another menu in the section settings.

## Demo theme vs clean install

The demo theme is a Kitrise preview with products, images and menus filled in so every section can be seen. A clean install is the same code without that store data. Your products, collections and menus are yours to add. Nothing in the theme code depends on demo data.

## Recommended first steps

Work through these steps in the theme editor.

1. **Logo.** Open the Header section. Set **Logo on light backgrounds** (use a dark logo). Optionally set **Logo on dark or transparent backgrounds** and **Text logo fallback**. Adjust **Logo width** and **Mobile logo width**. The footer has its own logo settings (**Logo (default)**, **Logo (dark background)**) and a **Brand display** choice.
2. **Favicon.** Theme settings > **Brand** > **Favicon**.
3. **Colors.** Theme settings > **Colors**: Text, Background, Secondary background, Secondary background text, Accent, Accent text, and the six **Section palettes** colors. For a dark appearance, use **Color mode**: **Enable light and dark mode**, **Default appearance**, and the dark color settings.
4. **Typography.** Theme settings > **Typography**: **Body font**, **Body size**, **Additional body text scaling**, **Heading font**, **Heading size**. The defaults are Barlow Condensed Bold for headings and Barlow Regular for body text.
5. **Menus.** Create `main-menu` and `footer` in **Content > Menus**. In the Header, check **Main menu** and **Search shortcuts**. On desktop, when the menu does not fit in the header row, the last items move under a **More** item. The menu order is the priority order, so put the most important links first. The link set in **Featured navigation label** and **Featured navigation link** always stays visible. If fewer than two items fit, the menu button (drawer) is used instead. In the Footer, add or edit **Footer menu** blocks and set **Footer menu** and **Heading**.
6. **Home page.** Open the Home page in the editor. It ships with seven sections, in order: Kit hero, Media collections, Collection tabs, Image comparison, Kit builder, Blog posts, Icon benefits. Start with the Kit hero. It ships in the **Center stage** layout with five Kit blocks. In each **Kit** block, pick a product that uses the jersey template and has a back image, so the live name and number print shows. Until then it shows a placeholder jersey, and its primary button stays hidden because it has no link. Then pick collections, images and products in the other sections. Remove sections you do not need, or add more from the section list.
7. **Other settings worth a look.** Layout (**Page width**, which sets the content width of every section), Shapes, Product cards, Cart (**Cart type**), and Social media.

To send shoppers with an empty cart to the jersey builder, open Theme settings > **Cart** and set **Jersey builder link**. It adds a **Build your own kit** button next to **Continue shopping** when the cart is empty. Leave it blank to hide the button.

Quantity fields in the cart follow each product's quantity rules in Shopify admin (minimum, maximum and increment).

Each image setting shows a recommended size. Use it as a guide when you prepare images.

## Where to find each template

Open the page type in the theme editor preview selector.

| Template | Used for | Main section |
| --- | --- | --- |
| `index` | Home page | See step 6 |
| `collection`, `collection.sport` | Collection pages | Collection page |
| `list-collections` | All collections | Collection index |
| `product`, `product.gallery`, `product.gift-card`, `product.jersey`, `product.training` | Product pages | Product information (Jersey customizer on `product.jersey`) |
| `cart` | Cart page | Cart |
| `search` | Search results | Search results |
| `blog`, `article` | Blog and posts | Blog listing, Blog article |
| `page`, `page.about`, `page.care`, `page.contact`, `page.faq`, `page.orders`, `page.showcase`, `page.sport`, `page.teamwear`, `page.jersey-studio` | Pages. Pick the template on the page in Shopify admin. | Page content, FAQ, Contact form and others |
| `password` | Password page | Password page |
| `gift_card.liquid` | Gift card page | Standalone template |
| `404` | Not found | 404 page |

Customer account pages (sign in, orders and addresses) are not part of the theme. They use Shopify's customer accounts.

The header and footer live in two section groups: **Header group** (Announcement bar and Header) and **Footer** (Footer and Welcome popup).
