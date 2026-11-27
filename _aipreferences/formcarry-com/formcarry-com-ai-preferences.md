---
api_specs:
- filename: formcarry-com-api-openapi-generated.yml
  format: yaml
  label: formcarry-com api API
  slug: api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formcarry-com/openapi/_ae-authored/formcarry-com-api-openapi-generated.yml
- filename: formcarry-com-api-reference-openapi-generated.yml
  format: yaml
  label: formcarry-com api reference API
  slug: api-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formcarry-com/openapi/_ae-authored/formcarry-com-api-reference-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: If you are registering “bots” or other automated methods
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
    llms_txt_url: https://formcarry.com/llms.txt
    x-probed: https://formcarry.com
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
name: formcarry-com
provenance_date: '2026-11-09'
provider_name: formcarry-com
provider_slug: formcarry-com
slug: formcarry-com-ai-preferences
source_date: '2026-11-09'
source_filename: formcarry-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://formcarry.com/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: formcarry-com\naid: formcarry-com\nurl: https://formcarry.com/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: If you are registering “bots” or other automated methods\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://formcarry.com/llms.txt\n  x-probed: https://formcarry.com\n"
source_yaml_url: https://artifacts.apis.io/formcarry-com/ai-preferences/formcarry-com-ai-preferences.yml
stated_fields:
- agent_onboarding
summary_line: 1 quoted statement, read from formcarry-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Forms
- Backend-as-a-Service
- Webhook
---
