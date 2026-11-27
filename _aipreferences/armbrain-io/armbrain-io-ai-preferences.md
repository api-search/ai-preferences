---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use automated tools to scrape, crawl, or extract data from the Service beyond its intended API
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
    content_signals: true
    llms_txt_url: https://armbrain.io/llms.txt
    x-probed: https://armbrain.io
  train_ai:
    stance: prohibited
    text: We do not use Your Content to train, fine-tune, or improve AI models. Ever.
  train_genai:
    stance: prohibited
    text: We do not use Your Content to train, fine-tune, or improve AI models. Ever.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Armbrain
provenance_date: '2026-11-09'
provider_name: Armbrain
provider_slug: armbrain-io
slug: armbrain-io-ai-preferences
source_date: '2026-11-09'
source_filename: armbrain-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://armbrain.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Armbrain\naid: armbrain-io\nurl: https://armbrain.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use Your Content to train, fine-tune, or improve AI models. Ever.\ntrain_genai:\n  stance: prohibited\n  text: We do not use Your Content to train, fine-tune, or improve AI models. Ever.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use automated tools to scrape, crawl, or extract data from the Service beyond its intended API\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://armbrain.io/llms.txt\n  x-probed: https://armbrain.io\n"
source_yaml_url: https://artifacts.apis.io/armbrain-io/ai-preferences/armbrain-io-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Armbrain's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Memory
- Productivity
- Software-as-a-Service
- Multi-Client
---
