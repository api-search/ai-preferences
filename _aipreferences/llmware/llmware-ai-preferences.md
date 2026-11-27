---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Our Software allows users to scrape data that is publicly available on the internet.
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
    x-probed: https://llmware.ai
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
name: Llmware
provenance_date: '2026-11-09'
provider_name: Llmware
provider_slug: llmware
slug: llmware-ai-preferences
source_date: '2026-11-09'
source_filename: llmware-ai-preferences.yml
source_heading: AI Preferences
source_page: https://llmware.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Llmware\naid: llmware\nurl: https://llmware.ai/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Our Software allows users to scrape data that is publicly available on the internet.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://llmware.ai\n"
source_yaml_url: https://artifacts.apis.io/llmware/ai-preferences/llmware-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Llmware's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Enterprise
- Workflows
- Private
- LLM
---
