---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access the Service or Company's systems via any means other than through the interface provided by the Company, or via automated means, including by crawling, scraping, caching or otherwise
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: The Service incorporates artificial intelligence and large language model services or features and relies on various third-party data sources (the "AI Features").
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://joon.co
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
name: Joon
provenance_date: '2026-11-09'
provider_name: Joon
provider_slug: joon
slug: joon-ai-preferences
source_date: '2026-11-09'
source_filename: joon-ai-preferences.yml
source_heading: AI Preferences
source_page: https://joon.co/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Joon\naid: joon\nurl: https://joon.co/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: The Service incorporates artificial intelligence and large language model services or features and relies\n    on various third-party data sources (the \"AI Features\").\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access the Service or Company's systems via any means other than through the interface provided by the Company,\n    or via automated means,\
  \ including by crawling, scraping, caching or otherwise\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://joon.co\n"
source_yaml_url: https://artifacts.apis.io/joon/ai-preferences/joon-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Joon's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Cybersecurity
- SOC
- Automation
---
