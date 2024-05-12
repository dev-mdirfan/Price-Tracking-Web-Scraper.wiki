Welcome to the Price-Tracking-Web-Scraper wiki!

Project Name: Price tracking Web-Scraping

Real Legitimate Potential to make you a ton of money

**Web Scraping:**

Ability to collect the real-time data about travel, ecommerce, health-care, real-estate. You name it is already multi billion dollar industry.

## Functionality

Product Search Tool
- To analyse ecommerce prices
- Goes to Amazon & it will automatically scrape Amazon every single day for all of the different products.
- You can track another product
- Search for one time
- Or add it to my tracked product list to be automatically updated & run every single day.

1. Enable / Disable tracking of product
2. Add a new product that you want to track.
3. View the individual prices for these products.
4. Gives the current prices & any price change since last time scraper run.

On details page: all information:

1. Product URL
2. View Source
3. Newest price time current price
4. Graph represent whole history of a product from when this web scraper has been running.

The way this works is every single day, It automatically scrapes all of your tracked products & then gives you any updates on them.

## Tech Stack Used

- Frontend written in ReactJs
- Backend written in Flask with Python
- Actual scraper separate process from backend using playwright.
- Automation script which is very simple and just automatically sends a API request to my backend every day.
- App is connected to local SQLite database to store all of scrapped data.
- Setup different database tables using SQLAlchemy
- Bunch of different endpoints.
- Routes : `/results`
    - Web scraper submits its results
    - API really allows the web scraper to interact with database & backend.

## Idea and Problems

**The Potential:**

Imagine you are a drop shipper or an e-commerce seller & you are constantly completing against hundreds maybe even thousands of competitors, where your main differentiation is price or may be stock / availability.

- If you had access to real-time information and were able to to undercut your competitors prices or raise your prices when your competitors went low or out of stock.
- Think about how much money that could potentially make you.
- Do you have access to real-time information this content $4 million business decisions. And if you can provide that data to different clients or people who can cut of those profits.

**Idea / Purpose :**

We set out to build an automated web scraper that would scan ecommerce marketplaces for products of interest for either me or my clients.

- Automatically tracking their prices.
- And alerting me or my clients of any changes in those prices such that we could react and modify our prices so that we could take advantage of an opportunity.

### Process

- Use a framework (Like Playwright / Selenium)
- Setup a web scraper
- Go to the website
- scan a product
- Parse the HTML
- Grab the prices of the product
- Store that in the database
- Scan the database (see if there's been any changes since the last time we updated that product).

Then we can run the scanner automatically at a set increment. So every day, every hour, every minute, whatever increment I choose.

### Problems

**Issues you may encountered!:**

Most companies are going actively block you from grabbing this type of information, or even if they do provide an API, you are most likely going to deal with rate limiting out-of-data information and a whole bunch of other issues that can completely ruin the whole point of even having this system.
- Rate Limiting
- Out of Date Information
- Other Issues


Every time we attempt to do this, my IP address got blocked.

- I got stuck behind CAPTCHAs
- Got completely denied & shut out of the website.

After just a few attempts at scraping it. Now it turns out website are pretty smart, they detect bots and they really don't want you scraping their website.

### Solution

**Bright Data:** Essentially automatically unblock browser for you.

- It'll automatically solve CAPTCHAs
- Give access to their scraping browser which works with puppeteer selenium and playright.

It will -
1. Connect to proxy Network
2. Rotate your IP address
3. Automatically solve CAPTCHAs

Essentially allows you unguided access into a website and to perform web scraping. It also allows you to scaling meaning you can run 100 of instances of my scraper at the exact same time & I wasn't limited to a single instance whatever my local machine could handle.

## References

- YouTube: Tech With Tim https://www.youtube.com/watch?v=DJnH0jR8y5Q
