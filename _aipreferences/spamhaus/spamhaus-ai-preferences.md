---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: any "robot", "bot", "spider", "scraper" or other automated device
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: any automated analytical technique aimed at analysing text and data in digital form to generate information which includes but is not limited to patterns, trends and correlations.
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://spamhaus.org
  train_ai:
    stance: prohibited
    text: You shall not conduct, facilitate, authorize or permit any text or data mining or web scraping in relation to our site or any services provided via, or in relation to, our site.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Spamhaus
provenance_date: '2026-11-10'
provider_name: Spamhaus
provider_slug: spamhaus
slug: spamhaus-ai-preferences
source_date: '2026-11-10'
source_filename: spamhaus-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.spamhaus.org/terms-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Spamhaus\naid: spamhaus\nurl: https://www.spamhaus.org/terms-conditions/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You shall not conduct, facilitate, authorize or permit any text or data mining or web scraping in relation\n    to our site or any services provided via, or in relation to, our site.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: any automated analytical technique aimed at analysing text and data in digital form to generate information\n    which includes but is not limited to patterns, trends and correlations.\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: any \"robot\", \"bot\", \"spider\", \"scraper\" or other automated device\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://spamhaus.org\n"
source_yaml_url: https://artifacts.apis.io/spamhaus/ai-preferences/spamhaus-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Spamhaus's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Security
- Anti-Spam
- Reputation
- DNSBL
---
