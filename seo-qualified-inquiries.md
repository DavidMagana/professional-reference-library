# Search, local discovery and qualified-inquiry engineering

A reusable playbook for service-business landing pages, with a New York residential real-estate example. Objective: increase qualified, voluntarily initiated buyer inquiries, not vanity traffic. References checked December 23, 2026; tools are candidates, not installed or tested.

## Minimum viable funnel

1. Demand: identify intent with Google Search Console, Trends and Keyword Planner. Segment by service and geography, not personal identity or inferred wealth.
2. Landing page: retain distinctive brand design; explain the service, credible expertise and location. Provide clear tap-to-call/email and an accessible inquiry form, with approved business contacts.
3. Discovery: publish original, useful service/market pages, an XML sitemap and canonical URLs; remove noindex only after the site is approved for public discovery.
4. Distribution: organic search and Maps (if the practitioner is eligible), genuine broker/profile links, relevant editorial coverage and consent-based professional referrals. A small, capped search campaign can test high-intent queries after approval and tracking.
5. Measurement: new qualified inquiries and booked consultations by source, then cost per qualified lead and conversion to a client. Do not confuse a click with an actual lead.

## Open-source GitHub shortlist

| Repository | Why it earns a place |
| --- | --- |
| [GoogleChrome/lighthouse](https://github.com/GoogleChrome/lighthouse) | Audit performance, SEO basics and usability; establish a repeatable launch baseline. |
| [GoogleChrome/lighthouse-ci](https://github.com/GoogleChrome/lighthouse-ci) | Detect measurable regressions on GitHub builds. Add once the baseline exists. |
| [GoogleChrome/web-vitals](https://github.com/GoogleChrome/web-vitals) | Measure user experience in real sessions; avoid slowing a cinematic landing page. |
| [microsoft/playwright](https://github.com/microsoft/playwright) | Test navigation, mobile and contact/form success in actual browsers. |
| [dequelabs/axe-core](https://github.com/dequelabs/axe-core) | Run automated accessibility checks; supplement with manual keyboard testing. |
| [schemaorg/schemaorg](https://github.com/schemaorg/schemaorg) | Reference for accurate entity and service markup, not a ranking guarantee. |
| [googleapis/google-api-python-client](https://github.com/googleapis/google-api-python-client) | Automate read-only Search Console reports after owner consent. |
| [googleads/google-ads-python](https://github.com/googleads/google-ads-python) | Campaign reporting or drafts when justified; requires authorized Google Ads credentials and developer token. No automatic spend. |
| [plausible/analytics](https://github.com/plausible/analytics) | Privacy-focused analytics alternative; hosting costs and terms differ. Choose one analytics system, not several. |

## Primary documentation / free starting tools

- [Google SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)
- [Build and submit a sitemap](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap)
- [Google Search Console](https://search.google.com/search-console/about), [search performance reports](https://support.google.com/webmasters/answer/7576553) and [Search Console API](https://developers.google.com/webmaster-tools/v1/how-tos/search_analytics)
- [Google Trends](https://trends.google.com/trends/) and [Keyword Planner](https://support.google.com/google-ads/answer/7337243); validate demand and cost rather than assume search volume.
- [Google Business Profile practitioner rules](https://support.google.com/business/answer/3038177), for eligible verified public-facing professionals.
- [Google structured data guidance](https://developers.google.com/search/docs/appearance/structured-data/local-business) and [Rich Results Test](https://search.google.com/test/rich-results).
- [PageSpeed Insights](https://pagespeed.web.dev/) and [Core Web Vitals](https://web.dev/articles/vitals).
- [GA4 recommended lead events](https://support.google.com/analytics/answer/9267735) and [Analytics Data API](https://developers.google.com/analytics/devguides/reporting/data/v1).
- [Google Search spam policies](https://developers.google.com/search/docs/essentials/spam-policies). Avoid doorway pages, mass AI articles, manipulative backlinks or fake reviews.

## Example: high-intent New York buyer acquisition

Candidate queries, not measured traffic estimates:
- New York City: SoHo loft buying guide; Manhattan condo vs co-op; Tribeca buyer representation; luxury Manhattan apartment buyer agent.
- East End: Shelter Island waterfront homes; Shelter Island home buying guide; buying a second home on Shelter Island; Shelter Island real estate agent.
- Develop a useful page per distinct market need, not hundreds of near-identical local pages. Include sourced information about costs, transaction process, relevant market data, and property-specific considerations, with broker-reviewed copy.
- [NYC Department of Finance rolling sales](https://www.nyc.gov/site/finance/property/property-rolling-sales-data.page) and [NYC Open Data sales dataset](https://data.nyc.gov/dataset/NYC-Citywide-Rolling-Calendar-Sales/usep-8jbt/data) enable aggregated market analysis. Use local official sources, authorized MLS data and current disclosures when applicable. Do not use records to compile personal prospect lists.
- Distribute original insights through the broker's approved channels, professional referral relationships, useful social content and local press; no unsolicited bulk messaging or paid link schemes.
- Paid search pilot: draft two narrowly themed ad groups for Manhattan and Shelter Island using relevant buyer-intent keywords. Exclude clearly irrelevant search intents, not people. Validate projected CPC and demand in Keyword Planner. Review ad policy, budget and landing page with the broker before activation.

## Launch checklist and operating cadence

**First evening (prepare privately):** confirm broker authorization, license type, approved business contact details, required disclosures, and approved property/media permissions. Test contact actions on mobile and create a qualified inquiry event. Draft two market/service pages. Prepare Search Console domain verification and sitemap; do not request indexing until approved. Draft but do not activate any ads.

**First week after approval:** index the approved pages, verify search visibility, add genuine links from eligible business profiles, and share useful content through authorized channels. Establish the baseline. If immediate traffic is needed, consider a capped paid search test after approval.

**Weekly:** review search impressions, relevant visits, contact clicks, confirmed inquiries, qualified consultations, acquisition costs, and response speed. Keep only channels producing meaningful inquiries. Test one hypothesis at a time; do not claim rankings or leads without measured evidence. Use UTM source/medium/campaign on approved links, and record actual outcomes in an access-controlled lead log. No personal information in analytics parameters or public GitHub.

## Housing advertising guardrails

- New York [Real Estate License Law and regulations](https://dos.ny.gov/system/files/documents/2026/03/real-estate-license-law_03.2026.pdf), specifically sections 175.25 (broker authorization and advertising/site requirements) and 175.29 (fair-housing notice link on homepage); verify current requirements with supervising broker. State [advertising checklist](https://dos.ny.gov/system/files/documents/2021/03/real-estate-advertising-checklist.pdf).
- [Google housing ad targeting policy](https://support.google.com/adspolicy/answer/16701755) and [restricted targeting](https://support.google.com/adspolicy/answer/143465). US housing ads have restrictions on demographic and ZIP targeting. Promote real property/service intent broadly and inclusively, not inferred wealth lists or protected-class proxies.
- Use licensed/approved business contact information, accessible content, truthful listings, and appropriate privacy disclosure. Never upload personal contacts to ad platforms or scrape private profiles. Do not launch a campaign or alter a live site without the appropriate approval.

The operating principle is quality of demand and meaningful business outcomes rather than sheer visitor counts.


## Directory distribution: startup and software launches

- [What Launched Today directory submission](https://whatlaunched.today/directory-submission): paid manual submission packages advertised at $80 (30+), $149 (60+), $199 (100+); exact destinations and acceptance vary. Do not buy for ranking credit; check relevance and listing rules. Google treats low-quality directory links and paid ranking-credit links as spam. [Google policy](https://developers.google.com/search/docs/essentials/spam-policies#link-spam).
- For real estate, prioritize broker profiles, relevant real estate directories, eligible Google Business Profiles, and local editorial or association references over SaaS launch sites.
- Candidate inventory transcribed from a December 23, 2026 X post; individually unverified, not endorsements or submission targets by default.

- [sourceforge.net](https://sourceforge.net)
- [saashub.com](https://saashub.com)
- [fazier.com](https://fazier.com)
- [twelve.tools](https://twelve.tools)
- [whatlaunched.today](https://whatlaunched.today)
- [findly.tools](https://findly.tools)
- [dang.ai](https://dang.ai)
- [toolpilot.ai](https://toolpilot.ai)
- [pitchwall.co](https://pitchwall.co)
- [uneed.best](https://uneed.best)
- [peerpush.com](https://peerpush.com)
- [dev.to](https://dev.to)
- [tools.launchllama.co](https://tools.launchllama.co)
- [goodaitools.com](https://goodaitools.com)
- [tinylaunch.com](https://tinylaunch.com)
- [smollaunch.com](https://smollaunch.com)
- [launchigniter.com](https://launchigniter.com)
- [nicklaunches.com](https://nicklaunches.com)
- [devhunt.org](https://devhunt.org)
- [productwatch.com](https://productwatch.com)
- [scrolllaunch.com](https://scrolllaunch.com)
- [toolfame.com](https://toolfame.com)
- [auraplusplus.com](https://auraplusplus.com)
- [startupbase.io](https://startupbase.io)
- [microlaunch.net](https://microlaunch.net)
- [betterlaunch.co](https://betterlaunch.co)
- [noonlaunch.com](https://noonlaunch.com)
- [buildrship.xyz](https://buildrship.xyz)
- [productsboost.com](https://productsboost.com)
- [futuretools.io](https://futuretools.io)
- [buildhop.com](https://buildhop.com)
- [launchpanda.dev](https://launchpanda.dev)
- [easylaunch.io](https://easylaunch.io)
- [shipnlaunch.com](https://shipnlaunch.com)
- [vibecodinglist.com](https://vibecodinglist.com)
- [turbo0.com](https://turbo0.com)
- [startuptrusted.com](https://startuptrusted.com)
- [codehype.ai](https://codehype.ai)
- [starterbest.com](https://starterbest.com)
- [startupfame.com](https://startupfame.com)
- [f6s.com](https://f6s.com)
- [sameproduct.com](https://sameproduct.com)
- [stackboo.com](https://stackboo.com)
- [launchit.fast](https://launchit.fast)
- [megalaun.ch](https://megalaun.ch)
- [dailypings.com](https://dailypings.com)
- [launchaf.com](https://launchaf.com)
- [divvlaunches.com](https://divvlaunches.com)
- [launchpadly.com](https://launchpadly.com)
- [topsaas.space](https://topsaas.space)
