# Той бюджеті

A Kazakh-language app prototype for planning a Kazakh wedding (той) within a budget. Couples compare restaurants, hosts (асаба), singers, dancers, photographers and other vendors, and see the total change as they choose.

![Той бюджеті home screen](toi-cover.png)

[Landing page](https://eldar0904.github.io/toi-budget/) · [Open the app](https://eldar0904.github.io/toi-budget/app/)

**Status:** clickable prototype. All vendors, profiles, ratings and prices are sample data. There are no accounts, bookings or payments.

## Run it

Open `index.html` for the landing page or `app/index.html` for the app. There is nothing to install or build. The fonts load from Google Fonts; without internet the app falls back to system fonts.

## What it does

- **Басты (Home):** wedding countdown, share of the budget planned, categories still to choose
- **Каталог (Catalog):** 10 categories and 31 sample vendors, with search, sorting and a filter for what fits the budget
- **Бюджет (Budget):** running total, cost by category, the split between the groom's and bride's sides, and automatic vendor selection within the budget
- **Таңдаулы (Saved):** favourite vendors
- **Vendor pages:** illustrated restaurant interiors with capacity and menu; performer profiles with experience, languages and program

Prices follow the guest count and date. Weekends add 15% and June–August adds 10%; both are placeholder figures.

## How it is built

The landing page is `index.html`, with its app screenshots in `images/`. The app is `app/index.html`. Both are plain HTML, CSS and JavaScript with no framework. Hall interiors and portraits are drawn as SVG in code. Choices are saved in the browser's local storage on that device only.

Social graphics, captions and their editable source are in `socials/`.

In `app/index.html`:

- Vendors and prices: the `CATS` array
- Starting names, date, budget and choices: the `DEF` object
- Weekend and summer price increases: the `mult` function (the labels that show the percentages are written separately)

The landing page's guest slider has its own copy of the four hall prices, in the `H` array in `index.html`.

## Still to do

- Native-speaker review of the Kazakh text
- Testing with couples and vendors, and on physical phones
- Visual check of the dark theme
- Real vendors, photos, prices and availability
