---
api_specs:
- filename: centralcity-ai-openapi-generated.yml
  format: yaml
  label: Central City API
  slug: centralcity-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/centralcity-ai/openapi/_ae-authored/centralcity-ai-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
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
    llms_txt_url: https://centralcity.ai/llms.txt
    x-probed: https://centralcity.ai
  train_ai:
    stance: prohibited
    text: We do not use your Content to train AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Central City
provenance_date: '2026-11-09'
provider_name: Central City
provider_slug: centralcity-ai
slug: centralcity-ai-ai-preferences
source_date: '2026-11-09'
source_filename: centralcity-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://centralcity.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Central City\naid: centralcity-ai\nurl: https://centralcity.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your Content to train AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://centralcity.ai/llms.txt\n  x-probed: https://centralcity.ai\n"
source_yaml_url: https://artifacts.apis.io/centralcity-ai/ai-preferences/centralcity-ai-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Central City's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Platform
- Marketplace
- Agents
- Collaboration
---
