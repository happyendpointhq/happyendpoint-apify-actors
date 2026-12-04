# Happy Endpoint Apify Actors

59 ready-to-run scrapers on the [Apify Store](https://apify.com/happyendpoint) for 27 real estate, retail, classifieds, automotive and travel platforms, including Redfin, Realtor.com, Houzz, Bayut, Property Finder, Idealista, IKEA, Sephora, Tesco and Priceline. Each actor takes an input form (a location, keyword, category or page link), runs on the Apify cloud and saves its results as a dataset you can download as JSON, CSV or Excel. No code or servers needed. For live data inside your own application, most platforms here also have a REST API.

- All actors on Apify: [apify.com/happyendpoint](https://apify.com/happyendpoint)
- The same list on our site: [happyendpoint.com/apify-actors](https://happyendpoint.com/apify-actors?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors)
- APIs for the same platforms: [happyendpoint.com/library](https://happyendpoint.com/library?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors)
- Machine-readable list: [actors.json](actors.json)

List as of 2026-12-04.

---

## Contents

- [Real estate](#real-estate) (27 actors)
- [Classifieds and marketplaces](#classifieds-and-marketplaces) (7 actors)
- [Automotive](#automotive) (5 actors)
- [Retail, beauty and grocery](#retail-beauty-and-grocery) (17 actors)
- [Travel](#travel) (3 actors)
- [How to run an actor](#how-to-run-an-actor)
- [FAQ](#faq)

## Real estate

### Redfin

redfin.com, United States. Also: [Redfin scraper guide](https://happyendpoint.com/redfin-scraper?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [API](https://happyendpoint.com/library/redfin-api?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [GitHub repo](https://github.com/happyendpointhq/redfin-api).

| Actor | What it collects |
|---|---|
| [Redfin Agents Scraper: Agent Profiles, Deals, Reviews](https://apify.com/happyendpoint/redfin-agents-scraper) | Build a directory of Redfin real estate agents by ZIP code, city, neighborhood or county, then go deeper on one agent: profile, brokerage, contact details, sales statistics, closed deals and client reviews. Filter by language, agent type and clients served. |
| [Redfin Property Search Scraper: Homes for Sale](https://apify.com/happyendpoint/redfin-property-search-scraper) | Search Redfin homes for sale by city, ZIP code, map polygon, coordinates or Redfin page link. Each result has price, beds, baths, square feet, status, address and photo. Presets find new listings, price cuts, open houses and foreclosures, with more than 40 filters. |
| [Redfin Sold Homes Scraper: Recent Sales and Comps](https://apify.com/happyendpoint/redfin-sold-homes-scraper) | Get homes that recently sold on Redfin, by city, ZIP code, region or map polygon, from the past day up to five years back. Each row has the sale price, sale date, beds, baths, square feet, home type, address and photo, for comparable sales, pricing and market reports. |
| [Redfin Foreclosures Scraper: Distressed Home Listings](https://apify.com/happyendpoint/redfin-foreclosures-scraper) | Pull Redfin foreclosure listings by Redfin region ID or by an area drawn as map coordinates. Each home comes with its asking price, beds, baths, square feet, home type, status, listed address, listing type and photo, ready for investor deal lists and distressed property research. |
| [Redfin Home Value Scraper: Estimates, History, Comps](https://apify.com/happyendpoint/redfin-property-valuation-scraper) | Value any Redfin home from its property ID: the Redfin Estimate and its monthly series against city and county, sale and tax history, rent estimate, mortgage inputs, price cut, market speed, Walk Score, flood and fire risk, and nearby comparable homes for sale and sold. |
| [Redfin Market Data Scraper: Trends, Schools, Rates](https://apify.com/happyendpoint/redfin-market-data-scraper) | Get housing market data from Redfin for a city, ZIP code, county or neighborhood: price and demand trends, market competitiveness, climate risk, listing statistics, nearby schools, map clusters and mortgage rates, plus national trends. |
| [Redfin Open Houses Scraper: Viewing Times by Area](https://apify.com/happyendpoint/redfin-open-houses-scraper) | Find Redfin homes for sale with an open house coming up, by Redfin region ID or by an area drawn as map coordinates. Each row holds the scheduled viewing times next to the price, beds, baths, square feet, home type, status, listed address and photo, for planning visits and buyer tours. |
| [Redfin Property Details Scraper: Home Facts and Photos](https://apify.com/happyendpoint/redfin-property-details-scraper) | Open one Redfin home by property ID, listing ID, page link or address and get its full record: price, beds, baths, lot, year built, status, every photo, amenities, schools, parcel number, public records, page views, tour slots, agent notes and listing agent contacts, for due diligence. |

### Realtor.com

realtor.com, United States. Also: [Realtor.com scraper guide](https://happyendpoint.com/realtor-com-scraper?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [API](https://happyendpoint.com/library/realtor-com-api?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors).

| Actor | What it collects |
|---|---|
| [Realtor.com Agents Scraper: Profiles, Reviews, Ratings](https://apify.com/happyendpoint/realtor-com-agents-scraper) | Search the Realtor.com agent directory by ZIP code or city and get each agent's brokerage, office, ratings and sales activity, then open any profile for license, languages, specialties and service areas, plus the reviews and recommendations left for them. |
| [Realtor.com Market Data Scraper: Prices, Schools, Commute](https://apify.com/happyendpoint/realtor-com-market-data-scraper) | Get local market figures from Realtor.com for a ZIP code, city, county or neighborhood: market heat score, median prices and days on market, neighborhood guides, area boundaries, new and price-cut listings, schools, districts and commute times. |
| [Realtor.com Mortgage Rates Scraper: Rates and Payments](https://apify.com/happyendpoint/realtor-com-mortgage-rates-scraper) | Get current mortgage rates for each loan type in a ZIP code, compare rate offers from named lenders for a loan size, and calculate a monthly payment with property tax, insurance and HOA fees. Rows give rate, term, points and payment parts. |
| [Realtor.com Scraper](https://apify.com/happyendpoint/realtor-com-scraper) | Scrape Realtor.com US real estate: homes for sale, for rent and recently sold by city, ZIP or link, full property details, similar homes, agents with phone numbers, reviews and listings. |
| [Realtor.com Scraper: Homes for Sale, Rent and Sold](https://apify.com/happyendpoint/realtor-com-property-search-scraper) | Search Realtor.com listings across the United States: homes for sale, rentals, recently sold homes and new construction. Search by place, ZIP code, map shape, point, commute time or results page, with dozens of filters. Each result gives price, beds, baths, size, status and the listed address. |

### Bayut

bayut.com, United Arab Emirates. Also: [API](https://happyendpoint.com/library/bayut-api?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [GitHub repo](https://github.com/happyendpointhq/bayut-api).

| Actor | What it collects |
|---|---|
| [UAE Real Estate Agent Scraper](https://apify.com/happyendpoint/uae-real-estate-agent-scraper) | Bayut agent scraper: extract UAE real estate agent profiles and leads: mobile numbers, WhatsApp, agency, RERA licence, TruBroker status and property listings. Search agents by location, name or specialisation in Dubai, Abu Dhabi and across the UAE. Broker lead generation, no proxies. Propertyfinder. |
| [UAE Real Estate Scraper](https://apify.com/happyendpoint/uae-real-estate-scraper) | Bayut scraper & UAE real estate API: extract live property listings for sale or rent in Dubai, Abu Dhabi and across the UAE: apartments, villas, townhouses, offices and shops. Filter by location, price, bedrooms, type and ready or off-plan. Real-time data, no proxies. Export to CSV. Propertyfinder. |

### Idealista

idealista.com, Spain, Italy and Portugal. Also: [Idealista scraper guide](https://happyendpoint.com/idealista-scraper?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [API](https://happyendpoint.com/library/idealista-api?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors).

| Actor | What it collects |
|---|---|
| [Idealista](https://apify.com/happyendpoint/idealista-scraper-by-url) | Idealista scraper by URL: paste any idealista.com search URL and extract property listings from Spain, Italy and Portugal: price, size, rooms, photos, location, agency and contact details. Homes, offices and commercial property for sale or rent. Real estate data, no proxies. Export CSV. Fotocasa. |
| [Idealista Scraper](https://apify.com/happyendpoint/idealista-scraper) | Idealista scraper & API: extract property listings from Spain, Italy and Portugal by place name, URL, ZIP code, coordinates or property code. Price, size, rooms, photos, agency and contacts, plus optional listing statistics, comments and nearby places. Real estate data, no proxies needed. Fotocasa. |

### PropertyFinder

propertyfinder.ae, United Arab Emirates. Also: [API](https://happyendpoint.com/library/propertyfinder-api-2?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [GitHub repo](https://github.com/happyendpointhq/propertyfinder-api).

| Actor | What it collects |
|---|---|
| [Propertyfinder Scraper](https://apify.com/happyendpoint/propertyfinder-scraper) | Collect UAE property details from Property Finder by URL: price, agent, broker, unit number, features and location. No proxies needed. |
| [Propertyfinder Property Search](https://apify.com/happyendpoint/propertyfinder-property-search) | Propertyfinder scraper & UAE property API: search live Propertyfinder listings in Dubai, Abu Dhabi and across the UAE to buy or rent, commercial and new projects. Filter by location, price, size, bedrooms, bathrooms, furnishing and completion status. Real-time data, no proxies. Bayut alternative. |

### Rent.com

rent.com, United States. Also: [Rent.com scraper guide](https://happyendpoint.com/rent-com-scraper?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [API](https://happyendpoint.com/library/rent-com-api?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [GitHub repo](https://github.com/happyendpointhq/rent-com-api).

| Actor | What it collects |
|---|---|
| [Rent.com Listing Details Scraper: Fees and Rent Estimates](https://apify.com/happyendpoint/rent-com-listing-details-scraper) | Open any Rent.com listing by ID or link for floor plans with unit rents, fees, pet rules, amenities, photos, schools and walk scores. Also estimates market rent for a point and bedroom count, shows utility usage by ZIP code, and lists nearby places, similar rentals and building units. |
| [Rent.com Scraper: Rentals, Agents and Managers](https://apify.com/happyendpoint/rent-com-rental-search-scraper) | Search Rent.com rentals across the United States by place, ZIP code, map point, drawn shape, building name or page link. Each result gives rent, bedrooms, bathrooms, size, address, photos and deals. Also lists the agents and management companies behind rentals, with phone numbers. |

### Wasalt

wasalt.sa, Saudi Arabia. Also: [Wasalt scraper guide](https://happyendpoint.com/wasalt-scraper?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [API](https://happyendpoint.com/library/wasalt-api?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [GitHub repo](https://github.com/happyendpointhq/wasalt-api).

| Actor | What it collects |
|---|---|
| [Wasalt Scraper: Saudi Property for Sale and Rent](https://apify.com/happyendpoint/wasalt-property-search-scraper) | Search Wasalt, the Saudi property portal: homes and land for sale or long-term rent, short-term rentals, and lookups for cities, districts and neighborhoods. Each listing has price, area, bedrooms, location and licence status. Filters cover use, category, size and building age. |
| [Wasalt Projects and Auctions Scraper: Off-Plan and Bids](https://apify.com/happyendpoint/wasalt-projects-auctions-scraper) | Browse Wasalt off-plan developments in Saudi Arabia with price bands, unit mix and availability, and follow property auctions: events, lots, starting and highest bids, deposits and activity. Filter by city, zone, auction stage, format and seller. |

### 28Hse

28hse.com, Hong Kong. Also: [28Hse scraper guide](https://happyendpoint.com/28hse-scraper?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [API](https://happyendpoint.com/library/28hse-api?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors).

| Actor | What it collects |
|---|---|
| [28Hse Hong Kong Property Scraper: Listings, Estates, Prices](https://apify.com/happyendpoint/28hse-property-search-scraper) | Collect Hong Kong homes for sale and to rent from 28Hse, plus estates with price and yield figures, new developments, recorded sale and lease transactions, and full listing pages with photos and the agency and agent behind each ad. |

### 99.co Singapore

99.co, Singapore. Also: [99.co Singapore scraper guide](https://happyendpoint.com/99co-scraper?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [API](https://happyendpoint.com/library/99co-api?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [GitHub repo](https://github.com/happyendpointhq/99co-api).

| Actor | What it collects |
|---|---|
| [99.co Scraper](https://apify.com/happyendpoint/99co-scraper) | Scrape 99.co Singapore: listings for sale or rent with filters, full listing details, new launch projects, past sale and rental transactions, and agent contacts. |

### Cian

cian.ru, Russia. Also: [Cian scraper guide](https://happyendpoint.com/cian-scraper?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [API](https://happyendpoint.com/library/cian-api?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [GitHub repo](https://github.com/happyendpointhq/cian-api).

| Actor | What it collects |
|---|---|
| [Cian Daily Rent Scraper: Nightly Prices, Reviews](https://apify.com/happyendpoint/cian-daily-rent-scraper) | Search short-term rentals on Cian, the Russian property portal: flats, single rooms, bed places and houses with nightly prices, stay totals for your dates, deposits and ratings, plus availability calendars, guest reviews and house rules for any rental. |

### UAE Real Estate API

, United Arab Emirates. Also: [API](https://happyendpoint.com/library/uae-realestate-api?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [GitHub repo](https://github.com/happyendpointhq/uae-real-estate-api).

| Actor | What it collects |
|---|---|
| [Bayut & Propertyfinder Agent Search](https://apify.com/happyendpoint/bayut-propertyfinder-agent-search) | Bayut & Propertyfinder agent scraper: search UAE real estate agents by name on both portals at once. Get agent profiles, contact details, agency, licence numbers, ratings and listing counts in Dubai and across the UAE. Real estate broker lead generation and agent data, no proxies needed. Dubizzle. |

## Classifieds and marketplaces

### 4Sale Kuwait

q84sale.com, Kuwait. Also: [4Sale Kuwait scraper guide](https://happyendpoint.com/4sale-scraper?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [API](https://happyendpoint.com/library/4sale-api?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors).

| Actor | What it collects |
|---|---|
| [4Sale Business Directory Scraper: Dealers and Shops](https://apify.com/happyendpoint/4sale-business-directory-scraper) | Find the dealers, property offices and shops that sell on 4Sale in Kuwait, and the local businesses in its directory. Get names in English and Arabic, contact numbers, branches, opening hours, ratings, tags and reviews, plus the ads each dealer has posted. |
| [4Sale Kuwait Listings Scraper: Ads and Categories](https://apify.com/happyendpoint/4sale-kuwait-listings-scraper) | Search 4Sale, the Kuwait classifieds site, by keyword, category, district, price and attributes, or from a category page link. Get ads in English and Arabic with price, district, photos, category and seller contact numbers, plus promoted and popular ads, the category tree, filters and districts. |

### Gumtree

gumtree.com, United Kingdom. Also: [Gumtree scraper guide](https://happyendpoint.com/gumtree-scraper?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [API](https://happyendpoint.com/library/gumtree-api?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors).

| Actor | What it collects |
|---|---|
| [Gumtree UK Scraper: Ads, Sellers and Reviews](https://apify.com/happyendpoint/gumtree-uk-listings-scraper) | Search Gumtree UK classified ads by keyword, category, place, price and seller type, or from a Gumtree page link. Get each ad with price, place, photos and attributes, plus seller profiles with ratings and reviews, a seller's other ads, similar ads, categories and trending searches. |

### Haraj

haraj.com.sa, Saudi Arabia. Also: [Haraj scraper guide](https://happyendpoint.com/haraj-scraper?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [API](https://happyendpoint.com/library/haraj-api?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [GitHub repo](https://github.com/happyendpointhq/haraj-api).

| Actor | What it collects |
|---|---|
| [Haraj Scraper: Saudi Classified Ads and Cars](https://apify.com/happyendpoint/haraj-listings-search-scraper) | Search Haraj, the Saudi classifieds site, by keyword, category, city or map area. Each ad comes with title, text, price, city, date, tags, photos and author details. Filter cars by model year, body style, fuel and mileage, or follow a Haraj page link. |

### Milanuncios

milanuncios.com, Spain. Also: [Milanuncios scraper guide](https://happyendpoint.com/milanuncios-scraper?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [API](https://happyendpoint.com/library/milanuncios-api?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors).

| Actor | What it collects |
|---|---|
| [Milanuncios Scraper: Spanish Classified Ads Search](https://apify.com/happyendpoint/milanuncios-search-scraper) | Search Milanuncios, the Spanish classified ads site, by keyword, category, province, city or map radius. Each ad has title, price, photos, category, place, date and seller type. Also price drops, ads of one seller or shop, and place and category lookups. |

### Njuškalo

njuskalo.hr, Croatia. Also: [Njuškalo scraper guide](https://happyendpoint.com/njuskalo-scraper?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [API](https://happyendpoint.com/library/njuskalo-api?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors).

| Actor | What it collects |
|---|---|
| [Njuskalo Scraper: Croatian Classified Ads Search](https://apify.com/happyendpoint/njuskalo-classifieds-search-scraper) | Search Njuskalo, the Croatian classifieds site, by keyword or category. Each ad has title, price, date, link and main photo. Also the newest ads, ad counts, search suggestions, category trees, filter lists, popular brands and place lookups. |

### Yad2

yad2.co.il, Israel. Also: [Yad2 scraper guide](https://happyendpoint.com/yad2-scraper?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [API](https://happyendpoint.com/library/yad2-api?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [GitHub repo](https://github.com/happyendpointhq/yad2-api).

| Actor | What it collects |
|---|---|
| [Yad2 Scraper](https://apify.com/happyendpoint/yad2-scraper) | Scrape Yad2, Israel's largest classifieds site: homes for sale or rent, cars and vehicles, new construction projects, recorded sale prices and marketplace items, with full listing details. |

## Automotive

### Motory

motory.com, Saudi Arabia and Jordan. Also: [Motory scraper guide](https://happyendpoint.com/motory-scraper?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [API](https://happyendpoint.com/library/motory-api?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [GitHub repo](https://github.com/happyendpointhq/motory-api).

| Actor | What it collects |
|---|---|
| [Motory New Cars Scraper: Trims, Prices and Comparisons](https://apify.com/happyendpoint/motory-new-cars-scraper) | Browse Motory's new-car catalogue, Saudi or Jordanian site, filtered by brand, body type, fuel, year, price or electric range. Get each trim's price, engine, horsepower and installment figures, the companies selling it, make lineups with price ranges, and two-car comparisons. |
| [Motory Scraper: Used Cars in Saudi Arabia](https://apify.com/happyendpoint/motory-used-cars-scraper) | Find used cars listed on Motory in Jordan and Saudi Arabia. Narrow them by city, make, model, model year, price, fuel, dealer or seller type. Each listing gives price, mileage, year, city, seller and photos; one car can be opened in full, and makes, models and filter counts can be listed. |
| [Motory Car News & Videos Scraper: Articles, Authors](https://apify.com/happyendpoint/motory-car-news-videos-scraper) | Collect car news and videos from Motory's Saudi and Jordan editorial pages. Search articles by keyword, category, author, tag or make; open an article with its tags and related stories; read author profiles; browse the video library by category, make, model and year. |
| [Motory Dealers, Offers & Finance Scraper: Showroom Deals](https://apify.com/happyendpoint/motory-dealers-offers-finance-scraper) | Collect Motory's car dealers with showroom city, stock count, phone and WhatsApp numbers and branch locations, brand promotions with start and end dates, finance companies, the fuel price table, and site-wide search results with autocomplete suggestions. |
| [Motory Saudi Auto Directory Scraper: Garages & Parts Shops](https://apify.com/happyendpoint/motory-saudi-auto-directory-scraper) | List workshops, parts shops, dealers and service centres from Motory's Saudi car directory. Narrow by shop name, district, city, car brand, service, amenity, weekday or official-agent status; open one business or company with its branches, phones, services and hours. |

## Retail, beauty and grocery

### Houzz

houzz.com, Global. Also: [Houzz scraper guide](https://happyendpoint.com/houzz-scraper?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [API](https://happyendpoint.com/library/houzz-api?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors).

| Actor | What it collects |
|---|---|
| [Houzz Products Scraper: Prices, Sellers and Reviews](https://apify.com/happyendpoint/houzz-products-scraper) | Search the Houzz shop of any of its 15 country sites by keyword or category, with brand, colour, style and price filters where the site offers them. Get each product's price and discount, seller, manufacturer, rating, attributes and images, plus product pages and reviews, for price tracking. |
| [Houzz Discussions, Stories & Videos Scraper: Forum Data](https://apify.com/happyendpoint/houzz-discussions-stories-scraper) | Read the Houzz community forum and its magazine. List threads by keyword, tag, country or kind, open one for the full question, poll and answers, browse stories with their sections and comments, and list project videos by project. |
| [Houzz Photos & Ideabooks Scraper: Design Ideas by Room](https://apify.com/happyendpoint/houzz-photos-ideabooks-scraper) | Search Houzz design photos by keyword, room, style, colour, budget or metro area. Open a photo for its image set, project, ideabooks and tagged products, read its comments, find similar photos, search ideabooks and list the photos saved inside one. |
| [Houzz Professional Details Scraper: Phone, Website, Rating](https://apify.com/happyendpoint/houzz-professional-details-scraper) | Look up one Houzz professional by user ID or profile link and get its full profile in one row: business and contact names, phone, website, social links, address, license number, rating and aspect scores, cost estimate, services, areas served and badges. For vetting contractors and CRM upkeep. |
| [Houzz Professional Reviews Scraper: Ratings and Replies](https://apify.com/happyendpoint/houzz-professional-reviews-scraper) | Pull the client reviews of one Houzz professional by its professional ID: star rating, full text, the reviewer's relationship to the job, posted and edited dates, likes, photos, reviewer name and every reply from the business. Sort newest, oldest, best or worst first, up to 1,000 reviews a run. |
| [Houzz Scraper: Pros, Reviews and Projects](https://apify.com/happyendpoint/houzz-professionals-scraper) | Find Houzz contractors, architects and interior designers by trade and place in 15 countries. Get business phone, website, address, rating and cost estimate, up to 1,000 client reviews per run with the reply of the business, plus portfolio photos and projects, for lead lists and reputation research. |

### Ninja

ananinja.com, Saudi Arabia and the GCC. Also: [Ninja scraper guide](https://happyendpoint.com/ninja-scraper?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [API](https://happyendpoint.com/library/ninja-api?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [GitHub repo](https://github.com/happyendpointhq/ninja-api).

| Actor | What it collects |
|---|---|
| [Ninja Grocery Product Scraper: Prices and Catalog](https://apify.com/happyendpoint/ninja-saudi-grocery-product-scraper) | Read the grocery, beauty and pharmacy catalog that Ninja serves in Saudi Arabia: find the stores at a delivery point, then search products, browse a category or brand, and get prices, discounts, units, categories and brands for price monitoring. |
| [Ninja Scraper: Saudi Restaurants and Delivery](https://apify.com/happyendpoint/ninja-saudi-restaurant-scraper) | Find restaurants that deliver to any point in Saudi Arabia on Ninja. Get branch name, open status, rating, delivery distance and fee, running offers and matching dishes. Filter by cuisine, free delivery, top rating or offers, or open a branch. |
| [Ninja Food Deals Scraper: Offers, Banners and Searches](https://apify.com/happyendpoint/ninja-saudi-food-deals-scraper) | Pull the discount campaigns Ninja runs for restaurants at any delivery point in Saudi Arabia: campaign titles, the discounted dishes with their old and new prices, home page collections and banners, plus search suggestions and trending keywords for market research. |
| [Ninja Saudi Menu Scraper: Dishes, Prices, Delivery Fees](https://apify.com/happyendpoint/ninja-saudi-menu-scraper) | Read the full menu of one Ninja branch in Saudi Arabia: every section and dish with variants, prices in riyals and stock, calories and allergens where listed, plus its delivery fee bands (with the free delivery threshold where the branch sets one), its discounted dishes and suggested add-ons. |
| [Ninja Stock & Offers Scraper: Promotions and Search Trends](https://apify.com/happyendpoint/ninja-saudi-stock-offers-scraper) | Monitor what Ninja grocery stores in Saudi Arabia stock and promote: live stock counts per product, store promotions with buy-and-get terms, promoted product slots, merchandising tags, story banners and the most searched shopping phrases with their frequencies. |

### Ikea

ikea.com, Global. Also: [Ikea scraper guide](https://happyendpoint.com/ikea-scraper?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [API](https://happyendpoint.com/library/ikea-pro?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [GitHub repo](https://github.com/happyendpointhq/ikea-api).

| Actor | What it collects |
|---|---|
| [Ikea Scraper](https://apify.com/happyendpoint/ikea-scraper) | IKEA scraper & API: search the IKEA catalog by keyword and extract real-time product data: names, prices, ratings, images and full product details for many countries. Sort by price, rating, newest or popularity. Furniture price monitoring, no proxies needed. Export to JSON, CSV, Excel. Wayfair. |
| [IKEA Products by Category](https://apify.com/happyendpoint/ikea-products-bycategory) | IKEA category scraper & API: extract products from any IKEA category page with real-time prices, ratings, images and product details for many countries. Sort by price, rating, newest or popularity. Furniture price monitoring and catalog data, no proxies needed. Export to JSON, CSV, Excel. Wayfair. |

### iGraal

igraal.com, France, Germany, Spain and Poland. Also: [iGraal scraper guide](https://happyendpoint.com/igraal-scraper?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [API](https://happyendpoint.com/library/igraal-api?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors).

| Actor | What it collects |
|---|---|
| [iGraal Merchants and Cashback Rates Scraper](https://apify.com/happyendpoint/igraal-merchants-cashback-scraper) | Get the shops listed on iGraal and Shoop in France, Germany, Poland and Spain. Each row gives the shop name, its website, the network behind it, a grade and the number of live coupons. Open one shop for its cashback rate tiers and conditions, or follow its rate changes. |

### Kohls

kohls.com, United States. Also: [Kohls scraper guide](https://happyendpoint.com/kohls-scraper?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [API](https://happyendpoint.com/library/kohls-data?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [GitHub repo](https://github.com/happyendpointhq/kohls-api).

| Actor | What it collects |
|---|---|
| [Kohl's Scraper](https://apify.com/happyendpoint/kohls-scraper) | Kohl's scraper & API: extract Kohls.com product data with real-time prices, sale prices, discounts, ratings, availability, reviews, Q&As, categories and store locations. Search by keyword with brand, size, color and price filters. Price monitoring, retail analytics. No proxies. Macy's alternative. |

### Sephora

sephora.com, United States. Also: [Sephora scraper guide](https://happyendpoint.com/sephora-scraper?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [API](https://happyendpoint.com/library/sephora-api?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [GitHub repo](https://github.com/happyendpointhq/sephora-api).

| Actor | What it collects |
|---|---|
| [Sephora Scraper](https://apify.com/happyendpoint/sephora-scrapper) | Sephora scraper & API: extract real-time Sephora.com data for the US and Canada: product prices, ratings, reviews, ingredients, brands, categories and store locations. Search by keyword, category or brand with price and rating filters. Beauty and cosmetics data, no proxies needed. Ulta alternative. |

### Tesco

tesco.com, United Kingdom and Ireland. Also: [Tesco scraper guide](https://happyendpoint.com/tesco-scraper?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [API](https://happyendpoint.com/library/tesco-data?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors).

| Actor | What it collects |
|---|---|
| [Tesco Scraper](https://apify.com/happyendpoint/tesco-scraper) | Tesco scraper & API: extract real-time Tesco UK and Ireland grocery data: product prices, product details, keyword search results, category pages and the full category tree. Grocery price tracking and supermarket analytics. No proxies needed. Export to JSON, CSV, Excel. Sainsbury's alternative. |

## Travel

### Vrbo

vrbo.com, Global. Also: [Vrbo scraper guide](https://happyendpoint.com/vrbo-scraper?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [API](https://happyendpoint.com/library/vrbo-api?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors).

| Actor | What it collects |
|---|---|
| [Vrbo Scraper: Vacation Rentals, Prices and Ratings](https://apify.com/happyendpoint/vrbo-vacation-rental-search-scraper) | Search Vrbo vacation rentals in the US, France, Germany, New Zealand and Australia by destination, map point, map area or search page link. Each result has the rental name, a short summary, nightly price, guest score and review count. Filters cover dates, guests, beds, amenities and booking options. |
| [Vrbo Price and Availability Scraper: Rates and Calendar](https://apify.com/happyendpoint/vrbo-price-availability-scraper) | Track one Vrbo rental by property ID: the booking calendar day by day with minimum stay and arrival days, the full price of a stay for your dates and guests under each rate plan with fees and taxes, and the refund deadlines of the stay. Made for rate monitoring and availability tracking. |

### Priceline

priceline.com, Global. Also: [Priceline scraper guide](https://happyendpoint.com/priceline-scraper?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [API](https://happyendpoint.com/library/priceline-pro?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors), [GitHub repo](https://github.com/happyendpointhq/priceline-api).

| Actor | What it collects |
|---|---|
| [Priceline Hotels Scraper](https://apify.com/happyendpoint/priceline-hotels-scraper) | Priceline hotel scraper & API: extract real-time hotel prices, room rates, availability, star and guest ratings, amenities, photos and verified reviews for any city and dates. Hotel price monitoring and travel/OTA data. No proxies or location IDs needed. Export CSV, Excel. Booking.com alternative. |

## How to run an actor

1. Open the actor on the Apify Store and sign in to Apify.
2. Fill in the input form. Each actor page documents its input fields and shows an example output.
3. Start the run, or schedule it to run daily or weekly.
4. Download the dataset as JSON, CSV or Excel, or send it on with an Apify integration (Make, Zapier, n8n, Google Sheets and others).

To run an actor from code, use the [Apify API](https://docs.apify.com/api/v2) or the official clients for
[Python](https://docs.apify.com/api/client/python) and [JavaScript](https://docs.apify.com/api/client/js). The actor ID is
`happyendpoint/<actor-name>`, for example `happyendpoint/redfin-sold-homes-scraper`.

## FAQ

### What is an Apify actor?

A program that runs on the Apify cloud platform. You give it an input, it runs, and it stores the results in a dataset you can export or read through the Apify API.

### How much does it cost to run these actors?

Pricing is set per actor and shown on each actor page on the Apify Store. Runs are billed through your Apify account.

### Should I use an actor or an API?

Use an actor for scheduled runs and exported files without hosting anything. Use an API when your application needs live data on each request. Where a platform has both, its section above links to each.

### What if the platform I need is not listed?

Email hello@happyendpoint.com with the platform and the fields you need, or see [custom datasets](https://happyendpoint.com/custom-datasets?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors).

## Related repos

- [awesome-real-estate-apis](https://github.com/happyendpointhq/awesome-real-estate-apis) - real estate APIs and data sources by country, including free and official ones
- [awesome-ecommerce-data-apis](https://github.com/happyendpointhq/awesome-ecommerce-data-apis) - ecommerce, retail and price data sources
- [redfin-api](https://github.com/happyendpointhq/redfin-api) - Redfin API and scraper examples
- [uae-real-estate-api](https://github.com/happyendpointhq/uae-real-estate-api) - Bayut and Property Finder listings and Dubai transactions
- [happyendpoint-mcp](https://github.com/happyendpointhq/happyendpoint-mcp) - an MCP server for the same data, for AI assistants

---

## Disclaimer

Happy Endpoint is an independent provider. This project is **not affiliated
with, endorsed by, sponsored by, or connected to** any of the websites,
platforms, retailers, or marketplaces referenced here, or to Apify.

All product names, brands, trademarks, and registered trademarks are the
property of their respective owners. Any reference to them is descriptive only,
to identify the subject matter of the data, and does not imply any association
or endorsement.

Users are responsible for ensuring their use of any data complies with
applicable laws and the terms of service of the relevant source.

---

## About Happy Endpoint

[Happy Endpoint](https://happyendpoint.com/?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors) builds and maintains data APIs, Apify actors and
datasets for property portals, retailers, and marketplaces.

- APIs: [happyendpoint.com/library](https://happyendpoint.com/library?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors)
- Datasets: [happyendpoint.com/datasets](https://happyendpoint.com/datasets?utm_source=github&utm_medium=readme&utm_campaign=happyendpoint-apify-actors)
- Documentation: [docs.happyendpoint.com](https://docs.happyendpoint.com)
- Contact: hello@happyendpoint.com

## Licence

MIT. See [LICENSE](LICENSE).
