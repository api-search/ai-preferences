---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: access Digg by automated means outside of any interfaces or rate limits we publish, including scraping or crawling beyond what we permit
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
    llms_txt_url: https://digg.com/llms.txt
    x-probed: https://digg.com
  train_ai:
    stance: conditional
    text: use Digg or any data obtained from Digg to train, fine-tune, or evaluate machine learning models without our prior written permission
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Digg
provenance_date: '2026-11-09'
provider_name: Digg
provider_slug: digg
slug: digg-ai-preferences
source_date: '2026-11-09'
source_filename: digg-ai-preferences.yml
source_heading: AI Preferences
source_page: https://digg.com/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Digg\naid: digg\nurl: https://digg.com/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: use Digg or any data obtained from Digg to train, fine-tune, or evaluate machine learning models without\n    our prior written permission\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: access Digg by automated means outside of any interfaces or rate limits we publish, including scraping or\n    crawling beyond what we permit\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://digg.com/llms.txt\n  x-probed: https://digg.com\n"
source_yaml_url: https://artifacts.apis.io/digg/ai-preferences/digg-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Digg's own page on 2026-11-09.
synthetic: false
tags:
- Company
- News Aggregation
- Social News
- Content Curation
- Technology
- Media
- Artificial Intelligence
- News
---
