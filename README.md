![SpaceX Valuation Model Unbiased Analysis Brian Scott Glassman](https://raw.githubusercontent.com/briang1621/SpaceX-Valuation-Model-Unbiased/refs/heads/main/image1.webp)

# SpaceX-Valuation-Model-Unbiased

## Overview of the Excel Model

This repository contains an Excel-based valuation model for SpaceX built from the ground up by modeling revenues and direct operating costs across four major engines of the business: AI compute (the SI segment), Starlink broadband, cell phone telecom services enabled by Starlink, and SpaceX launch operations. The author provides an accompanying 40-page article that explains the key assumptions and drivers of SpaceX revenue and profitability in a way that is compatible with financial analysis and easy to understand.

The model forecasts each operation for 2027, 2028, and 2029 and adds them up to net income of \$30.7B in 2027, \$60.6B in 2028, and \$86.4B in 2029. Applying a price-to-earnings (P/E) multiple to that net income gives a share price of approximately \$222 in 2028 and \$280 in 2029, against \$155.15 today, which is growth of 43% and 80%. At today's share price, SpaceX trades at a forward P/E of 68.6 on 2027 earnings, 34.8 on 2028 earnings, and 24.4 on 2029 earnings.

The AI compute revenue model is driven by two inputs: the gigawatts (GW) of nameplate compute SpaceX has installed in its data centers, and the revenue it collects per GW per year. The model adds 5.5 GW in 2027 and 4 GW a year in 2028 and 2029, and lowers revenue per GW by 10% a year. Cursor and advertising on X complete the segment. AI compute is approximately 75% of SpaceX's revenue in the model in 2027.

The Starlink revenue model is driven primarily by three inputs: subscriber count, subscriber growth rate, and the average subscription price paid by customers, plus about \$200 of one-time Starlink Kit revenue for each new subscriber. These assumptions flow through to estimate consumer broadband revenue, which is approximately 66% of Starlink's revenue in the model in 2027. The remaining 34% comes from enterprise and government customers, including maritime and aircraft connectivity, which the model grows 30% a year from the estimated 2026 level through 2029.

For SpaceX space launch operations, the revenue model centers on the number of paid customer launches and the price per launch. A key metric is the price per metric ton delivered to low Earth orbit, and Starship is modeled as a step change that reduces SpaceX's own cost per ton by roughly 75% compared with the existing Falcon 9 launch system, while the price charged to customers per ton is set 30% to 35% below Falcon's. Paid Falcon launches fall from 40 in 2027 to 10 in 2029, and paid Starship launches rise from 12 in 2027 to 55 in 2029.

The telecom services segment is modeled as an additional growth layer enabled by Starlink's direct-to-cell capabilities, with revenue determined by the number of devices served and the average revenue per device, plus a small hybrid cell phone service that SpaceX is assumed to launch under its own name in late 2028. This revenue stream is minor relative to Starlink broadband, at approximately 1% of total revenue.

Finally, potential future businesses such as space mining and Moon and Mars missions are argued to be non-viable in the accompanying article and are therefore not included in this valuation model. AI data centers on the ground are no longer speculative and are now the largest segment in the model (Section 2). AI compute placed in orbit is discussed in Section 2.12 and is not included; see the article for additional detail.

## Limited License

This SpaceX Valuation Model herein is provided free of charge under a custom license by Brian Scott Glassman.

You may:
- Use the model for personal, academic, research, or internal business purposes.
- Use the model within financial institutions, including for client-facing analysis.
- Modify the model for internal use or for free distribution to clients.

You may not:
- Sell, resell, license, or sublicense the model.
- Sell, resell, license, or sublicense modified or derivative versions.
- Charge any fee for access to the model or its derivatives.
- Include the model or derivatives in any paid product, service, or subscription.

Important conditions:
- Any distribution to clients must be free of charge.
- Attribution must be retained and displayed first, clearly, and obviously and say:  
  "Original model created by Dr. Brian Scott Glassman"

See the full license text in the [LICENSE](LICENSE.md) file for complete terms and conditions.

----
# **SpaceX Valuation Model: Forecasting Enterprise Value and Stock Price, 2027 to 2029**

A Clear Revenue, Profit, and Stock Price Forecast Model for Financial Analysts, Investors, and Space Enthusiasts

## **Outline of Article**

**Executive Summary**

**Section 1: SpaceX’s Revenue Forecast Results**\
1.1 SpaceX Revenue and Profit Forecast Tables, 2026 to 2029\
1.2 How the Price-to-Earnings Multiple Is Chosen\
1.3 SpaceX Enterprise Value and Stock Price, 2027 to 2029

**Section 2: Revenues from AI Compute (SpaceX's SI Segment)**\
2.1 Global Demand for AI Compute\
2.2 Anthropic and OpenAI: Massive Demand and High Valuations\
2.3 Compute Contracts Signed with SpaceX\
2.4 SpaceX's Speed Advantage: Data Centers in Months, Not Years\
2.5 Securing NVIDIA Chips and Electrical Power Ahead of Others\
2.6 How AI Compute Is Sold, and Why the Data Centers Are Specialized\
2.7 Payback on the Data Center Investment\
2.8 Price per Gigawatt of AI Compute, and Why It Is a Poor Measure\
2.9 Compute Additions and Revenue in 2027\
2.10 AI Compute Revenue in 2029\
2.11 Competition for AI Compute\
2.12 AI Compute in Space

**Section 3: Revenues from Starlink Internet Services**\
3.1 Market Position and Competitive Landscape\
3.2 Pricing and Capacity Constraints\
3.3 Subscriber Base\
3.4 Revenue Estimates for Starlink\
3.5 Unit Economics and Servicing Costs\
3.6 Rapid Expansion of Starlink via Access to Large Countries\
3.7 Growth of the Subscriber Base\
3.8 Enterprise & Government Revenues from Aviation, Marine, and Other Customers\
3.9 Starlink Expected Revenues in 2027 to 2029\
3.10 Future Competition for Starlink\
3.11 Major Risks to Starlink

**Section 4: Telecom Services Provided via Starlink**\
4.1 Pricing Model for Telecom via Starlink\
4.2 Number of Subscribers for Telecom via Starlink\
4.3 Valuation of Starlink Telecom Services\
4.4 The Larger Opportunity: The Hybrid Cell Phone Carrier\
4.5 SpaceX's Spectrum Holdings\
4.6 Benefits of a Hybrid System from the Customer's Perspective\
4.7 Size of the U.S. Cell Phone Market\
4.8 Lower Operating Cost than Existing Cell Phone Carriers\
4.9 Hybrid Cell Phone Service Forecast for 2028 and 2029

**Section 5: SpaceX Launch Services**\
5.1 SpaceX Cost Per Ton to LEO and Margins\
5.2 The Starship Launch Platform Changes the Game\
5.3 Revenues from Launch Services in 2027 to 2029

**Section 6: Future Speculative Revenue Streams**\
6.1 Mars and Moon Missions\
6.2 Space-mining

**Section 7: Introduction to the Model**\
7.1 Target Readers\
7.2 No Outside Interests Were Involved\
7.3 Supporting Excel Revenue, Operating, and Valuation Model on GitHub\
7.4 Accuracy of the Valuation Model\
7.5 Summary of the SpaceX Valuation Model\
7.6 Expertise of the Author: Dr. Brian Scott Glassman

**About the Author Dr. Brian Scott Glassman**

## **Executive Summary**

This article presents a transparent revenue, profit, and valuation forecast for SpaceX for 2027, 2028, and 2029, in a single forecast case built up from each major revenue line. The table below is the result: total revenue by year, the forecasted market capitalization, and the associated stock price.

| | 2026 Est. | 2027 | 2028 | 2029 |
|---|---|---|---|---|
| Total revenue (\$B) | \$45.7 | \$134.8 | \$216.4 | \$280.4 |
| Net income (\$B) | | \$30.7 | \$60.6 | \$86.4 |
| P/E applied to net income | | 68.6x (today's) | 50.0x | 44.4x |
| **Market capitalization (\$ trillion)** | | **\$2.11 (today)** | **\$3.03** | **\$3.84** |
| **Stock price (\$)** | | **\$155.15 (today)** | **\$222** | **\$280** |
| Change vs. today's stock price | | | 43% | 80% |

SpaceX Revenue, Market Capitalization, and Stock Price Forecast: 2027 to 2029

The main points of the forecast and of each section are:

- **Stock price and market capitalization (Section 1).** At the December 24, 2026 closing price of \$155.15 per share, SpaceX has a market capitalization of approximately \$2.11 trillion, which is 68.6 times this model's 2027 net income of \$30.7B. Pricing 2028 net income of \$60.6B at a P/E of 50 gives a market capitalization of approximately \$3.03 trillion and a stock price of approximately \$222. Pricing 2029 net income of \$86.4B at a P/E of 44.4 gives a market capitalization of approximately \$3.84 trillion and a stock price of approximately \$280, which is 80% above today's price.
- **Revenue and profit (Section 1).** Total revenue is projected at approximately \$134.8B in 2027, \$216.4B in 2028, and \$280.4B in 2029, up from an estimated \$45.7B in 2026 and a reported \$18.7B in 2025 (SpaceX IPO prospectus). After R&D, SG&A, and a 21% tax, net income is approximately \$30.7B in 2027, \$60.6B in 2028, and \$86.4B in 2029.
- **AI compute, SpaceX's SI segment (Section 2).** AI compute is now the primary value driver, at about three quarters of total revenue. SpaceX began renting the compute in its data centers to other AI companies in the second quarter of 2026 (SpaceX Q3 2026 Form 10-Q). SI revenue is projected to scale from an estimated \$23.0B in 2026 to approximately \$101.0B in 2027, \$169.9B in 2028, and \$214.9B in 2029. This is driven by installed compute growing from 2.5 GW at the end of 2026 to 8 GW at the end of 2027 and 16 GW at the end of 2029, with the revenue collected per GW falling 10% a year.
- **Starlink internet services (Section 3).** Starlink is the second largest segment. Revenue is projected to scale from an estimated \$17.2B in 2026 to approximately \$24.3B in 2027, \$33.4B in 2028, and \$45.3B in 2029. This is driven by consumer subscribers growing from an estimated 14.6 million at the end of 2026 to 40.9 million at the end of 2029, expanded country-level regulatory approvals, and increasing satellite bandwidth capacity, with the average subscription price held at the reported \$69 per month.
- **Telecom services via Starlink (Section 4).** Telecom revenue grows from approximately \$1.4B in 2027 to \$3.1B in 2029, including a hybrid cell phone service assumed to launch in late 2028. This segment remains relatively small, at approximately 1% of projected revenue.
- **Launch services (Section 5).** The Starship platform dramatically lowers the cost to orbit for payloads. Launch revenue is forecast to grow from a reported \$4.1B in 2025 and an estimated \$4.6B in 2026 to approximately \$8.0B in 2027, \$11.2B in 2028, and \$17.1B in 2029, as paid Starship launches rise from 12 in 2027 to 55 in 2029.
- **Speculative revenue streams (Section 6).** Lunar missions, Mars exploration, space mining, and AI compute placed in orbit are discussed, but they remain too speculative to include in a disciplined valuation today.
- **About the model (Section 7).** All revenue assumptions, operating cost estimates, and valuation calculations are fully documented and available in the accompanying Excel financial model. The January 2026 version of this article estimated an enterprise value of \$500B to \$700B for the IPO without the AI compute business.

Taken together, the analysis positions SpaceX as a company with credible near term revenue visibility, unusually strong long term optionality, and a valuation grounded in clear, auditable financial assumptions rather than narrative driven speculation.

## **1. SpaceX’s Revenue Forecast Results**

This analysis focuses on the high revenue opportunities for SpaceX, with estimates for each year from 2027 to 2029, the three years used for the enterprise value and stock price.

To accomplish this, the article will start by reviewing SpaceX’s largest revenue opportunity, AI compute, followed by Starlink Internet Services, telecom services provided by Starlink, and then Space Launch Services. Opportunities that do not generate revenue today are also discussed, such as the Moon, Mars, space mining, and space-based AI data centers.

### **1.1 SpaceX Revenue and Profit Forecast Tables, 2026 to 2029**

**Below are the author’s estimates of SpaceX’s revenue from 2026 to 2029, and profit from 2026 to 2029.** There is one forecast case. Starlink Mobile is reported by SpaceX inside its Connectivity segment and is shown here under Telecom (Stock Price 2026-2029 sheet of the workbook). For comparison, SpaceX reported total revenue of \$18,674M in 2025 (SpaceX IPO prospectus).

The table adds up the revenue of the four segments and then takes the total revenue down to net income. The operating profit before R&D and SG&A is the sum of the four segments, each explained in Sections 2 to 5. R&D and SG&A are then deducted for the company as a whole, followed by a 21% tax. Net income starts in 2027, the first year used for the P/E.

| Annual forecast (\$M), year ending Dec 31 | 2026 | 2027 | 2028 | 2029 |
|---|---|---|---|---|
| Starlink Revenue | \$17,176 | \$24,317 | \$33,381 | \$45,304 |
| Space Launch Revenue | \$4,561 | \$8,046 | \$11,159 | \$17,053 |
| Telecom (Starlink Mobile) Revenue | \$972 | \$1,409 | \$2,045 | \$3,147 |
| SI / AI Revenue | \$23,007 | \$101,042 | \$169,862 | \$214,873 |
| **Total Revenue (\$M)** | **\$45,716** | **\$134,814** | **\$216,446** | **\$280,376** |
| Yearly Growth Rate | 145% | 195% | 61% | 30% |
| Operating Profit before R&D, SG&A (\$M) | \$27,291 | \$80,995 | \$131,591 | \$172,337 |
| Operating Margin before R&D, SG&A | 59.7% | 60.1% | 60.8% | 61.5% |
| Less: R&D and SG&A (\$M) | \$21,326 | \$42,108 | \$54,856 | \$62,957 |
| **Operating Income (\$M)** | **\$5,965** | **\$38,887** | **\$76,735** | **\$109,379** |
| Operating Income Margin | 13.0% | 28.8% | 35.5% | 39.0% |
| Less: Tax (\$M) | | \$8,166 | \$16,114 | \$22,970 |
| **Net Income (\$M)** | | **\$30,721** | **\$60,620** | **\$86,410** |
| Net Income Growth (Y/Y) | | | 97% | 43% |

SpaceX Revenue and Profit Projections: 2026 to 2029

![SpaceX annual revenue and net income forecast 2026 to 2029 from the Excel model](images/stock-price-annual-forecast.jpg)

Excel model, Stock Price 2026-2029 sheet: annual forecast from segment revenue down to net income

### **1.2 How the Price-to-Earnings Multiple Is Chosen**

The January 2026 valuation for SpaceX was based on a 2027 revenue multiple approach, using a selected multiple of 25x. This multiple was informed by large IPOs of high-growth, comparable technology companies, including Anduril Industries at 30.5x, Cloudflare at 27.6x, CrowdStrike at 20.6x, and Slack Technologies at 21.0x revenue multiples at IPO, with an average multiple of approximately 24.9x. That approach suited a private company with no reported profit. SpaceX has since listed on Nasdaq under the symbol SPCX at an initial public offering price of \$135.00 per share (SpaceX IPO prospectus) and reported net income of \$4,404M in the third quarter of 2026 (SpaceX Q3 2026 Form 10-Q), so this version values the company on its earnings, using a price-to-earnings (P/E) multiple.

The author still uses 2027 as the base year, because valuing a high-growth company on its next full year of earnings is the standard convention, balancing near-term visibility with growth trajectory while remaining within the credible forecasting window institutional investors accept. The 2027 P/E is not an assumption: it is today's market capitalization divided by this model's 2027 net income, which is 68.6x.

For 2028 and 2029 the P/E is the author's input, and it is set lower each year because a P/E falls as a company's growth slows. In this model net income grows 97% in 2028 and 43% in 2029. The author applies a P/E of 50 to 2028 net income. For 2029 the author applies 44.4, which is the forward P/E of 40.4 that NVIDIA traded at when it earned a similar profit, plus a 10% premium (Stock Price 2026-2029 sheet of the workbook). Both inputs can be changed in the workbook, and Section 1.3 shows the 2029 share price at P/Es from 30 to 68.6.

### **1.3 SpaceX Enterprise Value and Stock Price, 2027 to 2029**

Moving on to the estimated enterprise value and stock price, the calculation has three steps for each year. First, market capitalization is that year's net income multiplied by the P/E. Second, the share price is the market capitalization divided by the shares outstanding. Third, enterprise value is the market capitalization less net cash. SpaceX held \$89.9B of cash and marketable securities against \$38.8B of debt and finance leases at September 30, 2026, for net cash of approximately \$51.0B (SpaceX Q3 2026 Form 10-Q). The workbook does not forecast a balance sheet, so it holds net cash at that level in all three years.

The starting point is net income. Total revenue of \$134.8B in 2027, \$216.4B in 2028, and \$280.4B in 2029 (Section 1.1) produces a profit before R&D and SG&A of approximately \$81.0B, \$131.6B, and \$172.3B from the four segments. R&D and SG&A were \$15,023M in the first nine months of 2026 (SpaceX Q3 2026 Form 10-Q); with the fourth quarter held at the third quarter level of \$6,303M, the 2026 total is approximately \$21.3B. The model grows these costs at half the rate of revenue growth, in line with the third quarter of 2026, when they rose 41% from the second quarter while revenue rose 87%. That gives R&D and SG&A of approximately \$42.1B, \$54.9B, and \$63.0B, and operating income of approximately \$38.9B, \$76.7B, and \$109.4B. After tax at the 21% U.S. federal rate, net income is approximately \$30.7B in 2027, \$60.6B in 2028, and \$86.4B in 2029. No interest is charged.

For 2027, the value is today's. SpaceX closed at \$155.15 per share on December 24, 2026 (Nasdaq: SPCX), with 13,581 million Class A and Class B shares outstanding as of October 15, 2026 (SpaceX Q3 2026 Form 10-Q). That is a market capitalization of approximately \$2.11 trillion and an enterprise value of approximately \$2.06 trillion. It is 68.6 times this model's 2027 net income of \$30.7B, or \$2.26 of earnings per share, and 15.3 times 2027 revenue, well under the 25x revenue multiple used in the January 2026 version of this article.

For 2028, net income of \$60.6B at a P/E of 50 gives a market capitalization of approximately \$3.03 trillion and an enterprise value of approximately \$2.98 trillion. The share count grows 0.5% a year for stock-based pay, to 13,649 million, which gives a share price of approximately \$222.07, or 43.1% above today's price, on earnings per share of \$4.44.

For 2029, net income of \$86.4B at a P/E of 44.4 gives a market capitalization of approximately \$3.84 trillion and an enterprise value of approximately \$3.79 trillion, which is 13.5 times 2029 revenue. On 13,717 million shares, the share price is approximately \$279.69, or 80.3% above today's price, on earnings per share of \$6.30. On this forecast, \$100,000 invested at today's price becomes approximately \$180,300.

| Stock price, priced on the net income of: | 2027 (today) | 2028 | 2029 |
|---|---|---|---|
| Net Income for the Year (\$M) | \$30,721 | \$60,620 | \$86,410 |
| P/E (2027 is today's; 2028 and 2029 are inputs) | 68.6x | 50.0x | 44.4x |
| **Market Capitalization (\$M)** | **\$2,107,102** | **\$3,031,016** | **\$3,836,594** |
| Shares Outstanding (M) | 13,581 | 13,649 | 13,717 |
| **Share Price (\$)** | **\$155** | **\$222** | **\$280** |
| Change vs. Today | 0% | 43% | 80% |
| Earnings per Share (\$) | \$2.26 | \$4.44 | \$6.30 |
| Memo: Share Price if Today's P/E Is Held (\$) | \$155 | \$305 | \$432 |
| Memo: Today's Share Price / That Year's Earnings (forward P/E) | 68.6x | 34.8x | 24.4x |

SpaceX Share Price Based on a Price-to-Earnings Approach: 2027 to 2029

![SpaceX share price 2027 to 2029 from the Excel model](images/stock-price-share-price.jpg)

Excel model, Stock Price 2026-2029 sheet: net income, P/E, market capitalization, and share price

| Enterprise value, priced on the net income of: | 2027 (today) | 2028 | 2029 |
|---|---|---|---|
| Market Capitalization (\$M) | \$2,107,102 | \$3,031,016 | \$3,836,594 |
| Less: Net Cash (\$M) | \$51,011 | \$51,011 | \$51,011 |
| **Enterprise Value (\$M)** | **\$2,056,091** | **\$2,980,005** | **\$3,785,583** |
| Enterprise Value / Revenue | 15.3x | 13.8x | 13.5x |

SpaceX Enterprise Value: 2027 to 2029

![SpaceX enterprise value 2027 to 2029 from the Excel model](images/stock-price-enterprise-value.jpg)

Excel model, Stock Price 2026-2029 sheet: enterprise value

The result depends heavily on the P/E the market pays in 2029. The table below changes only that P/E, and the 2029 share price ranges from approximately \$189 at a P/E of 30 to \$432 if today's 68.6 still holds. Again, the author does not believe that today's P/E will hold through 2029, given the inherent risks of space operations, risks associated with the CEO’s public image, the market’s limited experience valuing space-based operations companies, and the dependence of this forecast on AI compute: SI is approximately 75% of 2027 revenue in this model, a single SI customer accounted for 34.5% of all SpaceX revenue in the third quarter of 2026, and SpaceX's cloud contracts can typically be terminated by either party on 90 days' notice (SpaceX Q3 2026 Form 10-Q).

| Sensitivity: 2029 share price at different P/Es | 2029 Share Price (\$) | Change vs. Today | Amount Invested Becomes (\$) |
|---|---|---|---|
| 30.0x | \$189 | 22% | \$121,805 |
| 40.0x | \$252 | 62% | \$162,407 |
| 44.4x | \$280 | 80% | \$180,272 |
| 50.0x | \$315 | 103% | \$203,009 |
| 60.0x | \$378 | 144% | \$243,611 |
| 68.6x | \$432 | 178% | \$278,480 |

The amount invested is \$100,000 at today's price. 44.4x is the P/E used in this model and 68.6x is today's P/E.

SpaceX 2029 Share Price at Different Price-to-Earnings Multiples

![SpaceX 2029 share price sensitivity to the P/E multiple from the Excel model](images/stock-price-sensitivity.jpg)

Excel model, Stock Price 2026-2029 sheet: 2029 share price sensitivity to the P/E

## **2. Revenues from AI Compute (SpaceX's SI Segment)**

SpaceX reports its AI business as the SI (Super Intelligence) segment, which holds the COLOSSUS data centers, the Grok models, the X platform, and Cursor. It is SpaceX's largest business by revenue and, amazingly, the newest to the lineup. Here, SI revenue was \$7,560M in just the third quarter of 2026, against \$813M a year earlier, and more than the Connectivity (\$5,248M) and Space (\$1,767M) segments combined (SpaceX Q3 2026 earnings release). Most of that growth comes from one activity, renting AI compute in SpaceX's data centers to other AI companies, and this large and growing revenue stream is the focus of this section.

### **2.1 Global Demand for AI Compute**

Demand for AI compute at the end of 2026 is much larger than the industry can supply. Microsoft, Alphabet, Amazon, and Meta have guided to a combined \$720B to \$740B of capital spending in 2026, most of it on AI data centers, and all four expect to spend more in 2027 ([Microsoft](https://www.fool.com/earnings/call-transcripts/2026/10/29/microsoft-msft-q1-2027-earnings-call-transcript/), [Alphabet](https://www.cnbc.com/2026/10/28/alphabet-googl-earnings-q3-2026.html), [Amazon](https://www.fool.com/earnings/call-transcripts/2026/10/30/amazon-amzn-q3-2026-earnings-call-transcript/), [Meta](https://investor.atmeta.com/investor-news/press-release-details/2026/Meta-Reports-Third-Quarter-2026-Results/default.aspx)). NVIDIA, which supplies most of the chips, reported data center revenue of \$107.6B in the single quarter ended October 25, 2026, up 110% from a year earlier ([NVIDIA Q3 fiscal 2027 release](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000088/q3fy27pr.htm)).

The author thinks that Goldman Sachs's forecast that global data center capacity will grow from about 103 GW in 2025 to 273 GW by 2030 is very much overblown, but it does back the thesis that massive growth in AI compute is required ([Goldman Sachs, as reported by Yahoo Finance](https://finance.yahoo.com/technology/ai/articles/goldman-raises-global-data-center-004019419.html)). Even at that pace, supply is short today: Microsoft's CFO said in October 2026 that "customer demand continues to exceed available supply," and Amazon's CEO said that customers take up capacity almost as fast as it is installed.

### **2.2 Anthropic and OpenAI: Massive Demand and High Valuations**

AI demand is not a bubble or a fad; it is a long-term need that is sustained by the highly valuable applications that AI is enabling globally. Without AI compute, you cannot serve customers using the latest or even older AI models. And the more applications use AI, the more that demand increases, from both the AI frontier labs and the growing corporate and organizational uses of AI.
There is a significant amount of demand from frontier AI labs. Anthropic went public on November 18, 2026, raising \$81.3B at a market value of about \$1.5 trillion ([CNBC](https://www.cnbc.com/2026/11/18/anthropic-ipo-ai-offering-price.html)).

Its annualized revenue reached approximately \$81B as of October 31, 2026, up from \$47B in May, and it has committed to spend approximately \$900.9B, substantially all of it on compute and infrastructure. Anthropic states that it has "consistently operated in a compute-constrained environment where customer demand exceeds available compute" ([Anthropic IPO prospectus](https://www.sec.gov/Archives/edgar/data/2130357/000162828026074944/anthropicpbc-424b4.htm)).

OpenAI is still private and is raising money at a \$1.25 trillion valuation ([Fortune](https://fortune.com/2026/12/16/openai-struggles-to-close-funding-round-investors-anthropic-ipo/)). It has told investors, in what this author considers a dramatically overblown number, that OpenAI is targeting roughly \$600B of compute spending and 30 GW of capacity by 2030 ([CNBC](https://www.cnbc.com/2026/02/20/openai-resets-spend-expectations-targets-around-600-billion-by-2030.html), [CNBC](https://www.cnbc.com/2026/04/09/openai-slams-anthropic-in-memo-to-shareholders-as-rival-gains-momentum.html)).

In short, the two leading labs have trillion-dollar valuations and revenue in the tens of billions because there is a clear and undeniable need for their AI services, and the key supply chain item is AI compute; without it, all global AI deployment will be stifled.

### **2.3 Compute Contracts Signed with SpaceX**

Demand for AI compute from SpaceX is dramatically outstripping supply. SpaceX began renting compute to outside customers in the second quarter of 2026 (SpaceX Q3 2026 Form 10-Q), and the AI labs came quickly because of the amount of AI compute available. The first contract was with Anthropic in May 2026, for approximately 325,000 NVIDIA GPUs across COLOSSUS and COLOSSUS II at \$1.25B per month through May 2029 (SpaceX IPO prospectus).

That contract has since grown: Anthropic's own prospectus puts its SpaceX agreements at approximately \$3.1B per month once all capacity is delivered, expected in December 2026, and up to \$120.5B in total over terms extending into 2029. The contracts disclosed so far are:

| Customer | Monthly fee | Start | Term | Source |
|---|---|---|---|---|
| Anthropic | \$1.25B at signing, about \$3.1B once all capacity is delivered | May 2026 | Into 2029, up to \$120.5B | SpaceX IPO prospectus; [Anthropic IPO prospectus](https://www.sec.gov/Archives/edgar/data/2130357/000162828026074944/anthropicpbc-424b4.htm) |
| Google | \$920M | October 2026 | Through June 2029 | [CNBC](https://www.cnbc.com/2026/06/05/google-to-pay-spacex-920-million-a-month-for-xai-compute-capacity.html) |
| Reflection AI | \$150M | July 2026 | Through 2029 | [CNBC](https://www.cnbc.com/2026/06/22/spacex-ai-colossus-data-center-reflection.html) |
| Undisclosed hosting customer | \$1.11B | December 2026 | Not disclosed | [CFO Bret Johnsen, as reported by Yahoo Finance](https://ca.finance.yahoo.com/news/spacex-signs-another-ai-computing-deal-with-100-billion-in-arr-on-track-cfo-says-152933886.html) |
| Undisclosed customer | \$6.7B over six months | October 2026 | Six months | [SpaceX Q2 2026 earnings call](https://stockanalysis.com/stocks/spcx/transcripts/692542-q2-2026/) |

Together the four monthly contracts come to about \$5.3B per month, or approximately \$63B a year, before the six-month contract.

The filings show the same picture: company backlog rose from \$27,621M at March 31, 2026, to \$62,959M at September 30, 2026, with 67% expected to be recognized within one year, and a single SI customer accounted for 34.5% of all SpaceX revenue in the third quarter (SpaceX Q3 2026 Form 10-Q). Note that Google is itself one of the largest cloud providers, and it is renting from SpaceX. On the third quarter earnings call, Elon Musk said, "We could rent out our compute several times over if we said yes to everyone" ([SpaceX Q3 2026 earnings call](https://stockanalysis.com/stocks/spcx/transcripts/723936-q3-2026/)).

### **2.4 SpaceX's Speed Advantage: Data Centers in Months, Not Years**

The reason the labs came to SpaceX is speed. SpaceX brought the first cluster at COLOSSUS online, approximately 100,000 H100 processors and 130 megawatts, in 122 days by repurposing the shell of an existing factory; this was a monumental achievement. At COLOSSUS II the first cluster of approximately 110,000 GB200 processors and 210 megawatts took 91 days, and the second cluster of 110,000 GB300 processors and 220 megawatts took 64 days.

SpaceX's own comparison is that the industry benchmark to bring online a 100-megawatt data center on a new site is approximately two years (SpaceX IPO prospectus). Independent figures agree: a hyperscale data center takes 18 to 36 months to site, build, and commission, and the transmission lines to power it typically take 5 to 10 years to plan, permit, and energize ([POWER Magazine](https://www.powermag.com/data-centers-and-the-grid-how-hyperscale-computing-is-reshaping-power-infrastructure/)).

SpaceX and Elon's genius was to do the work in-house and skip the usual chain of developers, contractors, and utility queues. It retrofits existing industrial buildings, and it brought COLOSSUS and COLOSSUS II online almost entirely on power generation it designed, built, and deployed itself, namely natural gas turbines and Tesla Megapack batteries (SpaceX IPO prospectus). Mr. Musk said on the third quarter call that SpaceX can bring power online 12 to 18 months faster than anyone else.

In this author's view, this capability is the core of the business: because SpaceX can fill the demand quicker, it is first to lock up large compute contracts from the frontier labs. Jefferies estimates that every gigawatt SpaceX brings online a year ahead of competitors pulls forward about \$18B of revenue, but that will decrease by 50%, according to the author, by 2030; still, even at half the rate, that is a tremendous revenue stream ([Jefferies, as reported by Yahoo Finance](https://finance.yahoo.com/technology/ai/articles/spacex-edge-fast-bring-power-110523965.html)).

### **2.5 Securing NVIDIA Chips and Electrical Power Ahead of Others**

Two inputs limit every AI data center: chips and electricity. On chips, the size of SpaceX's orders puts it at the front of NVIDIA's line. SpaceX believes COLOSSUS II was one of the world's first data centers to deploy GB200 and GB300 processors at significant scale, and states that it is able to access and bring online the highest-performing hardware before its competitors (SpaceX IPO prospectus).

Mr. Musk said SpaceX builds exclusively on NVIDIA and that "our understanding with NVIDIA is that we will receive a very significant percentage of their GPUs next year" ([SpaceX Q2 2026 earnings call](https://stockanalysis.com/stocks/spcx/transcripts/692542-q2-2026/)).

On December 1, 2026, SpaceX signed a lease with Apollo covering up to approximately \$51.3B of GPU equipment over about five years at a rate of approximately 8.28% (SpaceX Form 8-K, December 4, 2026), with deliveries expected to begin in the first half of 2027 (SpaceX Form 8-K, October 26, 2026).

NVIDIA is also a SpaceX shareholder, holding about 122.8 million shares as of June 30, 2026 ([TheStreet](https://au.finance.yahoo.com/news/nvidia-stake-spacex-came-unexpected-223300497.html)).

On power, SpaceX pays up front, which dramatically helps speed up the installation of utilities. It states that it partners closely with local utilities to fund grid infrastructure expansions, and that it has pledged to cover the cost of all new power delivery infrastructure upgrades needed to service its data centers (SpaceX IPO prospectus).

It also spends billions on its own power: approximately \$2,000M for mobile gas turbines in April 2026, and Megapack purchases from Tesla of \$506M in 2025 and \$480M in the first nine months of 2026 (SpaceX IPO prospectus and Q3 2026 Form 10-Q).

The Tennessee Valley Authority connected COLOSSUS II to its grid on November 29, 2026, which Mr. Musk said will provide almost a gigawatt of additional power ([Memphis Report](https://memphisreport.com/2026/11/30/tva-spacexai-colossus-2-whitehaven-connected-tva-grid-nov-30-2026/)).

In this author's view, the willingness to put billions of upfront capital into electrical infrastructure is why power authorities work with SpaceX and why its sites get power ahead of others.

### **2.6 How AI Compute Is Sold, and Why the Data Centers Are Specialized**

AI compute at this scale is not sold by the hour to many small customers. It is sold in a few massive, multibillion-dollar contracts. SpaceX's contracts charge a fixed monthly fee for continuous access to reserved compute capacity, and the revenue is recognized evenly over the contract term (SpaceX Q3 2026 Form 10-Q). The buyers are the frontier labs and even other cloud providers, such as Google. The rest of the industry sells the same way: Microsoft signed a five-year, \$17.4B contract with Nebius ([SiliconANGLE](https://siliconangle.com/2025/09/08/microsoft-turns-nebius-nearly-20b-ai-infrastructure-deal/)), and CoreWeave reported a contract backlog of approximately \$132.5B ([CoreWeave Q3 2026 release](https://www.sec.gov/Archives/edgar/data/0001769628/000176962826000461/coreweave3q26earningspress.htm)).

These data centers are also a niche product, not general-purpose cloud facilities. They are built around dense racks of NVIDIA AI servers with direct-to-chip liquid cooling and high-speed networking that ties hundreds of thousands of GPUs into one cluster (SpaceX IPO prospectus). They run both old and new generations of NVIDIA chips: H100 processors at COLOSSUS, GB200 and GB300 processors at COLOSSUS II, and the next generation, Vera Rubin, expected in 2027 ([Yahoo Finance](https://finance.yahoo.com/markets/stocks/articles/spacex-leasing-51-3-billion-061608049.html)). The older chips keep earning. Anthropic rented the capacity at COLOSSUS, which was built on H100 processors ([Anthropic](https://www.anthropic.com/news/higher-limits-spacex)), and across the market the rental price of an H100, a chip introduced in 2022, rose 57% over the past year to \$3.08 per hour ([Silicon Data](https://www.silicondata.com/blog/gpu-rents-outrun-forward-curve-h100-b200)).

### **2.7 Payback on the Data Center Investment**

The spending is massive, and it is paying back quickly. SI capital expenditures were \$12,727M in 2025 and \$39,995M in the first nine months of 2026, or \$52.7B in total (SpaceX IPO prospectus and Q3 2026 earnings release). Over the same period SI Segment Adjusted EBITDA went from a loss of \$609M in the first quarter of 2026 to a profit of \$4,953M in the third quarter. CFO Bret Johnsen said on the third quarter call that "at current pricing, new compute deployments are generating a payback of less than a year" ([SpaceX Q3 2026 earnings call](https://stockanalysis.com/stocks/spcx/transcripts/723936-q3-2026/)).

The arithmetic supports him. SpaceX's SI capital spending works out to about \$37.6B per GW of compute added, and the workbook uses \$40B per GW. Against a contract price of \$30B to \$50B per GW per year (Section 2.8), roughly \$40B of investment is returned in revenue in about one year. This applies to compute that is rented out. Compute that SpaceX uses itself to train Grok earns no rental revenue, so on SpaceX's whole fleet the payback is closer to two years.

### **2.8 Price per Gigawatt of AI Compute, and Why It Is a Poor Measure**

The industry has roughly adopted the gigawatt (GW) of compute as its unit of size and of price. Mr. Johnsen said that SpaceX's "pricing is currently tracking slightly above the high end of the \$30 to \$50 per watt range," which is \$30B to \$50B per GW per year, and Mr. Musk added that customers are "renewing at higher dollars per watt, not lower" ([SpaceX Q3 2026 earnings call](https://stockanalysis.com/stocks/spcx/transcripts/723936-q3-2026/)).

For comparison, Nebius reported new contracts above \$25M per megawatt per year, or \$25B per GW ([Nebius Q3 2026 shareholder letter](https://www.sec.gov/Archives/edgar/data/1513845/000110465926126008/tm2629571d1_ex99-2.htm)), and Pershing Square estimates that a large cloud provider earns \$15B to \$20B per GW per year ([Pershing Square, as reported by Seeking Alpha](https://www.tradingview.com/news/seekingalpha:964d5f803094b:0-ackman-s-pershing-square-says-wall-street-estimates-penalize-hyperscalers-for-ai-spending/)).

The model does not use the contract price. It uses the revenue SpaceX actually collects per GW of nameplate compute, which is lower because nameplate compute counts every installed GPU, including those SpaceX uses itself (SpaceX Q3 2026 Form 10-Q). That figure was about \$16.6B per GW per year in the third quarter of 2026 and is estimated at \$19.6B per GW per year in the fourth quarter.

Downward pressure on AI compute rental prices is expected as more capacity is built. Jefferies projects rental prices for current NVIDIA Blackwell chips falling 40% to 48% in 2027 ([Jefferies, as reported by Lapaas Voice](https://lapaasvoice.com/nvidia-gpu-rental-rates-fall-7-4-in-december)).

The margins, however, are very healthy. SI cost of revenue was 35% of SI revenue in the third quarter of 2026, a margin before R&D and SG&A of 65% (SpaceX Q3 2026 earnings release). At that cost level a 20% price cut would still leave a margin of about 56%, and a 50% price cut a margin of about 29%. In this author's view, SpaceX can easily tolerate the price declines that are coming. The model assumes revenue per GW falls 10% a year. However, price cuts are uncertain, as AI applications are consuming more compute and delivering more value, so the downward trend and rate of decline in pricing are very unsure.

In this author's view, price per GW is a bad measure, even though it has been roughly adopted. A gigawatt measures electricity consumed, not computing delivered, and each new generation of NVIDIA GPU produces far more output for the same amount of electricity. SemiAnalysis measured NVIDIA's Vera Rubin systems at about 2 to 5.4 times the output per megawatt of the GB300 systems they replace ([SemiAnalysis](https://newsletter.semianalysis.com/p/vera-rubin-nvl72-vs-gb200-nvl72-inference)), and NVIDIA itself claims 10 times the performance per watt ([CNBC](https://www.cnbc.com/2026/03/16/nvidia-gtc-2026-ceo-jensen-huang-keynote-blackwell-vera-rubin.html)).

NVIDIA's CEO Jensen Huang said the hardware in one gigawatt has gone from about \$18B for the Hopper generation to \$25B for Blackwell and \$40B for Vera Rubin, but the author thinks this is marketing puffery from the CEO that does not mention the dramatic increase in AI output for each generation of chip ([NVIDIA Q2 fiscal 2027 earnings call](https://s201.q4cdn.com/141608511/files/content_files/TRANSCRIPT_-NVIDIA-Corp-NVDA-US-Q2-2027-Earnings-Call-26-August-2026-5_00-PM-ET.pdf)).

AI pricing is therefore less about electricity consumed and more about the performance of the GPU hardware at outputting results from specialized, very large AI models, which is not factored into the GW pricing metric.

### **2.9 Compute Additions and Revenue in 2027**

Future additions to AI compute by SpaceX are varied, but if history is any marker, SpaceX's ability to push very hard deadlines and make things happen quickly is a good indicator of its capability to install AI compute.

SpaceX ended the third quarter of 2026 with 1.7 GW of nameplate compute, and management expects 2.5 to 3 GW by the end of 2026. For 2027, Mr. Musk said he is "fairly confident of being able to bring an incremental 10 gigawatts of compute online" and would be surprised by less than 13 GW at year end ([SpaceX Q3 2026 earnings call](https://stockanalysis.com/stocks/spcx/transcripts/723936-q3-2026/)). Analysts are split: Bernstein assumes 13 GW at the end of 2027 ([Investing.com](https://ca.investing.com/news/stock-market-news/bernstein-raises-spacex-stock-price-target-on-ai-expansion-plans-93CH-4901965)), Jefferies assumes 10.5 GW, and BNP Paribas doubts 10 GW can be added in one year ([Yahoo Finance](https://finance.yahoo.com/technology/ai/articles/spacex-edge-fast-bring-power-110523965.html)).

This author is more conservative. The model starts from 2.5 GW at the end of 2026 and adds 5.5 GW in 2027, reaching 8 GW at year end of 2027. At \$40B per GW that is about \$220B of capital spending in one year, which is roughly what the guided fourth quarter 2026 spending of \$35B to \$40B, if held for a year, plus the \$51.3B Apollo lease can pay for.

The new capacity is in SpaceX's U.S. data centers: six data centers in the Memphis and Southaven area by the end of 2026 ([Action News 5](https://www.actionnews5.com/2026/11/06/spacexai-build-2-more-ai-data-centers-southaven/)), plus two announced campuses of more than \$24B at Starbase, Texas, and roughly \$50B in Cochise County, Arizona ([Reuters, as reported by Investing.com](https://www.investing.com/news/stock-market-news/spacex-to-invest-over-74-billion-in-supercompute-facilities-in-texas-arizona-5022690)).

At today's \$19.6B per GW per year, the 5.5 GW added in 2027 would bring in approximately \$108B of additional revenue a year once it is all in service. Even at a price reduction of 20% that is approximately \$86B a year, and at a price reduction of 50% it is approximately \$54B a year. The model uses a 10% reduction, to \$17.6B per GW, applied to the average of 5.25 GW in service during the year, which gives AI compute revenue of approximately \$92.6B in 2027, up from an estimated \$19.4B in 2026. As a check, management guided total company revenue to \$33B to \$37B for the first quarter of 2027 alone; this model's 2027 total for all of SpaceX, approximately \$134.8B, averages \$33.7B per quarter.

### **2.10 AI Compute Revenue in 2029**

For 2028 and 2029 the model adds 4 GW a year, reaching 12 GW at the end of 2028 and 16 GW at the end of 2029. Revenue per GW keeps falling 10% a year, to \$15.9B in 2028 and \$14.3B in 2029, which is 27% below today's level. On that basis AI compute revenue is approximately \$158.7B in 2028 and \$199.9B in 2029.

Two smaller businesses complete the SI segment. Cursor, the AI coding company SpaceX acquired on August 14, 2026, at an implied equity value of \$60.0B, contributed \$608M of revenue in its first 48 days (SpaceX Form 8-K, August 14, 2026 and Q3 2026 Form 10-Q); the model grows it 40% a year to approximately \$12.8B in 2029. Advertising on X was \$1,844M in 2025 and is grown 5% a year.

The margin before R&D and SG&A is set at 60% for 2027 through 2029, a reduction from the 65% reported in the third quarter of 2026, to allow for lower prices. Total SI revenue is therefore approximately \$101.0B in 2027, \$169.9B in 2028, and \$214.9B in 2029, with a profit before R&D and SG&A of approximately \$60.6B, \$101.9B, and \$128.9B (AI SI 2025-2029 sheet of the workbook).

| | 2025 | 2026 | 2027 | 2028 | 2029 |
|---|---|---|---|---|---|
| **Compute assumptions (GW of nameplate compute)** | | | | | |
| Nameplate Compute Added in Year (2027-29 are inputs) | 0.5 | 1.7 | 5.5 | 4.0 | 4.0 |
| Nameplate Compute, Year End (GW) | 0.8 | 2.5 | 8.0 | 12.0 | 16.0 |
| **Forecast - Compute (cloud, Grok, X subscriptions, API)** | | | | | |
| Revenue per Avg GW (\$M/GW/yr) - 2026 is Q4 annualized | \$2,467 | \$19,589 | \$17,630 | \$15,867 | \$14,280 |
| Compute Revenue (\$M) | \$1,357 | \$19,367 | \$92,556 | \$158,667 | \$199,921 |
| Memo: Fees under Disclosed Contracts, if Not Terminated (\$M) | | | \$41,160 | \$41,160 | \$26,890 |
| **Forecast - Cursor** | | | | | |
| Cursor Revenue Growth (Y/Y) | | | 40% | 40% | 40% |
| Cursor Revenue (\$M) - 2027 grows from Q4 2026 annualized | \$0 | \$1,773 | \$6,526 | \$9,136 | \$12,791 |
| **Forecast - Advertising (X)** | | | | | |
| Advertising Revenue Growth (Y/Y) | | 1% | 5% | 5% | 5% |
| Advertising Revenue (\$M) | \$1,844 | \$1,867 | \$1,960 | \$2,058 | \$2,161 |
| **Total SI** | | | | | |
| **Total Revenue (\$M)** | **\$3,201** | **\$23,007** | **\$101,042** | **\$169,862** | **\$214,873** |
| Operating Margin (2025-26 reported/est., then input) | 32.0% | 63.0% | 60.0% | 60.0% | 60.0% |
| Operating Costs (\$M) | \$2,178 | \$8,507 | \$40,417 | \$67,945 | \$85,949 |
| **Operating Profit (\$M)** | **\$1,023** | **\$14,500** | **\$60,625** | **\$101,917** | **\$128,924** |

In this table and the segment tables that follow, the operating margin and operating profit are before R&D and SG&A.

![SpaceX SI AI compute revenue forecast 2025 to 2029 from the Excel model](images/si-ai-compute-forecast.jpg)

Excel model, AI SI 2025-2029 sheet: compute, Cursor, and advertising forecast

The 2026 revenue per GW is the fourth quarter estimate, annualized. These profit figures are before R&D and SG&A; SI R&D, which includes the compute used to train Grok, was \$3,183M in the third quarter of 2026, or 42% of SI revenue (SpaceX Q3 2026 earnings release). For comparison, before the IPO Goldman Sachs projected AI segment revenue of \$322B by 2030 ([Goldman Sachs, as reported by Yahoo Finance](https://finance.yahoo.com/sectors/technology/articles/goldman-sachs-expects-spacexs-ai-152151131.html)). The author notes this estimate but has not adjusted this forecast to match it. Compute placed in orbit is not included in this forecast and is discussed in Section 2.12.

### **2.11 Competition for AI Compute**

SpaceX is not the only company installing gigawatts of AI compute. CoreWeave had more than 1.7 GW of active power and more than 4.6 GW contracted as of September 30, 2026 ([CoreWeave Q3 2026 release](https://www.sec.gov/Archives/edgar/data/0001769628/000176962826000461/coreweave3q26earningspress.htm)), Oracle is building the multi-gigawatt Stargate campuses for OpenAI ([OpenAI](https://openai.com/index/five-new-stargate-sites/)), and Microsoft, Alphabet, Amazon, and Meta are each spending well over \$100B a year on their own data centers (Section 2.1). Yet none of this new capacity is sitting empty. CoreWeave's contract backlog more than doubled in a year to \$132.5B, and since September 30, 2026, it has signed short contracts of three to six months at pricing of approximately \$40M per megawatt ([CoreWeave prospectus supplement](https://www.sec.gov/Archives/edgar/data/0001769628/000162828026077548/coreweave-finalprosupp.htm)). Oracle reported that its GPU fleet was 98% utilized and that "demand continues to outpace supply," with \$638B of contracted future revenue ([Oracle earnings call, December 2026](https://www.fool.com/earnings/call-transcripts/2026/12/15/oracle-orcl-q2-2027-earnings-call-transcript/)); Microsoft reported \$677B ([Microsoft earnings call](https://www.fool.com/earnings/call-transcripts/2026/10/29/microsoft-msft-q1-2027-earnings-call-transcript/)) and Amazon's AWS \$578B ([Amazon earnings call](https://www.fool.com/earnings/call-transcripts/2026/10/30/amazon-amzn-q3-2026-earnings-call-transcript/)). Jefferies estimates that SpaceX will hold about 21% of global AI data center capacity outside China in 2027 ([Jefferies, as reported by Yahoo Finance](https://finance.yahoo.com/technology/ai/articles/spacex-edge-fast-bring-power-110523965.html)). In this author's view, even with competitors installing gigawatts of compute, the demand for AI is still strong and more than enough to fill SpaceX's data centers.

### **2.12 AI Compute in Space**

Starship can also launch AI compute into space. SpaceX states that it expects to begin deploying orbital AI compute satellites as early as 2028, powered by solar arrays and cooled by radiating heat into space, with a long-term goal of launching 100 gigawatts of compute to orbit each year. The satellites are targeted to carry approximately 100 kilowatts of compute power per metric ton, and Starship V3 is designed to deliver 100 metric tons to orbit (SpaceX IPO prospectus). One Starship launch would therefore place about 10 megawatts of AI compute in orbit.

In this author's view, the value of compute in space is not its cost. It is that the compute is untouchable by militaries, drones, or missiles, cannot be sabotaged or interrupted by electrical outages, cannot be touched physically by spies or hackers, and, if needed, can be isolated. That is highly valuable to governments around the world for running their vital applications. A redundant, space-based data and AI backbone that is always up, regardless of global events or fuel shortages, is a new capability unseen in the market. Even if the compute cost 2 to 4 times as much to operate as compute on the ground, it would still be attractive to governments because of these attributes.

The amount of AI compute SpaceX can put in space is limited by how often Starship can launch. If a Starship carrying AI compute launched once every 5 days for a full year, that would be 73 launches, and SpaceX would put about 0.7 GW of AI compute in space. On the ground, 0.7 GW of AI compute brings in about \$14B a year. In this author's view, compute in space will sell for 4 times the price on the ground, so the same 0.7 GW in space would bring in approximately \$57B a year.

The cost has two parts. The first is launch: 73 launches at a cost to SpaceX of \$30M each (Section 5.2) is about \$2.2B. The second is hardware: on the ground, AI compute costs SpaceX about \$35B per GW to build ([Bernstein, as reported by Investing.com](https://ca.investing.com/news/stock-market-news/bernstein-raises-spacex-stock-price-target-on-ai-expansion-plans-93CH-4901965)), so 0.7 GW costs about \$26B, and the author assumes hardware built for space costs 3 times as much, including solar and cooling, or about \$77B. The total investment is therefore about \$79B, almost all of it hardware. Against revenue of \$57B a year, that investment would take about 1.4 years to pay for itself, which is still pretty attractive considering the uniqueness and security of this AI compute. This revenue is not included in the forecast in Section 2.10.

## **3. Revenues from Starlink Internet Services**

### **3.1 Market Position and Competitive Landscape**

Starlink offers a high-profit revenue stream with little to no comparable competition. Competitors such as HughesNet and Viasat may advertise download speeds of up to 100 Mbps, but in practice they fall far short due to latency of 0.5 to 1 second. By comparison, Starlink reports a median download speed of 225 Mbps during peak hours for residential users and a median latency of approximately 0.025 seconds, as of March 31, 2026 per the SpaceX IPO prospectus, which consumers will always favor ([Link to Starlink Speed Specs](https://starlink.com/legal/documents/DOC-1470-99699-90)).

In addition, these competitors’ satellite internet services are geographically limited, whereas Starlink offers near-global coverage, serving customers across 174 countries, territories, and other markets as of September 30, 2026 (SpaceX Q3 2026 Form 10-Q); however, availability in certain countries remains pending regulatory approval. Most importantly, Starlink has secured access in regions with high-value customers (see [their coverage map](https://starlink.com/map)).

As of September 30, 2026, Starlink operates over 11,100 broadband and mobile satellites in low Earth orbit (SpaceX Q3 2026 Form 10-Q), which can be viewed in real time on a live satellite map. These satellites provide internet service via a user installed dish that communicates with low Earth orbit satellites, which then relay data to an Earth based ground station typically located within 200 miles of the customer. Over oceans and remote regions, data is relayed through high bandwidth laser links between multiple Starlink satellites until it reaches a ground station, resulting in slightly higher latency.

### **3.2 Pricing and Capacity Constraints**

SpaceX reported that Starlink consumer subscribers paid an average of \$69 per month in the third quarter of 2026 (Starlink consumer ARPU, per the SpaceX Q3 2026 earnings release and Form 10-Q), down from \$81 per month in 2025 as lower-priced plans and international markets were added. The model holds this \$69 per month for 2027 through 2029. On top of the monthly subscription, the model counts about \$200 of one-time Starlink Kit (dish and hardware) revenue for each new subscriber added. Pricing is tiered and based on download speeds. More importantly, the number of customers that can be served is hard limited by total available satellite bandwidth and the number of satellites in orbit. As a result, deploying next generation Starlink satellites with higher capacity will be a primary driver of expanded internet availability, increased speeds, and future subscriber growth. SpaceX’s next generation V3 satellites are designed to offer one Tbps of downlink capacity each. The first 26 were delivered to orbit on Starship in the third quarter of 2026, and a single Starship launch is expected to deploy up to 60 of them, roughly twenty times the downlink capacity deployed by a Falcon 9 launch (SpaceX IPO prospectus and Q3 2026 earnings release).

### **3.3 Subscriber Base**

Outside of dense urban centers, Starlink’s current deployment has been able to mostly keep pace with rural demand. Since its June 2026 IPO, SpaceX publishes its Starlink consumer subscriber count every quarter, and this metric is now public and closely scrutinized. Reported consumer subscribers were 4.4 million at December 31, 2024, 8.9 million at December 31, 2025, 10.3 million at March 31, 2026, 12.0 million at June 30, 2026, and 13.6 million at September 30, 2026 (SpaceX IPO prospectus and Q2 and Q3 2026 earnings releases).

SpaceX has not yet reported the fourth quarter of 2026. Bank of America’s Starlink tracker estimates that net consumer additions slowed to more than 420,000 in October 2026 and about 280,000 in November 2026 ([TIKR](https://www.tikr.com/blog/starlinks-net-adds-slowed-to-about-280000-in-november-from-over-420000-thats-a-problem-for-spacex)). Assuming December matches November, the model uses an estimate of 14.6 million consumer subscribers at December 31, 2026.

### **3.4 Revenue Estimates for Starlink**

The January 2026 version of this article, written before SpaceX reported any results, estimated Starlink revenue as follows:

> Subscriber statistics are tracked at [IDEMEST](https://idemest.com/reports/starlink-country-data-tracker/) but this report was not verified by the author. Revenue figures are estimates and are not officially published. For 2024, estimated revenue is approximately \$8.2B. With roughly 4.63 million subscribers, this implies an average annual subscription price of about \$1,700 per user, or approximately \$150 per month. With 8 million subscribers in November 2025 and the same pricing, expected revenue would be approximately \$9.6B. However, the author expects the average subscription price per customer to decline as Starlink introduces lower cost plans and bandwidth capacity increases.

SpaceX now reports these figures in its Connectivity segment. For 2025, reported Connectivity revenue was \$11,387M, of which \$7,208M came from consumers and \$4,179M from enterprise and government customers (including Starlink Mobile). The table below shows the reported results and the author’s estimate for the fourth quarter of 2026 (SpaceX IPO prospectus, Q2 and Q3 2026 earnings releases, and Q3 2026 Form 10-Q).

| Reported results - Connectivity segment (\$M) | FY 2025 (actual) | Q1 2026 (actual) | Q2 2026 (actual) | Q3 2026 (actual) | Q4 2026 Est. (forecast) | FY 2026 Est. (forecast) |
|---|---|---|---|---|---|---|
| Starlink Consumer Subscribers, Period End (M) | 8.9 | 10.3 | 12.0 | 13.6 | 14.6 | 14.6 |
| Starlink Consumer ARPU, as Reported (\$/month) | \$81 | \$66 | \$66 | \$69 | \$69 | |
| Consumer Revenues (\$M) | \$7,208 | \$2,148 | \$2,485 | \$3,121 | \$3,119 | \$10,873 |
| Consumer Revenue per Avg Subscriber (\$/month, incl. kits) | \$90.3 | \$74.6 | \$74.3 | \$81.3 | \$73.7 | \$77.1 |
| Enterprise & Government Revenues, incl. Mobile (\$M) | \$4,179 | \$1,109 | \$1,806 | \$2,127 | \$2,233 | \$7,275 |
| Enterprise & Government Growth vs. Prior Quarter | | | 63% | 18% | 5% | |
| **Connectivity Revenues (\$M)** | **\$11,387** | **\$3,257** | **\$4,291** | **\$5,248** | **\$5,352** | **\$18,148** |
| Cost of Revenue (\$M) | \$5,921 | \$1,651 | \$2,060 | \$2,368 | \$2,415 | \$8,494 |
| Gross Margin (before R&D, SG&A) | 48.0% | 49.3% | 52.0% | 54.9% | 54.9% | 53.2% |
| Income from Operations (\$M) | \$4,423 | \$1,188 | \$1,656 | \$2,367 | | |
| Segment Adjusted EBITDA (\$M) | \$7,168 | \$2,087 | \$2,597 | \$3,499 | | |
| Capital Expenditures (\$M) | \$4,178 | \$1,332 | \$1,367 | \$1,543 | | |
| Memo: Consumer Subscribers at Dec 31, 2024 (M) | 4.4 | | | | | |

![Starlink Connectivity segment reported results 2025 and 2026 from the Excel model](images/starlink-reported-results.jpg)

Excel model, Starlink 2025-2029 sheet: reported Connectivity segment results

The fourth quarter of 2026 is an estimate built from three inputs: 14.6 million year-end subscribers (Section 3.3), the third quarter ARPU of \$69 per month plus \$200 of one-time kit revenue per new subscriber, and enterprise and government revenue growing 5% over the third quarter.

### **3.5 Unit Economics and Servicing Costs**

The largest cost for servicing customers is the cost of maintaining and growing the Starlink constellation of satellites. The cost to service each subscriber is fairly difficult to calculate and not published by SpaceX. Here SpaceX has some excellent developments to lower costs per customer served like increased bandwidth capacity with next generation Starlink satellites and lower launch costs due to Starship.

As a rough estimate, a Falcon 9 launch costs SpaceX approximately \$45M and is reported to carry about 29 Starlink satellites each costing \$200k, implying roughly \$1.75M per satellite in launch costs. Second generation (V2) Starlink satellites are estimated to cost approximately \$800K each to manufacture and weigh about 800 kg, allowing Falcon 9 to deploy roughly 25 per launch with a deploy cost of \$2.6M per V2 satellite. Unpublished estimates suggest a capacity of approximately 1,000 users per first generation satellite and about 4,000 users per second generation satellite.

Using second-generation Starlink satellites as a reference, this implies a total upfront cost of about \$2.6M per satellite, which amortized over five years equates to approximately \$130 per user per year, or about \$11 per month per user. Against the reported average subscription price of \$69 per month, this represents roughly 16% of the subscription fee. Users also require a satellite dish on their premises, the Starlink Kit, which is often included free or discounted at signup and retails for about \$349. In January 2026 the author expected it to cost SpaceX closer to \$100.

On closer review the kit costs more than that. A typical home Wi-Fi router is estimated to cost roughly \$30 to \$50 to manufacture, and three times that would put the kit at \$90 to \$150. However, the Starlink dish is not a simple router. It is a phased array antenna with roughly 1,200 antenna elements driven by custom chips, plus a Wi-Fi router, mount, cable, and power supply, and independent teardown estimates put its manufacturing cost at about \$400 to \$500 ([abgoyal.com](https://abgoyal.com/posts/starlink-dish-rf-deep-dive/)). SpaceX does not disclose its cost per kit, but it states that the average manufacturing cost of a Starlink Kit has fallen about 59% since 2022 (SpaceX IPO prospectus), and it reports that higher kit deliveries added \$539M to Connectivity cost of revenue in the first nine months of 2026 (SpaceX Q3 2026 Form 10-Q). Over the same period Starlink added about 1.9 million more net new subscribers than a year earlier, which works out to roughly \$280 per additional subscriber.

On the revenue side, reported consumer revenue minus subscription revenue works out to roughly \$165 to \$295 per net new subscriber across 2025 and the first three quarters of 2026, which supports the \$200 of one-time kit revenue used in the model. The model therefore assumes \$200 of revenue and \$250 of manufacturing cost per kit, a loss of about \$50 per kit, or a margin of negative 25%. This is a very different margin from the subscription service: at \$69 per month, Starlink recovers the hardware loss in under two months. In the model, kits bring in approximately \$1.3B of revenue and a loss of \$0.3B in 2027, growing to \$2.3B of revenue and a loss of \$0.6B in 2029. These amounts are already included in the totals in Section 3.9. Excluding kits, the margin on the subscription service itself is approximately 60% in 2027, 62% in 2028, and 64% in 2029.

The cost to service a customer with internet via Starlink is expected to decline significantly. The author estimates the satellite portion could fall toward roughly \$2 per user per month as satellite user capacity improves and future satellites are deployed using the lower cost Starship launch platform. In January 2026 the author expected only a small portion of revenue, approximately 10%, to be allocated to launching new Starlink satellites, managing the satellite constellation, and operating land based ground stations.

Reported results show the total cost to deliver the service is much higher than the satellite cost alone. In the third quarter of 2026, Connectivity cost of revenue was \$2,368M, or 45% of the segment’s \$5,248M of revenue (SpaceX Q3 2026 Form 10-Q). Beyond launch and satellite depreciation, this cost includes Starlink Kit hardware, shipping, customer support and installation, ground operations, payment processor fees, and warranty. This cost has been falling as a share of revenue, from 52% in 2025 to 45% in the third quarter of 2026, and SpaceX states that it expects it to keep decreasing as a percentage of revenue (SpaceX IPO prospectus). Accordingly, the model uses a margin before R&D and SG&A of 55% in 2027, 58% in 2028, and 60% in 2029.

### **3.6 Rapid Expansion of Starlink via Access to Large Countries**

The rapid addition of large subscriber bases will be driven by market openings in large countries pending regulatory approval such as Pakistan, Thailand, and Turkey. Vietnam licensed Starlink in February 2026 for up to 600,000 terminals, while Egypt and Morocco have no announced launch dates ([Digital Information World](https://www.digitalinformationworld.com/2026/08/starlink-coverage-expands-as-some.html), [Business Recorder](https://www.brecorder.com/news/amp/40427961)). Note that China does not look like a likely prospect due to preferred government internet controls. These agreements, which do not include India, are likely to add big segments of customers, between 2 million and 10 million additional users, over the next three years. At the reported average subscription price of \$69 per month, this would contribute approximately \$1.7B to \$8.3B in additional annual revenue after 3 years, which is quite sizable.

India, the largest of these markets, is stalled. Starlink holds its Indian operating licenses and says it has met the government’s security conditions, but as of December 2026 no spectrum has been assigned and no launch date or pricing has been announced ([The Hans India](https://www.thehansindia.com/tech/starlink-ready-for-india-but-launch-still-on-hold-1148352), [Gizbot](https://www.gizbot.com/telecom/starlink-india-security-conditions-met-spectrum-pending-launch-date-price-130069.html)). In this author’s view, Reliance Jio and Bharti Airtel are clearly using the government to block Starlink’s expansion, falsely claiming national security as a risk. India is known for being hard on foreign companies, so this is no surprise. Accordingly, India is not in this forecast: the model assumes no subscribers or revenue from India through 2029.

### **3.7 Growth of the Subscriber Base**

Starlink’s reported consumer subscriber base grew 102% in 2025, and the author’s year-end estimate implies growth of about 64% in 2026. The author assumes declining growth rates over time: 45% in 2027, 40% in 2028, and 38% in 2029. Starting from an estimated base of 14.6 million subscribers at the end of 2026, this results in approximately 21.2 million subscribers at the end of 2027, 29.6 million at the end of 2028, and 40.9 million at the end of 2029.

This remains below Wall Street. Wells Fargo forecasts 17 million subscribers at the end of 2026 and 46.7 million by 2028 ([Advanced Television](https://www.advanced-television.com/2026/09/24/forecast-47m-starlink-subs-by-2028/)), and Morgan Stanley expects subscriber growth of approximately 65% through 2027 ([Futu News](https://news.futunn.com/en/post/1007789429/morgan-stanley-s-2027-commercial-space-outlook-spacex-reshapes-the)). The author’s lower figures reflect the slowdown in net additions seen in late 2026 (Section 3.3) and the exclusion of India (Section 3.6).

Taken together, the average subscription price is held at the reported \$69 per month through 2029, with \$200 of one-time kit revenue for each new subscriber. With a subscriber base growing from 14.6 million to 40.9 million users, this implies annual Starlink consumer revenues of approximately \$16.1B in 2027, \$22.7B in 2028, and \$31.5B in 2029.

### **3.8 Enterprise & Government Revenues from Aviation, Marine, and Other Customers**

Additional revenue from aviation, maritime, enterprise, and government customers has proven to be far larger than the author estimated in January 2026. SpaceX reported enterprise and government revenue of \$4,179M in 2025, or 37% of Connectivity revenue, and \$5,042M in the first nine months of 2026, with the third quarter of 2026 up 91% year over year (SpaceX Q3 2026 earnings release and Form 10-Q). These figures include Starlink Mobile, which is modeled separately in Section 4. The January 2026 bottom-up estimates below covered only cruise ships and commercial airliners, and so missed commercial shipping, business aviation, fixed enterprise sites, and government customers.

As of 2025 there are roughly 370 cruise ships worldwide, with equipped ships typically using two to four Starlink terminals. Pricing ranges from \$4,000 to a negotiated average of approximately \$8,000 per month per ship. In January 2026 the author estimated that 100% of cruise ships would be equipped with Starlink by 2027, generating approximately \$35 million in annual revenue. The SpaceX IPO prospectus sizes the full maritime market far larger, at approximately 99,000 commercial merchant ships, 21,000 fishing vessels, and 4,000 cruise ships and private yachts.

Similarly, long haul commercial aircraft represent another opportunity. In January 2026 the author estimated that approximately 4,000 aircraft globally equipped at \$4,000 per month would generate approximately \$192 million in annual revenue in 2029, assuming 100% saturation that year. SpaceX has since reported over 3,800 aircraft already equipped with Starlink as of September 30, 2026 (SpaceX Q3 2026 earnings release), against a market the prospectus puts at approximately 23,900 commercial aircraft and 24,500 privately owned aircraft.

Short haul aircraft are less attractive candidates for Starlink upgrades due to higher installation costs and shorter flight times, which reduce passenger willingness to pay for in flight internet access outside of premium airline carriers. However, with 10% to 15% saturation expected by 2029 and a lower monthly subscription rate of \$2,000, the author’s January 2026 estimate put these revenues at \$48 million to \$72 million in 2029.

For the forecast, the model no longer builds this segment from ship and aircraft counts. It takes reported enterprise and government revenue, excluding Starlink Mobile, and grows it 30% a year. This gives approximately \$6.3B in 2026 (nine months reported plus a fourth quarter estimate), \$8.2B in 2027, \$10.7B in 2028, and \$13.8B in 2029.

### **3.9 Starlink Expected Revenues in 2027 to 2029**

Starlink appears to be a strong cash generator. The model uses a margin before R&D and SG&A of 55% in 2027, in line with the 54.9% SpaceX reported for the Connectivity segment in the third quarter of 2026, rising to 58% in 2028 and 60% in 2029. Goldman Sachs also projects rising margins, with the segment’s operating margin going from 38.8% in 2025 to 54.1% in 2031 ([Goldman Sachs, as reported by Bitget News](https://www.bitget.com/news/detail/12560605493741)), which is very close to the author’s starting 55%. Under these assumptions, Starlink revenues (excluding Starlink Mobile) are projected at \$24.3 billion in 2027, \$33.4 billion in 2028, and \$45.3 billion in 2029.

| | 2025 | 2026 | 2027 | 2028 | 2029 |
|---|---|---|---|---|---|
| **Forecast - Consumer (Starlink subscribers)** | | | | | |
| Consumer Subscribers, Year End (M) | 8.9 | 14.6 | 21.2 | 29.6 | 40.9 |
| Consumer Average Subscription Price (\$/month; 2026 = Q3 reported) | \$81 | \$69 | \$69 | \$69 | \$69 |
| Consumer Revenue (\$M, service + one-time kits) | \$7,208 | \$10,873 | \$16,123 | \$22,728 | \$31,455 |
| **Forecast - Enterprise & Government (ex. Mobile)** | | | | | |
| Enterprise & Gov. Revenue Growth (Y/Y) | | 78% | 30% | 30% | 30% |
| Enterprise & Gov. Revenue excl. Starlink Mobile (\$M) | \$3,547 | \$6,303 | \$8,194 | \$10,653 | \$13,848 |
| **Total Starlink (excl. Starlink Mobile)** | | | | | |
| **Total Revenue (\$M)** | **\$10,755** | **\$17,176** | **\$24,317** | **\$33,381** | **\$45,304** |
| Operating Margin (2025-26 reported/est., then input) | 48.0% | 53.2% | 55.0% | 58.0% | 60.0% |
| Operating Costs (\$M) | \$5,592 | \$8,039 | \$10,943 | \$14,020 | \$18,122 |
| **Operating Profit (\$M)** | **\$5,163** | **\$9,137** | **\$13,374** | **\$19,361** | **\$27,182** |

![Starlink revenue forecast 2025 to 2029 from the Excel model](images/starlink-forecast.jpg)

Excel model, Starlink 2025-2029 sheet: consumer, enterprise and government, and total forecast

For comparison, Wells Fargo forecasts revenue of \$30 billion by the end of 2027 and \$51 billion by the end of 2028 ([Advanced Television](https://www.advanced-television.com/2026/09/24/forecast-47m-starlink-subs-by-2028/)). The author notes this estimate but has not adjusted this forecast to match it.

### **3.10 Future Competition for Starlink**

There is current competition for Starlink, as noted above, from Viasat and HughesNet, but the largest future entrant that could pose a challenge is Amazon Leo. Amazon says it has deployed over 450 satellites, with about 428 tracked in orbit as of December 2026, or approximately 13% of the planned 3,236 ([Satnews](https://satnews.com/2026/12/21/spacex-falcon-9-launches-24-amazon-leo-satellites-to-close-2026-manifest/), [Orbital Radar](https://orbitalradar.com/amazon-leo-tracker)). The FCC license requires 1,618 satellites, half of the constellation, a level Amazon was originally due to reach by July 30, 2026. Amazon completed only 10 launch missions in 2026 against more than 20 planned, lost 40 satellites in a Vulcan launch failure on November 15, 2026, and has not yet opened consumer service. At that pace it would take several more years for the system to reach the required level, unless the deployment rate increases significantly via Blue Origin’s New Glenn rocket. Unfortunately, on May 28, 2026 a New Glenn rocket carrying Amazon Leo satellites blew up during a static fire test in a massive explosion, which to this author looked like a small nuclear bomb going off. It destroyed both stages of the rocket and heavily damaged Launch Complex 36, and Blue Origin has since pushed New Glenn’s return to flight to January 2027 ([Engadget](https://www.engadget.com/2308647/blue-origin-new-glenn-launch-delay-will-continue-into-2027/), [WESH](https://www.wesh.com/article/blue-origin-new-glenn-launch-delay-florida/74349223)).

Another potential future competitor is China, which could deploy a large constellation. The author believes these systems will remain primarily domestic or regionally limited, as most foreign governments in developed nations have major privacy and security concerns about routing their internet data through a Chinese data carrier. Developing nations will be less concerned, and a low price point would put China in a strong position with customers in these countries.

Again, barriers to entry in satellite internet are extremely high. Replicating a high-bandwidth, low-latency, low-Earth-orbit internet constellation would require tens of billions of dollars in satellite manufacturing and launch costs and would be most constrained by limited launch vehicle availability and cadence.

Blue Origin also plans to develop a competing satellite internet system for governments and data centers, the TeraWave space-based network, with an initial deployment schedule beginning in Q4 2027. The timeline to achieve meaningful scale remains extended. Assuming they use their top-line New Glenn launch vehicle’s approximately 45 metric ton capacity to low Earth orbit and satellite specifications broadly comparable to Starlink V2 at roughly 800 kilograms per satellite, approximately 50 TeraWave satellites could be deployed per launch.

To reach the announced constellation size of 5,280 satellites in low Earth orbit would therefore require on the order of 106 launches. Given the May 2026 launch pad explosion and New Glenn’s grounding until at least January 2027, it is reasonable to estimate that it will take a further four to seven years from the end of 2027 to complete constellation deployment, implying a 2032 to 2034 completion timeframe.

Despite the mentioned new entrants, Starlink is expected to have achieved significant global penetration, creating a decent competitive moat. Notably, Blue Origin is considering contracting SpaceX to launch a portion of its satellites, which could accelerate that timeframe. As a result, the author believes SpaceX is unlikely to face meaningful near-term competition from rival satellite internet constellations.

### **3.11 Major Risks to Starlink**

However, competitive dynamics are not the only risk. Space is an inherently hostile operating environment, where low probability but high impact events such as extreme solar activity or debris cascade scenarios, often referred to as Kessler Syndrome, could disrupt satellite operations, forcing replacement satellites to be deployed and potentially reducing total network bandwidth.

## **4. Telecom Services Provided via Starlink**

Telecom ground coverage for cell phones is generally good to excellent in large cities across the world due to the significant profits generated from offering 5G and 4G cellular services (see the [cell phone coverage global map](https://verizon.cellmaps.com/)). However, outside of major population centers, especially in developing nations, cell phone coverage becomes far more challenging. To erect a cell phone tower, there must be sufficient local traffic to justify the expense; as a result, many rural areas in less developed nations are not currently covered and are unlikely to be covered in the future.

Consequently, SpaceX launched a telecom service offering, now named Starlink Mobile, enabled by newer generations of Starlink satellites that can support modern cell phones via the 4G/LTE protocol at 5 to 10Mbps. The first mobile satellites were launched in early 2024, and the current "V1" constellation consists of approximately 650 dedicated mobile satellites (SpaceX IPO prospectus). This allows near global coverage for messaging, light data, and over-the-top voice such as WhatsApp and FaceTime, albeit with lower bandwidth data, and opens vast, previously underserved rural populations to cellular coverage. Furthermore, the number of customers that can be served concurrently per satellite is estimated to be significantly higher than for land based internet services in the 3,000 to 10,000 range, and thousands of SMS per second.

This section covers two separate businesses. Sections 4.1 to 4.3 cover the Starlink Mobile service that exists today, which is sold through other cell phone carriers as an add-on. Sections 4.4 to 4.9 cover a new business that SpaceX has said it intends to launch under its own name: a hybrid cell phone system, in which SpaceX itself becomes the customer's cell phone carrier.

### **4.1 Pricing Model for Telecom via Starlink**

In January 2026 the author expected the pricing and business model to take the form of an add-on service offered through existing cellular providers in each country, priced by the carriers in the range of \$2–\$10 per month depending on the country, with SpaceX getting 30% to 50% of the local cell carrier's price, or roughly \$2 per month (\$24 per year) per subscriber. SpaceX has since confirmed the add-on model: it charges mobile network operators either a fixed fee or a per-mobile-user fee, which is typically passed through to the customer by the carrier as an add-on feature, and it also earns revenue through revenue-sharing arrangements (SpaceX IPO prospectus). In the United States, T-Mobile sells the service as "T-Satellite" for \$10 per month per line, or includes it in its top plans ([Yahoo Finance](https://finance.yahoo.com/technology/articles/spacex-wants-starlink-become-major-153653557.html)).

The revenue SpaceX actually collects has been well above initial estimates by this author. SpaceX reported that its mobile connectivity business grew by \$632M in 2025, and that it served approximately 7.4 million monthly unique devices as of March 31, 2026 (SpaceX IPO prospectus). Dividing one by the other gives about \$85 per device per year, or roughly \$7.12 per month, and this is the figure the model holds for 2027 through 2029. For comparison, SpaceX's own market sizing in the prospectus assumes a weighted average of \$8 per user per month worldwide, made up of \$18 in high-income markets, \$5 in upper-middle income markets, and \$2 in lower-middle and low income markets.

### **4.2 Number of Subscribers for Telecom via Starlink**

The range of potential subscribers for Starlink’s Telecom services is difficult to estimate today, as it depends heavily on the quality of service, whether country-based telecom providers and national governments choose to promote or block the offering, the affordability of the service for rural populations, and if SpaceX puts a significant marketing push behind this service line. For example, a country such as Brazil alone could ultimately support millions of rural subscribers.

SpaceX now discloses some of these figures. As of March 31, 2026 it partnered with approximately 30 mobile network operators on six continents, including T-Mobile in the United States, One NZ, Optus, Telstra, Rogers, KDDI, Salt, Entel, Kyivstar, and VMO2, covering an area that is home to approximately 1.9 billion people, and it served approximately 7.4 million monthly unique devices (SpaceX IPO prospectus). On the third quarter 2026 earnings call, SpaceX President Gwynne Shotwell said the service had reached 22 million monthly users worldwide, all through partner carriers ([Moor Insights & Strategy](https://moorinsightsstrategy.com/field-notes/spacex-earnings-call-leaves-starlink-mobiles-big-questions-unanswered/)). The model starts from the 7.4 million devices in the prospectus and grows them 45% a year, reaching approximately 11.4 million at the end of 2026, 16.5 million in 2027, 23.9 million in 2028, and 34.7 million in 2029. Against the 22 million reported on the call, this path is conservative.

### **4.3 Valuation of Starlink Telecom Services**

Shifting to the valuation, in January 2026 the author estimated for scale that 8 million subscribers at \$24 per year would generate approximately \$192M in annual revenue, while 100 million subscribers would generate roughly \$2.4B, and expected 2027 revenue of less than \$5 million. Reported results are already far larger than that: about \$632M in 2025. SpaceX reports Starlink Mobile inside its enterprise and government revenue and does not publish it every quarter, so the 2026 figure of \$972M is the author's estimate, built from the \$85M increase SpaceX reported for the first quarter of 2026 (SpaceX IPO prospectus).

For the forecast, the model multiplies the device counts in Section 4.2 by \$85 per device per year. This gives Starlink Mobile revenue of approximately \$1.4B in 2027, \$2.0B in 2028, and \$3.0B in 2029. The margin before R&D and SG&A is not disclosed for this business, so it is set equal to Starlink's 2027 margin of 55%, giving a profit before R&D and SG&A of approximately \$0.8B in 2027, \$1.1B in 2028, and \$1.6B in 2029. Even at these levels, this revenue stream remains small in comparison with Starlink’s core internet service revenues of \$45.3B in 2029 (Section 3.9).

| Forecast - Starlink Mobile | 2025 | 2026 | 2027 | 2028 | 2029 |
|---|---|---|---|---|---|
| Number of Devices Served (M) | 7.4 | 11.4 | 16.5 | 23.9 | 34.7 |
| **Total Revenue (\$M)** | **\$632** | **\$972** | **\$1,409** | **\$2,044** | **\$2,963** |
| Operating Margin (2025-26 segment actual/est., then input) | 48.0% | 53.2% | 55.0% | 55.0% | 55.0% |
| Operating Costs (\$M) | \$329 | \$455 | \$634 | \$920 | \$1,333 |
| **Operating Profit (\$M)** | **\$303** | **\$517** | **\$775** | **\$1,124** | **\$1,630** |

![Starlink Mobile telecom revenue forecast 2025 to 2029 from the Excel model](images/telecom-starlink-mobile-forecast.jpg)

Excel model, Telecom 2025-2029 sheet: Starlink Mobile forecast

### **4.4 The Larger Opportunity: The Hybrid Cell Phone Carrier**

Everything above describes SpaceX as a supplier to other carriers. The larger opportunity is for SpaceX to become the carrier. SpaceX told investors during its IPO roadshow that it was considering a Starlink retail mobile product ([The Next Web, citing the Financial Times](https://thenextweb.com/news/spacex-starlink-mobile-us-consumers)), and on the third quarter 2026 earnings call Ms. Shotwell said the company expects to turn on its own U.S. service in early 2028, while CFO Bret Johnsen said SpaceX would use its spectrum to become a major mobile carrier ([StockTitan](https://www.stocktitan.net/articles/spacex-starlink-mobile-phone-service-early-2028)). SpaceX has not announced a price, a plan, or a list of supported phones.

The design is what the industry calls a hybrid network, one that combines satellites with ground-based radios. SpaceX describes it as "the first fully-integrated nationwide satellite and terrestrial network" ([Starlink News](https://starlink-news.com/2026/11/05/starlink-mobile-set-for-first-half-of-2028-with-no-price-yet/)). As this author understands it, the system has three layers:

1. **On the road: satellites.** Away from home, the phone connects directly to SpaceX's next-generation "V2 Mobile" satellites, the direct-to-cell counterpart of the V3 broadband satellites described in Section 3.2. The FCC approved up to 15,000 of these satellites on October 6, 2026, and SpaceX plans to begin launching them on Starship in 2027, approximately 50 per launch ([RV Mobile Internet Resource Center](https://www.rvmobileinternet.com/spacex-wins-fcc-approval-for-starlink-mobiles-massive-next-generation-direct-to-cell-constellation/), SpaceX IPO prospectus). SpaceX states that these satellites, combined with its new spectrum, are expected to increase capacity by orders of magnitude over the first generation and to enable 5G connectivity to ordinary phones.

2. **At home and at work: the Starlink box.** Ms. Shotwell said SpaceX will deploy "smaller radios" that leverage existing Starlink installations at homes and businesses, noting that 85% to 93% of mobile traffic already goes over Wi-Fi ([Moor Insights & Strategy](https://moorinsightsstrategy.com/field-notes/spacex-earnings-call-leaves-starlink-mobiles-big-questions-unanswered/)). On the second quarter call she described mounting small cellular base stations, known as femtocells, on the hardware that holds Starlink dishes ([StockTitan](https://www.stocktitan.net/articles/spacex-starlink-mobile-phone-service-early-2028)). In this author's view, the natural product is a Starlink home internet box with a cell phone connection built into it, so that every Starlink home becomes its own small cell site with the Starlink dish as its link to the network.

3. **In towns: conventional radios.** SpaceX has signed a multi-year agreement with Qualcomm for radios covering tens of thousands of sites, with rollout starting in 2027 ([StockTitan](https://www.stocktitan.net/articles/spacex-starlink-mobile-phone-service-early-2028)).

In this author's view, SpaceX will first offer this as a small system rather than a nationwide launch: a \$30 per month plan, probably with unlimited data, text, and calls, arriving in late 2028 rather than the early 2028 the company is targeting, in which coverage on the road comes from the satellites and coverage at home comes from the Starlink box. The first customers will be existing Starlink households in rural areas.

### **4.5 SpaceX's Spectrum Holdings**

A cell phone carrier cannot exist without licensed radio spectrum, and this is where SpaceX has spent the most. Today's Starlink Mobile service runs on spectrum borrowed from its carrier partners, which is why it can only be sold through them. To operate on its own, SpaceX has made two purchases. First, it agreed to purchase from EchoStar 65 MHz of mid-band spectrum in the United States, made up of the AWS-4 and H-block licenses (50 MHz) and up to 15 MHz of unpaired AWS-3 spectrum, together with certain global Mobile Satellite Service licenses, for approximately \$19.6 billion, made up of approximately \$11.1 billion in SpaceX shares and up to \$8.5 billion to pay off EchoStar debt. The FCC approved the transaction on May 12, 2026, and the licenses were moved into a trust on May 22, 2026, where they remain until the final closing, with SpaceX paying the interest on EchoStar's debt through at least November 30, 2027 and no later than November 30, 2028 (SpaceX Q3 2026 Form 10-Q). SpaceX cannot begin its planned commercial service on this spectrum until the acquisition is complete and the V2 Mobile satellites are in orbit (SpaceX IPO prospectus). Second, on October 8, 2026 SpaceX agreed to acquire a nationwide portfolio of up to 14 MHz of paired low-band spectrum in the 800 MHz band, expected to close in the first half of 2027 (SpaceX Q3 2026 earnings release). The seller is Grain Management, and the price, which the companies did not disclose, has been reported at about \$8 billion ([The Threshold](https://thethreshold.media/blog/starlink-mobile-spacex-800mhz-spectrum-carrier-2026)). Low-band spectrum travels farther and passes through walls better than mid-band, which matters for ground-based coverage. Together this gives SpaceX approximately 79 MHz of nationwide U.S. spectrum for a commitment of roughly \$28 billion. The EchoStar spectrum can be used both from satellites and from the ground, which is what makes a hybrid system possible, and the associated global licenses carry very senior international priority for the satellite constellation (SpaceX IPO prospectus). There is one technical limit worth noting: the satellite versions of these frequency bands are not yet supported by the hardware in any phone on sale today, so full performance depends on phone makers adding support in future models (SpaceX IPO prospectus).

### **4.6 Benefits of a Hybrid System from the Customer's Perspective**

From the customer's side, the benefits are straightforward:

1. **Coverage everywhere, with no dead zones.** The phone works on any road, farm, lake, or trail with a view of the sky. SpaceX's stated aim is to entirely eliminate mobile dead zones (SpaceX IPO prospectus).
2. **Strong signal inside the home.** Rural homes often have weak indoor signal because the nearest tower is miles away. A cell radio in the Starlink box puts the "tower" inside the house.
3. **A lower price.** At the author's assumed \$30 per month, the plan would cost about half of what AT&T collects from an average postpaid phone line, \$58.90 per month in the third quarter of 2026 ([NextG Communications](https://www.nextgcomm.com/financials-att-q3-earnings-result-2026/)).
4. **One provider and one bill** for home internet and cell phone service.
5. **Service that survives disasters.** Satellites keep working when storms, fires, or power outages take down ground towers.

In this author's view, the first customers will be in the rural U.S. Midwest, where cell phone coverage is weakest and the high-priced plans of the national carriers buy the least. One coverage comparison, for example, lists Nebraska as T-Mobile's weakest state, with 4G covering 16.5% of its area ([WhistleOut](https://www.whistleout.com/CellPhones/Guides/T-Mobile-coverage-map)). These are also the areas where Starlink home internet is already common, so the home half of the system is already installed.

### **4.7 Size of the U.S. Cell Phone Market**

The market SpaceX would be entering is very large. In 2025 the three national carriers reported the following U.S. revenues from cell phone service, excluding sales of phones:

| Carrier | 2025 service revenue | Source |
|---|---|---|
| Verizon | \$83.7B wireless service revenue | [Verizon Q4 2025 earnings release](https://www.sec.gov/Archives/edgar/data/732712/000073271226000003/a2025q4exhibit99.htm) |
| T-Mobile | \$71.3B total service revenue, of which \$57.9B postpaid | [RCR Wireless](https://www.rcrwireless.com/20260212/business/us-telcos-broadband), [T-Mobile Q4 2025 earnings release](https://www.t-mobile.com/news/business/t-mobile-q4-2025-earnings) |
| AT&T | \$67.4B Mobility service revenue | [PhoneArena](https://www.phonearena.com/news/at-t-had-better-than-expected-quarter_id177767) |
| Total | approximately \$222B | |

The three figures are not defined identically (T-Mobile's includes its home broadband service), but together they show a market of roughly \$220 billion a year in the United States alone. Verizon by itself collected an average of about \$47 per month from each of its 146.9 million wireless retail connections. For comparison, SpaceX's entire Connectivity segment had revenue of \$11.4B in 2025. Each 1% of this market is worth approximately \$2.2 billion a year.

### **4.8 Lower Operating Cost than Existing Cell Phone Carriers**

The existing carriers cover the country with ground towers, and a tower costs roughly the same to build and run whether it serves ten thousand customers in a city or fifty on a rural highway. Rural coverage is therefore the most expensive part of a carrier's network per customer. Verizon, for example, spent \$27.8B on cost of services and \$17.0B on capital expenditures in 2025 against 146.9 million wireless retail connections ([Verizon Q4 2025 earnings release](https://www.sec.gov/Archives/edgar/data/732712/000073271226000003/a2025q4exhibit99.htm)), which works out to about \$25 per connection per month to run and maintain its network. This figure includes Verizon's wireline business, so it is somewhat overstated, but it is a useful benchmark.

A hybrid system removes most of the rural part of that cost. The satellites that cover the open road are the same ones SpaceX builds and launches itself for its worldwide service, so a rural U.S. customer adds little cost. And because 85% to 93% of mobile traffic already travels over Wi-Fi, most of a customer's usage is carried by a Starlink dish the customer has already paid for. Independent analysis supports the direction: Analysys Mason estimates that direct-to-cell service becomes cheaper than keeping a rural tower running once the tower carries less than roughly 10 to 20 terabytes of traffic a year ([Analysys Mason](https://www.analysysmason.com/test/satellite-versus-towers/)), and Moor Insights & Strategy estimates that leaving rural areas out of a ground build could save up to 50% of the deployment cost ([Moor Insights & Strategy](https://moorinsightsstrategy.com/field-notes/spacex-earnings-call-leaves-starlink-mobiles-big-questions-unanswered/)).

Accordingly, this author assumes the hybrid system costs 50% of what an existing carrier spends to cover the same area, or about \$12.70 per line per month. At a price of \$30 per month this leaves a margin before R&D and SG&A of approximately 58%, in line with the 55% to 60% the model uses for Starlink internet service. An existing carrier charging \$30 would be left with only about \$5 per line after its \$25 network cost, which is how SpaceX could price well below the existing carriers and still make its margin.

### **4.9 Hybrid Cell Phone Service Forecast for 2028 and 2029**

The author assumes very small user growth in 2028, as the service launches late in the year, and that by 2029 SpaceX has the system figured out. In this author's view, SpaceX will probably allow unlimited data, text, and calls to make the plan more attractive, and at \$30 per month the price difference against the national carriers is substantial. The author therefore assumes U.S. subscribers grow to 1 million by the end of 2029, starting in the Midwest. The model uses 20,000 subscribers at the end of 2028 and 1,000,000 at the end of 2029, at \$30 per month, with three months of service in 2028.

| | 2025 | 2026 | 2027 | 2028 | 2029 |
|---|---|---|---|---|---|
| **Forecast - Hybrid cell phone service** | | | | | |
| **Number of U.S. Subscribers, Year End (#)** | 0 | 0 | 0 | 20,000 | 1,000,000 |
| Average Subscribers while in Service (#) | | 0 | 0 | 10,000 | 510,000 |
| Months of Service in Year | 0 | 0 | 0 | 3 | 12 |
| **Hybrid Revenue (\$M)** | **\$0** | **\$0** | **\$0** | **\$1** | **\$184** |
| Operating Margin (input) | | | | 57.7% | 57.7% |
| Operating Costs (\$M) | \$0 | \$0 | \$0 | \$0 | \$78 |
| **Operating Profit (\$M)** | **\$0** | **\$0** | **\$0** | **\$1** | **\$106** |
| **Total Telecom (Starlink Mobile + Hybrid)** | | | | | |
| **Total Revenue (\$M)** | **\$632** | **\$972** | **\$1,409** | **\$2,045** | **\$3,147** |
| **Operating Profit (\$M)** | **\$303** | **\$517** | **\$775** | **\$1,125** | **\$1,736** |
| Blended Operating Margin | 48.0% | 53.2% | 55.0% | 55.0% | 55.2% |

The hybrid service is priced at \$30 per line per month with a network cost of \$12.70 per line per month (Section 4.8).

![SpaceX hybrid cell phone service forecast 2028 and 2029 from the Excel model](images/telecom-hybrid-forecast.jpg)

Excel model, Telecom 2025-2029 sheet: hybrid cell phone service and total Telecom forecast

Even at 1 million subscribers this remains a small business: \$183.6M of revenue in 2029 against total SpaceX revenue of approximately \$280.4B in the same year. In this author's view, for the hybrid service to become an attractive business its subscriber base will need to reach about 10 million globally, which at \$30 per month would bring in approximately \$3.6B a year. That is possible by buying a couple of regional carriers and swapping their customers over to the hybrid network, and SpaceX is already reported to be in talks to acquire Boost Mobile ([Starlink News, citing Android Authority](https://starlink-news.com/2026/11/05/starlink-mobile-set-for-first-half-of-2028-with-no-price-yet/)). Regardless, the revenue will stay small unless regional carriers are bought and swapped over, because the marketing and growth of a new carrier takes a lot of effort. Combined with the Starlink Mobile add-on service of Section 4.3, total Telecom revenue in the model is approximately \$1.4B in 2027, \$2.0B in 2028, and \$3.1B in 2029, with a profit before R&D and SG&A of approximately \$0.8B, \$1.1B, and \$1.7B.

## **5. SpaceX Launch Services**

Valuing SpaceX’s launch services is complex because of an ongoing shift to a new, and mega sized, launch vehicle named Starship. In 2025, SpaceX performed 170 launches: 165 with Falcon 9 and 5 Starship test flights. Of the 165 Falcon launches, 122, or about 74%, did not generate direct revenue because they deployed Starlink satellites, and 43 of them were paid for by customers (SpaceX IPO prospectus, June 2026). The Space segment generated \$4,086M of revenue in 2025, made up of \$2,576M of Launch Services revenue, or about \$60M per customer launch, and \$1,510M of Launch & Development revenue. Launch & Development is the work SpaceX performs for government agency space programs using Falcon 9, Falcon Heavy, Starship, and Dragon, such as NASA’s cargo resupply missions to the International Space Station (prospectus). Cost of revenue was \$1,352M, so the margin before R&D was 66.9%, for a profit of \$2,734M from launch operations in 2025 before R&D and SG&A (prospectus).

Starship took up a significant R&D budget, but in this author’s view that spending will be recouped, and it is actually fairly reasonable considering the overblown budgets of NASA-related projects. Space segment R&D, which mainly relates to the development, build, and testing of Starship, was \$3,004M in 2025, leaving the segment with a loss from operations of \$657M (prospectus). R&D costs are expected to fall as Starship comes into operation and ramps up. The profit figures in this section and in the workbook are before R&D and SG&A, so they describe the profitability of the launch operations themselves and not of the segment after Starship development.

In the first nine months of 2026, SpaceX completed 29 customer launches, down from 36 in the same period of 2025, yet Launch Services revenue rose to \$2,108M from \$2,056M due to what the company calls a favorable customer mix. That works out to \$72.7M per customer launch. Launch & Development revenue was \$1,240M, and cost of revenue was \$1,045M, for a margin of 68.8% before R&D. R&D was \$3,231M, leaving a loss from operations of \$1,211M (SpaceX Q3 2026 Form 10-Q). With an estimated 11 customer launches in the fourth quarter, the workbook puts full-year 2026 Space revenue at approximately \$4.56B from 40 customer launches.

For financial analysts, the core economic metric to monitor is the price per metric ton deployed to low Earth orbit (LEO), as this provides a consistent baseline for comparing launch providers across countries. Deployments to medium Earth orbit, high Earth orbit, or geosynchronous orbit are effectively derived from this baseline, reflecting reduced payload capacity relative to LEO for the same launch vehicle.

The second number to watch is the launch cadence, or launches per year, as that dictates how much tonnage can be put into space. SpaceX performed [170 launches in 2025](https://spacestatsonline.com/launches/year/2025), with the next closest being China with an impressive 93 launches across all of its providers, of which the state-owned CASC performed 69 ([Wikipedia, 2025 in spaceflight](https://en.wikipedia.org/wiki/2025_in_spaceflight)).

Note that growth in launch cadence is slow, as manufacturing and readying rockets for launch is a lengthy procedure. In 2026 Falcon cadence fell for the first time: SpaceX launched 110 Falcon rockets in the first nine months of 2026 against 124 in the same period of 2025 (SpaceX Q3 2026 Form 10-Q). This is consistent with the prospectus, which states that SpaceX expects Falcon 9 launches to decrease over time as Starship becomes a larger contributor to its launch volume. Starship carries 100 tons per launch, and in the future 200 tons, which is about 5 to 10 times more than one Falcon 9 carries in a single launch.

### **5.1 SpaceX Cost Per Ton to LEO and Margins**

After a detailed analysis not shown here, the SpaceX Falcon 9 launch platform is effectively priced for customers at around \$3M to \$5M per metric ton to low Earth orbit (cost variation is due to payload configuration variations) with one rocket putting up approximately 23 metric tons when fully expendable (prospectus). The reported figures support this range. At the 2026 average of \$72.7M per customer launch, the price is about \$3.2M per metric ton at full capacity. In practice rockets rarely fly full: the prospectus states that Falcon 9 launches have averaged 13 metric tons per mission since 2023, which puts the effective price near \$5.6M per metric ton actually carried.

Reported results show a Space segment margin of 66.9% in 2025 and 68.8% in the first nine months of 2026, before R&D, and the model uses 69%. At that margin a Falcon launch costs SpaceX about \$22.5M, so one metric ton costs SpaceX approximately \$1.0M to launch at full capacity and \$1.7M at the average load.

### **5.2 The Starship Launch Platform Changes the Game**

Starship, due to its large size and reusability, fundamentally disrupts the launch industry. Starship V3, the version now flying, is designed to deliver 100 metric tons to orbit in a fully reusable configuration, and SpaceX states that future generations could reach 200 metric tons, potentially as soon as Starship V4 (prospectus).

In this author’s view, Starship will always launch as fully reusable and will carry about 100 to 150 metric tons per launch, or about 4.3x to 6.5x the payload to LEO of one Falcon 9 launch, with customer flights starting in the second quarter of 2027.

Based on this author’s internal calculations, a fully reusable Starship launch will cost SpaceX about \$30M, which lowers the cost to Low Earth Orbit to approximately \$200k to \$300k per ton while deploying 100 to 150 tons per launch. For comparison, SpaceX states that Starship can eventually, optimistically, reduce the cost to \$185 per kilogram, or about \$185k per metric ton.

Starship V3 began flying in May 2026, and in September 2026 Flight 14 became the first Starship to reach orbit and delivered 26 Starlink V3 satellites, which SpaceX called its first revenue-generating Starship mission (SpaceX Q3 2026 earnings release). In November the upper stage was caught by the launch tower for the first time, and on the December 21, 2026 flight both the booster and the ship were caught, the first recovery of both stages of an orbital rocket ([Spaceflight Now](https://spaceflightnow.com/2026/12/22/double-catch-historic-milestone-for-spacexs-revolutionary-starship-launcher)).

Development spending is still rising: Space segment R&D, mostly Starship, was \$3,004M in 2025 (prospectus) and \$3,231M in the first nine months of 2026 alone (SpaceX Q3 2026 Form 10-Q).

These expenses are now shifting toward a rapid manufacturing line for producing hundreds of Starships per year. The per-unit cost of a single Starship is not public but can be estimated at approximately \$100M (\$50M for the upper stage and \$50M for the lower stage), with an additional fixed \$8M per launch for fuel and support costs and another \$2M for staff.

With full reuse the vehicle cost is spread across many flights, and the author estimates the total cost at about \$30M per launch. These assumptions underpin the payload cost estimates above.

With per-ton launch costs measured in the hundreds of thousands rather than millions of dollars, Starship fundamentally changes the economics of launch. This gives SpaceX the ability to aggressively undercut competitors while retaining pricing control.

To date, SpaceX has not published a price for a Starship launch, and the prospectus does not give one. In this author’s view, SpaceX will not pass along the cost savings to customers, but it will lower the price enough to significantly boost customer demand for payload to space.

This model therefore prices Starship per metric ton at 30% less than Falcon in 2027 and 35% less in 2028 and 2029. Against the Falcon price of about \$3.2M per ton at full capacity, that is about \$2.2M per ton on Starship in 2027 and \$2.05M per ton in 2028 and 2029. At 125 metric tons per paid launch, the midpoint of the author’s 100 to 150 metric tons, a Starship customer launch is priced at approximately \$277M in 2027 and \$257M in 2028 and 2029. Against a cost to SpaceX of \$30M per launch, that is a margin of approximately 89% in 2027, more than enough to fund ongoing R&D spending to increase the number of launch pads and Starships, allowing for launches from multiple locations concurrently.

| Starship pricing assumptions | 2027 | 2028 | 2029 |
|---|---|---|---|
| Falcon Price per Metric Ton at Full 23 t Load (\$M) | \$3.16 | \$3.16 | \$3.16 |
| Starship Discount to Falcon Price per Ton (input) | 30% | 35% | 35% |
| Starship Price per Metric Ton (\$M) | \$2.21 | \$2.05 | \$2.05 |
| Starship Payload per Customer Launch (metric tons, input) | 125 | 125 | 125 |
| Starship Price per Customer Launch (\$M) | \$276.6 | \$256.8 | \$256.8 |
| Starship Cost per Launch, Fully Reusable (\$M, input) | \$30 | \$30 | \$30 |
| Starship Operating Margin | 89.2% | 88.3% | 88.3% |

![Starship launch pricing assumptions 2027 to 2029 from the Excel model](images/launch-starship-pricing.jpg)

Excel model, Space Launch 2025-2029 sheet: Starship pricing assumptions

### **5.3 Revenues from Launch Services in 2027 to 2029**

In 2026 Starship flew five times, all from SpaceX’s Texas facility. The pace is expected to rise sharply. Elon Musk said on the Q3 2026 earnings call that he is targeting weekly Starship flights in the first half of 2027 ([NewSpace Economy](https://newspaceeconomy.ca/2026/12/16/spacex-starship-weekly-flights-2027-florida-turnaround/)). In this author’s view, given the recent successful landings, refurbishing and turning around a booster and a Starship is a reasonable task, especially if five vehicles are in rotation.

The FAA has approved up to 44 Starship launches a year from pad LC-39A in Florida, in addition to 25 a year from Texas ([FAA](https://www.faa.gov/space/stakeholder_engagement/spacex_starship_ksc)).

SpaceX has also announced Starbase, Louisiana, a new spaceport designed to support thousands of Starship flights a year, with the first launch targeted for 2029 (SpaceX Q3 2026 earnings release).

Most of these flights will carry SpaceX’s own Starlink satellites, which generate no Space segment revenue, so the number that matters for this section is paid customer launches.

The revenue model for space launches from Starship assumes 12 paid Starship launches in 2027, in the latter half of the year, rising to 30 in 2028 and 55 in 2029.

In this author’s view, Starship will take over most of SpaceX’s launch business, but Falcon will still be around. Falcon will be the choice of very conservative military and NSA customers who need a specific or unusual orbit, and it will keep the manned space flights on Crew Dragon and the smaller military payloads. The filings and recent statements point the same way.

In September 2026 NASA ordered three more Falcon 9 and Dragon crew missions for \$946M, with the contract running through 2030 ([NASA](https://www.nasa.gov/missions/station/commercial-crew/nasa-awards-spacex-three-crew-flights-to-space-station/)).

For military payloads, Falcon 9 and Falcon Heavy are the vehicles certified for national security launches, and Starship is not yet certified ([Air & Space Forces Magazine](https://www.airandspaceforces.com/ula-launch-failure-trouble-space-force/)).

In this author’s view, the USA will only be sending people into space via Crew Dragon for the next three years because of the long testing and qualifying cycle, and because Starship is so complex and has so many points of failure, it will take a minimum of five years to get it qualified for human flight to space. The model therefore keeps 10 Falcon customer launches in 2029.

For 2027, the model assumes 12 paid Starship launches and 40 paid Falcon launches, the same number of Falcon customer launches as in 2026. Falcon customer launches then fall to 20 in 2028 and 10 in 2029 as customers move to Starship. Falcon launches are priced at the 2026 average of \$72.7M with a 69% margin.

Starship launches are priced at \$277M in 2027 and \$257M in 2028 and 2029, with a cost of \$30M per launch. Launch & Development revenue grows 10% a year from the 2026 estimate of \$1,653M at a 69% margin.

Combined launch services revenue is approximately \$8.0B in 2027, \$11.2B in 2028, and \$17.1B in 2029, with a profit before R&D and SG&A of approximately \$6.2B, \$9.2B, and \$14.5B (Space Launch 2025-2029 sheet of the workbook).

By 2029, launch services revenue is about 3.7 times the 2026 level, as Starship’s larger payloads and lower price per ton stimulate incremental demand.

| | 2025 | 2026 | 2027 | 2028 | 2029 |
|---|---|---|---|---|---|
| **Customer launch assumptions (# of launches)** | | | | | |
| Falcon Customer Launches (2027-29 are inputs) | 43 | 40 | 40 | 20 | 10 |
| Starship Customer Launches (input) | 0 | 0 | 12 | 30 | 55 |
| **Forecast - Falcon customer launches** | | | | | |
| Launch Services Revenue (\$M) | \$2,576 | \$2,908 | \$2,908 | \$1,454 | \$727 |
| Operating Costs (\$M) | \$852 | \$908 | \$901 | \$451 | \$225 |
| Operating Profit (\$M) | \$1,724 | \$2,000 | \$2,007 | \$1,003 | \$502 |
| **Forecast - Starship customer launches** | | | | | |
| Revenue (\$M) | \$0 | \$0 | \$3,319 | \$7,705 | \$14,125 |
| Operating Costs (\$M) | \$0 | \$0 | \$360 | \$900 | \$1,650 |
| Operating Profit (\$M) | \$0 | \$0 | \$2,959 | \$6,805 | \$12,475 |
| **Forecast - Launch & Development (gov. contracts)** | | | | | |
| Revenue (\$M) | \$1,510 | \$1,653 | \$1,819 | \$2,001 | \$2,201 |
| Operating Costs (\$M) | \$500 | \$516 | \$564 | \$620 | \$682 |
| Operating Profit (\$M) | \$1,010 | \$1,137 | \$1,255 | \$1,380 | \$1,518 |
| **Total Space Launch** | | | | | |
| **Total Revenue (\$M)** | **\$4,086** | **\$4,561** | **\$8,046** | **\$11,159** | **\$17,053** |
| Operating Costs (\$M) | \$1,352 | \$1,424 | \$1,825 | \$1,971 | \$2,558 |
| Blended Operating Margin | 66.9% | 68.8% | 77.3% | 82.3% | 85.0% |
| **Operating Profit (\$M)** | **\$2,734** | **\$3,137** | **\$6,220** | **\$9,188** | **\$14,495** |

![SpaceX launch services revenue forecast 2025 to 2029 from the Excel model](images/launch-forecast.jpg)

Excel model, Space Launch 2025-2029 sheet: Falcon, Starship, and Launch & Development forecast

The customer pipeline supports this growth. In the third quarter of 2026 SpaceX reported signing three additional NASA crew missions to the International Space Station, 18 National Security Space Launch missions, three commercial Starfall missions, and a contract to deliver a payload to the lunar surface with Starship (SpaceX Q3 2026 earnings release).

Competing heavy launch vehicles are also struggling. Blue Origin’s New Glenn has been grounded since a May 2026 nuclear-bomb-sized explosion that severely damaged its only launch pad in Florida ([CNBC](https://www.cnbc.com/2026/06/30/blue-origin-explosion-launchpad.html)), United Launch Alliance’s Vulcan suffered its first total mission failure in November 2026 ([Spaceflight Now](https://spaceflightnow.com/2026/11/15/ula-suffers-first-total-mission-failure-with-loss-of-vulcan-rocket-carrying-40-amazon-leo-satellites/)), and Rocket Lab delayed the first flight of its Neutron rocket to 2027 ([SpaceNews](https://spacenews.com/rocket-lab-delays-first-neutron-launch-again/)).

## **6. Future Speculative Revenue Streams**

### **6.1 Mars and Moon Missions**

If the U.S. government were to fully fund a lunar base, it could represent a profitable endeavor for SpaceX. However, extensive data collected from rovers over more than a decade strongly indicate that both the Moon and Mars are largely barren environments. Claims to the contrary are optimistic beyond the evidence currently available.

Hence, it is this author’s view that SpaceX’s public emphasis on Mars missions serves primarily as a long-term motivational narrative for engineers, investors, and the public rather than a near-term revenue opportunity.

### **6.2 Space-mining**

This opportunity remains highly speculative. While asteroid mining could theoretically yield hundreds of billions of dollars in rare-earth minerals, it is likely at least a decade away from assessing technical and economic viability through robotic missions to asteroids. As such, space mining cannot be responsibly incorporated into any current valuation estimates.

## **7. Introduction to the Model**

### **7.1 Target Readers**

The target readers for this article are financial analysts, investors, and space enthusiasts. First, financial analysts will understand the business and see the economics of their activities stripped down to the most important factors driving profitability and growth. Second, investors will learn about the major revenue lines and how SpaceX can specifically drive growth in the future. Finally, space enthusiasts will understand how the complex engineering boils down to a few key factors that satisfy customers, investors, and drive profits.

### **7.2 No Outside Interests Were Involved**

The author created this valuation unprompted, unpaid, and has no association with SpaceX or other space-related companies. The author owns some SpaceX stock, less than \$200K in value. The author performed this evaluation for their own fair assessment of the value of SpaceX and its stock with the intent of being fair, unbiased and accurate.

### **7.3 Supporting Excel Revenue, Operating, and Valuation Model on GitHub**

This article is accompanied by an Excel valuation workbook on GitHub with 5 worksheets that detail the revenue assumptions and projections across SpaceX’s major business segments. Four worksheets model revenues (and direct operating costs) for AI compute (SI), Starlink broadband, Starlink-enabled telecom services, and SpaceX launch operations, providing segment-level breakdowns that support the analysis in the article. The fifth, the Stock Price worksheet, adds the four segments together and calculates net income, market capitalization, enterprise value, and share price for 2027 to 2029. The workbook can be downloaded for free but not resold.

### **7.4 Accuracy of the Valuation Model**

This article is meant to be broad. In January 2026 the accuracy of the information was hard to verify because SpaceX was private. Since its June 2026 IPO, SpaceX files its results with the SEC, and the reported figures in this article are taken from the SpaceX IPO prospectus, the Form 10-Q filings for the second and third quarters of 2026, and the quarterly earnings releases. The fourth quarter of 2026 and all figures for 2027 to 2029 are the author's estimates. The author has taken efforts to do background research from leading online sources tracking SpaceX and its activities and to make grounded estimates and set key assumptions. The model and Excel workbook highlight the key assumptions so readers can make adjustments as they see fit.

### **7.5 Summary of the SpaceX Valuation Model**

SpaceX is fundamentally a large bet on AI compute, global Starlink services, and space launch activities. In 2025 the Connectivity segment (Starlink) accounted for approximately 61% of total revenue and roughly 59% of profit before R&D and SG&A, and the SI segment for only 17% of revenue (SpaceX IPO prospectus). That has reversed: in the third quarter of 2026 SI revenue was \$7,560M of SpaceX's \$14,575M total, or 52% (SpaceX Q3 2026 Form 10-Q). The analysis presented in this article shows that it is highly feasible that SI could grow from an estimated \$23.0B of revenue in 2026 to approximately \$101.0B in 2027 and \$214.9B in 2029, with a margin before R&D and SG&A of 60%; hence, this is a very valuable revenue stream.

Starlink, which generated \$10.8B of revenue in 2025 excluding Starlink Mobile, could grow from an estimated \$17.2B in 2026 to approximately \$45.3B by 2029, with margins before R&D and SG&A rising from 55% in 2027 to 60% in 2029 due to economies of scale and advances in satellite bandwidth capacity.

Similarly, SpaceX’s launch activities will increasingly be driven by Starship and could generate approximately \$8.0B in revenue in 2027, scaling to roughly \$17.1B by 2029. With the help of the new launch platform, Starship (about 5 times the payload of Falcon 9), the margin before R&D and SG&A could move from a reported 66.9% in 2025 to approximately 85% in 2029. Telecom services provided by Starlink also represent another revenue stream; these were \$632M in 2025 and are estimated to grow to approximately \$3.1B by 2029.

In aggregate, SpaceX has the potential to become an exceptionally valuable and profitable company if it continues its record of operational excellence and low-cost execution.

From a valuation standpoint, SpaceX is now a public company with reported earnings and is best analyzed using a price-to-earnings model. Under this perspective, today's share price of \$155.15 values SpaceX at a market capitalization of approximately \$2.11 trillion, which is 68.6 times projected 2027 net income of \$30.7B. Applying a P/E of 50 to projected 2028 net income and 44.4 to projected 2029 net income puts the enterprise value at approximately **\$2.98 trillion in 2028 and \$3.79 trillion in 2029, or \$222 and \$280 per share.** Given SpaceX's strong position in AI compute, global satellite internet, and launch services, this estimate seems reasonable. However, space operations do have significant risks, and assuming that today's P/E of 68.6 holds through 2029 seems a bit excessive.

### **7.6 Expertise of the Author: Dr. Brian Scott Glassman**

I have been following SpaceX operations fervently for 15 years. As a trained senior mechanical engineer with a Ph.D. in Business and Innovation Management, I understand the technical details of the company’s operations and engineering and place them in perspective in terms of their true business value. In short, fancy engines or large rocket ships are nice, but they ultimately must serve the goal, which is to reliably beat the competition, generate profitable revenue, and fuel growth, hence my focus to highlight these aspects.

## **About the Author Dr. Brian Scott Glassman**

The author is a fan of space operations and closely follows developments at SpaceX and other space companies. He holds a Ph.D. in Product Innovation from Purdue and three engineering degrees. He currently specializes in AI strategy and software, and is the Senior Advisor for AI and Innovation to the New York Republican State Committee.

He can be contacted on [LinkedIn](https://www.linkedin.com/in/drbrianglassman/), and his written work can be viewed on his personal website, [https://DrBrianGlassman.com](https://DrBrianGlassman.com/).
