# How to Automate Competitors’ & Benchmark Analysis With Python

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=automate-competitors-benchmark-analysis&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=automate-competitors-benchmark-analysis&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=automate-competitors-benchmark-analysis&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=automate-competitors-benchmark-analysis&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

- [What is automated competitor benchmark analysis?](#what-is-automated-competitor-benchmark-analysis)
- [Using Oxylabs’ solution to retrieve the SERPs results](#using-oxylabs-solution-to-retrieve-the-serps-results)
- [Scraping URLs of the top results](#scraping-urls-of-the-top-results)
- [Obtaining the off-page metrics](#obtaining-the-off-page-metrics)
- [Obtaining the Page Speed metrics](#obtaining-the-page-speed-metrics)
- [Converting Python list into a dataframe and exporting it as an Excel file](#converting-python-list-into-a-dataframe-and-exporting-it-as-an-excel-file)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

Doing competitors’ or benchmark analysis for SEO can be a burdensome task as it requires taking into account many factors which usually are extracted from different data sources. 

The purpose of this article is to help you automate the data extraction processes as much as possible. After learning how to do this, you can dedicate your time to what matters: the analysis itself and coming up with actionable insights to strategize.

For a detailed explanation, see our [blog post](https://oxylabs.io/blog/how-automate-competitors-benchmark-analysis?utm_source=github&utm_medium=referral&utm_content=automate-competitors-benchmark-analysis&groupid=877).

## What is automated competitor benchmark analysis?

Competitor benchmark analysis is the routine of taking the pages that rank for your keywords and
measuring them on the factors you care about — authority, backlinks, load speed — so your own pages
can be compared against them. Done by hand it is a morning of copying numbers between tabs, and it
is stale by the time it is finished.

Automating it turns that into a script: query the search results, keep the top URLs, request the
off-page and performance metrics for each, and write everything into one spreadsheet. This guide
builds exactly that pipeline in Python, ending with an Excel export you can hand to someone else.

> **About this guide:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. It is kept for customers who already use Web Scraper API. If you are new to Oxylabs, use [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=automate-competitors-benchmark-analysis&groupid=877) and the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=automate-competitors-benchmark-analysis&groupid=877) instead.

## Using Oxylabs’ solution to retrieve the SERPs results

```python
import requests

keyword = "<your_keyword>"

payload = {
    "source": "SEARCH_ENGINE_search",
    "domain": "com",
    "query": keyword,
    "parse": "true",
}

response = requests.request(
    "POST",
    "https://realtime.oxylabs.io/v1/queries",
    auth=("<your_username>", "<your_password>"),
    json=payload,
)

list_comparison = [
    [x["url"], x["title"]]
    for x in response.json()["results"][0]["content"]["results"]["organic"]
]
```

Viewing the results:

```python
>>> print(list_comparison)
[
    ["https://example.com/result/example-link", "Example Link - Example"],
    ["https://more-examples.net", "Homepage - More Examples"],
    ["https://you-searched-for.com/query=your_keyword", "You Searched for 'your_keyword'. Analyze your search now!"],
]
```

## Scraping URLs of the top results

```python
import requests
from bs4 import BeautifulSoup

for y in list_comparison:
    try:
        print("Scraping: " + y[0])
        html = requests.request("get", y[0])
        soup = BeautifulSoup(html.text)

        try:
            metatitle = (soup.find("title")).get_text()
        except Exception:
            metatitle = ""

        try:
            metadescription = soup.find("meta", attrs={"name": "description"})["content"]
        except Exception:
             metadescription = ""

        try:
            h1 = soup.find("h1").get_text()
        except Exception:
            h1 = ""

        paragraph = [a.get_text() for a in soup.find_all('p')]
        text_length = sum(len(a) for a in paragraph)
        text_counter = sum(a.lower().count(keyword) for a in paragraph)
        metatitle_occurrence = keyword in metatitle.lower()
        h1_occurrence = keyword in h1.lower()
        metatitle_equal = metatitle == y[1]        
        y.extend([metatitle, metatitle_equal, metadescription, h1, paragraph, text_length, text_counter, metatitle_occurrence, h1_occurrence])

    except Exception as e:
        print(e)
        y.extend(["No data"]*9)
```

## Obtaining the off-page metrics

```python
import time
from mozscape import Mozscape

client = Mozscape("<MOZ username>", "<MOZ password>")

for y in list_comparison:
    try:
        print("Getting MOZ results for: " + y[0])
        domainAuthority = client.urlMetrics(y[0])
        y.extend([domainAuthority["ueid"], domainAuthority["uid"], domainAuthority["pda"]])
    except Exception as e:
        print(e)
        time.sleep(10)  # Retry once after 10 seconds.
        domainAuthority = client.urlMetrics(y[0])
        y.extend([domainAuthority["ueid"], domainAuthority["uid"], domainAuthority["pda"]])
```

## Obtaining the Page Speed metrics

```python
import json

pagespeed_key = "<your page speed key>"


for y in list_comparison:
    try:

        print("Getting results for: " + y[0])
        url = "https://www.googleapis.com/pagespeedonline/v5/runPagespeed?url=" + y[0] + "&strategy=mobile&locale=en&key=" + pagespeed_key
        response = requests.request("GET", url)
        data = response.json() 

        overall_score = data["lighthouseResult"]["categories"]["performance"]["score"] * 100
        fcp = data["loadingExperience"]["metrics"]["FIRST_CONTENTFUL_PAINT_MS"]["percentile"]/1000
        fid = data["loadingExperience"]["metrics"]["FIRST_INPUT_DELAY_MS"]["percentile"]/1000
        lcp = data["loadingExperience"]["metrics"]["LARGEST_CONTENTFUL_PAINT_MS"]["percentile"]
        cls = data["loadingExperience"]["metrics"]["CUMULATIVE_LAYOUT_SHIFT_SCORE"]["percentile"]/100



        y.extend([fcp, fid, lcp, cls, overall_score])

    except Exception as e:
        print(e)
        y.extend(["No data", "No data", "No data", "No data", overall_score])
```

## Converting Python list into a dataframe and exporting it as an Excel file

```python
import pandas as pd

df = pd.DataFrame(list_comparison)
df.columns = ["URL","Metatitle SERPs", "Metatitle Onpage","Metatitle Equal", "Metadescription", "H1", "Paragraphs", "Text Length", "Keyword Occurrences Paragraph", "Metatitle Occurrence", "Metadescription Occurrence", "Equity Backlinks MOZ", "Total Backlinks MOZ", "Domain Authority", "FCP", "FID","LCP","CLS","Overall Score"]
df.to_excel('<filename>.xlsx', header=True, index=False)
```

If you wish to find out more, see our [blog post](https://oxylabs.io/blog/how-automate-competitors-benchmark-analysis?utm_source=github&utm_medium=referral&utm_content=automate-competitors-benchmark-analysis&groupid=877).

## Practical use cases

| Use case | What it shows |
| --- | --- |
| Collecting SERP results | A search query sent through the API, returning the ranking pages |
| Extracting the top URLs | The result set reduced to the competitor pages worth measuring |
| Off-page metrics | Domain and backlink figures pulled for each of those URLs |
| Page speed metrics | PageSpeed data requested per URL and read out of the response |
| Assembling the data set | Every metric joined into one pandas DataFrame |
| Exporting the report | The finished frame written to an Excel file for sharing |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=automate-competitors-benchmark-analysis&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### What does this pipeline actually collect?

The ranking URLs for a query, their off-page metrics, and their Page Speed figures — joined into a single DataFrame and exported to Excel. Each step is a section above.

### Why automate the SERP collection rather than copying it?

Because results are personalised and localised, and because a benchmark is only useful repeated. A scripted query returns a clean, comparable result set every time you run it.

### Can I benchmark more than one keyword?

Yes — loop the whole pipeline over a list of queries and concatenate the frames before export. Nothing in the structure assumes a single search.

### How often should this run?

Often enough to see movement, rarely enough to stay useful: weekly suits most teams, daily where rankings are volatile. Schedule the script rather than running it by hand.

### What do I need to run it?

Python with pandas, Oxylabs API credentials for the search step, and a key for whichever off-page metrics provider you use. The setup is covered in the sections above.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=automate-competitors-benchmark-analysis&groupid=877) — managed fetching, rendering and parsing, and its [documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=automate-competitors-benchmark-analysis&groupid=877)
- [How to automate competitors' benchmark analysis](https://oxylabs.io/blog/how-automate-competitors-benchmark-analysis?utm_source=github&utm_medium=referral&utm_content=automate-competitors-benchmark-analysis&groupid=877) — the full write-up
- [SEO monitoring](https://github.com/oxylabs/seo-monitoring) — a scheduled monitoring pipeline built on the same idea
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=automate-competitors-benchmark-analysis&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=automate-competitors-benchmark-analysis&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
