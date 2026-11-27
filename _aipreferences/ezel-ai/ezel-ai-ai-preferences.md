---
api_specs:
- filename: ezel-ai-openapi-generated.yml
  format: yaml
  label: Ezel API
  slug: ezel-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezel-ai/openapi/_ae-authored/ezel-ai-openapi-generated.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated means (bots, scrapers) to access the Service
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Transmit your Customer Data and Input to AI providers (Anthropic, OpenAI) for processing
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://ezel.ai
  train_ai:
    stance: prohibited
    text: Ezel will never use your Content or Customer Data to train AI models.
  train_genai:
    stance: prohibited
    text: We will not train any AI models using your Content or Customer Data
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Ezel
provenance_date: '2026-11-09'
provider_name: Ezel
provider_slug: ezel-ai
slug: ezel-ai-ai-preferences
source_date: '2026-11-09'
source_filename: ezel-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ezel.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ezel\naid: ezel-ai\nurl: https://ezel.ai/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Ezel will never use your Content or Customer Data to train AI models.\ntrain_genai:\n  stance: prohibited\n  text: We will not train any AI models using your Content or Customer Data\nai_use:\n  stance: conditional\n  text: Transmit your Customer Data and Input to AI providers (Anthropic, OpenAI) for processing\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated means (bots, scrapers) to access the Service\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://ezel.ai\n"
source_yaml_url: https://artifacts.apis.io/ezel-ai/ai-preferences/ezel-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Ezel's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Legal Tech
- Software-as-a-Service
- Platform
- Company
---
