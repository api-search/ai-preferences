---
api_specs:
- filename: modernmt-openapi-generated.yml
  format: yaml
  label: ModernMT API
  slug: modernmt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modernmt/openapi/_ae-authored/modernmt-openapi-generated.yml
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
    text: the automatic translation software through artificial intelligence systems of which ModernMT is the owner.
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.modernmt.com
  train_ai:
    stance: conditional
    text: will be used exclusively to improve the Customer's subsequent Automatic Translations and not also to feed the memory of the ModernMT Software for the benefit of other customers or for the improvement of its shared neural models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ModernMT
provenance_date: '2026-11-10'
provider_name: ModernMT
provider_slug: modernmt
slug: modernmt-ai-preferences
source_date: '2026-11-10'
source_filename: modernmt-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.modernmt.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ModernMT\naid: modernmt\nurl: https://www.modernmt.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: will be used exclusively to improve the Customer's subsequent Automatic Translations and not also to feed\n    the memory of the ModernMT Software for the benefit of other customers or for the improvement of its shared\n    neural models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: the automatic translation software through artificial intelligence systems of which ModernMT is the owner.\nagent_onboarding:\n  stance: unstated\n  text: null\n\
  agent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.modernmt.com\n"
source_yaml_url: https://artifacts.apis.io/modernmt/ai-preferences/modernmt-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from ModernMT's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Translation
- Multilingual
---
