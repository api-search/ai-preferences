---
api_specs:
- filename: pipeboard-co-openapi-generated.yml
  format: yaml
  label: pipeboard-co API
  slug: pipeboard-co-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipeboard-co/openapi/_ae-authored/pipeboard-co-openapi-generated.yml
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
    stance: allowed
    text: Pipeboard also offers optional features, such as Scheduled Reports, that use Large Language Models (LLMs) to generate reports on your behalf.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://pipeboard.co/llms.txt
    x-probed: https://pipeboard.co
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
name: pipeboard-co
provenance_date: '2026-11-10'
provider_name: pipeboard-co
provider_slug: pipeboard-co
slug: pipeboard-co-ai-preferences
source_date: '2026-11-10'
source_filename: pipeboard-co-ai-preferences.yml
source_heading: AI Preferences
source_page: https://pipeboard.co/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: pipeboard-co\naid: pipeboard-co\nurl: https://pipeboard.co/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Pipeboard also offers optional features, such as Scheduled Reports, that use Large Language Models (LLMs)\n    to generate reports on your behalf.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: https://pipeboard.co/llms.txt\n  x-probed: https://pipeboard.co\n"
source_yaml_url: https://artifacts.apis.io/pipeboard-co/ai-preferences/pipeboard-co-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from pipeboard-co's own page on 2026-11-10.
synthetic: false
tags:
- Advertising
- Marketing
- Artificial Intelligence
- Automation
- MCP
---
