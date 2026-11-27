---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Interfere with, disrupt, or place an unreasonable load on the Service or its infrastructure, including through automated scraping, denial-of-service activity, or circumventing rate limits.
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
    x-probed: https://llmstatus.ai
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
name: LLM Status
provenance_date: '2026-11-09'
provider_name: LLM Status
provider_slug: llmstatus
slug: llmstatus-ai-preferences
source_date: '2026-11-09'
source_filename: llmstatus-ai-preferences.yml
source_heading: AI Preferences
source_page: https://llmstatus.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: LLM Status\naid: llmstatus\nurl: https://llmstatus.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Interfere with, disrupt, or place an unreasonable load on the Service or its infrastructure, including through\n    automated scraping, denial-of-service activity, or circumventing rate limits.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://llmstatus.ai\n"
source_yaml_url: https://artifacts.apis.io/llmstatus/ai-preferences/llmstatus-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from LLM Status's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Model
- Monitoring
- CLI
---
