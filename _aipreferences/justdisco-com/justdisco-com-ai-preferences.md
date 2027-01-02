---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any data mining, robots or similar data gathering or extraction methods (including electronic address harvesting)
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
    llms_txt_url: https://www.disco.co/llms.txt
    x-probed: https://www.disco.co
  train_ai:
    stance: prohibited
    text: it will not use Organization Data, Learning Content, or Member Content to train or fine-tune any artificial intelligence (“AI”) or machine learning models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Disco
provenance_date: '2026-11-09'
provider_name: Disco
provider_slug: justdisco-com
slug: justdisco-com-ai-preferences
source_date: '2026-11-09'
source_filename: justdisco-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://privacy.disco.co/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Disco\naid: justdisco-com\nurl: https://privacy.disco.co/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: it will not use Organization Data, Learning Content, or Member Content to train or fine-tune any artificial\n    intelligence (“AI”) or machine learning models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any data mining, robots or similar data gathering or extraction methods (including electronic address\n    harvesting)\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.disco.co/llms.txt\n  x-probed: https://www.disco.co\n"
source_yaml_url: https://artifacts.apis.io/justdisco-com/ai-preferences/justdisco-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Disco's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Event Tech
- Audience Engagement
- Real-Time Analytics
- Ticketing
---
