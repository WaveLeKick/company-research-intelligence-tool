[Company Research Intelligence Tool](https://apify.com/easyapi/company-research-intelligence-tool?fpr=data)

## 📊 Overview

The **Company Research Intelligence Tool** is a powerful Apify actor that performs comprehensive research on any company using just its domain name. This actor leverages advanced APIs to gather detailed company information, creating a complete business intelligence report that includes demographic data, funding information, web traffic trends, and competitive analysis.

## ✨ Features

- 🏢 **Company Profile** - Extract comprehensive company information including industry classification, business challenges, and operational details
- 💰 **Funding Data** - Access investment rounds, funding amounts, and financial history
- 📈 **Web Traffic Analysis** - Understand website performance and visitor demographics
- 🥇 **Competitor Intelligence** - Identify key competitors and their comparative strengths/weaknesses
- 👥 **Decision Makers** - Discover key executives and decision-makers within the organization
- 🌐 **Social Media Presence** - Analyze the company's social footprint and engagement metrics

## 🚀 Use Cases

- **Market Research** - Gather in-depth intelligence on potential clients or competitors
- **Sales Prospecting** - Identify key decision-makers and understand company pain points
- **Investment Analysis** - Evaluate companies for potential investment opportunities
- **Competitive Intelligence** - Monitor competitors and understand their market positioning
- **Business Development** - Find partnership opportunities with complementary businesses

## 💡 Input Configuration

The actor requires only a company domain name (e.g., "apple.com") to generate a complete research report. Simply enter the domain, and the actor will handle the rest!

## 📋 Output Data

The actor produces a structured JSON output containing:

- Detailed company profile and categorization
- Business challenges and opportunities
- Competitive landscape analysis
- Decision-maker information with contact details
- Financial data and funding history
- Website traffic statistics and trends

## 🔄 Integration Possibilities

- Connect with CRM systems to enrich prospect data
- Feed into business intelligence dashboards
- Combine with other Apify actors for enhanced data collection
- Export to spreadsheets or databases for further analysis

## 🛠️ Technical Details

This actor uses secure API connections with proper authentication to ensure reliable data retrieval. The process is optimized for speed and accuracy, delivering comprehensive company intelligence in minutes.

## 🔗 Related Actors

Looking for more data collection tools? Check out these other powerful actors:

### Input Example

A full explanation of an input example in JSON.

```
{
    "domain": "apple.com"
}
```

### Output sample

The results will be wrapped into a dataset which you can always find in the **Storage** tab. Here's an excerpt from the data you'd get if you apply the input parameters above:

And here is the same data but in JSON. You can choose in which format to download your data: JSON, JSONL, Excel spreadsheet, HTML table, CSV, or XML.

```
[
    {
        "domain": "apple.com",
        "data": {
            "company_data": {
                "company": {
                    "business_challenges": "### Top 3 Business Challenges Discussed in the AAPL Earnings Call:\n\n1. **Macroeconomic Environment**:\n   - Tim Cook and Luca Maestri highlighted the challenges posed by an uneven macroeconomic environment, which impacts consumer spending and overall market conditions. This includes foreign exchange headwinds and inflationary pressures affecting product gross margins.\n\n2. **Product Revenue Declines**:\n   - Specific product categories such as iPhone, iPad, and Wearables, Home, and Accessories saw year-over-year revenue declines. For instance, iPhone revenue was down 10% due to a difficult comparison with the previous year, and iPad revenue was down 17% due to challenging comparisons with the previous year's product launches.\n\n3. **Competitive Market in China**:\n   - Despite some growth in iPhone sales in Mainland China, the overall Greater China segment saw an 8% decline. Tim Cook acknowledged that China remains the most competitive market in the world, which poses ongoing challenges for maintaining and growing market share.",
                    "category": {
                        "gicsCode": "45103010",
                        "industry": "Internet Software & Services",
                        "industryGroup": "Software & Services",
                        "naics6Codes": [
                            "511210"
                        ],
                        "naics6Codes2022": [
                            "513210"
                        ],
                        "naicsCode": "51",
                        "sector": "Information Technology",
                        "sic4Codes": [
                            "7372"
                        ],
                        "sicCode": "73",
                        "subIndustry": "Internet Software & Services"
                    },
                    "competitors_analysis": [
                        {
                            "description": "Samsung is a South Korean multinational conglomerate known for its wide range of electronics, including smartphones, tablets, and home appliances.",
                            "name": "Samsung",
                            "primary_difference": "Samsung offers a broader range of consumer electronics and home appliances compared to Apple's focus on personal electronics and software.",
                            "website_domain": "samsung.com"
                        },
                        {
                            "description": "Google is an American multinational technology company specializing in Internet-related services and products, including online advertising, search engine, cloud computing, and hardware.",
                            "name": "Google",
                            "primary_difference": "Google's primary focus is on software and services, particularly in search and advertising, whereas Apple focuses more on hardware and integrated ecosystems.",
                            "website_domain": "google.com"
                        },
                        {
                            "description": "Microsoft is an American multinational technology company that develops, manufactures, licenses, supports, and sells computer software, consumer electronics, and personal computers.",
                            "name": "Microsoft",
                            "primary_difference": "Microsoft is more focused on software and enterprise solutions, such as Windows OS and Office Suite, while Apple emphasizes consumer hardware and integrated software.",
                            "website_domain": "microsoft.com"
                        },
                        {
                            "description": "Huawei is a Chinese multinational technology company that provides telecommunications equipment and sells consumer electronics, including smartphones and tablets.",
                            "name": "Huawei",
                            "primary_difference": "Huawei has a strong presence in telecommunications infrastructure, which is not a focus for Apple, and it also offers a wide range of consumer electronics.",
                            "website_domain": "huawei.com"
                        },
                        {
                            "description": "Sony is a Japanese multinational conglomerate corporation known for its electronics, gaming, entertainment, and financial services.",
                            "name": "Sony",
                            "primary_difference": "Sony has a diverse portfolio that includes gaming (PlayStation), entertainment (movies and music), and financial services, whereas Apple focuses primarily on personal electronics and software.",
                            "website_domain": "sony.com"
                        }
                    ],
                    "crunchbase": {
                        "handle": "organization/apple"
                    },
                    "decision_makers": [
                        [
                            "Name",
                            "Title"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAAG1_uIBm7OwUJGZDdT4OHyCj7drPsA0L9U' target='_blank'>Gábor G.</a>",
                            "CEO"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAACAGRvABcg_gjaIGFYXs_hHUCeASWFR1pio' target='_blank'>Peter Wangaki</a>",
                            null
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAABPz7zYB13KQ9zH1JUmerAAGCYxUTlS9l2Y' target='_blank'>Young-jun Kim</a>",
                            null
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAEqw0_8BzlWWdPU-bs4MQELp7lgLsK6C2_Y' target='_blank'>Coco Puffs</a>",
                            "Chief Executive Officer"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAErVvgsBGL85tLRGWC01K7yUcf0CKn4jSpo' target='_blank'>Dhyaan Manganahalli</a>",
                            "Chief Executive Officer"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAEraWUABHJYhvk6pAhZD41e790AgaTAolw4' target='_blank'>William R</a>",
                            "Chief Executive Officer"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAErlb64BWzbmqH7CoNtULtysFLp6IXhYhVI' target='_blank'>saitama undefined</a>",
                            "Chief Executive Officer"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAAGTgfQBZImyv7v7wEZglfjv5Yq1ibvPGsw' target='_blank'>Robert LaRash</a>",
                            "Research Assistant"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAA0AkAwBQgM9BourbwfbdJ9FY9YpqCuLxPw' target='_blank'>Moritz Kugler</a>",
                            "King CEO"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAErKA6IB4-I5Im6pTXmkOqlVbx6tP7B535o' target='_blank'>DSGFDSFG DSFGFDSG</a>",
                            "CEO"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAACKiWNwBNsH2u_k_VOuiZQzcs4HcvWjHANM' target='_blank'>Steve Krause</a>",
                            "Chief Executive Officer"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAADhv7VgBycd2lXFXiHKyxr6ZwVS63Cm_6oU' target='_blank'>Sandy Martens</a>",
                            "CEO"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAACbHMZEBqbWE11aaaf8OyE9yUU1Pwndo5ms' target='_blank'>Shabeen Ashfak</a>",
                            "Chief Executive Officer"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAAKZ_4QBIw8GCk81q9gksxSO8oFGKXv8wD4' target='_blank'>Stephane Imberdis</a>",
                            null
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAADyKQdABL3ApsJ20IFCwvVOhmcJP0xFrhgk' target='_blank'>Carol Mccarthy</a>",
                            "Chief Technology Officer"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAADpAJEwB9lNv1MmSguhUU5k3YKRmRl-1eHs' target='_blank'>Arif Setiawan</a>",
                            "CMO"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAC7CzoQBFTOrCnE5xOiqYmY9Y0Hh5tuQDBE' target='_blank'>Shah Saoud</a>",
                            "Chief Executive Officer"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAErfglsBk_ridtSQap7whEju7dOiWwWJtxA' target='_blank'>Ollie Guyton</a>",
                            "Chief Executive Officer"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAErMEjgBUPrIToUuiF4oUc9II2pPFhB9qow' target='_blank'>shsj heje</a>",
                            "Chief Executive Officer"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAADKRTQkBdA8S8eWdLBk2S7HvFiLy8hlzruE' target='_blank'>Karam Moore</a>",
                            "Chief Financial Officer"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAADI4xmABYlpslz6QB9LPGfoX5AUwgGLTl3U' target='_blank'>Michel Bösiger</a>",
                            "CEO"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAAgjoaoB1W83jXbQPp4R725eYDE3whYb06I' target='_blank'>Edmond Matafu</a>",
                            "Chief Executive Officer"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAELPFo0Bb5TrtzG9GngsrYt9Gi3ck34obBA' target='_blank'>Ashish Jain</a>",
                            "Chief Executive Officer"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAAB02XwBneeCdE6mV3TYfkl4CfQi0Y_LQxs' target='_blank'>Philip Luongo</a>",
                            "Senior Producer, Marcom—iTunes Retail"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAAvUpasBKQSo2mcEoTu5EUb8fV_lCuYxz20' target='_blank'>Tomotaka Inoue</a>",
                            null
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAB6kTKkB97yeGRS4q9t1ClSRLaOM547QE6w' target='_blank'>Mohammed Hafizur Jalil</a>",
                            "Chief Executive Officer"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAARAIEABQgk9CLamKEikdQbCY46KABxEEZI' target='_blank'>Tapas Sahoo</a>",
                            "Chief Executive Officer"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAACR4r_kBDdaSk29olkNAigtpMm5PtkSdw18' target='_blank'>Joaquin Gonzalez</a>",
                            null
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAEq0lbABVR2v9FZqmnbPveJBaQxiv3s-TmM' target='_blank'>Isis Boer</a>",
                            "CEO"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAErBfcUBD2wdvWtvvuIuLACNw7LM-W7D5DU' target='_blank'>Explore Localization</a>",
                            "Chief Executive Officer"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAErbQkIBYpY-W5NWRWg0-4ZsZVgkiyEn8yk' target='_blank'>Robert Zhang</a>",
                            "Chief Executive Officer"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAEVS2S8B3oZcOqu4sKcR1AHG-i4tZ7k5vec' target='_blank'>Wei Jing Ow</a>",
                            "Chief Executive Officer"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAEq5beABPO62hie9hgvRktcnbMr1-BQUt0o' target='_blank'>Narasimha undefined</a>",
                            "Chief Executive Officer"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAANE2oQBCGfc1pRLojLGcdWMgRoMZimqxL4' target='_blank'>Rick Kuntz</a>",
                            "CEO"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAABUQdxcBZEhhoipOHWArZqxwVHyEsNVl4J0' target='_blank'>Jason Reed</a>",
                            "Chief Executive Officer"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAEFVMtwBuexL7Qr6oiZz2x5RXGV4F03Jk48' target='_blank'>Ires Oliveira</a>",
                            "CEO"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAACS65tsB4WYFcYrhIE8R1Cll91mTlIIt7lE' target='_blank'>Dhani Al-bukhori</a>",
                            null
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAErd1swBZrjqVeGw8XgGUiTecS2z-0K9TAw' target='_blank'>Sean Kremsky</a>",
                            null
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAErWHcoBWMYT9EbFKJ2_zwzG7u8V3WqVQZI' target='_blank'>Juan Lira</a>",
                            "CEO"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAErGtS8BmEj9addldm2BJAyucqlDVz_VobM' target='_blank'>bob joes</a>",
                            "Chief Executive Officer"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAADu5DQB8EnTFnmtppQz7Vxvp3qxYShxRik' target='_blank'>Jeff Jones</a>",
                            null
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAErTtHABRf2W2hFd6bZXJ-N4Rj4JPjtmb1g' target='_blank'>Sebastian Doering</a>",
                            "CEO"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAEq-3-EBbqicF1uYa_L1S9M44vw0Q0-V7eQ' target='_blank'>Adrian Nawabi</a>",
                            "Chief Executive Officer"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAEq8bhcBHrbbahzXdJevlRXyzp5lOunoyT8' target='_blank'>Ved Chary</a>",
                            "CEO of Apple"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAErVkJgB-WbsBjNK_q5qTe72-WDoNOi_pa0' target='_blank'>ERGRES GESRGERS</a>",
                            "Chief Executive Officer"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAEq1q4QB4HEDPMKEIbHhUFQiWbcgLyigGoU' target='_blank'>Beulah Jennifer</a>",
                            "Chief Executive Officer"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAErYme0B8vcEM-Nb9fZP3r7vmthmhp1lwc4' target='_blank'>Berjin Tan</a>",
                            "CEO"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAErMimgBPhTJqjkKf6OI8ZMlOuLk5AGF1eY' target='_blank'>Graham Belt</a>",
                            "Chief Executive Officer"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAErgBdMBIPNkzn3wqblkJaTRfA3i4TZbf8c' target='_blank'>E J</a>",
                            "Chief Executive Officer"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAAAWqxwBDqTdmnMwqZR3cYS9DRA5QYZCrjw' target='_blank'>Ed Bindels</a>",
                            null
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAADtGK9QBss1rALJhe18YTDZc3oSvdhaNNiw' target='_blank'>John Kenneth Paul George Benjamin Arthur Conrad Yu (유승철)(유승훈)我也是這樣的人生觀</a>",
                            "Franchise Owner"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAABc0Sb0BYYUXewRII2vFLzasVh3XxxOOqG4' target='_blank'>MD Mustafizur Rahman Chowdhury</a>",
                            null
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAADcLu5oBvJNUdl5O9e9q6xGHSuzPjxFvQEU' target='_blank'>Simon Duong</a>",
                            "CEO Finance"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAACYvyHcBcRMTT3fQhtga2AeYeACWd1smEWs' target='_blank'>Kanchan Bainwal</a>",
                            "Chief Executive Officer"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAD_gSdIB-sNQJ38NEmyC3KVjtcQEZB6IXTg' target='_blank'>John Phan</a>",
                            "Chief Executive Officer"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAACVNTAYBjnUjH1V9XFvX8AqE0SAPU1aL00s' target='_blank'>Johan Tan</a>",
                            null
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAErHBdABZekghIfHm3CzMSR1QISkQpW7Kp4' target='_blank'>Darius Baby</a>",
                            "Chief Executive Officer"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAADzcTIEBENmKuRJx7Mzn72hLVNn29XICm1U' target='_blank'>Simon Dsouza</a>",
                            "Chief Executive Officer"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAEq9N_cBHuDkVmJ75cZQiKqZOLEgkDPLwJQ' target='_blank'>Rodrigo Sobral</a>",
                            "CEO"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAErWYp8BIzY8xQn06x4qLESW6m2oFuaB2EA' target='_blank'>Toto Anmeo</a>",
                            "CEO"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAEq-AoUBH58_K1xxRvzUlryMz6zN1viTR18' target='_blank'>Lawman Wring</a>",
                            "Chief Executive Officer"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAAx27CQB6n4YXq51uQ-VEwpDkTXlO0rQnWw' target='_blank'>Akshay Nambiar</a>",
                            "Chief Executive Officer"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAAA3G8IQBs6ys5u5aIH8JH1GuowGtUCPRFu8' target='_blank'>Apple Lab</a>",
                            null
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/ACwAABIkYUYBNhFvRUAl29t-Qa7p7i9b4tDThRE' target='_blank'>MR AMIT PATEL</a>",
                            "Co-Owner"
                        ]
                    ],
                    "description": "Apple is a multinational corporation known for designing, manufacturing, and marketing consumer electronics, personal computers, and software. Their innovative product development and world-class operations have made them a leader in the industry, with...",
                    "domain": "apple.com",
                    "domainAliases": [
                        "zpple.com",
                        "prismo.com",
                        "applefilmaker.com",
                        "itunesparty.com",
                        "apple.com.py",
                        "apple.buzz",
                        "applestoremilano.com",
                        "iphone4.com",
                        "itunes.berlin",
                        "applestore.gr",
                        "applecomputer-imac.com",
                        "skyvines.info",
                        "apple-hk.com",
                        "itunes.pk",
                        "intrinsity.com",
                        "camelaudio.com",
                        "itunes.ch",
                        "imac.gr",
                        "quicktimestreaming.net",
                        "macbookair.kr",
                        "wwwapple.ca",
                        "apple-online.com",
                        "itunesradio.co.nz",
                        "braeburncapital.com",
                        "mac.me",
                        "iphoneclaro.com.br",
                        "intrinsity.org",
                        "itunes12joursdecadeaux.fr",
                        "workflow.is",
                        "applecare.us",
                        "icloud.vn",
                        "marq.cc",
                        "icloud.de",
                        "itunesradio.ch",
                        "tidythemes.com",
                        "mach-os.net",
                        "ipod.com",
                        "mobileme.co.za",
                        "garageband.com",
                        "eworld.com",
                        "12diasderegalosdeitunes.co.cr",
                        "apple.es",
                        "ipod.gr",
                        "mac.tips",
                        "quicktimetv.info",
                        "applecomputerinc.com",
                        "theapplestore.org",
                        "desktopmovies.org",
                        "kingdomheartsunion.com",
                        "itunes.fr",
                        "schlaf-training.com",
                        "itunesstore.berlin",
                        "apple.com.de",
                        "ipod.berlin",
                        "apple.com.sv",
                        "applemusic.com.au",
                        "luxvuetechnology.de",
                        "applescript.info",
                        "apple-computers.us",
                        "nothingreal.com",
                        "itunes.com",
                        "apple.at",
                        "itunesradio.ae",
                        "ilife.eu",
                        "applestore.net.gr",
                        "itools.info",
                        "itunesradio.tn",
                        "12diasderegalosdeitunes.co",
                        "apple-oem.com",
                        "itunes12daysofgifts.com.kh",
                        "icloud.is",
                        "macossierra.com",
                        "itunesradio.es",
                        "ipod.co.nz",
                        "itunes12days.com",
                        "virgingates.com",
                        "qapple.com",
                        "apple.me",
                        "publishingsurvey.com",
                        "ipod.eu",
                        "imac.nl",
                        "imoviegallery.com",
                        "apple.com.au",
                        "qttv.net",
                        "itunesradio.cg",
                        "appleweb.net",
                        "velocityengine.com",
                        "ipodrip.ca",
                        "appstore.hk",
                        "apple.info",
                        "apple.co.uk",
                        "manifestyourbrilliance.com",
                        "iphonefc.com",
                        "alphapushpin.net",
                        "itunesradio.mn",
                        "apple.dk",
                        "ipod.com.fr",
                        "ipodnano.com",
                        "apple.it",
                        "iphone5.com"
                    ],
                    "earnings_report": "### Highlights from Apple's Q2 Fiscal Year 2024 Earnings Report:\n\n- **Revenue**: $90.8 billion, down 4% year-over-year.\n- **Earnings Per Share (EPS)**: Record of $1.53.\n- **Geographic Performance**: Revenue records in over a dozen countries, including Latin America, the Middle East, Canada, India, Spain, Turkey, and an all-time revenue record in Indonesia.\n- **Product Categories**:\n  - **iPhone**: Revenue of $46 billion, down 10% year-over-year.\n  - **Mac**: Revenue of $7.5 billion, up 4% year-over-year.\n  - **iPad**: Revenue of $5.6 billion, down 17% year-over-year.\n  - **Wearables, Home, and Accessories**: Revenue of $7.9 billion, down 10% year-over-year.\n- **Services**: All-time revenue record of $23.9 billion, up 14% year-over-year.\n- **Gross Margin**: 46.6%, up 70 basis points sequentially.\n- **Operating Expenses**: $14.4 billion, up 5% year-over-year.\n- **Net Income**: $23.6 billion.\n- **Operating Cash Flow**: $22.7 billion.\n- **Capital Return Program**: Returned over $27 billion to shareholders, including $3.7 billion in dividends and $23.5 billion in share repurchases. Authorized an additional $110 billion for share repurchases and raised the dividend by 4% to $0.25 per share.\n- **Outlook for June Quarter**: Expected total company revenue to grow low-single-digits year-over-year, with services expected to grow double-digits and iPad revenue to grow double-digits. Gross margin expected to be between 45.5% and 46.5%.\n\n### Key Points from CEO Tim Cook:\n- **Product Launches**: Thrilled with the launch of Apple Vision Pro and upcoming product announcements.\n- **Generative AI**: Significant investments in AI, with a focus on seamless hardware, software, and services integration.\n- **Market Performance**: Growth in iPhone revenue in Mainland China, with the iPhone 15 and iPhone 15 Pro Max being the best-selling smartphones in Urban China.\n- **Environmental Initiatives**: Apple has cut overall emissions by more than half since 2015 and is using more recycled materials in products.\n\n### Key Points from CFO Luca Maestri:\n- **Revenue Breakdown**: Products revenue was $66.9 billion, down 10% year-over-year, while services revenue set an all-time record of $23.9 billion.\n- **Gross Margin**: Products gross margin was 36.6%, and services gross margin was 74.6%.\n- **Capital Allocation**: Continued focus on getting to net cash-neutral over time, with significant share repurchases and dividend increases.\n\n### Analyst Q&A Highlights:\n- **Generative AI**: Seen as a key opportunity across products, with more details to be shared in the coming weeks.\n- **China Market**: Despite a competitive market, Apple saw growth in iPhone revenue in Mainland China.\n- **India Market**: Strong double-digit growth, with significant investments in retail, operations, and the developer ecosystem.\n- **Commodity Costs**: Favorable component costs, with memory prices starting to rise slightly.\n\nOverall, Apple reported strong financial performance with record EPS and significant growth in services, despite challenges in product revenue. The company remains optimistic about future opportunities, particularly in AI and emerging markets.",
                    "emailProvider": false,
                    "facebook": {
                        "handle": "137947732957611",
                        "likes": null
                    },
                    "foundedYear": 1976,
                    "founders": [
                        [
                            "Name",
                            "Role"
                        ],
                        [
                            "<a href='https://www.linkedin.com/in/woz/' target='_blank'>Steve Wozniak</a>",
                            "Co-Founder"
                        ]
                    ],
                    "funding_data": {
                        "highlights": "Backed By Matrix Partners India, Sequoia Capital, Venrock",
                        "investors": [
                            "Matrix Partners India",
                            "Berkshire Hathaway",
                            "Venrock",
                            "KB Securities",
                            "Sequoia Capital",
                            "Microsoft",
                            "Mike Markkula",
                            "Sam Shirazi Maqam"
                        ],
                        "last_at": "2021-04-30T00:00:00Z",
                        "last_total": null,
                        "last_type": "POST_IPO_EQUITY",
                        "rounds": 10,
                        "stages": [
                            [
                                "Series",
                                "Amount",
                                "Date"
                            ],
                            [
                                "POST IPO EQUITY",
                                "30M",
                                "2022年6月14日 星期二"
                            ],
                            [
                                "FUNDING ROUND",
                                "100K",
                                "2023年12月30日 星期六"
                            ],
                            [
                                "SERIES A",
                                "34M",
                                "2023年5月27日 星期六"
                            ]
                        ],
                        "total": 18271430000
                    },
                    "geo": {
                        "city": "Cupertino",
                        "country": "United States",
                        "countryCode": "US",
                        "lat": 37.3330288,
                        "lng": -122.0090292,
                        "postalCode": "95014",
                        "state": "California",
                        "stateCode": "CA",
                        "streetAddress": "1 Apple Park Way",
                        "streetName": "Apple Park Way",
                        "streetNumber": "1",
                        "subPremise": null
                    },
                    "glassdoor_report": "The average Glassdoor rating for apple.com is 4.2 out of 5 stars, based on over 43,483 reviews left anonymously by employees.",
                    "headcount_raw": [
                        {
                            "metric_value": 158328,
                            "timestamp": "2023-10-04"
                        },
                        {
                            "metric_value": 158328,
                            "timestamp": "2023-10-23"
                        },
                        {
                            "metric_value": 158429,
                            "timestamp": "2023-11-02"
                        },
                        {
                            "metric_value": 158429,
                            "timestamp": "2023-11-16"
                        },
                        {
                            "metric_value": 158429,
                            "timestamp": "2023-11-26"
                        },
                        {
                            "metric_value": 158452,
                            "timestamp": "2023-12-05"
                        },
                        {
                            "metric_value": 158452,
                            "timestamp": "2023-12-14"
                        },
                        {
                            "metric_value": 158452,
                            "timestamp": "2023-12-23"
                        },
                        {
                            "metric_value": 163411,
                            "timestamp": "2023-12-31"
                        },
                        {
                            "metric_value": 163128,
                            "timestamp": "2024-01-11"
                        },
                        {
                            "metric_value": 165688,
                            "timestamp": "2024-01-30"
                        },
                        {
                            "metric_value": 161477,
                            "timestamp": "2024-02-09"
                        },
                        {
                            "metric_value": 161477,
                            "timestamp": "2024-02-10"
                        },
                        {
                            "metric_value": 163395,
                            "timestamp": "2024-02-18"
                        },
                        {
                            "metric_value": 165130,
                            "timestamp": "2024-02-28"
                        },
                        {
                            "metric_value": 164103,
                            "timestamp": "2024-03-07"
                        },
                        {
                            "metric_value": 162511,
                            "timestamp": "2024-03-15"
                        },
                        {
                            "metric_value": 164214,
                            "timestamp": "2024-03-23"
                        },
                        {
                            "metric_value": 169106,
                            "timestamp": "2024-03-31"
                        },
                        {
                            "metric_value": 169118,
                            "timestamp": "2024-04-08"
                        },
                        {
                            "metric_value": 173276,
                            "timestamp": "2024-04-16"
                        },
                        {
                            "metric_value": 173732,
                            "timestamp": "2024-04-24"
                        },
                        {
                            "metric_value": 168456,
                            "timestamp": "2024-05-02"
                        },
                        {
                            "metric_value": 168052,
                            "timestamp": "2024-05-10"
                        }
                    ],
                    "id": "999e33a7-1ecb-4408-b819-5538ad718f63",
                    "identifiers": {
                        "usCIK": "0000320193",
                        "usEIN": "942404110"
                    },
                    "indexedAt": "2024-05-16T21:49:38.511Z",
                    "legalName": "Apple Inc.",
                    "linkedin": {
                        "handle": "company/apple"
                    },
                    "linkedin_follower_count": [
                        [
                            "When",
                            "Value",
                            "Change",
                            "% Change"
                        ],
                        [
                            "Today",
                            17563959,
                            "",
                            ""
                        ],
                        [
                            "14 Days Ago",
                            17558884,
                            5075,
                            0.03
                        ],
                        [
                            "30 Days Ago",
                            17570698,
                            -6739,
                            -0.04
                        ],
                        [
                            "90 Days Ago",
                            17467014,
                            96945,
                            0.56
                        ],
                        [
                            "180 Days Ago",
                            17675502,
                            -111543,
                            -0.63
                        ],
                        [
                            "365 Days Ago",
                            18558876,
                            -994917,
                            -5.36
                        ]
                    ],
                    "linkedin_follower_count_raw": [
                        {
                            "metric_value": 19260431,
                            "timestamp": "2023-10-23"
                        },
                        {
                            "metric_value": 17654475,
                            "timestamp": "2023-11-02"
                        },
                        {
                            "metric_value": 17670209,
                            "timestamp": "2023-11-16"
                        },
                        {
                            "metric_value": 17686087,
                            "timestamp": "2023-11-26"
                        },
                        {
                            "metric_value": 17593601,
                            "timestamp": "2023-12-05"
                        },
                        {
                            "metric_value": 17593567,
                            "timestamp": "2023-12-05"
                        },
                        {
                            "metric_value": 17537687,
                            "timestamp": "2023-12-14"
                        },
                        {
                            "metric_value": 17418791,
                            "timestamp": "2023-12-23"
                        },
                        {
                            "metric_value": 17431977,
                            "timestamp": "2023-12-31"
                        },
                        {
                            "metric_value": 17431611,
                            "timestamp": "2024-01-11"
                        },
                        {
                            "metric_value": 17449749,
                            "timestamp": "2024-01-30"
                        },
                        {
                            "metric_value": 17461435,
                            "timestamp": "2024-02-09"
                        },
                        {
                            "metric_value": 17461435,
                            "timestamp": "2024-02-10"
                        },
                        {
                            "metric_value": 17467014,
                            "timestamp": "2024-02-18"
                        },
                        {
                            "metric_value": 17500272,
                            "timestamp": "2024-02-28"
                        },
                        {
                            "metric_value": 17518085,
                            "timestamp": "2024-03-07"
                        },
                        {
                            "metric_value": 17544649,
                            "timestamp": "2024-03-15"
                        },
                        {
                            "metric_value": 17555326,
                            "timestamp": "2024-03-23"
                        },
                        {
                            "metric_value": 17564086,
                            "timestamp": "2024-03-31"
                        },
                        {
                            "metric_value": 17567196,
                            "timestamp": "2024-04-08"
                        },
                        {
                            "metric_value": 17570530,
                            "timestamp": "2024-04-16"
                        },
                        {
                            "metric_value": 17571701,
                            "timestamp": "2024-04-24"
                        },
                        {
                            "metric_value": 17558038,
                            "timestamp": "2024-05-02"
                        },
                        {
                            "metric_value": 17563959,
                            "timestamp": "2024-05-10"
                        }
                    ],
                    "location": "1 Apple Park Way, Cupertino, CA 95014, USA",
                    "logo": "https://logo.clearbit.com/apple.com",
                    "metrics": {
                        "alexaGlobalRank": 45,
                        "alexaUsRank": 28,
                        "annualRevenue": 383290000000,
                        "employees": 154000,
                        "employeesRange": "100K+",
                        "estimatedAnnualRevenue": "$10B+",
                        "fiscalYearEnd": 9,
                        "marketCap": 859290000000,
                        "raised": null,
                        "trafficRank": "very_high"
                    },
                    "name": "Apple",
                    "news_articles": [
                        [
                            "Title",
                            "Source",
                            "Published"
                        ],
                        [
                            "<a href='https://thefly.com/permalinks/entry.php/id3835481/AAPL-Apple-needs-new-growth-to-justify-soaring-stock-Barrons-says' target='_blank'>Apple needs new growth to justify soaring stock, Barron's says</a>",
                            "thefly.com",
                            null
                        ],
                        [
                            "<a href='https://www.forbes.com/sites/davidphelan/2023/12/24/setting-up-a-new-apple-iphone-the-7-things-you-need-to-do/' target='_blank'>Setting Up A New Apple iPhone: The 7 Things You Need To Do</a>",
                            "Forbes",
                            null
                        ],
                        [
                            "<a href='https://www.benzinga.com/news/23/12/36376742/apple-executives-spill-the-beans-heres-why-the-iphone-makers-chips-outshine-rivals' target='_blank'>Apple Executives Spill The Beans: Here's Why The iPhone Maker's Chips Outshine Rivals</a>",
                            "Benzinga",
                            null
                        ],
                        [
                            "<a href='https://www.ilounge.com/news/iphone/when-is-the-iphone-16-coming-out' target='_blank'>When is the iPhone 16 Coming Out? Apple’s 2024 Release</a>",
                            "iLounge",
                            null
                        ],
                        [
                            "<a href='https://www.ilounge.com/news/apple-savings-account-upped-to-4-25-apy' target='_blank'>Apple Savings Account upped to 4.25% APY</a>",
                            "iLounge",
                            null
                        ],
                        [
                            "<a href='https://www.businessinsider.com/apple-market-cap' target='_blank'>Apple market cap: History, how the price is calculated, relationship to available shares and stock price</a>",
                            "Business Insider",
                            null
                        ],
                        [
                            "<a href='https://indianexpress.com/article/technology/tech-news-technology/apples-newest-headache-an-app-that-upended-its-control-over-messaging-9080787/' target='_blank'>Apple’s newest headache: An app that upended its control over messaging</a>",
                            "The Indian Express",
                            null
                        ],
                        [
                            "<a href='https://9to5mac.com/2023/12/23/celona-adds-mobile-device-management/' target='_blank'>Apple @ Work: Celona adds Mobile Device Management support for its private cellular networks</a>",
                            "9to5Mac",
                            null
                        ],
                        [
                            "<a href='https://www.phonearena.com/news/apple-trains-mri-with-news-archives_id153772' target='_blank'>To prevent hallucinations, Apple wants to use the news to train its generative AI</a>",
                            "Phone Arena",
                            null
                        ],
                        [
                            "<a href='https://www.marketscreener.com/news/latest/Nvidia-passes-Apple-as-second-most-valuable-firm-46916530/' target='_blank'>Nvidia passes Apple as second-most valuable firm</a>",
                            "MarketScreener",
                            "1 weeks ago"
                        ],
                        [
                            "<a href='https://www.businessinsider.com/apple-hires-endeavor-exec-to-grow-streaming-brand-partnerships-business-2024-6' target='_blank'>Apple TV+ is making a big brand partnerships hire as it warms up to advertising</a>",
                            "Business Insider",
                            "1 weeks ago"
                        ],
                        [
                            "<a href='https://www.phonearena.com/news/apple-books-reese-book-club_id159066' target='_blank'>Apple is now the home of one of the most popular book clubs</a>",
                            "Phone Arena",
                            "1 weeks ago"
                        ],
                        [
                            "<a href='https://www.imore.com/ios/this-could-be-the-first-app-store-with-a-solution-to-apples-hated-core-technology-fee-find-out-why-20000-people-are-waiting-for-this-iphone-app-to-launch' target='_blank'>This could be the first app store with a solution to Apple's hated Core Technology Fee — Find out why 20,000 people are waiting for this iPhone app to launch</a>",
                            "iMore",
                            "1 weeks ago"
                        ],
                        [
                            "<a href='https://9to5mac.com/2024/06/05/have-an-apple-card-earn-up-to-200-free/' target='_blank'>Have an Apple Card? Earn up to $200 free by adding family members to your account</a>",
                            "9to5Mac",
                            "1 weeks ago"
                        ],
                        [
                            "<a href='https://www.droid-life.com/2024/06/05/apple-commits-to-5-years-of-os-updates-for-new-iphones/' target='_blank'>Apple Commits to 5 Years of OS Updates for New iPhones</a>",
                            "Droid Life",
                            "1 weeks ago"
                        ],
                        [
                            "<a href='https://www.theglobeandmail.com/investing/article-nvidia-on-verge-of-overtaking-apple-as-no-2-most-valuable-company/' target='_blank'>Nvidia on verge of overtaking Apple as No. 2 most valuable company</a>",
                            "The Globe and Mail",
                            "1 weeks ago"
                        ],
                        [
                            "<a href='https://appleinsider.com/articles/24/06/05/detroit-has-high-hopes-of-getting-its-first-apple-store' target='_blank'>Detroit has high hopes of getting its first Apple Store</a>",
                            "Apple Insider",
                            "1 weeks ago"
                        ],
                        [
                            "<a href='https://www.engadget.com/pick-up-apple-airtag-leather-loops-and-keyrings-while-theyre-on-sale-for-only-10-133729231.html' target='_blank'>Pick up Apple AirTag leather loops and keyrings while they're on sale for only $10</a>",
                            "Engadget",
                            "1 weeks ago"
                        ],
                        [
                            "<a href='https://www.digitaltrends.com/mobile/is-apple-watch-in-trouble-wearable-market-share-decline/' target='_blank'>Is the Apple Watch in trouble?</a>",
                            "Digital Trends",
                            "1 weeks ago"
                        ],
                        [
                            "<a href='https://www.techtimes.com/articles/305229/20240531/apple-iphone-charge-when-using-continuity-camera-magssafe-why.htm' target='_blank'>Apple iPhone Does Not Charge When Using Continuity Camera and MagsSafe—Why?</a>",
                            "Tech Times",
                            "2 weeks ago"
                        ],
                        [
                            "<a href='https://www.geeky-gadgets.com/raspberry-pi-open-source-media-centre/' target='_blank'>How to make an Apple TV style media centre with a Raspberry Pi 5</a>",
                            "Geeky Gadgets",
                            "2 weeks ago"
                        ],
                        [
                            "<a href='https://www.geeky-gadgets.com/?p=428712' target='_blank'>Samsung Galaxy Tab S9 Ultra vs Apple iPad Pro M4 Speed Test</a>",
                            "Geeky Gadgets",
                            "2 weeks ago"
                        ],
                        [
                            "<a href='https://www.fastcompany.com/91132623/post-quantum-encryption-what-is-apple-meta-zoom-signal-hdnl' target='_blank'>What is post-quantum encryption? Everything to know about the high-tech security feature adopted by Apple, Meta, and Zoom</a>",
                            "Fast Company",
                            "2 weeks ago"
                        ],
                        [
                            "<a href='https://www.law360.com/articles/1842949/you-didn-t-do-it-antitrust-judge-rips-apple-s-doc-production' target='_blank'>'You Didn't Do It': Antitrust Judge Rips Apple's Doc Production</a>",
                            "Law360",
                            "2 weeks ago"
                        ],
                        [
                            "<a href='https://www.cnet.com/tech/mobile/will-siri-become-more-like-chatgpt-all-eyes-on-apples-wwdc/' target='_blank'>Will Siri Become More Like ChatGPT? All Eyes on Apple's WWDC</a>",
                            "CNet",
                            "2 weeks ago"
                        ],
                        [
                            "<a href='https://9to5mac.com/2024/06/01/aircove-go-delivers-the-perfect-router-for-your-travel-bag/' target='_blank'>Apple @ Work: AirCove Go delivers the perfect router for your work travel bag</a>",
                            "9to5Mac",
                            "2 weeks ago"
                        ],
                        [
                            "<a href='https://www.forbes.com/sites/ewanspence/2024/06/01/apple-folding-macbook-pro-price-specs-macos-new-macbook-pro/' target='_blank'>Three Challenges Apple Must Face To Deliver A Foldable MacBook Pro</a>",
                            "Forbes",
                            "2 weeks ago"
                        ],
                        [
                            "<a href='https://www.macworld.com/article/2348553/everything-coming-from-apple-june-2024-wwdc-ios-18-and-more.html' target='_blank'>iOS 18, macOS 15 and everything else coming from Apple in June</a>",
                            "Macworld",
                            "2 weeks ago"
                        ],
                        [
                            "<a href='https://www.macrumors.com/2024/05/31/apple-vision-pro-international-launch-likely-july/' target='_blank'>Apple Vision Pro International Launch Likely Scheduled for July</a>",
                            "MacRumors",
                            "2 weeks ago"
                        ]
                    ],
                    "parent": {
                        "domain": null
                    },
                    "phone": "+1 408-996-1010",
                    "ppc_keyword_insights": "Here are some insights drawn from the provided PPC keyword data:\n\n- **High Competition for iPhone-related Keywords**: Keywords like \"iphone 15\", \"apple watch\", \"ipad\", \"iphone 15 pro max\", \"iphone\", and \"iphone 13\" all have a competition score of 1.00, indicating a highly competitive market for these terms. This suggests that Apple is investing heavily in maintaining top positions for its iPhone and related products.\n\n- **Significant Traffic and Cost Contribution from High Search Volume Keywords**: The keyword \"apple\" has the highest search volume (5,000,000) and contributes significantly to traffic (12.38%) and traffic cost (17.64%). This indicates that high search volume keywords are crucial for driving both traffic and cost efficiency.\n\n- **Lower CPC for Non-iPhone Products**: Keywords like \"apple store\" ($1.11), \"apple watch\" ($1.18), and \"ipad\" ($0.28) have lower CPCs compared to iPhone-related keywords. This suggests that advertising for non-iPhone products might be more cost-effective in terms of CPC.\n\n- **Seasonal Trends and Peaks**: The trends data for keywords like \"iphone 15\" and \"iphone 15 pro max\" show significant peaks in certain months (e.g., August for \"iphone 15\" and \"iphone 15 pro max\"), likely corresponding to product launches or major announcements. This indicates the importance of timing in PPC campaigns to capitalize on seasonal interest.\n\n- **Diverse Product Focus**: The company is investing in a wide range of products, from hardware like \"iphone\", \"ipad\", and \"apple watch\" to services like \"apple music\" and \"apple tv\". This diversified approach helps in capturing a broader audience and driving traffic across multiple product lines.\n\nThese insights can help in understanding the company's PPC strategy and areas of focus.",
                    "semrush_json": [
                        [
                            "PPC Spend",
                            "$3,396,622"
                        ],
                        [
                            "PPC Traffic",
                            "1,898,018"
                        ],
                        [
                            "PPC Keywords",
                            "6,445"
                        ],
                        [
                            "Organic Search Value",
                            "$197,754,955"
                        ],
                        [
                            "Organic Traffic",
                            "193,304,705"
                        ],
                        [
                            "Organic Keywords",
                            "41,206,268"
                        ],
                        [
                            "Search Traffic Rank",
                            "13"
                        ],
                        [
                            "Organic Keyword Values",
                            [
                                {
                                    "CPC": "2.55",
                                    "Competition": "0.82",
                                    "Keyword": "apple",
                                    "Number of Results": "51",
                                    "Position": "1",
                                    "Position Difference": "0",
                                    "Search Volume": "5000000",
                                    "Traffic (%)": "2.06",
                                    "Traffic Cost (%)": "5.15",
                                    "Trends": "0.54,0.44,0.29,0.29,0.66,0.54,0.29,1.00,0.66,0.66,0.44,0.36",
                                    "Url": "https://www.apple.com/"
                                },
                                {
                                    "CPC": "1.15",
                                    "Competition": "0.00",
                                    "Keyword": "facebook",
                                    "Number of Results": "67",
                                    "Position": "3",
                                    "Position Difference": "-1",
                                    "Search Volume": "124000000",
                                    "Traffic (%)": "1.15",
                                    "Traffic Cost (%)": "1.29",
                                    "Trends": "0.67,0.67,0.67,0.81,0.67,0.67,0.67,0.67,0.81,0.81,0.67,0.67",
                                    "Url": "https://apps.apple.com/us/app/facebook/id284882215"
                                },
                                {
                                    "CPC": "2.25",
                                    "Competition": "1.00",
                                    "Keyword": "iphone 15",
                                    "Number of Results": "5030000000",
                                    "Position": "1",
                                    "Position Difference": "0",
                                    "Search Volume": "2240000",
                                    "Traffic (%)": "0.92",
                                    "Traffic Cost (%)": "2.03",
                                    "Trends": "0.06,0.07,0.09,0.10,0.16,0.20,0.36,1.00,0.24,0.20,0.16,0.13",
                                    "Url": "https://www.apple.com/iphone-15/"
                                },
                                {
                                    "CPC": "1.54",
                                    "Competition": "0.42",
                                    "Keyword": "apple tv",
                                    "Number of Results": "4490000000",
                                    "Position": "1",
                                    "Position Difference": "0",
                                    "Search Volume": "1830000",
                                    "Traffic (%)": "0.75",
                                    "Traffic Cost (%)": "1.14",
                                    "Trends": "0.54,0.66,0.54,0.54,0.81,1.00,0.54,0.81,0.44,1.00,0.54,0.54",
                                    "Url": "https://tv.apple.com/"
                                },
                                {
                                    "CPC": "1.11",
                                    "Competition": "0.13",
                                    "Keyword": "apple store",
                                    "Number of Results": "8190000000",
                                    "Position": "1",
                                    "Position Difference": "0",
                                    "Search Volume": "1830000",
                                    "Traffic (%)": "0.75",
                                    "Traffic Cost (%)": "0.82",
                                    "Trends": "0.54,0.54,0.66,0.54,0.36,0.81,0.54,0.81,0.81,0.44,0.81,0.54",
                                    "Url": "https://www.apple.com/store"
                                },
                                {
                                    "CPC": "0.58",
                                    "Competition": "0.00",
                                    "Keyword": "gmail",
                                    "Number of Results": "5500000000",
                                    "Position": "6",
                                    "Position Difference": "0",
                                    "Search Volume": "55600000",
                                    "Traffic (%)": "0.63",
                                    "Traffic Cost (%)": "0.35",
                                    "Trends": "0.29,0.66,0.29,0.81,0.66,0.66,0.81,0.81,0.81,0.81,0.81,0.81",
                                    "Url": "https://apps.apple.com/us/app/gmail-email-by-google/id422689480"
                                },
                                {
                                    "CPC": "1.18",
                                    "Competition": "1.00",
                                    "Keyword": "apple watch",
                                    "Number of Results": "4920000000",
                                    "Position": "1",
                                    "Position Difference": "0",
                                    "Search Volume": "1500000",
                                    "Traffic (%)": "0.62",
                                    "Traffic Cost (%)": "0.71",
                                    "Trends": "0.36,0.44,0.36,0.54,0.44,0.44,0.44,0.54,0.54,0.81,0.81,0.44",
                                    "Url": "https://www.apple.com/watch/"
                                },
                                {
                                    "CPC": "1.04",
                                    "Competition": "0.00",
                                    "Keyword": "pornhub",
                                    "Number of Results": "36",
                                    "Position": "10",
                                    "Position Difference": "-10",
                                    "Search Volume": "185000000",
                                    "Traffic (%)": "0.57",
                                    "Traffic Cost (%)": "0.58",
                                    "Trends": "0.54,0.66,0.54,0.54,0.66,0.66,0.54,0.54,0.81,0.81,0.54,0.54",
                                    "Url": "https://podcasts.apple.com/us/podcast/the-pornhub-empire/id1746772639"
                                },
                                {
                                    "CPC": "0.45",
                                    "Competition": "1.00",
                                    "Keyword": "airpods",
                                    "Number of Results": "700000000",
                                    "Position": "1",
                                    "Position Difference": "-1",
                                    "Search Volume": "1220000",
                                    "Traffic (%)": "0.50",
                                    "Traffic Cost (%)": "0.22",
                                    "Trends": "0.44,0.44,0.36,0.44,0.44,0.36,0.44,0.44,0.44,0.81,0.81,0.44",
                                    "Url": "https://www.apple.com/airpods/"
                                },
                                {
                                    "CPC": "0.28",
                                    "Competition": "1.00",
                                    "Keyword": "ipad",
                                    "Number of Results": "4210000000",
                                    "Position": "1",
                                    "Position Difference": "0",
                                    "Search Volume": "1000000",
                                    "Traffic (%)": "0.41",
                                    "Traffic Cost (%)": "0.11",
                                    "Trends": "0.54,0.54,0.36,0.44,0.44,0.44,0.44,0.44,0.44,0.81,0.81,0.66",
                                    "Url": "https://www.apple.com/ipad/"
                                }
                            ]
                        ],
                        [
                            "Paid Keyword Values",
                            [
                                {
                                    "CPC": "2.55",
                                    "Competition": "0.82",
                                    "Keyword": "apple",
                                    "Number of Results": "68",
                                    "Position": "1",
                                    "Search Volume": "5000000",
                                    "Traffic (%)": "12.38",
                                    "Traffic Cost (%)": "17.64",
                                    "Trends": "0.54,0.44,0.29,0.29,0.66,0.54,0.29,1.00,0.66,0.66,0.44,0.36",
                                    "Url": "https://www.apple.com/apple-events/"
                                },
                                {
                                    "CPC": "2.25",
                                    "Competition": "1.00",
                                    "Keyword": "iphone 15",
                                    "Number of Results": "5030000000",
                                    "Position": "1",
                                    "Search Volume": "2240000",
                                    "Traffic (%)": "5.54",
                                    "Traffic Cost (%)": "6.97",
                                    "Trends": "0.06,0.07,0.09,0.10,0.16,0.20,0.36,1.00,0.24,0.20,0.16,0.13",
                                    "Url": "https://www.apple.com/iphone-15/"
                                },
                                {
                                    "CPC": "1.54",
                                    "Competition": "0.42",
                                    "Keyword": "apple tv",
                                    "Number of Results": "4490000000",
                                    "Position": "1",
                                    "Search Volume": "1830000",
                                    "Traffic (%)": "4.53",
                                    "Traffic Cost (%)": "3.89",
                                    "Trends": "0.54,0.66,0.54,0.54,0.81,1.00,0.54,0.81,0.44,1.00,0.54,0.54",
                                    "Url": "https://tv.apple.com/"
                                },
                                {
                                    "CPC": "1.11",
                                    "Competition": "0.13",
                                    "Keyword": "apple store",
                                    "Number of Results": "8190000000",
                                    "Position": "1",
                                    "Search Volume": "1830000",
                                    "Traffic (%)": "4.53",
                                    "Traffic Cost (%)": "2.81",
                                    "Trends": "0.54,0.54,0.66,0.54,0.36,0.81,0.54,0.81,0.81,0.44,0.81,0.54",
                                    "Url": "https://www.apple.com/store"
                                },
                                {
                                    "CPC": "1.18",
                                    "Competition": "1.00",
                                    "Keyword": "apple watch",
                                    "Number of Results": "6180000000",
                                    "Position": "1",
                                    "Search Volume": "1500000",
                                    "Traffic (%)": "3.71",
                                    "Traffic Cost (%)": "2.44",
                                    "Trends": "0.36,0.44,0.36,0.54,0.44,0.44,0.44,0.54,0.54,0.81,0.81,0.44",
                                    "Url": "https://www.apple.com/watch/"
                                },
                                {
                                    "CPC": "0.28",
                                    "Competition": "1.00",
                                    "Keyword": "ipad",
                                    "Number of Results": "4210000000",
                                    "Position": "1",
                                    "Search Volume": "1000000",
                                    "Traffic (%)": "2.47",
                                    "Traffic Cost (%)": "0.38",
                                    "Trends": "0.54,0.54,0.36,0.44,0.44,0.44,0.44,0.44,0.44,0.81,0.81,0.66",
                                    "Url": "https://www.apple.com/ipad/"
                                },
                                {
                                    "CPC": "2.32",
                                    "Competition": "1.00",
                                    "Keyword": "iphone 15 pro max",
                                    "Number of Results": "1980000000",
                                    "Position": "1",
                                    "Search Volume": "823000",
                                    "Traffic (%)": "2.03",
                                    "Traffic Cost (%)": "2.64",
                                    "Trends": "0.02,0.03,0.04,0.04,0.04,0.06,0.10,1.00,0.44,0.44,0.36,0.29",
                                    "Url": "https://www.apple.com/iphone-15-pro/"
                                },
                                {
                                    "CPC": "1.53",
                                    "Competition": "0.04",
                                    "Keyword": "apple music",
                                    "Number of Results": "2080000000",
                                    "Position": "1",
                                    "Search Volume": "823000",
                                    "Traffic (%)": "2.03",
                                    "Traffic Cost (%)": "1.74",
                                    "Trends": "0.67,0.67,0.45,0.45,0.55,0.67,0.55,0.67,0.81,0.81,0.81,0.55",
                                    "Url": "https://music.apple.com/us/subscribe"
                                },
                                {
                                    "CPC": "2.64",
                                    "Competition": "1.00",
                                    "Keyword": "iphone",
                                    "Number of Results": "9590000000",
                                    "Position": "1",
                                    "Search Volume": "673000",
                                    "Traffic (%)": "1.66",
                                    "Traffic Cost (%)": "2.45",
                                    "Trends": "0.55,0.67,0.55,0.67,0.67,0.67,0.67,1.00,0.67,0.82,0.67,0.55",
                                    "Url": "https://www.apple.com/iphone/"
                                },
                                {
                                    "CPC": "0.92",
                                    "Competition": "1.00",
                                    "Keyword": "iphone 13",
                                    "Number of Results": "6210000000",
                                    "Position": "1",
                                    "Search Volume": "673000",
                                    "Traffic (%)": "1.66",
                                    "Traffic Cost (%)": "0.85",
                                    "Trends": "0.06,0.06,0.04,0.04,0.06,0.06,0.06,0.07,0.06,0.07,0.07,0.06",
                                    "Url": "https://www.apple.com/shop/buy-iphone/iphone-13"
                                }
                            ]
                        ]
                    ],
                    "site": {
                        "emailAddresses": [
                            "contactus.de@euro.apple.com",
                            "contactus.dk@euro.apple.com",
                            "bangalore_admin@apple.com",
                            "ent_kr@apple.com",
                            "copyrightnotices@apple.com",
                            "reportphishing@apple.com",
                            "southafricapr@euro.apple.com",
                            "media.hk@apple.com",
                            "marcus_wong@apple.com"
                        ],
                        "phoneNumbers": [
                            "+1 877-255-5923",
                            "+1 408-996-1010",
                            "+1 800-761-0867",
                            "+1 800-761-0880",
                            "+1 800-800-2775",
                            "+1 800-692-7753",
                            "+1 800-854-3680",
                            "+1 800-263-3394",
                            "+1 800-442-4000",
                            "+1 877-204-3930"
                        ]
                    },
                    "tags": [
                        "Software",
                        "Computer Hardware",
                        "Consumer Electronics",
                        "Technology",
                        "Retail",
                        "Manufacturing",
                        "Consumer Discretionary",
                        "Computers",
                        "Internet of Things",
                        "Streaming Services",
                        "Design and Architectural Services",
                        "Sustainability",
                        "Customer Support",
                        "Tech Innovation",
                        "Publishers",
                        "Information",
                        "Publishing",
                        "E-commerce",
                        "SAAS",
                        "Mobile"
                    ],
                    "tech": [
                        "omniture_adobe_analytics",
                        "db2",
                        "grafana",
                        "planisware",
                        "marchex",
                        "oracle_crm",
                        "smartsheet",
                        "sybase",
                        "apache_kafka",
                        "informatica",
                        "sage_50cloud",
                        "splunk",
                        "stripe",
                        "oracle_endeca",
                        "appnexus",
                        "genesys",
                        "apache_http_server",
                        "apache_spark",
                        "ibm_infosphere",
                        "wrike",
                        "sap_hybris_marketing",
                        "couchbase",
                        "atlassian_fisheye",
                        "gitlab",
                        "dropbox",
                        "workamajig",
                        "workday",
                        "atlassian_jira",
                        "sas_enterprise",
                        "oracle_cash_and_treasury_management",
                        "qliktech",
                        "oracle_peoplesoft",
                        "thomson_reuters_eikon",
                        "flexera_software",
                        "entrust",
                        "tibco_spotfire",
                        "oracle_data_integrator",
                        "trello",
                        "baidu_analytics",
                        "ibm_websphere",
                        "medallia",
                        "sap_concur",
                        "xero",
                        "sap_warehouse_management",
                        "rabbitmq",
                        "cision",
                        "cloudera",
                        "apache_hadoop",
                        "couchdb",
                        "dstillery",
                        "oracle_business_intelligence",
                        "aws_dynamodb",
                        "oracle_weblogic",
                        "aws_cloudwatch",
                        "openx",
                        "netsuite",
                        "atlassian_confluence",
                        "oracle_hyperion",
                        "kentico",
                        "microsoft_dynamics",
                        "hootsuite",
                        "quickbooks",
                        "sap_crystal_reports",
                        "tibco_ems",
                        "apache_tomcat",
                        "microsoft_sql_server",
                        "hp_servers",
                        "hbase",
                        "basecamp",
                        "podio",
                        "snaplogic",
                        "okta",
                        "interspire",
                        "fortinet",
                        "mongodb",
                        "microsoft_project",
                        "ibm_cognos",
                        "pubmatic",
                        "ibm_infosphere_datastage",
                        "pagerduty",
                        "datadog",
                        "alteryx",
                        "dell_boomi_atomsphere",
                        "sas_data_integration",
                        "episerver",
                        "peoplesoft_crm",
                        "pentaho",
                        "saleslogix",
                        "goldengate",
                        "sap_sales_order_management",
                        "jaspersoft",
                        "aws_kinesis",
                        "apache_apex",
                        "salesforce_marketing_cloud",
                        "sap_business_objects",
                        "tibco_rendezvous",
                        "rubicon_project",
                        "sprinklr",
                        "qlikview",
                        "meltwater",
                        "salesforce",
                        "atlassian_crucible",
                        "sugarcrm",
                        "adp",
                        "aws_redshift",
                        "oracle_commerce_cloud",
                        "square",
                        "sailpoint",
                        "statcounter",
                        "teradata",
                        "sage_crm",
                        "aws_lambda",
                        "yext",
                        "google_search_appliance",
                        "sage_intacct",
                        "paypal",
                        "webmethods",
                        "acxiom",
                        "palo_alto_networks",
                        "pivotal_tracker",
                        "github",
                        "rsa_securid",
                        "zoho_crm",
                        "goldmine",
                        "microstrategy",
                        "oracle_fusion",
                        "sap_hana",
                        "matomo",
                        "netsuite_crm",
                        "oracle_essbase",
                        "unbounce",
                        "liferay",
                        "five9",
                        "information_builders",
                        "ring_central",
                        "apache_maven",
                        "klarna",
                        "talend",
                        "clearslide",
                        "twilio",
                        "mavenlink",
                        "kronos",
                        "peoplesoft_sales",
                        "postgresql",
                        "gigya",
                        "gotomeeting",
                        "mysql",
                        "windows_server",
                        "worldpay",
                        "progress_sitefinity",
                        "oracle_application_server",
                        "servicenow",
                        "cybersource",
                        "snowflake",
                        "janrain",
                        "applepay",
                        "oxid",
                        "adobe_marketing_cloud",
                        "invoca",
                        "paychex",
                        "gainsight",
                        "quest_foglight",
                        "microsoft_power_bi",
                        "drupal_commerce",
                        "aws_iam",
                        "sap_crm",
                        "cyberark",
                        "pipedrive",
                        "factset",
                        "qradar",
                        "netsuite_suitecommerce",
                        "magnolia_cms",
                        "facebook_workplace",
                        "neo4j",
                        "openid",
                        "hive",
                        "atlassian_crowd",
                        "filemaker_pro",
                        "apache_cassandra",
                        "vmware_server",
                        "sap_human_capital_management",
                        "zedo"
                    ],
                    "techCategories": [
                        "analytics",
                        "database",
                        "monitoring",
                        "project_management_software",
                        "marketing_automation",
                        "crm",
                        "productivity",
                        "data_processing",
                        "data_management",
                        "accounting_and_finance",
                        "payment",
                        "advertising",
                        "customer_support",
                        "web_servers",
                        "human_capital_management",
                        "business_management",
                        "security",
                        "survey",
                        "content_management_system",
                        "data_visualization",
                        "ecommerce",
                        "social_sharing",
                        "sales_productivity",
                        "cloud_computing_services",
                        "coversion_optimization"
                    ],
                    "tech_products": [
                        [
                            "Categories",
                            "Technologies"
                        ],
                        [
                            "cdn",
                            "Akamai Global Host"
                        ],
                        [
                            "ssl",
                            "HSTS, SSL by Default, HSTS IncludeSubdomains PreLoad"
                        ],
                        [
                            "analytics",
                            "Omniture SiteCatalyst"
                        ],
                        [
                            "javascript",
                            "Intersection Observer, lodash, core-js, React, Classnames"
                        ],
                        [
                            "cms",
                            "Google Search Appliance"
                        ],
                        [
                            "framework",
                            "ContactPoint Schema, Organization Schema, Service Schema"
                        ],
                        [
                            "link",
                            "Facebook, LinkedIn, Twitter, YouTube Link, Apple Music Link, Apple App Link, Google Play Store Link, Instagram"
                        ],
                        [
                            "language",
                            "Arabic HREF LANG, Bahrainian Arabic HREF LANG, Egyptian Arabic HREF LANG, Jordan Arabic HREF LANG, Kuwaiti Arabic HREF LANG, Oman Arabic HREF LANG, Qatar Arabic HREF LANG, Saudi Arabia Arabic HREF LANG, Bulgarian HREF LANG, Czech HREF LANG, Danish HREF LANG, German HREF LANG, Austrian German HREF LANG, Swiss German HREF LANG, Greek HREF LANG, English HREF LANG, Australian English HREF LANG, Irish English HREF LANG, Jamaican English HREF LANG, New Zealand English HREF LANG, Trinidad English HREF LANG, Spanish HREF LANG, Argentinian Spanish HREF LANG, Bolivian Spanish HREF LANG, Chile Spanish HREF LANG, Colombian Spanish HREF LANG, Costa Rican Spanish HREF LANG, Dominican Republic Spanish HREF LANG, Ecuadorian Spanish HREF LANG, Guatemalan Spanish HREF LANG, Honduran Spanish HREF LANG, Mexican Spanish HREF LANG, Nicaraguan Spanish HREF LANG, Panama Spanish HREF LANG, Peruvian Spanish HREF LANG, Paraguay Spanish HREF LANG, El Salvadorian Spanish HREF LANG, Uruguay Spanish HREF LANG, Venezuelan Spanish HREF LANG, Estonian HREF LANG, Finnish HREF LANG, French HREF LANG, Belgium French HREF LANG, Canadian French HREF LANG, Swiss French HREF LANG, Luxembourg French HREF LANG, Croatian HREF LANG, Hungarian HREF LANG, Italian HREF LANG, Japanese HREF LANG, Korean HREF LANG, Lithuanian HREF LANG, Latvian HREF LANG, Dutch HREF LANG, Norwegian Bokmål HREF LANG, Polish HREF LANG, Portuguese HREF LANG, Brazilian Portuguese HREF LANG, Romanian HREF LANG, Slovak HREF LANG, Swedish HREF LANG, Thai HREF LANG, Turkish HREF LANG, Ukrainian HREF LANG, Vietnamese HREF LANG, Chinese HREF LANG, Hong Kong Chinese HREF LANG, Taiwan Chinese HREF LANG"
                        ],
                        [
                            "mobile",
                            "Viewport Meta, IPhone / Mobile Compatible"
                        ],
                        [
                            "payment",
                            "Apple Pay"
                        ],
                        [
                            "mapping",
                            "Apple Mapkit"
                        ],
                        [
                            "robots",
                            "Baidu Bot Disallow, Sogou Bot Disallow"
                        ]
                    ],
                    "ticker": "AAPL",
                    "timeZone": "America/Los_Angeles",
                    "twitter": {
                        "avatar": "https://pbs.twimg.com/profile_images/1283958620359516160/p7zz5dxZ_normal.jpg",
                        "bio": "https://t.co/4dZx1rwvgY",
                        "followers": 9119742,
                        "following": 0,
                        "handle": "Apple",
                        "id": "380749300",
                        "location": "Cupertino, CA",
                        "site": null
                    },
                    "twitter_follower_count": [
                        [
                            "When",
                            "Value",
                            "Change",
                            "% Change"
                        ],
                        [
                            "Today",
                            9600000,
                            "",
                            ""
                        ],
                        [
                            "14 Days Ago",
                            9600000,
                            0,
                            0
                        ],
                        [
                            "30 Days Ago",
                            9600000,
                            0,
                            0
                        ],
                        [
                            "90 Days Ago",
                            9600000,
                            0,
                            0
                        ],
                        [
                            "180 Days Ago",
                            9600000,
                            0,
                            0
                        ],
                        [
                            "365 Days Ago",
                            9184848,
                            415152,
                            4.52
                        ]
                    ],
                    "twitter_follower_count_raw": [
                        {
                            "metric_value": 9100000,
                            "timestamp": "2023-04-20"
                        },
                        {
                            "metric_value": 9142424,
                            "timestamp": "2023-05-04"
                        },
                        {
                            "metric_value": 9184848,
                            "timestamp": "2023-05-18"
                        },
                        {
                            "metric_value": 9200000,
                            "timestamp": "2023-05-23"
                        },
                        {
                            "metric_value": 9200000,
                            "timestamp": "2023-06-06"
                        },
                        {
                            "metric_value": 9200000,
                            "timestamp": "2023-06-22"
                        },
                        {
                            "metric_value": 9239623,
                            "timestamp": "2023-07-06"
                        },
                        {
                            "metric_value": 9279245,
                            "timestamp": "2023-07-20"
                        },
                        {
                            "metric_value": 9318868,
                            "timestamp": "2023-08-03"
                        },
                        {
                            "metric_value": 9358491,
                            "timestamp": "2023-08-17"
                        },
                        {
                            "metric_value": 9398113,
                            "timestamp": "2023-08-31"
                        },
                        {
                            "metric_value": 9437736,
                            "timestamp": "2023-09-14"
                        },
                        {
                            "metric_value": 9477358,
                            "timestamp": "2023-09-28"
                        },
                        {
                            "metric_value": 9500000,
                            "timestamp": "2023-10-06"
                        },
                        {
                            "metric_value": 9600000,
                            "timestamp": "2023-10-23"
                        }
                    ],
                    "type": "public",
                    "ultimateParent": {
                        "domain": null
                    },
                    "utcOffset": -7,
                    "web_traffic": [
                        [
                            "When",
                            "Value",
                            "Change",
                            "% Change"
                        ],
                        [
                            "Today",
                            432990758,
                            "",
                            ""
                        ],
                        [
                            "14 Days Ago",
                            445622562,
                            -12631804,
                            -2.83
                        ],
                        [
                            "30 Days Ago",
                            458254365,
                            -25263607,
                            -5.51
                        ],
                        [
                            "90 Days Ago",
                            462085080,
                            -29094322,
                            -6.3
                        ],
                        [
                            "180 Days Ago",
                            492122943,
                            -59132185,
                            -12.02
                        ],
                        [
                            "365 Days Ago",
                            454251382,
                            -21260624,
                            -4.68
                        ]
                    ],
                    "web_traffic_raw": [
                        {
                            "metric_value": 432990758,
                            "timestamp": "2024-05-11"
                        },
                        {
                            "metric_value": 458254365,
                            "timestamp": "2024-04-26"
                        },
                        {
                            "metric_value": 458254365,
                            "timestamp": "2024-04-11"
                        },
                        {
                            "metric_value": 445702397,
                            "timestamp": "2024-03-21"
                        },
                        {
                            "metric_value": 474884050,
                            "timestamp": "2024-01-23"
                        },
                        {
                            "metric_value": 474884050,
                            "timestamp": "2024-01-22"
                        },
                        {
                            "metric_value": 474884050,
                            "timestamp": "2024-01-21"
                        },
                        {
                            "metric_value": 474884050,
                            "timestamp": "2024-01-20"
                        },
                        {
                            "metric_value": 474884050,
                            "timestamp": "2024-01-19"
                        },
                        {
                            "metric_value": 474239601,
                            "timestamp": "2024-01-04"
                        },
                        {
                            "metric_value": 474239601,
                            "timestamp": "2024-01-03"
                        },
                        {
                            "metric_value": 474239601,
                            "timestamp": "2023-12-18"
                        },
                        {
                            "metric_value": 492122943,
                            "timestamp": "2023-12-02"
                        },
                        {
                            "metric_value": 492122943,
                            "timestamp": "2023-11-18"
                        },
                        {
                            "metric_value": 529493125,
                            "timestamp": "2023-11-02"
                        },
                        {
                            "metric_value": 529493125,
                            "timestamp": "2023-10-26"
                        },
                        {
                            "metric_value": 529493125,
                            "timestamp": "2023-10-10"
                        },
                        {
                            "metric_value": 454251382,
                            "timestamp": "2023-10-08"
                        },
                        {
                            "metric_value": 454251382,
                            "timestamp": "2023-09-19"
                        },
                        {
                            "metric_value": 454251382,
                            "timestamp": "2023-09-18"
                        }
                    ]
                },
                "linkedin": {
                    "details": {
                        "call_to_action": {
                            "text": "Visit website",
                            "url": "http://www.apple.com/careers"
                        },
                        "company_id": 162479,
                        "description": "We’re a diverse collective of thinkers and doers, continually reimagining what’s possible to help us all do what we love in new ways. And the same innovation that goes into our products also applies to our practices — strengthening our commitment to leave the world better than we found it. This is where your work can make a difference in people’s lives. Including your own.\n\nApple is an equal opportunity employer that is committed to inclusion and diversity. Visit apple.com/careers to learn more.",
                        "followers": 17568540,
                        "founded": {
                            "day": null,
                            "month": null,
                            "year": 1976
                        },
                        "funding_data": {
                            "funding_rounds_url": "https://www.crunchbase.com/organization/apple/funding_rounds/funding_rounds_list?utm_source=linkedin&utm_medium=referral&utm_campaign=linkedin_companies&utm_content=all_fundings",
                            "last_funding_round": {
                                "announced_on": {
                                    "day": 30,
                                    "month": 4,
                                    "year": 2021
```