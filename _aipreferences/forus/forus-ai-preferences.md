---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Access, use, or copy any portion of the Website, including any of its content, through the use of indexing agents, spiders, scrapers, bots, web crawlers, or other automated devices or mechanisms.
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
    llms_txt_url: null
    x-probed: https://forus.com
  train_ai:
    stance: prohibited
    text: Engage in data mining or similar data gathering or extraction activities or retrieve data or other content from the Website for purposes of creating or compiling that content for any purpose.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Forus
provenance_date: '2026-11-09'
provider_name: Forus
provider_slug: forus
slug: forus-ai-preferences
source_date: '2026-11-09'
source_filename: forus-ai-preferences.yml
source_heading: AI Preferences
source_page: https://forus.com/tou
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Forus\naid: forus\nurl: https://forus.com/tou\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Engage in data mining or similar data gathering or extraction activities or retrieve data or other content\n    from the Website for purposes of creating or compiling that content for any purpose.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Access, use, or copy any portion of the Website, including any of its content, through the use of indexing\n \
  \   agents, spiders, scrapers, bots, web crawlers, or other automated devices or mechanisms.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://forus.com\n"
source_yaml_url: https://artifacts.apis.io/forus/ai-preferences/forus-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Forus's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- Health IT
- Prior Authorization
- Patient Access
- Pharmacy
- Artificial Intelligence
- Biopharma
---
