---
api_specs:
- filename: builtonrails-com-openapi-generated.yml
  format: yaml
  label: BuiltOnRails API
  slug: builtonrails-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/builtonrails-com/openapi/_ae-authored/builtonrails-com-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Be reasonable about volume; we rate limit, and we may block a client that degrades the service for everyone else.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The public data is there to be used, including by automated clients and AI agents.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://builtonrails.com/llms.txt
    x-probed: https://builtonrails.com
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
name: BuiltOnRails
provenance_date: '2026-11-09'
provider_name: BuiltOnRails
provider_slug: builtonrails-com
slug: builtonrails-com-ai-preferences
source_date: '2026-11-09'
source_filename: builtonrails-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://builtonrails.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BuiltOnRails\naid: builtonrails-com\nurl: https://builtonrails.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The public data is there to be used, including by automated clients and AI agents.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Be reasonable about volume; we rate limit, and we may block a client that degrades the service for everyone\n    else.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://builtonrails.com/llms.txt\n  x-probed: https://builtonrails.com\n"
source_yaml_url: https://artifacts.apis.io/builtonrails-com/ai-preferences/builtonrails-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from BuiltOnRails's own page on 2026-11-09.
synthetic: false
tags:
- Ruby on Rails
- Stack Data
---
