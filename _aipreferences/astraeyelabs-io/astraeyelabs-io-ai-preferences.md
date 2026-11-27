---
api_specs:
- filename: astraeyelabs-io-openapi-generated.yml
  format: yaml
  label: AstraEye Labs API
  slug: astraeyelabs-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astraeyelabs-io/openapi/_ae-authored/astraeyelabs-io-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Access the platform or its data by automated means (including bots, spiders, scrapers, or crawlers) except through an API that AstraEye Labs authorizes and within its published limits.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: AstraEye Labs uses AI models and deterministic software systems to process market data, portfolio data, research artifacts, and user questions
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://astraeyelabs.io/llms.txt
    x-probed: https://astraeyelabs.io
  train_ai:
    stance: prohibited
    text: It does not permit AstraEye Labs or its providers to use your personal or portfolio data to train or fine-tune AstraEye Labs or third-party AI models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AstraEye Labs
provenance_date: '2026-11-09'
provider_name: AstraEye Labs
provider_slug: astraeyelabs-io
slug: astraeyelabs-io-ai-preferences
source_date: '2026-11-09'
source_filename: astraeyelabs-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://astraeyelabs.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AstraEye Labs\naid: astraeyelabs-io\nurl: https://astraeyelabs.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: It does not permit AstraEye Labs or its providers to use your personal or portfolio data to train or fine-tune\n    AstraEye Labs or third-party AI models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: AstraEye Labs uses AI models and deterministic software systems to process market data, portfolio data,\n    research artifacts, and user questions\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n\
  \  stance: conditional\n  text: Access the platform or its data by automated means (including bots, spiders, scrapers, or crawlers) except\n    through an API that AstraEye Labs authorizes and within its published limits.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://astraeyelabs.io/llms.txt\n  x-probed: https://astraeyelabs.io\n"
source_yaml_url: https://artifacts.apis.io/astraeyelabs-io/ai-preferences/astraeyelabs-io-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from AstraEye Labs's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Finance
- Cryptocurrency
- Stocks
- Research
---
