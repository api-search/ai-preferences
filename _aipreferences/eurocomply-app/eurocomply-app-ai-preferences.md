---
api_specs:
- filename: eurocomply-app-mcp-tools.json
  format: json
  label: EuroComply MCP API
  slug: eurocomply-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eurocomply-app/openapi/eurocomply-app-mcp-tools.json
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use automated means to scrape or extract data from the Service without prior written consent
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
    llms_txt_url: https://eurocomply.app/llms.txt
    x-probed: https://eurocomply.app
  train_ai:
    stance: prohibited
    text: Brevio Ventures does not use Customer Data to train its own AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: EuroComply
provenance_date: '2026-11-09'
provider_name: EuroComply
provider_slug: eurocomply-app
slug: eurocomply-app-ai-preferences
source_date: '2026-11-09'
source_filename: eurocomply-app-ai-preferences.yml
source_heading: AI Preferences
source_page: https://eurocomply.app/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: EuroComply\naid: eurocomply-app\nurl: https://eurocomply.app/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Brevio Ventures does not use Customer Data to train its own AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use automated means to scrape or extract data from the Service without prior written consent\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://eurocomply.app/llms.txt\n  x-probed: https://eurocomply.app\n"
source_yaml_url: https://artifacts.apis.io/eurocomply-app/ai-preferences/eurocomply-app-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from EuroComply's own page on 2026-11-09.
synthetic: false
tags:
- AI Act
- GDPR
- NIS2
- DORA
- RegTech
---
