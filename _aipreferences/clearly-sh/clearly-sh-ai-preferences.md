---
api_specs:
- filename: clearly-sh-openapi-generated.yml
  format: yaml
  label: Clearly API
  slug: clearly-sh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearly-sh/openapi/_ae-authored/clearly-sh-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use bots to mass-create accounts, scrape Showcase content, or abuse the API
  agent_onboarding:
    stance: allowed
    text: Free includes three connected agents per person in each workspace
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
    llms_txt_url: https://www.clearly.sh/llms.txt
    x-probed: https://clearly.sh
  train_ai:
    stance: conditional
    text: Train competing AI models on data from our service
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Clearly
provenance_date: '2026-11-09'
provider_name: Clearly
provider_slug: clearly-sh
slug: clearly-sh-ai-preferences
source_date: '2026-11-09'
source_filename: clearly-sh-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.clearly.sh/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Clearly\naid: clearly-sh\nurl: https://www.clearly.sh/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Train competing AI models on data from our service\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: Free includes three connected agents per person in each workspace\nagent_actions:\n  stance: conditional\n  text: Use bots to mass-create accounts, scrape Showcase content, or abuse the API\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://www.clearly.sh/llms.txt\n  x-probed: https://clearly.sh\n"
source_yaml_url: https://artifacts.apis.io/clearly-sh/ai-preferences/clearly-sh-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Clearly's own page on 2026-11-09.
synthetic: false
tags:
- AI Agents
- Workspace
- Design Tools
---
