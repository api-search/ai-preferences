---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access, search or create accounts for the Services by any means other than our publicly supported interfaces (e.g. “scraping” or creating accounts in bulk);
  agent_onboarding:
    stance: prohibited
    text: access, search or create accounts for the Services by any means other than our publicly supported interfaces (e.g. “scraping” or creating accounts in bulk);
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
    llms_txt_url: https://www.tem.energy/llms.txt
    x-probed: https://tem.energy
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
name: Tem
provenance_date: '2026-11-10'
provider_name: Tem
provider_slug: tem
slug: tem-ai-preferences
source_date: '2026-11-10'
source_filename: tem-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.tem.energy/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Tem\naid: tem\nurl: https://www.tem.energy/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: access, search or create accounts for the Services by any means other than our publicly supported interfaces\n    (e.g. “scraping” or creating accounts in bulk);\nagent_actions:\n  stance: prohibited\n  text: access, search or create accounts for the Services by any means other than our publicly supported interfaces\n    (e.g. “scraping” or creating\
  \ accounts in bulk);\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.tem.energy/llms.txt\n  x-probed: https://tem.energy\n"
source_yaml_url: https://artifacts.apis.io/tem/ai-preferences/tem-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Tem's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Energy
- Electricity
- Utilities
- Sustainability
- Renewable Energy
- Fintech
- Infrastructure
- United Kingdom
---
