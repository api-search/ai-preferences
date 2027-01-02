---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: If you generate an API key for an AI agent, that key acts on your behalf within the scope you grant it (read-only or read and write).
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
    llms_txt_url: https://asohawk.cc/llms.txt
    x-probed: https://asohawk.cc
  train_ai:
    stance: conditional
    text: to calibrate and improve ASOHawk algorithms, including the download and revenue estimates
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ASOHawk
provenance_date: '2026-11-09'
provider_name: ASOHawk
provider_slug: asohawk-cc
slug: asohawk-cc-ai-preferences
source_date: '2026-11-09'
source_filename: asohawk-cc-ai-preferences.yml
source_heading: AI Preferences
source_page: https://asohawk.cc/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ASOHawk\naid: asohawk-cc\nurl: https://asohawk.cc/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: to calibrate and improve ASOHawk algorithms, including the download and revenue estimates\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: If you generate an API key for an AI agent, that key acts on your behalf within the scope you grant it (read-only\n    or read and write).\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://asohawk.cc/llms.txt\n  x-probed: https://asohawk.cc\n"
source_yaml_url: https://artifacts.apis.io/asohawk-cc/ai-preferences/asohawk-cc-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from ASOHawk's own page on 2026-11-09.
synthetic: false
tags:
- ASO
- Artificial Intelligence
- iOS
- Keyword Tracking
- App Store Optimization
- MCP
---
