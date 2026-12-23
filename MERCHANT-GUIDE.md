# Running TuneWear — the admin guide

For whoever runs the shop day to day. Every screenshot was taken on the
real admin (staging, September 2026; 1.2–1.5, the Add product page, and 7.6 on a demo order, October 2026; the photo guide, 11.7, from the live site). The gold rings and numbers show what
to click, in order. Nothing here needs a terminal, code or a deploy: every
change reaches the website by itself, most within seconds.

**How each section is laid out:** _when_ you would use it, _what_ it does,
_who_ may use it, then the clicks, with a worked example.

> **Notice (M52, 2026-12-15).** The old website editor (Payload) has been removed. Wherever this guide says Payload, "Site content", a Payload login or the shop's `/admin` address, it describes the old editor, which no longer exists. The new editor is in the Medusa admin: **Pages**, **Media library** and **Site settings**. Chapter 11 and every mention of Payload are being rewritten.

## Contents

0. Getting started — the two admins, logging in, the sidebar
1. Products — adding one, sizes and colours, photos, price, the extras
2. Categories — the tiles on /men and /women
3. Prices and sales — the base price, price lists, Publish changes
4. Discount codes and offers (promotions)
5. Delivery charges
6. Inventory (stock)
7. Orders — from the website, what to do when one arrives, and DM orders you type in
8. Customers and password resets
9. Shop claims — what the site says about the business
10. Sales channels
11. The website's words and photos (Payload, the old editor: being rewritten), and the photo guide — the right size and shape for every photo; 11.10 the Photos and videos library for the new page editor
12. Staff and roles
13. Store settings
14. Analytics
15. Glossary

---

## 0. Getting started

### The two admins

The shop has **two separate admin panels**, each with its own address and
login.

| Admin              | Address                                          | Holds                                                              |
| ------------------ | ------------------------------------------------ | ------------------------------------------------------------------ |
| **Medusa**         | `https://tunewear-admin.<domain>/greenroom`      | Products, categories, prices, stock, orders, customers, staff      |
| **Payload**        | `https://tunewear.<domain>/admin`                | The words and photos on the pages: home, about, footer, FAQ…       |

> **Notice (M52, 2026-12-15).** The **Payload** row is out of date: that panel was removed. There is one admin panel now, Medusa's, and the website's words and photos are edited in it (**Pages**, **Media library**, **Site settings**). This section is being rewritten.

> The Medusa address ends in **`/greenroom`**, not `/app`. `/app` shows a
> "not found" page.

![Medusa login](assets/merchant-guide/00-login-medusa.webp)

![Payload login](assets/merchant-guide/00-login-payload.webp)

### The sidebar

![The Medusa sidebar](assets/merchant-guide/00-sidebar.webp)

What you see depends on your role (chapter 12). A Staff login, for
example, has no Price Lists, Promotions or Analytics. **Draft orders** —
orders you type in from messages — are under **Orders → Drafts** (7.4).

### Where each thing is edited

> **Notice (M52, 2026-12-15).** Every row marked **Payload** below is out of date: those things are now edited in the Medusa admin, under **Pages**, **Media library** and **Site settings**. This table is being rewritten.

| I want to change…                                           | Admin   | Go to                                                      |
| ----------------------------------------------------------- | ------- | ---------------------------------------------------------- |
| A product, its sizes, colours, photos, price, stock         | Medusa  | **Products** (chapter 1)                                   |
| The category tiles on /men and /women                       | Medusa  | **Products → Categories** (chapter 2)                      |
| Sale prices                                                 | Medusa  | **Price Lists**, then **Publish changes** (chapter 3)      |
| Discount codes, free delivery offers                        | Medusa  | **Promotions** (chapter 4)                                 |
| Delivery charges (Inside / Outside Dhaka)                   | Medusa  | **Settings → Locations & Shipping** (chapter 5)            |
| Orders, DM orders                                           | Medusa  | **Orders**, **Draft orders** (chapter 7)                   |
| Home page hero, the Men/Women/Sale cards, section headings  | Payload | **Pages → Home**                                           |
| The Men or Women page's hero and text                       | Payload | **Pages → Men** / **Pages → Women**                        |
| Sale page (masthead, Mix & Match photo, offer strip)        | Payload | **Pages → Sale**                                           |
| About, Contact, FAQ, and pages you add (Shipping, Returns…) | Payload | **Pages → About us / FAQ / Contact / Shipping…**           |
| Footer, the trust strip, the scrolling marquee              | Payload | **Site content → Footer / Trust Bar / Announcement strip** |

---

## 1. Products

**When:** a new garment arrives, or one changes (new colour, new photo,
new price).\
**Who:** Staff and above can add and edit products. Changing a price is
also allowed for Staff; cost price is covered in 1.9.

### 1.1 The one idea everything depends on: options and variants

A product has **options** — here **Size**, and **Colour** if it comes in
more than one. Every combination of option values is a **variant**: the
thing a shopper actually buys, with its own stock count.

_Example:_ a T-shirt in Black and White, sizes S, M and L, has 2 × 3 = 6
variants: Black / S, Black / M, … White / L.

> **Decide the colours when you add the product** (1.4). Colours added
> later do not reach the sizes that already exist, and each size then has
> to be given its colour by hand (1.6).

A shop that lists each colour as **its own product** can do that too: name
them `Solid Summer T-Shirt - White`, `Solid Summer T-Shirt - Blue`, give
each a Colour option with its one colour, and the product page shows the
others under **Other colours** by itself (1.12).

**The colour dots — there is no switch.** The shop decides from how many
colours the product's Colour option has:

| Colours on the product                    | Card in the shop | Colour filter   | Product page                                   |
| ----------------------------------------- | ---------------- | --------------- | ---------------------------------------------- |
| **None** (only Size)                      | No dot           | Not listed      | No colour dots                                 |
| **One** (e.g. `White`)                    | One dot          | Under **White** | Nothing — the colour is already chosen         |
| **Two or more** (e.g. Black, White, Navy) | A dot for each   | Under each      | Colour dots to click; photos follow the colour |

To get clickable dots, give the product a second colour. To remove them,
leave it one colour.

Two or more colours — `Everyday Crew Tee` in White, Navy and Black: the
dots to click (1), and the photos change to the colour picked (2). For
that, pick each photo's colour (1.10).

![Several colours: dots to click](assets/merchant-guide/01-46-colour-dots.webp)

One colour — `Polo Shirt - White`: no colour line at all — there is
nothing to choose, so the page picks the colour for the shopper and goes
straight to the sizes (1). Its other colour, sold as its own product
`Polo Shirt - Black`, is one click away under **Other colours** (2; how, in
1.12).

![One colour: nothing to choose, straight to the sizes](assets/merchant-guide/01-45-one-colour.webp)

### 1.2 Add a product — everything on one page

Sidebar **Products** → **Create**. One page opens, **Add product**, with
everything a new garment needs, from top to bottom. Nothing is saved until
you press **Publish** or **Save as draft** at the bottom right.

![Products list, Create](assets/merchant-guide/01-01-products-create.webp)

**Details.** The garment's **Name** (1), its **Price** (2) and, if you like,
a **Description** (3) — fabric, fit, how to wash it. The price is **one
price for every size and colour**: type it once. The web address is made
from the name by itself; two products may share a name.

![Details: name, one price, description](assets/merchant-guide/01-50-add-details.webp)

### 1.3 Where it shows — who it is for, category, tags

**Who it is for** (1) decides the aisle: **Men** shows the product on
/men, **Women** on /women, **Unisex** on both. **Category** (2) puts it in
a tile (chapter 2) — and gives the sizes (1.4). **Tags** (3) are optional
labels such as `new-arrival`: click one to add it, again to take it off
(what each tag does: 1.11). The delivery set-up and the website's sales
channels are filled in for you — there is nothing to choose.

![Who it is for, category, tags](assets/merchant-guide/01-52-add-where.webp)

### 1.4 Colours and sizes

**Colours.** Type a colour and press **Enter** (1); the box empties, ready
for the next one. Each colour gets a **swatch** — the dot shoppers tap:
click the square to pick the colour (2), or paste its code, such as
`#5b5e3a`, into the box beside it (3). A colour with no swatch says so;
the shop then guesses one from the name.

**Sizes** come from the **category's size chart** (4): they are already
ticked. Untick any size this garment does not come in (5). A category with
no size chart offers S to XXL to tick. **Another size** adds one that is
not on the list (e.g. 3XL).

![Colours with swatches, and sizes from the size chart](assets/merchant-guide/01-53-add-colours-sizes.webp)

### 1.5 Photos, stock, and publishing

**Add photos** (1): click, or drag photos onto the box. The box states the
photo rule — JPEG or WebP, tall 2 : 3, under 2 MB (more in 1.10). For each
photo, pick **the colour it shows** (2); a shopper who picks that colour is
taken straight to it. The list holds the colours you added above (1.4);
leave **Every colour** for a photo that is not one colour. The
**description** (3) is written for you from the name and the colour — read
by screen readers and Google Images; change it only if you have a better
one. The first photo is the **Cover** — the one on the product's card in
the shop. **Make cover** (4) moves a photo to the front.

![Photos, each with its colour and description](assets/merchant-guide/01-51-add-photos.webp)

**Stock** — how many of each are on the shelf now. One box for every colour
and size. If they are all the same, type the number once in **Same for
every size and colour** (1) and press **Fill all boxes** (2); then change
any box that differs (3). The total underneath (4) is what the shop will
sell. A size left at 0 shows on the website as sold out, crossed out.
Every size is counted: the shop stops selling it at zero by itself. To
change a count later, use the **Inventory** page (chapter 6) or the
**Sizes and stock** box on the product's page.

![Stock: fill all boxes, then change one](assets/merchant-guide/01-55-add-stock.webp)

**Extra details** (optional): **Fit** and **Fabric weight (GSM)** — the
Fit and GSM rows under the description — and **Cost price**, what one piece
costs you (never shown to shoppers; used only for the profit figure in
Analytics, 1.9). All three can be filled in later on the product page too.

**Complete the look** (optional, 1) — up to two other products shown under
this one; search and click (more in 1.12). Then **Save as draft** (2) — not
on the website yet — or **Publish** (3), on the website within seconds.

![Complete the look, then Save as draft or Publish](assets/merchant-guide/01-56-add-publish.webp)

If something is missing, nothing is saved and the bar says what (1); the
empty boxes are outlined in red.

![What is still needed](assets/merchant-guide/01-57-add-missing.webp)

After saving you land on the product's own page, where everything can be
changed later (1.6 onwards).

### 1.6 Adding a colour afterwards

If the product was created with sizes only, add the colour under
**Options** (type it, press Enter), then give **each existing size** its
colour: in the **Sizes and stock** box, the size's **⋯** (1) → **Edit
size** (2) → **Colour** → pick → **Save**. A new colour also needs new
sizes: **Add size** in the same box, choose the size and the colour,
**Continue**, give it a price, **Save** — then type its stock in the box.
Sizes, then price, then stock: until all three exist the colour shows on
the website crossed out as sold out.

![Colour option](assets/merchant-guide/01-16-colour-option.webp)

![Colour value](assets/merchant-guide/01-17-colour-black.webp)

![The Colours box says the colour has no sizes yet](assets/merchant-guide/01-18-colour-missing.webp)

