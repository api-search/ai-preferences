---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Conduct, facilitate authorise or permit any text or data mining or web scraping in relation to the Software and/or the Platform;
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
    x-probed: https://www.doorfeed.com
  train_ai:
    stance: prohibited
    text: Conduct, facilitate authorise or permit any text or data mining or web scraping in relation to the Software and/or the Platform;
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: DoorFeed
provenance_date: '2026-11-09'
provider_name: DoorFeed
provider_slug: doorfeed
slug: doorfeed-ai-preferences
source_date: '2026-11-09'
source_filename: doorfeed-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.doorfeed.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: DoorFeed\naid: doorfeed\nurl: https://www.doorfeed.com/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Conduct, facilitate authorise or permit any text or data mining or web scraping in relation to the Software\n    and/or the Platform;\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Conduct, facilitate authorise or permit any text or data mining or web scraping in relation to the Software\n    and/or the Platform;\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.doorfeed.com\n"
source_yaml_url: https://artifacts.apis.io/doorfeed/ai-preferences/doorfeed-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from DoorFeed's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Fintech
- PropTech
- Real Estate
- Investment
- Residential
- Property Data
- France
- United Kingdom
---
