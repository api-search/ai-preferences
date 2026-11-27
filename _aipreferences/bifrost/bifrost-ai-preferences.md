---
api_specs:
- filename: bifrost-health-api-openapi.yml
  format: yaml
  label: Bifrost Health API
  slug: bifrost-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bifrost/openapi/bifrost-health-api-openapi.yml
- filename: bifrost-chat-completions-api-openapi.yml
  format: yaml
  label: Bifrost Chat Completions API
  slug: bifrost-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bifrost/openapi/bifrost-chat-completions-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use web crawlers, web robots, web scutters, ants, automatic indexers, bots, worms, and other such devices in connection with the Site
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
    llms_txt_url: https://www.getmaxim.ai/llms.txt
    x-probed: https://www.getmaxim.ai
  train_ai:
    stance: conditional
    text: Maxim will not use Customer Data or Outputs to train, fine-tune, or otherwise improve any machine learning or AI models, or to develop models or functionality for the benefit of other customers, without your prior written consent.
  train_genai:
    stance: conditional
    text: Maxim will not use Customer Data or Outputs to train, fine-tune, or otherwise improve any machine learning or AI models, or to develop models or functionality for the benefit of other customers, without your prior written consent.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Bifrost
provenance_date: '2026-11-09'
provider_name: Bifrost
provider_slug: bifrost
slug: bifrost-ai-preferences
source_date: '2026-11-09'
source_filename: bifrost-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.getmaxim.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bifrost\naid: bifrost\nurl: https://www.getmaxim.ai/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Maxim will not use Customer Data or Outputs to train, fine-tune, or otherwise improve any machine learning\n    or AI models, or to develop models or functionality for the benefit of other customers, without your prior written\n    consent.\ntrain_genai:\n  stance: conditional\n  text: Maxim will not use Customer Data or Outputs to train, fine-tune, or otherwise improve any machine learning\n    or AI models, or to develop models or functionality for the benefit of other\
  \ customers, without your prior written\n    consent.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use web crawlers, web robots, web scutters, ants, automatic indexers, bots, worms, and other such devices\n    in connection with the Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.getmaxim.ai/llms.txt\n  x-probed: https://www.getmaxim.ai\n"
source_yaml_url: https://artifacts.apis.io/bifrost/ai-preferences/bifrost-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Bifrost's own page on 2026-11-09.
synthetic: false
tags:
- AI Gateway
- LLM
- Load Balancing
- Open Source
- OpenAI-Compatible
- MCP
---
