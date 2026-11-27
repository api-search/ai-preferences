---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 'You agree not to engage in any prohibited activities, including but not limited to: harassment, spamming, hacking, uploading viruses or malicious code, impersonation, scraping, data mining'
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
    x-probed: https://www.cheddar.com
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
name: Cheddar
provenance_date: '2026-11-09'
provider_name: Cheddar
provider_slug: cheddar
slug: cheddar-ai-preferences
source_date: '2026-11-09'
source_filename: cheddar-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.cheddar.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cheddar\naid: cheddar\nurl: https://www.cheddar.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: 'You agree not to engage in any prohibited activities, including but not limited to: harassment, spamming,\n    hacking, uploading viruses or malicious code, impersonation, scraping, data mining'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.cheddar.com\n"
source_yaml_url: https://artifacts.apis.io/cheddar/ai-preferences/cheddar-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Cheddar's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Media
- News
- Business News
- Video
- Streaming
- Technology
- Finance
---
