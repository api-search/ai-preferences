---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Scrape, crawl, or use automated means to access the Service without our written consent;
  agent_onboarding:
    stance: unstated
    text: null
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
    llms_txt_url: https://payna.com/llms.txt
    x-probed: https://payna.com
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
name: Payna
provenance_date: '2026-11-10'
provider_name: Payna
provider_slug: payna
slug: payna-ai-preferences
source_date: '2026-11-10'
source_filename: payna-ai-preferences.yml
source_heading: AI Preferences
source_page: https://payna.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Payna\naid: payna\nurl: https://payna.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Scrape, crawl, or use automated means to access the Service without our written consent;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://payna.com/llms.txt\n  x-probed: https://payna.com\n"
source_yaml_url: https://artifacts.apis.io/payna/ai-preferences/payna-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Payna's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Compliance
- RegTech
- Financial Services
- Licensing
- Money Transmission
- Lending
- Insurance
---
