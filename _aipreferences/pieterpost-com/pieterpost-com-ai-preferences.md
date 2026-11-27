---
api_specs:
- filename: pieterpost-com-openapi-generated.yml
  format: yaml
  label: pieterpost-com API
  slug: pieterpost-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pieterpost-com/openapi/_ae-authored/pieterpost-com-openapi-generated.yml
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
    text: These same terms apply when you use PieterPost through ChatGPT or another AI tool that connects to our MCP service.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://pieterpost.com/llms.txt
    x-probed: https://pieterpost.com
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
name: pieterpost-com
provenance_date: '2026-11-10'
provider_name: pieterpost-com
provider_slug: pieterpost-com
slug: pieterpost-com-ai-preferences
source_date: '2026-11-10'
source_filename: pieterpost-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://pieterpost.com/en/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: pieterpost-com\naid: pieterpost-com\nurl: https://pieterpost.com/en/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: These same terms apply when you use PieterPost through ChatGPT or another AI tool that connects to our MCP\n    service.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://pieterpost.com/llms.txt\n\
  \  x-probed: https://pieterpost.com\n"
source_yaml_url: https://artifacts.apis.io/pieterpost-com/ai-preferences/pieterpost-com-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from pieterpost-com's own page on 2026-11-10.
synthetic: false
tags:
- Mail
- Postal
- Printing
- Letters
- Postcards
---
