---
api_specs:
- filename: spin-ai-entities-api-openapi.yml
  format: yaml
  label: Spin.AI Entities API
  slug: spin-ai-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spin-ai/openapi/spin-ai-entities-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (b) collect information or data regarding other users, including email addresses, without their consent (e.g., using harvesting bots, robots, spiders, or scrapers);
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
    llms_txt_url: https://spin.ai/llms.txt
    x-probed: https://www.spin.ai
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
name: Spin.AI
provenance_date: '2026-11-10'
provider_name: Spin.AI
provider_slug: spin-ai
slug: spin-ai-ai-preferences
source_date: '2026-11-10'
source_filename: spin-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://spin.ai/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Spin.AI\naid: spin-ai\nurl: https://spin.ai/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (b) collect information or data regarding other users, including email addresses, without their consent\n    (e.g., using harvesting bots, robots, spiders, or scrapers);\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://spin.ai/llms.txt\n  x-probed: https://www.spin.ai\n"
source_yaml_url: https://artifacts.apis.io/spin-ai/ai-preferences/spin-ai-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Spin.AI's own page on 2026-11-10.
synthetic: false
tags:
- Backup
- Compliance
- Data Protection
- Ransomware
- SaaS Security
---
