---
api_specs:
- filename: belindoc-com-openapi-generated.yml
  format: yaml
  label: Belin Doc API
  slug: belindoc-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/belindoc-com/openapi/_ae-authored/belindoc-com-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use automated programs, bots, or other means to access the service in bulk beyond normal use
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
    llms_txt_url: https://belindoc.com/llms.txt
    x-probed: https://belindoc.com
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
name: Belin Doc
provenance_date: '2026-11-09'
provider_name: Belin Doc
provider_slug: belindoc-com
slug: belindoc-com-ai-preferences
source_date: '2026-11-09'
source_filename: belindoc-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://belindoc.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Belin Doc\naid: belindoc-com\nurl: https://belindoc.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use automated programs, bots, or other means to access the service in bulk beyond normal use\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://belindoc.com/llms.txt\n  x-probed: https://belindoc.com\n"
source_yaml_url: https://artifacts.apis.io/belindoc-com/ai-preferences/belindoc-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Belin Doc's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Document Translation
- Free
- PDF
- Multilingual
---
