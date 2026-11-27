---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, crawler, scraper or other automated means or interface not provided by us to access the Services or to extract data
  agent_onboarding:
    stance: prohibited
    text: Create an account or post, store or upload (or otherwise make available) any User Content if you are not over 13 years of age
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://gyft.com
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Gyft
provenance_date: '2026-11-09'
provider_name: Gyft
provider_slug: gyft
slug: gyft-ai-preferences
source_date: '2026-11-09'
source_filename: gyft-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.gyft.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Gyft\naid: gyft\nurl: https://www.gyft.com/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Create an account or post, store or upload (or otherwise make available) any User Content if you are not\n    over 13 years of age\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, crawler, scraper or other automated means or interface not provided by us to access\n    the Services or to extract data\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://gyft.com\n"
source_yaml_url: https://artifacts.apis.io/gyft/ai-preferences/gyft-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Gyft's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Gift Cards
- Digital Gift Cards
- Payments
- Rewards
- Incentives
- Fintech
- E-Commerce
---
