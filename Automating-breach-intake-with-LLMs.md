## Automating the summary
SUMRY is becoming less and less accurate. It appears the world is working harder to prevent scraping (as a result of the rise of LLMs), so SUMRY is having a harder time scraping. Microsoft Copilot does a really good job with the following prompt

```
provide a concise summary of the following url in a single paragraph:
```

## Automating the JSON format

Microsoft Copilot does an OK-ish job of automating. As with all LLMs, it hallucinates. At first glance the hallucination looks correct. 

Examples where it got things totally wrong:
* https://www.vpnmentor.com/news/report-coronalab-breach/

```
Extract information from this url: https://www.vpnmentor.com/news/report-coronalab-breach/

Use the json below as a template. Enclose the entire JSON structure in triple backticks (```) to create a code block. This ensures that the formatting is preserved.
Indent the JSON keys and values consistently

month, year, cost-usd, impacted-user-count are integers. entity, link items, summary, actor, and motive are strings.

limit the description to 140 charactors or less

set the first link in links to the full url provided above

convert the cost to us dollars, if it is not already

actor is a choice of the following list:

  "?",
  "Criminal",
  "Hacktivist",
  "Insider",
  "Nation State"

motive is a choice of the following list:

  "Espionage",
  "Hacktivism:?",
  "Hacktivism:Press",
  "Hacktivism:Schadenfreude",
  "Money:Bank Transfer",
  "Money:Credit Card",
  "Money:Cryptocurrency",
  "Money:Data Sold",
  "Money:Misc",
  "Money:Ransom",
  "PII:?",
  "Political"

initial access is a choice of the following list

  "BEC:Impersonation",
  "Broken Access Control",
  "Broken Authentication and Session Management",
  "Compromised Account",
  "DOS",
  "Hardware Additions",
  "Hijack:BGP",
  "Hijack:Domain",
  "Injection",
  "Insider",
  "Lack of hardware inventory",
  "Misconfiguration",
  "Missing Patch",
  "Monitoring Failure",
  "Phishing",
  "Phishing:Attachment",
  "Phishing:Deep Fake",
  "Phishing:Link",
  "Phishing:SMS",
  "SIM Card Swap"


{
    "entity": "?",
    "links": [
        "?"
    ],
    "month": ?,
    "summary": "?",
    "tags": {
        "actor": "?",
        "cost-usd": 0,
        "impacted-user-count": 0,
        "initial-access": "?",
        "motive": "?"
    },
    "year": ?
}

provide an explanation of the choices you made


```