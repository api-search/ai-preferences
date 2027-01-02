---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: The use of automated agents (like artificial intelligence systems, bots, crawlers, and similar programmatic tools) to access or collect data from the Site for any purpose, including both public and password-protected areas, is strictly prohibited
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: does not perform, attempt to perform, or facilitate unauthorized agentic transactions, except through an interface or process expressly authorized by us
  ai_use:
    stance: conditional
    text: artificial intelligence platforms and AI-powered answer services may access publicly available Content solely to generate limited summaries of that Content
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.americanexpress.com/llms.txt
    x-probed: https://www.americanexpress.com
  train_ai:
    stance: prohibited
    text: Caching, archiving, and training artificial intelligence or machine learning models using Site content are also prohibited.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: American Express
provenance_date: '2026-11-09'
provider_name: American Express
provider_slug: american-express
slug: american-express-ai-preferences
source_date: '2026-11-09'
source_filename: american-express-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.americanexpress.com/us/legal-disclosures/website-rules-and-regulations.html?inav=footer_Terms_of_Use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: American Express\naid: american-express\nurl: https://www.americanexpress.com/us/legal-disclosures/website-rules-and-regulations.html?inav=footer_Terms_of_Use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Caching, archiving, and training artificial intelligence or machine learning models using Site content are\n    also prohibited.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: artificial intelligence platforms and AI-powered answer services may access publicly available Content solely\n    to generate limited summaries of that Content\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: The use of automated agents (like artificial intelligence systems, bots, crawlers, and similar programmatic\n    tools) to access or collect data from the Site for any purpose, including both public and password-protected\n    areas, is strictly prohibited\nagent_purchases:\n  stance: conditional\n  text: does not perform, attempt to perform, or facilitate unauthorized agentic transactions, except through an\n    interface or process expressly authorized by us\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.americanexpress.com/llms.txt\n  x-probed: https://www.americanexpress.com\n"
source_yaml_url: https://artifacts.apis.io/american-express/ai-preferences/american-express-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from American Express's own page on 2026-11-09.
synthetic: false
tags:
- Credit Cards
- Financial Services
- Payments
- Card Network
- Tokenization
- Fraud Prevention
- Open Banking
- Rewards
- United States
- Fortune 100
- Banking
- Canada
- Schedule II Bank
- Foreign Bank Subsidiary
- Consumer-Driven Banking
---
