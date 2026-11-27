---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: allowed
    text: you authorize it to read and write your BaseThread context within the permissions you grant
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
    llms_txt_url: https://basethread.ai/llms.txt
    x-probed: https://basethread.ai
  train_ai:
    stance: conditional
    text: solely to operate and provide the Service to you
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: BaseThread
provenance_date: '2026-11-09'
provider_name: BaseThread
provider_slug: basethread-ai
slug: basethread-ai-ai-preferences
source_date: '2026-11-09'
source_filename: basethread-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://basethread.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BaseThread\naid: basethread-ai\nurl: https://basethread.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: solely to operate and provide the Service to you\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: you authorize it to read and write your BaseThread context within the permissions you grant\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://basethread.ai/llms.txt\n  x-probed: https://basethread.ai\n"
source_yaml_url: https://artifacts.apis.io/basethread-ai/ai-preferences/basethread-ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from BaseThread's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Collaboration
- Productivity
- Teamware
- Software-as-a-Service
---
