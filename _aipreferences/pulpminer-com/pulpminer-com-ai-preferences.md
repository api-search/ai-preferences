---
api_specs:
- filename: pulpminer-com-openapi-generated.yml
  format: yaml
  label: pulpminer-com API
  slug: pulpminer-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulpminer-com/openapi/_ae-authored/pulpminer-com-openapi-generated.yml
claim_count: 2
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
    text: HTML content fetched from those URLs is sent to the paid tier of the Google Gemini API to be converted into the structured columns you define.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://pulpminer.com
  train_ai:
    stance: conditional
    text: Data received from Google Workspace APIs is not used to train or improve generalized AI/ML models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: pulpminer-com
provenance_date: '2026-11-10'
provider_name: pulpminer-com
provider_slug: pulpminer-com
slug: pulpminer-com-ai-preferences
source_date: '2026-11-10'
source_filename: pulpminer-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.pulpminer.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: pulpminer-com\naid: pulpminer-com\nurl: https://www.pulpminer.com/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Data received from Google Workspace APIs is not used to train or improve generalized AI/ML models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: HTML content fetched from those URLs is sent to the paid tier of the Google Gemini API to be converted into\n    the structured columns you define.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n \
  \ stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://pulpminer.com\n"
source_yaml_url: https://artifacts.apis.io/pulpminer-com/ai-preferences/pulpminer-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from pulpminer-com's own page on 2026-11-10.
synthetic: false
tags:
- Web Scraping
- Real-Time
- JSON
- Low-Code
---
