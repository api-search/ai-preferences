---
api_specs:
- filename: intrinio-openapi-generated.yml
  format: yaml
  label: Intrinio API
  slug: intrinio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intrinio/openapi/_ae-authored/intrinio-openapi-generated.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any method, software, or program designed to collect identity information, authentication credentials, or other information from the Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: use of Intrinio Data in AI or machine learning systems is permitted under your existing license without additional rights only where (i) all outputs remain strictly internal to your organization and are not made available to any third party, and (ii) the AI or machine learning system is fully hosted and controlled within your own infrastructure
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://intrinio.com
  train_ai:
    stance: prohibited
    text: use of Intrinio Data to train, fine-tune, or otherwise embed data into any model or system capable of reproducing, approximating, or revealing the underlying Intrinio Data in its outputs.
  train_genai:
    stance: prohibited
    text: use of Intrinio Data to train, fine-tune, or otherwise embed data into any model or system capable of reproducing, approximating, or revealing the underlying Intrinio Data in its outputs.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Intrinio
provenance_date: '2026-11-09'
provider_name: Intrinio
provider_slug: intrinio
slug: intrinio-ai-preferences
source_date: '2026-11-09'
source_filename: intrinio-ai-preferences.yml
source_heading: AI Preferences
source_page: https://about.intrinio.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Intrinio\naid: intrinio\nurl: https://about.intrinio.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use of Intrinio Data to train, fine-tune, or otherwise embed data into any model or system capable of reproducing,\n    approximating, or revealing the underlying Intrinio Data in its outputs.\ntrain_genai:\n  stance: prohibited\n  text: use of Intrinio Data to train, fine-tune, or otherwise embed data into any model or system capable of reproducing,\n    approximating, or revealing the underlying Intrinio Data in its outputs.\nai_use:\n  stance: conditional\n  text: use of Intrinio\
  \ Data in AI or machine learning systems is permitted under your existing license without\n    additional rights only where (i) all outputs remain strictly internal to your organization and are not made\n    available to any third party, and (ii) the AI or machine learning system is fully hosted and controlled within\n    your own infrastructure\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any method, software, or program designed to collect identity information, authentication credentials,\n    or other information from the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://intrinio.com\n"
source_yaml_url: https://artifacts.apis.io/intrinio/ai-preferences/intrinio-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Intrinio's own page on 2026-11-09.
synthetic: false
tags:
- Finance
- Financial Data
- Market Data
- Stocks
- Options
- Fundamentals
- ETFs
- Real-Time Data
---