![A size's menu: Edit size](assets/merchant-guide/01-19-variant-menu.webp)

![Pick the colour](assets/merchant-guide/01-21-variant-colour.webp)

![Save](assets/merchant-guide/01-22-variant-save.webp)

Each size now shows its colour (1). **Add size** (2) adds a new one.

![Colour set, and Add size](assets/merchant-guide/01-23-colour-set.webp)

The **Add or rename a colourway** button in the Colours box opens the same
Options screen.

### 1.7 The colour swatch

Set when you add the product (1.4). To change it later: the **Colours**
box on the product page — pick the colour or type its code (`#1a1a1a`) →
**Save colours**.

![Swatch](assets/merchant-guide/01-24-swatch.webp)

![Swatch saved](assets/merchant-guide/01-25-swatch-saved.webp)

### 1.8 Price — one box for every size

Set when you add the product (1.2). To change it later: at the top of the
**Sizes and stock** box on the product page, type the new price (1) →
**Apply to all** (2). Every size and colour takes it. A size that costs
something else shows its price in orange in the table; its **⋯** offers to
bring it back in line. Sale prices are separate (chapter 3).

![Price for every size](assets/merchant-guide/01-12-price.webp)

### 1.9 Cost price (for profit in Analytics)

What the garment costs you, per piece. Never shown to shoppers; Analytics
uses it to show profit. Leave it empty if you do not know it — empty
means "unknown", never zero.

> **Notice (2026-12-15).** You can now also set the cost price (and the selling price) for many products at once on the **Prices and costs** page: use the **Prices and costs** button at the top of the Products list, or **Add cost prices** on the Analytics Profit box. The cost is copied onto each order when it is placed, so changing a cost later does not change the profit of orders already placed. Profit is worked out only from products that have a cost price. The two screenshots below show the old way and are out of date.

![Cost](assets/merchant-guide/01-26-cost.webp)

![Cost saved](assets/merchant-guide/01-27-cost-saved.webp)

### 1.10 Photos and colours

**The shape of a photo — shoot every product photo tall, at 2 : 3** (for
example 1200 × 1800 pixels; 1365 × 2048 is fine too). That one shape is
what the shop is built around: the product cards and the small pictures
under the main photo show the whole 2 : 3 photo, and the big photo on the
product page is a little shorter (4 : 5 on a phone and on a computer,
square on a tablet), so it trims a thin strip off the top and bottom.
Leave some space above and below the garment so nothing important sits
on those edges. Use the same framing for every colour of a product, so
the photos look like one set when a shopper switches colours. More on
sizes and file types in the photo guide, section 11.7.

**Each photo must be under 2 MB, as JPEG or WebP.** The upload box says so
(1). A bigger photo is refused with its name; drop it into **tinypng.com**
(free), download the smaller copy, and add that instead. PNG is only for
logos and graphics — a PNG photo is several times bigger.

![The upload box states the rule, and names a photo that is too big](assets/merchant-guide/01-28b-media-upload-rules.webp)

Photos added with the product already have their colour (1.5). Photos
added later, on the product page: the **Photographs & image SEO** box — for
each photo, pick which colour it shows (or **Shows every colour**). A shopper who picks that colour is taken
to that photo. The description underneath is read by screen readers and
Google Images; it is pre-written for you.

![Photo colour](assets/merchant-guide/01-28-photo-colour.webp)

![Photo colour saved](assets/merchant-guide/01-29-photo-colour-saved.webp)

### 1.11 Tags

**Organize** box → **⋯ → Edit** → **Tags**: pick an existing tag, or type a
new one and choose **Create "…"**. **Save.** (If the tag already exists,
Create is greyed out — pick it from the list.)

![Create a tag](assets/merchant-guide/01-41-tag-create.webp)

What each tag does on the website:

| Tag            | What it does                                                                                                                                                                                                                         |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `new-arrival`  | A **New** label on the product, and the product is listed on the **New arrivals** page. That page shows **only** tagged products: take the tag off and the product leaves the page. With none tagged, the page shows an empty shelf. |
| `featured`     | A **Featured** label; puts the product on the home page's rail, and first on the shop pages.                                                                                                                                         |
| `bestseller`   | A **Bestseller** label.                                                                                                                                                                                                              |
| A tag you made | Shown as a label on the product.                                                                                                                                                                                                     |

Worked example: a new hoodie arrives — add `new-arrival` and it appears on
New arrivals. A month later, remove the tag and it leaves the page; it is
still in the shop everywhere else.

A photo card has room for two labels, so it shows the two tags added most
recently; the product page shows them all.

### 1.12 Complete the look, Other colours, You may also like

Three sections under the details on every product page.

- **Complete the look** — up to two pieces **you** choose, when you add the
  product (1.5) or later on the product's admin page, **Complete the look** box: type a name in the search box,
  click the product. It saves at once. **Remove** takes one off. With
  nothing picked, the section does not show.
- **Other colours** — turned on by the product names. Steps just below.
- **You may also like** — automatic. Same category, in stock, best seller
  first.

![Complete the look — admin](assets/merchant-guide/01-42-complete-the-look-admin.webp)

![Two pieces picked](assets/merchant-guide/01-42b-complete-the-look-picked.webp)

![On the website](assets/merchant-guide/01-43-complete-the-look-shop.webp)

#### Other colours, step by step

This is for a garment you list **as one product per colour**. There is no
switch to turn on: **the product names are the switch.**

1. Make each colour its own product (1.2), with its own sizes, stock and
   photos.
2. Give every one the **same garment name**, then a space, a dash, a space,
   and the colour:
   - `Solid Summer T-Shirt - Blue`
   - `Solid Summer T-Shirt - White`

   Any garment works the same way: `Polo Shirt - White`,
   `Polo Shirt - Black`.

3. **Give each one its colour** — one **Colour** option with **one**
   colour, when you add it (1.4): type `Blue`. This
   is what puts the product under **Blue** in the shop's colour filter and
   the blue dot on its card. The product page names it — "Color: Blue"
   with its dot — but there is nothing to click: switching colour is what
   the tiles below are for.
4. In **Media**, put the photo you want on the small tile **first**. The
   tile shows each product's first photo.
5. Publish them. Within seconds every one of their pages shows all the
   colours, the one being looked at outlined in gold. Click a tile and the
   shopper is on that colour's page.

![Other colours](assets/merchant-guide/01-44-other-colours.webp)

Which names join the group:

| Title                          | Joins?                                  |
| ------------------------------ | --------------------------------------- |
| `Solid Summer T-Shirt - Green` | Yes                                     |
| `solid summer t-shirt - Green` | Yes — capital letters do not matter     |
| `Solid Summer T-Shirt Green`   | No — there is no dash                   |
| `Solid Summer T-Shirt-Green`   | No — the dash needs a space either side |
| `Solid Summer Tee - Green`     | No — the garment words are different    |

- **A new colour** joins by being named the same way. Nothing else to do.
- **To take a product out**, rename it so the garment words differ.
- **Sold out** — the colour stays, faded and crossed out, so shoppers see
  it exists.
- **Only one product with that name** — the section does not show.
- **Skipped step 3?** The tiles still work, using the colour from the name,
  but the product is missing from the colour filter.

> A garment sold as **one product with several colours** (1.1) shows them
> as colour dots beside the sizes instead. Use one way or the other for a
> garment, not both.

### 1.13 The rest of the product page's boxes

- **What this garment's page claims** — this product's own rating and
  customer count; empty uses the shop's (chapter 9).

  ![Claims](assets/merchant-guide/01-14-claims.webp)

  ![Claims saved](assets/merchant-guide/01-15-claims-saved.webp)

- **SEO** — the title and text Google and WhatsApp previews show. Leave
  empty to use the product's own.

  ![SEO](assets/merchant-guide/01-30-seo.webp)

- **Size chart** — comes from the category; pick another only for an
  exception.

  ![Size chart missing](assets/merchant-guide/01-31-size-chart-missing.webp)

  ![Size chart from the category](assets/merchant-guide/01-36-size-chart-inherited.webp)

- **Fit and weight** — the Fit and GSM rows under the description.

  ![Fit and weight](assets/merchant-guide/01-32-fit-weight.webp)

  ![Saved](assets/merchant-guide/01-33-fit-weight-saved.webp)

- **Material** — in the product's main edit form (**⋯ → Edit**).

  ![Edit menu](assets/merchant-guide/01-34-edit-menu.webp)

  ![Material](assets/merchant-guide/01-35-material.webp)

### 1.14 Publish

**Publish** on the Add product page puts it on the website at once (1.5).
A product saved as a draft is published later from its page: top of the
product, **⋯ → Edit** → **Status: Published** → **Save**. The product is on
the website within seconds.

![Status](assets/merchant-guide/01-37-publish-status.webp)

![Save](assets/merchant-guide/01-38-publish-save.webp)

![Published](assets/merchant-guide/01-39-published.webp)

![On the website](assets/merchant-guide/01-40-storefront-product.webp)

**Not showing?** In order: it is Draft; every size is out of stock (it
shows, but crossed out).

---

## 2. Categories

**When:** a new kind of garment (Hoodies, Jackets) needs its own tile on
/men and /women.\
**Who:** Admin and above. Staff can put products into existing categories
from the product, but not create or change categories.

**The one thing to understand first:** you never choose "men" or "women" on
the category. A category appears on **/men** as soon as it holds at least
one product whose **Type** is `men` or `unisex`, and on **/women** when it
holds a `women` or `unisex` product. A category with both shows on both
pages. Example: Polos holds one `men` product, so it shows on /men only;
Sweaters holds all three types, so it shows on both.

### 2.1 Create the category

1. Sidebar **Products → Categories** → **Create**.
2. **Title** — the name on the tile, e.g. `Hoodies`. Leave **Handle**
   empty (Medusa makes `hoodies`; it is only the end of the web address —
   the tile links to `/men/hoodies` and `/women/hoodies`).
3. **Description** — the short line under the name on the tile. **Status**
   `Active`, **Visibility** `Public` are already chosen.
4. **Continue** → **Organize Ranking**: drag it to its place in the list →
   **Save**.

![Categories](assets/merchant-guide/02-01-categories.webp)

![Details](assets/merchant-guide/02-02-category-details.webp)

![Ranking](assets/merchant-guide/02-03-category-ranking.webp)

![Created](assets/merchant-guide/02-04-category-created.webp)

### 2.2 Put products in it

On the category's page, **Products** box → **Add** → tick the products →
save. (Or from each product: **Organize → ⋯ → Edit → Categories**.) Each
product must also be Published, in the TuneWear Storefront channel, and
have the right Type.

![Add products](assets/merchant-guide/02-05-category-add-product.webp)

![Has a product](assets/merchant-guide/02-06-category-has-product.webp)

### 2.3 The tile photo

**Tile photograph** box → **Upload photo** (up to 8 MB). Your upload always
wins over the photo the site came with. The tile is close to square (a bit
taller on phones, a bit wider on computers), so upload a photo about
**1200 × 1200** with the person in the middle and their head well below
the top edge. There is no focal-point setting here, so what you see in
the middle is what stays. See the photo guide, section 11.7.

![Tile photo](assets/merchant-guide/02-10-tile-photo.webp)

![Saved](assets/merchant-guide/02-11-tile-photo-saved.webp)

![On /men](assets/merchant-guide/02-14-men-tile.webp)

### 2.4 The category's size chart and search text

**Default size chart** — every product in the category shows this chart
unless the product picks another (1.13). **SEO** — the Google title and
text for the category page.

![Size chart](assets/merchant-guide/02-07-category-size-chart.webp)

![Save](assets/merchant-guide/02-08-category-size-chart-save.webp)

![Saved](assets/merchant-guide/02-09-category-size-chart-saved.webp)

![SEO](assets/merchant-guide/02-12-category-seo.webp)

![Saved](assets/merchant-guide/02-13-category-seo-saved.webp)

### 2.5 Size charts themselves

Sidebar **Size charts** → **Create**: a title, the unit, the measurement
columns (Chest, Length…) and one row per size. A category then uses it
(2.4).

**The website's Size guide page shows these charts by itself** — one card
per chart, named after the categories that use it (for example
"Sweaters · Cardigans"), with every size. Change a chart here, or give a
category a different one, and the Size guide and the product pages change
together within seconds. There is nothing to copy into Payload; the words
above the charts are edited in Payload → **Size guide** (11.5).

> **Notice (M52, 2026-12-15).** Payload was removed; the words above the charts are now edited in the page editor (**Pages**).

![Size charts](assets/merchant-guide/03-01-size-charts-page.webp)

![New chart](assets/merchant-guide/03-02-new-chart.webp)

![Created](assets/merchant-guide/03-03-chart-created.webp)

**A tile not showing?** In order: the category has no products; none of
them has Type `men`/`unisex` (or `women`/`unisex`); they are Draft or not
in the TuneWear Storefront channel; the category is Inactive or Internal.

---

## 3. Prices and sales

### 3.1 The base price

What a garment normally costs: the product's **Price** box (1.8). Staff and
above.

### 3.2 Price lists — sales, and special prices

**When:** a sale ("Eid sale — 20% off the logo tee"), or a special price
for a group of customers (wholesale).\
**Who:** Admin and above.

> For a plain "percent off" sale, use **Sale campaigns** (3.4) instead: it needs no
> prices typed.

A **price list** holds different prices for some products. While it is
active, the shop shows those prices — a sale price shows the normal price
struck through beside it, and the gold `-N%` badge on the photo.

| Setting                      | What it means                                                                                         |
| ---------------------------- | ----------------------------------------------------------------------------------------------------- |
| **Type: Sale**               | A temporary lower price. The shop shows it as a sale (struck-through price, `-N%`).                   |
| **Type: Override**           | A different price with no "sale" look — for a customer group, e.g. wholesale buyers.                  |
| **Status**                   | Active = in use (within its dates). Draft = switched off.                                             |
| **Start date / Expiry date** | Optional. The list switches itself on and off at those times — a scheduled sale.                      |
| **Customer availability**    | Optional. Only customers in the chosen **customer groups** get these prices (they must be logged in). |

#### Create one

Sidebar **Price Lists** → **Create**.

![Price lists](assets/merchant-guide/03-01-price-lists.webp)

1. **Details:** type, title, status, and optionally dates and customer
   groups.

   ![Details](assets/merchant-guide/03-02-price-list-details.webp)

   ![Dates](assets/merchant-guide/03-03-price-list-dates.webp)

   ![Customer groups](assets/merchant-guide/03-09-price-list-groups.webp)

2. **Products:** tick the products the list covers — one, several, or all
   of a category (search, then tick).

   ![Products](assets/merchant-guide/03-04-price-list-products.webp)

3. **Prices:** type the price for each size in the **Price BDT** column.
   Tip: type it in the first row, then drag the cell's corner down to copy
   it to every size.

   ![Prices](assets/merchant-guide/03-05-price-list-prices.webp)

4. **Save.**

#### Make the shop show it — Publish changes

> **Out of date (2026-12-12):** Price Lists and its Publish changes button are gone from the admin (M53a, ADR-160). Sales are made on **Sale campaigns** and reach the shop by themselves. This section is rewritten in the user-docs overhaul.

**Price lists are the one change that does not reach the shop by itself.**
After creating, editing or ending a price list, press **Publish changes**
on the Price Lists page. Worked example: a sale price of ৳990 on the logo
tee — before Publish changes the shop still shows ৳1,290; after, it shows
~~৳1,290~~ **৳990 −23%**.

![Publish changes](assets/merchant-guide/03-06-publish-changes.webp)

![Done](assets/merchant-guide/03-07-publish-toast.webp)

![On the shop](assets/merchant-guide/03-08-sale-price-live.webp)

#### Where a sale shows on the website

Once published, every product in an active **Sale** list:

- shows the sale price, the normal price struck through, and the gold
  `-N%` badge — on its photo card and on its product page;
- is listed in the **Best deals for you** row on the **Sale** page (and the
  best-deals row in the home page's sale section);
- is found by the **On sale** tick, the first box in the filter on every
  shop page — The Collection, Men, Women, each category, New arrivals.

**View all** beside the Sale page's row opens **The Collection** with **On sale**
already ticked: every product on sale, ready to narrow by size, colour or
price.

You never pick the Sale page's products by hand — the price lists decide
them. An **Override** list has no sale look (3.2), so its products are not
listed there.

#### The sale numbers come from the prices — and the Sale disappears by itself

You do not type the sale percent anywhere. The shop works it out from the
real prices of the products that are on sale:

- The gold tag and the big line on the Sale masthead say **Up to 26% off**
  when the discounts differ (26% is the deepest one), and **Flat 20% off**
  when every product on sale has the same percent. Change a price list,
  press **Publish changes**, and the numbers follow.
- On the home page the masthead's gold button is **Shop the sale**; on the
  Sale page it is **See all deals**, which opens **The Collection** with
  **On sale** ticked. **Shop men** and **Shop women** sit beside it.
- **When no product is discounted** (no active price list, or every one has
  ended or is a Draft), the Sale link leaves the menu, the footer and the
  search shortcuts, and the Sale card, masthead, deals row and offer strip
  leave the home page. The Sale address still opens, with a friendly "No sale
  right now" page that points to New arrivals and The Collection; search
  engines are told to ignore it until a sale returns. Nothing to switch off
  or on. **Timing:** press **Publish changes** and it happens within seconds.
  A **Sale campaign** (3.4) that starts or ends **by its own dates** flips
  on the shop within about a minute, with nothing to press. A **hand-made
  price list** (3.2) with start or end dates is only picked up by the website
  within about an hour (the shop refreshes its prices hourly), so the Sale link
  can stay up for up to an hour after such a sale ended, and a scheduled one can
  take up to an hour to appear; press **Publish changes** at the start or end
  time to make it exact.
- **The countdown** counts down to the **end of the sale itself**: the latest
  end date among the sales running now (a Sale campaign's **Ends**, or a price
  list's expiry date). It appears when **Pages → Sale → Prepaid offer strip**
  has **Show the countdown** ticked **and** the sale has an end date still
  ahead. If any running sale has no end date, or nothing is on sale, there is
  no countdown. The old "end date" box in Pages → Sale is no longer used.
  When the end passes the countdown removes itself from the page.
- **The Collection** (every product on one page) is in the main menu as
  **Shop**, on the computer and in the phone menu.

#### Change, extend, end, or delete a sale

Open the list:

![A price list](assets/merchant-guide/03-10-price-list-page.webp)

- **Edit prices** (3): the same grid — change any price, **Save**.
- **Add products** (2): add more products to the sale.
- **End it now or change its dates**: **Configuration** (4) → **⋯ → Edit** →
  set the expiry date to now (or move it later to extend) → **Save**.

  ![Configuration](assets/merchant-guide/03-12-configuration-menu.webp)

  ![Dates](assets/merchant-guide/03-13-configuration-dates.webp)

- **Pause it**: ⋯ (1) → **Edit** → Status **Draft**.
- **Delete it**: ⋯ (1) → **Delete**. Prices go back to normal.

  ![Menu](assets/merchant-guide/03-11-price-list-menu.webp)

After any of these, press **Publish changes**.

### 3.3 Which price wins

- **Sale:** the shopper pays the lower of the normal price and the sale
  price. A sale can never make something dearer.
- **Override:** for the customers it covers, it simply replaces the normal
  price — even if it is higher. Use it deliberately (a wholesale price).
- Two sales on the same product: the lower one wins.

### 3.4 Sale campaigns — a percent off, in one form

**When:** "20% off all the Sweaters this weekend", "Eid sale: 15% off
everything until Friday".\
**Who:** Admin and above. Staff see a message and cannot start sales.\
**Where:** the **Sale campaigns** item in the left menu.

This is the quick way to run a sale. You do not type prices: you say how much
off and for which products, check the preview, and press one button. (3.2 is
still there for special cases, like a wholesale price list.)

> Screenshots for this section are **to reshoot**: the page is new.

#### Start a sale

1. Open **Sale campaigns** in the left menu.
2. **Name**: only you see it ("Eid sale").
3. **Percent off**: a whole number from 1 to 90. Prices are rounded to the
   nearest whole taka.
4. **Applies to**, pick one:
   - **Everything in the shop**
   - **One category**, then choose the category
   - **Men** or **Women**, which includes unisex pieces because they show on
     both pages
   - **Picked products**: search by name and press **Add**
5. **Starts** and **Ends** are both optional. Empty start: the sale begins as
   soon as you press the button. Empty end: it runs until you end it. Press
   **Clear** to empty one.
6. Read the **Preview**: each product, its normal price, its sale price and
   the percent off, and above it how many products and sizes will be on sale.
   Sizes that are left out are explained (for example, a size that already has
   a lower price from another sale).
7. Press **Start this sale**, or **Schedule this sale** when you chose a start
   time in the future. A box repeats what will happen; confirm it.

The shop shows the sale within a minute of its start time. You do not press
anything else, and you do not need **Publish changes**.

#### Your sales

The table lists every sale, newest first:

| Status        | What it means                       | What you can do          |
| ------------- | ----------------------------------- | ------------------------ |
| **Scheduled** | Starts later; shoppers see nothing  | **Change** or **Cancel** |
| **Live**      | On the shop now                     | **End this sale now**    |
| **Ended**     | Finished; kept so you can look back | Nothing: it is history   |

**End this sale now** asks you to confirm and then puts prices back to normal
on the shop within a minute.

#### Good to know

- Two sales cannot run at the same time on the same product. If you try, the
  page says which sale is in the way: end or cancel that one first, or pick
  other products or dates.
- A sale made by hand in **Price lists** (3.2) keeps working. If it already has
  a lower price for a size, the shop charges the lower price, and the preview
  says that size is left out.
- **Sale prices are fixed when you start or schedule the sale.** If you change
  a product's normal price during the sale, the sale price does not move, so
  the discount gets deeper or shallower. A size or product you add later is not
  in the sale. To include them, end the sale and start a new one.
- Each sale you make here also appears in **Price Lists**. Look, but do not
  edit it there: change, end or cancel it from **Sale campaigns**, or the page
  and the shop can disagree.
- The countdown on the Sale page counts to the end date of the sale (3.2).
- If the shop could not be told about a start or an end (for example the
  website was restarting), the page tries again every minute until it works.

---

## 4. Discount codes and offers (promotions)

**When:** a code you hand out ("`EID20` for 20% off"), or an offer that
applies by itself ("free delivery", "buy 2 get 1").\
**Who:** Admin and above.

Shoppers type codes in the **Discount code** box in the checkout summary.
One code per order: a second code replaces the first. The discount shows
as its own line at checkout, on the confirmation page and on the
customer's order page.

![A code applied at checkout](assets/merchant-guide/04-13-checkout-code.webp)

If a code is refused, the box says why: **"That code isn't valid"** (no
such code, or it is switched off), **"This code can't be used on this
bag"** (its conditions are not met), or **"Choose your district first"**
(a free-delivery code, before a district is chosen).

### 4.1 The six kinds

Sidebar **Promotions → Create** → choose the kind → **Continue**.

![Promotions](assets/merchant-guide/04-01-promotions.webp)

![Kinds](assets/merchant-guide/04-02-promo-type.webp)

| Kind                       | Example                                             |
| -------------------------- | --------------------------------------------------- |
| **Amount off products**    | ৳200 off the logo tee                               |
| **Amount off order**       | ৳300 off any order                                  |
| **Percentage off product** | 20% off everything in Sweaters                      |
| **Percentage off order**   | 10% off the whole order (`TUNE10`)                  |
| **Buy X Get Y**            | Buy 2 T-shirts, get 1 free                          |
| **Free shipping**          | Free delivery (`FREESHIP`), for everyone or a group |

### 4.2 The settings every kind shares

![Method and status](assets/merchant-guide/04-06-method-status.webp)

- **Method — Promotion code** (1): shoppers must type the code. **Automatic**
  (2): applies by itself to every bag that qualifies — no code.
- **Status — Active** (3) to use it now; **Draft** keeps it switched off.
- **Code** — what shoppers type, e.g. `EID20` (capitals; shoppers can type
  it in any case).
- **Who can use this code?** — leave empty for everyone, or **Add
  condition** → **Customer group** to limit it (e.g. VIP customers).
- **Usage Limit** — how many times it can be used across all orders, e.g.
  100 for "first 100 orders". Empty = unlimited.

### 4.3 Value, and which items

![Value and allocation](assets/merchant-guide/04-07-value-allocation.webp)

- **Promotion Value** (1) — the percentage or the amount.
- **Maximum Quantity** — how many pieces in one bag get the discount.
- **Allocation** (2) — **Each**: every matching piece is discounted;
  **Once**: only up to the maximum quantity.
- **What items will the promotion be applied to?** — **Add condition** →
  **Select Attribute** (1) → Product, Category, Type or Tag → the values.
  "20% off Sweaters" = Category **In** Sweaters.

![Item conditions](assets/merchant-guide/04-08-item-conditions.webp)

### 4.4 Amount off — pick Taka

For **Amount off order**, the **Currency Code** (1) condition starts empty
and the amount box shows **USD $**. Choose **BDT** in the currency
condition, then type the amount in Taka (2). Without BDT the code does
nothing on a Taka order.

![Currency](assets/merchant-guide/04-09-currency.webp)

### 4.5 Buy X Get Y

"What needs to be in the cart to unlock the promotion?" — the minimum
quantity and the product(s) that must be bought. "What items will the
promotion be applied to?" — the free (or discounted) piece(s).

![Buy X Get Y](assets/merchant-guide/04-10-buy-x-get-y.webp)

### 4.6 Free delivery

Choose **Free shipping**. Leave "What shipping methods…" empty for every
delivery, or limit it to one delivery type (e.g. Inside Dhaka). Make it
**Automatic** for "free delivery for everyone this week", or give it a
code. The shopper sees the delivery charge and then a Discount line taking
it off, as soon as they pick their district.

> **Not possible here: "free delivery over ৳3,000".** Medusa's conditions
> are customer group, region, country, sales channel and currency — there
> is no minimum order amount. A minimum-spend offer needs a developer.

![Free shipping](assets/merchant-guide/04-11-free-shipping.webp)

### 4.7 Dates and budgets — campaigns

The last step, **Campaign**, groups promotions with a **start and end
date** and a **budget** (a total number of uses, or a total amount of
discount). When the end date passes or the budget runs out, the promotion
stops by itself. Choose **Without campaign** for an open-ended code.

![Campaign](assets/merchant-guide/04-04-promo-campaign.webp)

![Created](assets/merchant-guide/04-05-promo-created.webp)

![Details](assets/merchant-guide/04-03-promo-details.webp)

### 4.8 Pause, change or delete

Open the promotion → **⋯** → **Edit** (set Status to **Draft** to pause it,
or change the value) or **Delete**.

![Promotion menu](assets/merchant-guide/04-12-promotion-page.webp)

---

## 5. Delivery charges

**When:** the courier's rate changes, or you want a different charge
inside or outside Dhaka.\
**Who:** Admin and above.

Checkout charges by district:

| Delivery          | For                         | Staging price |
| ----------------- | --------------------------- | ------------- |
| **Inside Dhaka**  | the **Dhaka district** only | ৳60           |
| **Outside Dhaka** | every other district        | ৳160          |

The shopper sees the charge the moment they pick their district, and the
order is charged exactly that. Change a price here and checkout shows the
new one straight away — no code, no deploy. The website's **Shipping**
page lists the same deliveries and prices, read from here, so it changes
too within a few seconds; there is nothing to edit in Payload.

> **Notice (M52, 2026-12-15).** Payload was removed; the Shipping page's words are now edited in the page editor (**Pages**).

> **Only change prices — never add or delete a delivery.** Checkout picks
> the delivery by a hidden setting, not by its name, so a second delivery
> can be charged instead of the real one: a leftover "Test" delivery
> charged ৳180 instead of ৳60. To try a new price, change the real
> delivery (5.1).

### 5.1 Change a delivery charge

1. **Settings** (bottom of the sidebar) → **Locations & Shipping** (1) →
   **Dhaka Warehouse** (2).

   ![Locations](assets/merchant-guide/04b-01-locations.webp)

2. Under **Shipping options**, the **⋯** (1) beside the delivery to change.

   ![Shipping options](assets/merchant-guide/04b-02-option-menu.webp)

3. **Edit prices** (1).

   ![Edit prices](assets/merchant-guide/04b-03-edit-prices.webp)

4. Click the price (1), type the new amount, **Save** (2).

   ![Price](assets/merchant-guide/04b-04-price-grid.webp)

   ![Saved](assets/merchant-guide/04b-05-saved.webp)

> **Free delivery is a promotion** (4.6), not a ৳0 price here — a ৳0
> price would make delivery free for everyone, always.

### 5.2 Shipping profiles — you do not need one

Inside and outside Dhaka are **not** shipping profiles; they are the
deliveries above. Every product uses the one **Default Shipping Profile**,
and every delivery belongs to it. Do not create another profile: a product
moved to a profile with no delivery cannot be ordered at all — checkout
has nothing to charge it.

### 5.3 A delivery is missing

If **Inside Dhaka** or **Outside Dhaka** is no longer in the list, do not
create a new one — tell your developer. A new delivery needs a hidden
setting the admin cannot show clearly, and a wrong one charges the wrong
price at checkout.

---

## 6. Inventory (stock)

**When:** new stock arrives, a count is wrong, a size sells out.\
**Who:** Staff and above.

### 6.1 The Inventory page

Sidebar **Inventory** (1). One table: a row for every garment and colour, a
column for every size, and in each a box with the number **in stock**.
Find one by name, or narrow the list by **Category**, **Type** or **Tag**
(2); **Clear filters** shows everything again. **Running low** (3 or
fewer left) and **Sold out** (3) show only those. These always look through
every product, not just the page on screen; 20 products show per page, with
**Next** and **Prev** at the bottom.

Under each box (4): **in orders** — pieces already sold but not yet shipped
— and how many are **left** to sell. The website sells only what is left.
Worked example: Cable Knit Turtleneck, size L — 45 in stock, 6 in
orders, 39 left.

![The Inventory page](assets/merchant-guide/05-10-stock-page.webp)

### 6.2 Changing a count

Type the new number **in stock** in the box (1) — not what is left;
the shop takes the orders off by itself. Then, under the table (2):
**Save** puts it on the website; **Undo** puts the boxes back. Change as
many boxes as you like, then Save once. A box cannot go below what is in
orders: those pieces are already sold.

![Change a count, then Save](assets/merchant-guide/05-11-stock-save.webp)

The same boxes are on each product's own page, in the **Sizes and stock**
box (1), next to each size's photo, SKU and price.

![Sizes and stock on the product page](assets/merchant-guide/05-12-product-stock.webp)

Every size is always counted: when it reaches 0 the website shows it
crossed out as sold out, and nobody can buy it.

### 6.3 When stock really goes down

1. **Order placed** → the pieces are **reserved**. In stock stays the same;
   available drops at once, so nobody else can buy the last one.
2. **Order fulfilled** (packed, chapter 7) → in stock goes down and the
   reservation disappears. Available does not change again.
3. **Order cancelled before fulfilling** → the reservation is released and
   the piece is available again.

---

## 7. Orders

**Who:** Staff and above — except **Capture payment** and **Refund**, which
need Admin (7.6).

### 7.1 What the shopper sees

At checkout the shopper picks **Cash on Delivery** or **Online Payment**
(card, bKash, Nagad through SSLCommerz):

![Checkout](assets/merchant-guide/06-01-checkout-cod.webp)

After placing an order the shopper gets this page, with an order reference
like **TW-Q2NG7A**. That is what they will quote on WhatsApp.

![Order confirmed](assets/merchant-guide/06-02-order-confirmed.webp)

### 7.2 Finding an order

Sidebar **Orders**. Paste the shopper's `TW-…` reference — or their phone
number — into the search box to find it. The list shows each order's
customer by **name** and their **Phone**.

To show or hide columns, press the **sliders** button above the list:
**Search columns** at the top of that menu finds one by name.

![Orders](assets/merchant-guide/06-03-orders-list.webp)

![Search by reference](assets/merchant-guide/06-04-orders-search-reference.webp)

### 7.3 From placed to done — the four steps

| Step                  | What it means                                              | What happens to stock and money |
| --------------------- | ---------------------------------------------------------- | ------------------------------- |
| **Fulfill**           | You picked and packed the items — "ready for the courier". | Stock goes down for real (6.3). |
| **Mark as shipped**   | Handed to the courier. Say which courier, and its link.    | —                               |
| **Mark as delivered** | The customer has it.                                       | —                               |
| **Capture payment**   | For Cash on Delivery: the rider handed over the cash.      | The order counts as paid.       |

**Fulfill** — order page → **⋯** → **Fulfill items**. The number beside
each item is **how many of it go in this package** (not stock) — send
part of an order now and the rest later if one piece is late. It also
shows which location the stock leaves from.

![Fulfill](assets/merchant-guide/06-05-fulfill-menu.webp)

![Fulfill form](assets/merchant-guide/06-06-fulfill-form.webp)

![Fulfilled](assets/merchant-guide/06-07-fulfilled.webp)

**Mark as shipped** → the two boxes are already open:

- **Courier provider** — pick the courier from the list (Pathao,
  Steadfast, RedX…). Not there? Pick **Other courier** and type its name
  in the box that appears.
- **Tracking URL** — paste the parcel's tracking link from the courier's
  app or website (it starts `https://`).

**Save.** On the order page the courier's name then appears under
**Tracking**, as a link to that parcel. Leave both boxes empty and the
order is still marked shipped, just without a courier.

![Mark as shipped](assets/merchant-guide/06-08-mark-shipped.webp)

![Tracking](assets/merchant-guide/06-09-tracking.webp)

![Shipped](assets/merchant-guide/06-10-shipped.webp)

**Mark as delivered.**

![Mark as delivered](assets/merchant-guide/06-11-mark-delivered.webp)

![Confirm](assets/merchant-guide/06-12-delivered-confirm.webp)

**Capture payment** — for Cash on Delivery, once the cash is in. Online
payments (SSLCommerz: card, bKash, Nagad) are captured already.

![Capture](assets/merchant-guide/06-13-capture.webp)

![Confirm](assets/merchant-guide/06-14-capture-confirm.webp)

![Done](assets/merchant-guide/06-15-order-complete.webp)

**Printing an invoice.** On any order, at the top of the **Summary** box,
beside the **⋯** menu, there are two buttons:

| Button                    | For                                                               |
| ------------------------- | ----------------------------------------------------------------- |
| **Print invoice (A4)**    | A normal printer. One A4 page (more for a very long order).       |
| **Print receipt (80 mm)** | A small receipt printer (80 mm paper roll). A narrow paper strip. |

Each opens the invoice in a new tab; press **Print** there (or `Ctrl+P`).
Use the button that matches your printer — an A4 invoice sent to a receipt
printer comes out tiny.

The invoice shows the shop's phone, email and address exactly as they are
on the website's **Contact** page — change them there (11.4) and every
invoice follows. Its number is the order reference the customer saw
(`TW-…`). It always shows the order as it is now, so print again after a
change. There are no pictures on it, on purpose.

Under each item, the order page now says which size (and colour) was
ordered — **Size: S** — rather than a bare "S".

### 7.4 DM orders — Draft orders

**When:** someone orders on Instagram, Facebook or WhatsApp. Type the order
in so stock, sales and Analytics include it.

Sidebar **Orders → Drafts** (1) → **Create** (2). The list shows each draft's
customer, phone, where it came from and its total.

![Draft orders](assets/merchant-guide/06-16-drafts.webp)

1. **Order came from** (1): **Facebook DM**, **Insta DM** or the website.
   Then the **Customer** (2) if they have bought before, or just their
   **Email**. Then the **delivery address** (3): name, address, area /
   thana, **District** and **Phone**. The phone is needed: every order gets
   a call before packing. Bangladesh and the billing address are filled in
   for you. **Save** (4).

   ![Draft form](assets/merchant-guide/06-17-draft-form.webp)

   Choosing a customer (1) fills in their name, address, district and
   phone (2) by itself — from their saved address, or else their last
   order. A note at the top says where it came from. Check it with the
   customer and change anything that is different before you save.

   ![The customer's details filled in](assets/merchant-guide/06-17b-draft-customer-filled.webp)

2. **Items** → **Edit** → **+** → **Add items** → pick the size → **Save**.

   ![Edit items](assets/merchant-guide/06-18-draft-edit-items.webp)

   ![Plus](assets/merchant-guide/06-19-draft-add-plus.webp)

   ![Add items](assets/merchant-guide/06-20-draft-add-items.webp)

   ![Pick size](assets/merchant-guide/06-21-draft-pick-variant.webp)

   ![Save](assets/merchant-guide/06-22-draft-items-save.webp)

3. **Delivery** → **Add delivery charge** (1).

   ![Add delivery charge](assets/merchant-guide/06-23-draft-add-shipping.webp)

   Pick **Inside Dhaka** or **Outside Dhaka** (1) — Inside Dhaka for the
   Dhaka district. **Different amount** (2) only if this order's delivery
   costs something else. **Add** (3).

   ![Delivery charge](assets/merchant-guide/06-24-draft-shipping-option.webp)

   Then **Save** (1) on the Delivery page.

   ![Save](assets/merchant-guide/06-26-draft-shipping-save.webp)

4. **Convert to order** → confirm. It is now a normal order (7.3).

   ![Convert](assets/merchant-guide/06-27-draft-convert.webp)

   ![Confirm](assets/merchant-guide/06-28-draft-convert-confirm.webp)

   ![Converted](assets/merchant-guide/06-29-draft-converted.webp)

### 7.5 Orders in a customer's account

An order placed while the customer is **logged in** appears in their
account (/account and /account/orders). An order placed **as a guest**
stays a guest order — it does not move into an account later, even with
the same email. At checkout a logged-in customer's email is locked to
their account's.

### 7.6 When a new order arrives — what to do, in order

**When:** every new order, from the first look to a refund if it comes
back. The pictures follow one demo order (#20) the whole way through.

**Who:** Staff and above for 7.6.1–7.6.6. **Capture payment** (7.6.4) and
**Refund** (7.6.7) need **Admin** — a Staff login does not have permission
for either. Ask an Admin, or your developer if Staff should be allowed.

| Step  | What                              | Every order?            |
| ----- | --------------------------------- | ----------------------- |
| 7.6.1 | Open the newest order             | Yes                     |
| 7.6.2 | See how it was paid               | Yes                     |
| 7.6.3 | Call first (no system check now)  | Yes                     |
| 7.6.4 | Pack, ship, deliver, take payment | Yes                     |
| 7.6.5 | Cancel                            | Only if it is not going |
| 7.6.6 | A customer sends something back   | Only for a return       |
| 7.6.7 | Give the money back               | Only for a refund       |
| 7.6.8 | The reason lists                  | Rarely                  |

#### 7.6.1 Open the newest order

**The shop does not email or text you about new orders yet.** Open
**Orders** at least every morning and evening.

1. Sidebar **Orders** (1).
2. The list checks for new orders every 2 minutes while it is open, and
   again whenever you come back to it. **Refresh** (2) checks straight
   away.
3. The newest order is always at the top (3). Click anywhere on its row to
   open it.

![Newest order at the top](assets/merchant-guide/06-30-new-order-list.webp)

#### 7.6.2 See how it was paid

On the order page, scroll to the **Payments** box and read the label at
its top right (1):

![Payment label](assets/merchant-guide/06-31-payment-authorized.webp)

| Label shows            | Means                                                                    |
| ---------------------- | ------------------------------------------------------------------------ |
| **Authorized**         | Cash on Delivery. Nothing paid yet — the rider collects it.              |
| **Captured**           | Paid: online (card, bKash, Nagad), or COD after you captured it (7.6.4). |
| **Partially refunded** | Some of the money was given back (7.6.7).                                |
| **Canceled**           | The order was cancelled (7.6.5).                                         |

An online order only appears here **after** SSLCommerz has confirmed the
money, so an online order you can see is a paid one.

#### 7.6.3 Call the customer first: the fraud / fake order check

> **Notice (2026-12-15).** The fake order check is removed. There is no **Fraud / fake order check** column on the Orders list and no such box on the order page any more, so the table, the box and the buttons below no longer exist (**Suspicious**, **Verified**, **Customer confirmed**, **No answer**). Calling the customer before you pack the order is still a good habit, but you do it by hand now and nothing records it. This section is being rewritten.

**Every order gets a phone call before it is packed.** A fake order is one
nobody meant to receive: a made-up address, a prank, or someone who will
refuse the parcel at the door. Each one costs two courier trips and keeps
the pieces off sale. The shop helps you spot them. It never cancels
anything by itself: you decide.

**On the Orders list,** the **Fraud / fake order check** column shows each
order's state:

| Shows           | Means                                                      |
| --------------- | ---------------------------------------------------------- |
| **Suspicious**  | Not called yet, and something looks wrong. Call carefully. |
| **Unverified**  | Not called yet. Nothing looks wrong.                       |
| **No answer**   | Someone called and nobody answered. Call again.            |
| **Verified**    | The customer confirmed on the phone. Safe to pack.         |
| **Paid online** | Already paid online. A call is up to you.                  |
| **—**           | An older order, from before this check existed.            |

**On the order page,** the **Fraud / fake order check** box (right-hand
side) shows:

- **Why it looks suspicious**, in plain words. For example: "This number
  had 2 orders cancelled or returned before (#21, #20)", "Another order
  from this number within a day (#24)", or "The address looks incomplete".
- **This number at TuneWear**: how many earlier orders were delivered,
  cancelled or returned. Click an order number to open it.

**What to do:**

1. In the **Customer** box, the second line under **Contact** is the
   phone number (1). The copy button beside it copies it.
2. Ring it and confirm the **size**, the **address**, and that they still
   want it. If the box says **Suspicious** and you are not sure, ask for
   the delivery charge by bKash before you send it.
3. Record what happened in the **Fraud / fake order check** box:
   - They said yes: click **Customer confirmed**. The order shows
     **Verified**.
   - Nobody answered: click **No answer**, and try again later. The box
     counts the tries.
   - Clicked by mistake: **Undo** puts it back.
4. Pack only **Verified** orders. If the order is fake, cancel it (7.6.5)
   so the pieces go back on sale. The next order from that number will
   then show **Suspicious**.

![Customer phone](assets/merchant-guide/06-32-customer-phone.webp)

#### 7.6.4 Pack, ship, deliver, take payment

These four steps are in 7.3, with a picture for every click:

1. **Fulfill** — **Unfulfilled Items** box → **⋯** → **Fulfill items** →
   check the numbers → confirm. Stock goes down now.
2. **Mark as shipped** — pick the courier, paste its tracking link →
   **Save**.
3. **Mark as delivered** — when the courier says it arrived → confirm.
4. **Capture payment** (Cash on Delivery only, **Admin**) — once the
   courier hands you the cash: **Payments** box → **Capture payment** →
   **Continue**. Online orders were captured already; skip this.

When all four are done the order shows **Captured** and **Delivered**.

#### 7.6.5 Cancel an order

**When:** the customer changed their mind before it was packed, the phone
never answers, or it is a fake order. **Do it before Fulfill** — the
pieces go back on sale at once (6.3).

1. Top box of the order → **⋯** (1) → **Cancel** (2).

   ![Cancel](assets/merchant-guide/06-33-cancel-menu.webp)

2. Read the message, then **Continue** (1). This cannot be undone.

   ![Confirm cancel](assets/merchant-guide/06-34-cancel-confirm.webp)

3. The order now shows **Canceled** (1).

   ![Cancelled](assets/merchant-guide/06-35-cancelled.webp)

**Already fulfilled?** Cancel refuses. If it has **not** left the shop:
cancel the fulfilment first (**Fulfillment** box → **⋯** → **Cancel**),
then cancel the order. If it already went to the courier, it is a return
(7.6.6) once it comes back.

**Paid online and cancelled?** Give the money back too (7.6.7), with the
reason **Cancelled order**.

#### 7.6.6 A customer sends something back (a return)

**When:** a delivered piece comes back — wrong size, damaged, not as
pictured. Worked example: the customer returns the **Cable Knit Button
Cardigan** from order #20 because it is too small, and keeps the sweater.

The order must be **Delivered**. Do the return when the parcel is in your
hands, so what you type matches what came back.

1. **Summary** box → **⋯** (1) → **Create Return** (2).

   ![Create Return](assets/merchant-guide/06-36-return-menu.webp)

2. **Add items** (1).

   ![Add items](assets/merchant-guide/06-37-return-add-items.webp)

3. Tick the piece that came back (1) → **Save** (2). Tick only what
   actually came back; the sweater stays unticked.

   ![Pick the item](assets/merchant-guide/06-38-return-pick-item.webp)

4. On the item, **⋯** (1) → **Add Reason** (2).

   ![Add reason](assets/merchant-guide/06-39-return-add-reason.webp)

5. Open the **Reason** box and pick why it came back (1). The list is
   already filled in (7.6.8); here, **Wrong size / doesn't fit**.

   ![Reason list](assets/merchant-guide/06-40-return-reason-list.webp)

6. Check the form:

   - (1) **Reason** — the one you picked.
   - (2) **Location** — **Dhaka Warehouse**. This box starts **empty**:
     pick it, or the return has nowhere to put the stock.
   - (3) **Return shipping** — **leave it empty.** It is optional, and
     the shop has no return delivery option. If the customer paid the
     courier themselves, there is nothing to enter here.
   - (4) **Confirm Return**.

   ![Return form](assets/merchant-guide/06-41-return-form.webp)

7. **Continue** to confirm.

   ![Confirm return](assets/merchant-guide/06-42-return-confirm-dialog.webp)

8. Back on the order, the Summary shows the return and its reason (1).
   Press **Receive items** (2) once the piece is checked and back on the
   shelf. **Refund** (3) is the next section — do it **after** receiving.

   ![Return requested](assets/merchant-guide/06-43-return-requested.webp)

9. The number (1) is how many came back — normally the number already
   there. **Save** (2). Stock goes back up by that number straight away;
   the piece is on sale again.

   ![Receive items](assets/merchant-guide/06-44-receive-items.webp)

**Stopped halfway?** A **Return initiated** box appears at the top of the
order with **Continue** (carry on where you left off) and **Cancel
Return** (throw it away; nothing changes).

#### 7.6.7 Give the money back (a refund)

**Who:** Admin.

**Pressing Refund here does NOT send any money.** It records, on the
order, that money went back and why — so sales and Analytics stay right.
Send the money first, then record it:

| The customer paid by                | Send the money back                                                    |
| ----------------------------------- | ---------------------------------------------------------------------- |
| Online (card, bKash, Nagad)         | In the **SSLCommerz merchant panel** — find it by its amount and date. |
| Cash on Delivery (already captured) | By bKash, Nagad or cash, the way you agreed with the customer.         |

When an online payment is refunded (or its paid order is cancelled), the
bell at the top right shows **Refund this online payment in the SSLCommerz
merchant panel**, with the order and the amount. That is your reminder: the
shop cannot send the money itself.

Then:

1. Order page → **Refund ৳…** (1), under the order totals. It appears
   whenever the shop owes the customer money (after a return is received,
   or a paid order is cancelled) and already holds the right amount.

   ![Refund button](assets/merchant-guide/06-45-refund-button.webp)

2. **Select payment to refund** → the one payment on the order.
3. **Refund Reason** → pick why (1). For a return, **Returned item**.

   ![Refund reasons](assets/merchant-guide/06-46-refund-reason-list.webp)

4. Check the form:

   - (1) the payment;
   - (2) **Amount** — filled in already with what is owed. **Check it**
     matches what you actually sent;
   - (3) the reason;
   - (4) **Note** — how and when you sent it, e.g. "Sent 2,150 Tk by
     bKash to 01700000001 on 10 Oct." The next person to open the order
     will thank you;
   - (5) **Save**.

   ![Refund form](assets/merchant-guide/06-47-refund-form.webp)

5. The **Payments** box shows the refund with its reason (1), and
   **Total paid by customer** drops by that amount.

   ![Refund recorded](assets/merchant-guide/06-48-refund-recorded.webp)

**Do not refund from the payment's own ⋯ menu.** It fills in the **whole
payment**, not what is owed, and saving a wrong amount cannot be undone.
Use the **Refund ৳…** button from step 1.

**"I paid but there is no order."** If a customer says this, look the
payment up in the SSLCommerz merchant panel. If SSLCommerz shows it paid
and there is no order here, refund it there or type the order in as a
Draft order (7.4) — tell your developer either way, because it should not
happen.

You will usually be told first: the bell shows **A payment arrived with no
matching order: check SSLCommerz**, with the transaction number and the
amount when the shop knows them. Search that number in the SSLCommerz panel,
then refund it there or enter the order by hand as above.

#### 7.6.8 The reason lists

The shop comes with these, ready to pick:

| Return reasons (7.6.6)   | Refund reasons (7.6.7)                          |
| ------------------------ | ----------------------------------------------- |
| Wrong size / doesn't fit | Returned item                                   |
| Damaged or faulty        | Cancelled order                                 |
| Wrong item sent          | Shipping Issue — lost, late or wrong address    |
| Not as pictured          | Customer Care Adjustment — goodwill, "sorry" Tk |
| Changed mind             | Pricing Error — charged too much, missed a code |

To add, rename or remove one (**Admin**): **Settings → Return Reasons**
(1) or **Refund Reasons** (1) → **Create** (2), or **⋯** on a row to edit
or delete it. **Label** is what you will see in the list. **Value** (or
**Code**) is a short name for the computer: small letters and `_`, no
spaces — for "Sleeves too long", type `sleeves_too_long`.

![Return reasons](assets/merchant-guide/06-50-settings-return-reasons.webp)

![Refund reasons](assets/merchant-guide/06-51-settings-refund-reasons.webp)

---

## 8. Customers and password resets

### 8.1 Customers

Sidebar **Customers**. **Has Account** (1) says whether the person
registered on the website (Yes) or only ordered as a guest (No). The same
email can appear twice: once as a guest, once registered.

![Customers](assets/merchant-guide/08-01-customers.webp)

Open one to see their orders, addresses and details.

![A customer](assets/merchant-guide/08-02-customer-page.webp)

**Customer groups** (sidebar **Customers → Customer Groups → Create**)
collect customers for a special price list (3.2) or a promotion (4.2),
for example "Wholesale" or "VIP".

![Customer groups](assets/merchant-guide/08-03-customer-groups.webp)

### 8.2 Resetting a customer's password

**When:** a customer cannot log in and asks for help.\
**Who:** Super Admin, or an Admin marked **Trusted** (12.3). Never Staff.

The shop does not send emails yet, so you make the link and send it
yourself (WhatsApp, SMS). You never see or type their password.

1. Sidebar **Password resets** → type their name or email (1) →
   **Search** (2).

   ![Search](assets/merchant-guide/08-04-password-resets.webp)

2. **Generate reset link** (1) on the right person.

   ![Result](assets/merchant-guide/08-05-reset-search.webp)

3. **Copy** (1) and send it to them. It works once, for 7 days; the page
   will not show it again.

   ![The link](assets/merchant-guide/08-06-reset-link.webp)

---

## 9. Shop claims — what the site says about the business

**When:** to set the three tiles under every product photo — happy
customers, rating, and a quality claim.\
**Who:** Admin and above.

Sidebar **Shop claims**. Anything left empty is left off the site — an
unsaid claim is better than an untrue one.

- **Happy customers** — a number you type, or **Use real** to show the
  real count of customers who ordered. "From real orders at 10" means the
  real number takes over once the shop has 10.
- **Product rating** — used by every garment without its own. Leave it
  empty if no one has rated your products.
- **Third tile** — your own wording and icon, for example "100% Premium
  quality".
- **One garment at a time** — a product's own rating or customer count,
  where it differs. A faded number means it is using the shop's.

![Shop claims](assets/merchant-guide/09-01-shop-claims.webp)

A rating tells shoppers other customers scored the piece. Only enter one
you can stand behind.

---

## 10. Sales channels

Sidebar **Settings → Sales Channels**. There are three: **TuneWear
Storefront** (the website), **Facebook DM** and **Insta DM** (orders taken
in messages, typed in as Draft orders — 7.4). Every new product is put in
all three by itself. There is **no Facebook or Instagram shop connected**.

![Sales channels](assets/merchant-guide/10-01-sales-channels.webp)

---

## 11. The website's words and photos (Payload)

> **Notice (M52, 2026-12-15).** This chapter describes the old website editor (Payload), which has been removed. The new editor is in the Medusa admin (**Pages**, **Media library**, **Site settings**). This chapter is being rewritten.

**Where:** `https://tunewear.<domain>/admin` — a different login from
Medusa.\
**Who:** anyone with a Payload login. Payload has its own two roles:
**Super Admin** (can add and remove Payload logins) and **Admin** (edits
everything else). Medusa's roles do not apply here.

![Payload](assets/merchant-guide/10-01-payload-dashboard.webp)

### 11.1 Three things that surprise people

1. **Save publishes immediately.** There is no draft: the live page shows
   the change within about 2 seconds.
2. **Live Preview** — the eye button beside Save (1) opens the real page
   beside the form. It refreshes **when you press Save**, not as you type.
3. **Sale prices are not here** — they are Medusa's (chapter 3).

![Footer, with Live Preview open](assets/merchant-guide/11-06-footer.webp)

### 11.2 The pages

| Sidebar entry                          | What it edits                                                                                    |
| -------------------------------------- | ------------------------------------------------------------------------------------------------ |
| **Pages → Home**                       | Hero, the Men / Women / Sale cards, the sale section on/off, section headings, brand story       |
| **Pages → Men**, **Women**             | Each aisle's hero and text (the category tiles are Medusa's, chapter 2)                          |
| **Pages → Sale**                       | Masthead wording and photo, Mix & Match photo, the prepaid-offer strip (strip on/off, countdown on/off; the countdown's end comes from the sale itself). The sale percent is not typed here: it comes from the prices (3.2) |
| **Pages → New arrivals**, **The Collection** | Page headings                                                                              |
| **Pages → About us, FAQ, Contact…**    | One link per page: About us, FAQ, Contact, Shipping, Returns, Size guide, Privacy policy, yours  |
| **Site content → Footer**              | The line under the shop name, the four column headings and the last line                                              |
| **Site content → Trust Bar**           | The reassurance strip (delivery, returns, secure payment)                                        |
| **Site content → Announcement strip**  | The scrolling words under the header — one list for home, one for other pages                    |
| **Media**                              | Every uploaded photo and video, with a focal point for photos (what stays in frame when cropped) |

**Which products appear is not set here.** Payload holds the words and
photos; the products come from Medusa. New arrivals lists the products
tagged `new-arrival` (1.11). The Sale page's row lists the products in a
sale price list (3.2).

Example — the Home page: open **Pages → Home**, change a heading, **Save**.

![The Pages section](assets/merchant-guide/11-01-pages-list.webp)

![Home tabs](assets/merchant-guide/10-02-home-tabs.webp)

![Before saving](assets/merchant-guide/10-03-home-edit-before-save.webp)

![After saving](assets/merchant-guide/10-04-home-edit-after-save.webp)

![Trust Bar](assets/merchant-guide/11-07-trust-bar.webp)

![Announcement strip](assets/merchant-guide/11-08-announcement.webp)

#### Hiding the sale, the offer strip or the timer — and bringing them back

Three switches. Untick to hide, tick to show again, then **Save**. What
you typed is kept while hidden; nothing has to be retyped.

| To hide…                                                                 | Go to                                      | Switch                    |
| ------------------------------------------------------------------------ | ------------------------------------------ | ------------------------- |
| Just the countdown timer                                                 | **Pages → Sale** → **Prepaid offer strip** | **Show the countdown**    |
| The whole offer strip ("Extra 10% off…"), on the home page and Sale page | **Pages → Sale** → **Prepaid offer strip** | **Show this strip**       |
| The sale section on the home page (Sale masthead, best-deals row, strip) | **Pages → Home** → **Sale section**        | **Show the sale section** |

The last one only changes the home page; `/sale` itself stays. The change
is live within seconds of **Save**. The countdown also needs the **sale to have an end date**
that is still ahead, or it stays hidden. (The countdown's end now comes from
the sale itself, not from a date typed here.) When nothing is discounted the shop
hides every sale link by itself (3.2); these switches are for hiding a sale
that is running.

### 11.3 The FAQ

**Pages → FAQ** → the FAQ block → one row per
question: **Question** (1), **Topic** (2), **Answer** → **Save**.

- **Topic** groups questions under headings. One topic only = a plain list.
- Topic buttons appear with two or more topics; a search box with six or
  more questions.
- The "Still have a question?" card uses the WhatsApp number from Contact.
- The questions on staging are **demo text** — replace them before launch.

![FAQ](assets/merchant-guide/11-02-faq.webp)

### 11.4 The Contact page

WhatsApp, phone, email, address, hours and social links live in the
Contact block. A field left empty (or still `[Add …]`) never becomes a
dead link. There is no message form on purpose — customers message you
directly.

![Contact](assets/merchant-guide/11-03-contact.webp)

### 11.5 Adding a page (Shipping, Returns, Size guide…)

**Pages → + Add a page** → **Title** (1, only
shown in this list), **Slug** (2, the address: `shipping` → `/shipping`)
→ **Add Block** (3) → **Save**. Then link it from **Site content →
Footer**. Addresses the site already uses (`men`, `sale`, `checkout`…) are
refused with a message saying where that page is edited.

![Add a page](assets/merchant-guide/11-04-add-page.webp)

![Blocks](assets/merchant-guide/11-05-block-picker.webp)

A **Section (columns)** block puts other blocks side by side, with its own
tablet and phone layouts ("Reverse the column order when stacked" puts the
photo first on phones).

A **Text** block has three widths: **Narrow** (short lines at the left),
**Centred column** (wider, in the middle of the page — use it for every
section of a long page like Shipping, Returns or the Privacy policy) and
**Full width** (short lines only).

The **Shipping** and **Returns** pages are filled in from what the shop
already says (delivery time, payment, exchanges). The delivery charges on
Shipping are the **Delivery charges (from Medusa)** block: they always
match checkout, and change only in Medusa (chapter 5). The line in
[square brackets] on Returns — how many days a return can be asked for,
what cannot be returned, how refunds are paid — is yours to write.

The **Size charts (from Medusa)** block shows every category's size chart
(2.5). It is already on the **Size guide** page; it has only an optional
heading, because the charts themselves are edited in Medusa.

### 11.6 Privacy policy

**Pages → Privacy policy** (`/privacy-policy`,
linked from the footer). It arrives as a draft written from how the site
works. Replace every part in **[square brackets]** — business name and
address, courier, how long you keep records, your WhatsApp and email —
have it checked, delete the first "[Draft …]" line, and **Save**.

### 11.7 Photo guide — sizes, shapes, and the focal point

**When you need this:** every time you upload a photo, anywhere. The
website crops each photo to fit a frame, and a photo in the wrong shape
loses its head or its garment to the crop. Get the shape right before you
upload and it always looks right.

**Quick reference — size and aspect ratio of every photo**

Aspect ratio is width : height. The last column says whether the focal
point (below) works for that photo.

| Photo                                              | What it does                                                                                 | Upload size                                    | Aspect ratio                                      | Focal point |
| -------------------------------------------------- | -------------------------------------------------------------------------------------------- | ---------------------------------------------- | ------------------------------------------------- | ----------- |
| Product photo                                      | The pictures you add to a product. Shown on the shop cards and the product page.             | 1200 × 1800 px                                 | **2 : 3** (tall)                                  | No          |
| Category tile                                      | The picture on each tile on /men and /women.                                                 | 1200 × 1200 px                                 | About 1 : 1 (4 : 5 on phones, 5 : 4 on computers) | No          |
| Home page hero                                     | The big banner photos that slide at the top of the home page.                                | 1845 × 560 px                                  | About 3.3 : 1 (wide band)                         | Yes         |
| Home page hero **video**                           | Plays instead of the sliding photos when Background is **Video** (11.9). Silent, loops.      | 1920 × 1080 px · MP4 · under 6 MB · up to 20 s | 16 : 9 (trimmed to the wide band)                 | No          |
| Home page hero **phone video** (optional)          | The same clip cut tall for phones. Recommended: phones download less and see the whole shot. | 1080 × 1350 px · MP4 · under 4 MB · up to 20 s | 4 : 5 (tall)                                      | No          |
| Men and Women page heroes                          | The banner at the top of /men and /women.                                                    | 1845 × 560 px                                  | About 3.3 : 1 (wide band)                         | Yes         |
| Men / Women / Sale cards (home)                    | The three photo cards under the home page hero.                                              | 1600 × 900 px                                  | 16 : 9 (wide strip)                               | Yes         |
| Sale page banner                                   | The banner at the top of /sale.                                                              | 1845 × 560 px                                  | About 3.3 : 1 (wide band)                         | No          |
| Mix & Match photo (Sale)                           | The photo behind the Mix & Match strip on the Sale page.                                     | 1845 × 560 px                                  | About 3.3 : 1 (wide band)                         | Yes         |
| Brand story (home)                                 | The photo beside the "Made in Dhaka" story on the home page.                                 | 1600 × 1000 px                                 | 16 : 10                                           | No          |
| Photograph block, **Wide**                         | One photo with a caption, in a wide shape.                                                   | 1600 × 900 px                                  | 16 : 9                                            | Yes         |
| Photograph block, **Square**                       | The same block, in a square shape.                                                           | 1200 × 1200 px                                 | 1 : 1                                             | Yes         |
| Photograph block, **Tall**                         | The same block, in a tall shape.                                                             | 1200 × 1500 px                                 | 4 : 5                                             | Yes         |
| Photo slider block                                 | A sideways-scrolling row of tall photos with captions.                                       | 1200 × 1500 px                                 | 4 : 5                                             | Yes         |
| Gallery block (called **Photo grid** in Add Block) | Shows several photos as square tiles, 2 to 4 across, so a set of photos reads as one grid.   | 1200 × 1200 px                                 | 1 : 1                                             | Yes         |
| Image Text block                                   | A photo beside a paragraph and a button, like "Built for the cold snap" on About.            | 1600 × 1200 px                                 | 4 : 3                                             | Yes         |
| Section (columns) background                       | The photo behind a whole Section (columns) block.                                            | 1845 × 900 px                                  | About 2 : 1                                       | Yes         |

The **blocks** in this table (Photograph, Photo slider, Photo grid, Image
Text, Section) are the pieces you add to a page with **Add Block** (section
11.5). Each has its own photo box, so each has its own shape. The rest of
this section explains each one.

**The four rules**

1. **Crop to the frame's shape before you upload** — the table below says
   which. This is more reliable than anything the website can do for you.
2. **Keep the person or garment in the middle**, with space around them.
3. **Bigger in pixels is fine, smaller is not — but every file must be
   under 2 MB.** A photo smaller than the size in the table looks soft.
   Save it as JPEG or WebP; a file over 2 MB is refused with a message.
   Too big? Drop it into **tinypng.com** (free), download the smaller copy
   and upload that. The website still makes it lighter for phones by
   itself. Every upload box says the size it wants (1):

   ![Each photo box says its size and the file rule](assets/merchant-guide/11-16-photo-field-size.webp)

4. **Give every photo a description** in the **Alt** box. It is read to
   people who cannot see the photo, and it is required.

**Where each photo goes**

| Photo                                                  | Where you upload it                             | Shape                                      | Upload about                                             | Keep in mind                                                                                                          |
| ------------------------------------------------------ | ----------------------------------------------- | ------------------------------------------ | -------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **Product photos**                                     | Medusa → the product → Media (1.10)             | Tall, **2 : 3**                            | 1200 × 1800 px                                           | The big photo on the product page trims a little off the top and bottom (4 : 5)                                       |
| **Category tile** (the pictures on /men and /women)    | Medusa → the category → Tile photograph (2.3)   | Nearly square                              | 1200 × 1200 px                                           | Head well below the top edge; no focal point here                                                                     |
| **Home page hero** and the **Men / Women** page heroes | Payload → Pages → Home, Men, Women              | A wide band                                | 1845 × 560 px                                            | On a phone the band is almost square, so only the **middle third** of the width shows — keep the person in the middle |
| **Home page hero video** (11.9)                        | Payload → Pages → Home → Hero → **Video**       | Wide video, **16 : 9**                     | 1920 × 1080 px, MP4, under 6 MB, up to 20 seconds        | The top and bottom are trimmed to a wide band — keep the action in the middle                                         |
| **Home page hero phone video** (11.9, optional)        | Payload → Pages → Home → Hero → **Phone video** | Tall video, **4 : 5**                      | 1080 × 1350 px, MP4, under 4 MB, up to 20 seconds        | Recommended: phones download less and show the whole shot                                                             |
| **Men / Women / Sale cards** under the home hero       | Payload → Pages → Home                          | Wide strip                                 | 1600 × 900 px                                            | The words sit over the left side, so put the person on the **right**                                                  |
| **Sale page banner** and the **Mix & Match** photo     | Payload → Pages → Sale                          | Wide band                                  | 1845 × 560 px                                            | Darkened so the words stay readable                                                                                   |
| **Photograph** block, a page you add (11.5)            | Payload → the page → Photograph                 | You pick: **Wide**, **Square** or **Tall** | Wide 1600 × 900, Square 1200 × 1200, Tall 1200 × 1500 px | The photo is cropped to the shape you pick                                                                            |
| **Photo slider** and **Photo grid** blocks             | Payload → the page                              | Slider tall (4 : 5), grid square           | 1200 × 1500 px / 1200 × 1200 px                          | Use photos of one shape in the same block                                                                             |
| **Image Text** block                                   | Payload → the page                              | Landscape (4 : 3)                          | 1600 × 1200 px                                           |                                                                                                                       |
| **Brand story** (home)                                 | Payload → Pages → Home                          | Landscape (16 : 10)                        | 1600 × 1000 px                                           |                                                                                                                       |
| **Section (columns)** background photo                 | Payload → the page → Section                    | Fills the whole section                    | 1845 × 900 px                                            | Darkened; keep the subject in the middle                                                                              |

If you are unsure, upload the **biggest, cleanest** version you have, with
the person in the middle. The website never stretches a photo; it trims.

**One photo for computers and another for phones**

Payload has no "phone photo" box: a photo you upload is used on every
screen. If a picture needs to look different on a phone, do it in two
steps: build the part as **two Section (columns) blocks**, one with the
computer photo and one with the phone photo, and set **Show on** in each
(**Computers only** for one, **Phones and tablets only** for the other).
Only one of them shows on any screen. Use this for the odd banner, not
for every photo; one well-framed photo is easier to look after.

**The focal point — choosing what stays in the picture**

When a photo has to be trimmed, the website keeps the part around its
**focal point**, which starts in the middle. Move it onto the face or
the garment and every trimmed version stays centred on that.

1. **Media** (sidebar) → click the photo.
2. Click **Edit Image** (1).
3. In the **Focal Point** box drag the **+** on the picture onto what
   matters most, or type the **X %** (left to right) and **Y %** (top to
   bottom) numbers. **50** and **50** is the middle.
4. **Apply Changes**, then **Save**. The change is live within seconds.

![Edit Image on a photo](assets/merchant-guide/11-11-media-edit.webp)

![The focal point, the round + on the photo](assets/merchant-guide/11-12-media-focal.webp)

**Where the focal point is used.** It works for the **home page hero**,
the **Men and Women page heroes**, the **Men / Women / Sale cards**, the
**Mix & Match** photo, the **Brand story** photo, and the **Section
(columns)**, **Hero**, **Photograph**, **Photo slider**, **Photo grid** and
**Image Text** blocks. The Brand story photo also reads its description
from **Media** as alt text for screen readers.
It does **not** work for the **Sale banner**, product
photos or category tiles: those are framed by hand or managed in Medusa
and always trim from the middle, so crop those photos to shape before you
upload.

The focal point belongs to the **photo**, not to the place it is used, so
a photo used in two places is framed the same in both. It only changes
how a photo is trimmed: a photo already in the right shape shows the same
either way.

### 11.8 Photos and logins

![Media](assets/merchant-guide/11-09-media.webp)

![Payload users](assets/merchant-guide/11-10-users.webp)

### 11.9 The home page hero — a video, and how dark it is

**Where:** Payload → **Pages → Home** → **Hero** tab. Press **Save** when
done; the shop changes within seconds.

**How dark the picture is.** The photo or video behind the words is
darkened so the white words stay readable. Drag the **Darkness** slider
(1): left is lighter, right is darker. **0** is not darkened at all,
**100** is black, **40** is how the shop has always looked. The small
picture under the slider shows the result straight away, on your own first
photo or video. Bright daylight shots usually need more.

![The Darkness slider and its preview](assets/merchant-guide/11-15-hero-darkness.webp)

**A video instead of the sliding photos.**

1. Under **Background**, choose **Video** (1). The photo list hides — it
   is kept, so choosing **Sliding photos** again brings it back — and a
   box appears saying how to prepare the video.

   ![Background: Video, and how to prepare it](assets/merchant-guide/11-13-hero-background.webp)

2. Under **Video**, **Create New** and choose the file (or **Choose from
   existing** if it is already in Media). Give it a short description in
   **Alt**, then **Save** in that panel.
3. Wait a few seconds for **Cover ready**. The website takes the video's
   first frame as its **cover**: shoppers see it the moment the page opens,
   and the video takes its place as soon as it is playing, so there is no
   black gap. You do not upload a cover yourself.
4. **Phone video (recommended):** add the same clip cut tall, 4 : 5, the
   same way. Phones then download the smaller file and show the whole
   shot; without it, phones show only the middle of the wide video.
5. Set the **Darkness**, then **Save**.

Shoppers who have asked their phone to **reduce motion** or **save data**
see the cover only, and do not download the video.

**What the website checks for you**

- A video over **6 MB** (phone video over **4 MB**), or a file that is not
  MP4, is refused with the reason:

  ![A video that is too big](assets/merchant-guide/11-17-video-too-big.webp)

- A video this browser cannot play — usually an iPhone **.mov** — gets no
  cover, and the hero will not save until it is replaced. It would not
  play for shoppers either.
- A video the wrong shape for its box is flagged (1) — for example a tall
  phone clip in the **Video** box, where computers would show only a thin
  strip from its middle. It still saves; swap it if the warning is right.

  ![A tall video in the computer box](assets/merchant-guide/11-14-hero-video-cover.webp)

**How to prepare a video** (the same steps are in the box in Payload)

| What   | Computer video ("Video")     | Phone video             |
| ------ | ---------------------------- | ----------------------- |
| Shape  | Wide, **16 : 9**             | Tall, **4 : 5**         |
| Size   | 1920 × 1080 px               | 1080 × 1350 px          |
| File   | **MP4**, under **6 MB**      | **MP4**, under **4 MB** |
| Length | Up to **20 seconds**         | The same clip           |
| Sound  | Not played — it does no harm | Not played              |

1. **Cut it in CapCut** (phone or computer, free): trim the clip to 20
   seconds or less; for the phone video set the ratio to **4 : 5**; export
   at **1080p, 30 fps**. A clip that ends where it starts loops best.
2. **Shrink it with FreeConvert** (free, in the browser — the TinyPNG of
   video): open **freeconvert.com/video-compressor**, add the video, open
   the settings, choose **Target a file size** — about **5 MB** for the
   computer video, **3 MB** for the phone video — keep the codec **H.264**,
   compress, and download.
3. Upload that file as above.

**Changing the video later.** Choose the new one in the hero and **Save**;
the cover is made again and shoppers get the new video at once. If you
replaced the file inside **Media** instead, open **Pages → Home → Hero**
once, wait for **Cover ready**, and **Save**, so the cover matches.

Each time a video is chosen, its cover is saved in **Media** as a photo
named "… (first frame)". Covers of videos you no longer use can be
deleted there.

---

### 11.10 The Photos and videos library (for the new page editor)

**When you need this:** when you build a page in the new page editor
(**Pages** in the sidebar) and it needs a photo, or when you want to fix a
photo's description, its crop, or swap it for a better one. This is a
separate library from the Payload **Media** described above; photos do not
move between the two on their own.

**Who may use it:** Admin and Super Admin can add, change, replace and
delete. Staff can open the library and look, nothing more.

**What it does for you**

- You can upload a photo straight from your phone, up to 15 MB. You do not
  need to shrink it first. The shop turns it the right way up, makes it the
  right size, and **removes hidden details such as the place it was taken**.
- Every photo has a **description** (for example: _Two men in black polo
  shirts_). It is optional, but good for search engines (SEO): it is read
  aloud to people who cannot see the photo, and shown if the picture does
  not load. If you leave it empty, the file name is used instead (for
  example `summer-drop-01.jpg` becomes _summer drop 01_).
- You choose the part of the photo that must always stay in view (a face,
  a garment). The shop crops photos to many shapes; it follows that point.
- A photo is stored once and used on as many pages as you like. Change it
  here and every page that uses it follows.

**Add photos or videos (one button for both)**

1. In the sidebar, open **Photos and videos** (called **Photo library** before videos were added).
2. Press **Add photos or videos**, then drop files into the box or press
   **Choose files**. You can choose several, photos and videos mixed. You do
   not say which is which: the shop works it out from the file itself, and each
   row says "Photo" or "Video, will be prepared after upload".
3. Under each file you see a preview with a target on it. **Click the part
   that must always stay in view** (a face, a garment); for a video it is the
   part that matters most on a phone, because the phone version is taller and
   narrower and the sides are cut off. Leave it in the middle if unsure.
4. If you like, write each file's description (optional, good for SEO). You
   can press **Upload** without one: the file name is used instead.
5. Press **Upload**. Each file shows a bar while it is sent. When everything
   went through, the window closes by itself and the new items are at the top
   of the library. If the shop cannot take one, the window stays open and the
   reason is written under that file in plain words (for example, that it is
   an iPhone HEIC photo and how to send it as a JPG). The files that already
   went through are not sent again.

**Photos the shop will not take:** anything that is not a JPG, PNG or WebP
picture, SVG drawings (they can carry hidden code), iPhone HEIC photos,
damaged or cut-off files, and absurdly large pictures. The message tells
you what to do instead.

**Change the crop or the description**

1. Open the photo (click its row).
2. **Click the part of the photo that must stay in view.** Three small
   previews underneath (wide banner, square, tall) show what each shape will
   show. Press **Centre it** to start again.
3. Edit the description if you like (clear it to go back to the file name),
   then **Save changes**. The window closes by itself and you are back on
   the library. A small note under the box tells you when no description
   is set and the file name is being used.

Pages that use the photo pick up the change; the shop may take up to an
hour to show it. If the shop could not be told at once, you are told.

**Replace file:** to swap the picture for a better one without touching
any page, open the photo, press **Replace file** and choose the new
picture. The new picture takes the old one's place on every page that uses
it, and the old picture is deleted. The description and focal point stay,
so check them afterwards.

**Delete:** a photo that a page still uses cannot be deleted. The photo's
panel lists those pages (click one to open it), and **Delete** stays grey.
Take the photo off those pages first, or use **Replace file** instead. A
photo no page uses can be deleted; it is gone for good.

**Category tile photos:** the photo on a category's tile (on the Men and Women
pages) is chosen here too. Open **Products, Categories**, open the category and
find **Tile photograph**: press **Choose a photo**, pick one from the library
(or add a new one on the spot) and it shows at once, cropped the way the shop
will crop it. To move the crop, open the photo in the **Photo library** and
click the part that must stay in view. A category that still has an older photo
link shows it as "Old photo link" and keeps working; pressing **Replace with a
library photo** puts a library photo in its place (the old link stays saved and
comes back if you press **Remove photo** later). With no photo at all, the five
original categories show the shop's own photo and any other category shows a
plain tile. The photo's panel in the library lists the category by name under
"Where this photo is used", so you can see what a change will touch.

**Product photos** are not in the Photo library: add and change them on each
product's own page, as before.

**Videos (the same screen, now called Photos and videos)**

The sidebar entry and the screen are now called **Photos and videos**, with
buttons **All**, **Photos** and **Videos** above the pictures to show one kind.

1. Add a video with the same **Add photos or videos** button as for photos.
   Choose it straight from your phone (MP4 or MOV, up to 30 seconds and
   300 MB). You do not need to shrink it.
2. Describe it in a few words (optional, good for SEO, as for photos).
3. Click **which part of the video matters most on a phone** on its preview
   (if your browser cannot show a preview, the grey box works the same). The
   phone version is taller and narrower, so the sides are cut off. Leave it in
   the middle if unsure.
4. Press **Upload** and keep the window open until the bar is full; it then
   closes by itself.

The shop now gets the video ready, which takes a few minutes. It makes a
version for computers and a taller one for phones, takes a still picture to
show before the video plays, and **removes hidden details such as where it was
filmed**. The video plays **without sound**. The card shows "Getting it ready
for the shop..." with a bar that moves by itself, then the still picture with
the length (for example 0:23) when it is ready.

**If it fails**, the card says "Could not be prepared" and says why in plain
words (for example: longer than 30 seconds, or a format the shop cannot read).
Fix it as the message says and add the video again. A video that has been
"getting ready" for over an hour is marked as failed by the shop for you.

**A page with a video that is not ready cannot go live.** Pressing Publish
tells you which video is still being prepared and how far it is, or why it
failed. Wait until it is ready, or choose another video, then publish again.

You cannot replace a video's file. To change one, add the new video and choose
it where the old one was used; delete the old one once nothing uses it. A video
that is still being prepared cannot be deleted. The phone version is cut from
the part you chose when adding, so to change that part, add the video again.

**In the page editor:** the Hero block's **Photo** field shows the chosen
photo cropped the way the shop will show it. Press **Choose a photo**, pick
one from the library (or add a new one on the spot), and **Remove photo** to
clear it. A block with no photo says so in the editor. If a photo was
deleted from the library, the block says that too, and shows no photo on the
shop until you choose another.

---

## 12. Staff and roles

**Who:** Super Admin only.

### 12.1 The roles

| Role                | Can                                                                                 | Cannot                                                                                     |
| ------------------- | ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| **Super Admin**     | Everything, including staff accounts and roles                                      | —                                                                                          |
| **Admin**           | Products, categories, orders, prices, promotions, customers, settings, analytics    | Manage staff; see the audit log or make reset links unless **Trusted**                     |
| **Admin + Trusted** | Everything Admin can, plus the audit log and password reset links                   | Manage staff                                                                               |
| **Staff**           | Orders (open, pack, ship, cancel, returns), customers, products and variants, stock | Capture payment, refunds, price lists, promotions, analytics, audit log, categories, staff |

![Roles](assets/merchant-guide/12-04-roles.webp)

### 12.2 Adding someone

1. **Settings → Users → Invite** (1) → their email → send them the invite
   link.

   ![Users](assets/merchant-guide/12-01-users.webp)

   ![Invite](assets/merchant-guide/12-02-invite.webp)

2. Give them a role: **Settings → Roles** → the role → **Users → Add**.

   ![Role page](assets/merchant-guide/12-06-role-page.webp)

### 12.3 Pausing an account, and Trusted

On the person's page (**Settings → Users** → them):

- **Pause account** — blocks them at once, even mid-session, without
  deleting anything. Resume the same way.
- **Trusted admin → Grant access** — lets an **Admin** see the audit log
  and make password reset links. It has no effect on Staff.

![A user](assets/merchant-guide/12-03-user-page.webp)

### 12.4 The audit log

Sidebar **Audit log**: every change made in the dashboard — who, what,
when — in plain sentences. Super Admin, or a Trusted Admin.

![Audit log](assets/merchant-guide/12-05-audit-log.webp)

---

## 13. Store settings

**Who:** Admin and above.

- **Settings → Store** — the shop's name and currency (BDT).

  ![Store](assets/merchant-guide/13-01-store.webp)

- **Settings → Product Types** — `men`, `women`, `unisex`. **Do not rename
  or add types**: the website reads exactly these three to decide /men and
  /women. Any other type shows on both aisles.

  ![Product types](assets/merchant-guide/13-02-product-types.webp)

- **Settings → Locations & Shipping** — delivery charges (chapter 5).
- **Settings → Publishable API Keys** — **do not touch.** The website uses
  this key to load products; revoking or deleting it takes every product
  off the site.

  ![API keys](assets/merchant-guide/13-03-api-keys.webp)

---

## 14. Analytics

### 14.1 Analytics (in Medusa)

Sidebar **Analytics** (Admin and above). Pick the period at the top right.

> **Notice (2026-12-15).** The **Open visitor report** link is gone: the shop no longer measures visitors. **Profit** is worked out only from products that have a cost price, and the box says how much of your sales that covers. A new **Sales** section lists your best sales of the period (orders, pieces, revenue, discount given) and counts only orders placed after the shop started recording them; a sale's own page has a **Results** box too. This chapter is being rewritten.

| Number                  | Means                                                                                  |
| ----------------------- | -------------------------------------------------------------------------------------- |
| **Orders**              | Orders placed in the period                                                            |
| **Revenue**             | What those orders came to                                                              |
| **Average order value** | Revenue divided by orders                                                              |
| **Profit**              | Revenue minus cost price — only for products with a cost price (1.9); it says how much of your sales that covers |

Below them: the revenue trend, orders per day, best sellers (with stock
left) and revenue by product.

![Analytics](assets/merchant-guide/14-01-analytics.webp)

---

## 15. Glossary

| Word                | Plain meaning                                                       |
| ------------------- | ------------------------------------------------------------------- |
| **Option**          | A way a garment varies: Size, Colour.                               |
| **Variant**         | One combination a shopper buys — Black / M. Has its own stock.      |
| **SKU**             | A product code for one variant (optional).                          |
| **Type**            | `men`, `women` or `unisex` — which aisle the product shows in.      |
| **Category**        | A tile on /men and /women (Sweaters, Polos).                        |
| **Tag**             | A label on a product (`featured`, `new-arrival`).                   |
| **Price list**      | A set of different prices — a sale, or prices for a customer group. |
| **Promotion**       | A discount code or an automatic offer.                              |
| **Campaign**        | Dates and a budget shared by promotions.                            |
| **Customer group**  | Customers collected for a special price or offer.                   |
| **Reserved**        | Stock promised to orders not yet fulfilled.                         |
| **Fulfill**         | Pick and pack an order; stock goes down.                            |
| **Capture**         | Record that the money came in (Cash on Delivery).                   |
| **Draft order**     | An order you type in yourself (DM orders).                          |
| **Sales channel**   | Where products are sold — here only the website.                    |
| **Trusted admin**   | An Admin allowed to see the audit log and make reset links.         |
| **Publish changes** | The button that sends price-list changes to the website.            |
| **Live Preview**    | Payload's side-by-side view of the real page, refreshed on Save (removed with Payload). |
