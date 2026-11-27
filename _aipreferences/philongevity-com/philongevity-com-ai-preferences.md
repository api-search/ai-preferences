---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Reverse-engineer, scrape, or extract the Service’s underlying models, algorithms, or data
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
    llms_txt_url: https://philongevity.com/llms.txt
    x-probed: https://philongevity.com
  train_ai:
    stance: conditional
    text: By uploading data, you grant Phi Longevity a limited, non-exclusive, revocable license to process and analyze that data solely for the purpose of providing the Service to you.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Phi Longevity
provenance_date: '2026-11-10'
provider_name: Phi Longevity
provider_slug: philongevity-com
slug: philongevity-com-ai-preferences
source_date: '2026-11-10'
source_filename: philongevity-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://philongevity.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Phi Longevity\naid: philongevity-com\nurl: https://philongevity.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: By uploading data, you grant Phi Longevity a limited, non-exclusive, revocable license to process and analyze\n    that data solely for the purpose of providing the Service to you.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Reverse-engineer, scrape, or extract the Service’s underlying models, algorithms, or data\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://philongevity.com/llms.txt\n  x-probed: https://philongevity.com\n"
source_yaml_url: https://artifacts.apis.io/philongevity-com/ai-preferences/philongevity-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Phi Longevity's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Healthcare
- Health Data
- Lab Results
- Biomarkers
- Chronic Disease
- Longevity
- MCP
- A2A
- Agentic Payments
- x402
- Artificial Intelligence
---
