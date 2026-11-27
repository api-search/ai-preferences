---
api_specs:
- filename: archome-ai-openapi-generated.yml
  format: yaml
  label: Archome AI API
  slug: archome-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/archome-ai/openapi/_ae-authored/archome-ai-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use bots, scrapers or automated means to access the platform, except through our official API, MCP connector or plugins and within their rate limits;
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
    llms_txt_url: https://archome.ai/llms.txt
    x-probed: https://archome.ai
  train_ai:
    stance: prohibited
    text: We do not use your uploads to train AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Archome AI
provenance_date: '2026-11-09'
provider_name: Archome AI
provider_slug: archome-ai
slug: archome-ai-ai-preferences
source_date: '2026-11-09'
source_filename: archome-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://archome.ai/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Archome AI\naid: archome-ai\nurl: https://archome.ai/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your uploads to train AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: use bots, scrapers or automated means to access the platform, except through our official API, MCP connector\n    or plugins and within their rate limits;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://archome.ai/llms.txt\n  x-probed: https://archome.ai\n"
source_yaml_url: https://artifacts.apis.io/archome-ai/ai-preferences/archome-ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Archome AI's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Virtual Staging
- Architectural Rendering
- Design Tools
- Software-as-a-Service
---
