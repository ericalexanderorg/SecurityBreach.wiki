## Prompts

```
Extract information from this url: https://www.bleepingcomputer.com/news/security/cloudflare-hacked-using-auth-tokens-stolen-in-okta-attack/

Use the json below as a template. Enclose the entire JSON structure in triple backticks (```) to create a code block. This ensures that the formatting is preserved.
Indent the JSON keys and values consistently

month, year, cost-usd, impacted-user-count are integers. entity, link items, summary, actor, and motive are strings.

limit the description to 140 charactors or less

set the first link in links to the full url provided above

conver the cost to us dollars, if it is not already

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



```