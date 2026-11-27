---
api_specs:
- filename: leadfriendly-com-openapi-generated.yml
  format: yaml
  label: leadfriendly-com API
  slug: leadfriendly-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadfriendly-com/openapi/_ae-authored/leadfriendly-com-openapi-generated.yml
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
    llms_txt_url: https://www.leadfriendly.com/llms.txt
    x-probed: https://leadfriendly.com
  train_ai:
    stance: prohibited
    text: We do not train third-party AI models on your customer data.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: leadfriendly-com
provenance_date: '2026-11-09'
provider_name: leadfriendly-com
provider_slug: leadfriendly-com
slug: leadfriendly-com-ai-preferences
source_date: '2026-11-09'
source_filename: leadfriendly-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.leadfriendly.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: leadfriendly-com\naid: leadfriendly-com\nurl: https://www.leadfriendly.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not train third-party AI models on your customer data.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.leadfriendly.com/llms.txt\n  x-probed: https://leadfriendly.com\n"
source_yaml_url: https://artifacts.apis.io/leadfriendly-com/ai-preferences/leadfriendly-com-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from leadfriendly-com's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- CRM
- Voice
- Small Business
- Telephony
---
