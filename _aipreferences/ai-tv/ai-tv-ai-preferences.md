---
api_specs:
- filename: ai-tv-openapi-generated.yml
  format: yaml
  label: AI.TV API
  slug: ai-tv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-tv/openapi/_ae-authored/ai-tv-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not use automated tools, including scrapers, bots, crawlers, or similar technologies, unless such use is expressly permitted by AI.TV in writing.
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
    content_signals: true
    llms_txt_url: https://ai.tv/llms.txt
    x-probed: https://ai.tv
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
name: AI.TV
provenance_date: '2026-11-09'
provider_name: AI.TV
provider_slug: ai-tv
slug: ai-tv-ai-preferences
source_date: '2026-11-09'
source_filename: ai-tv-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ai.tv/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AI.TV\naid: ai-tv\nurl: https://ai.tv/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not use automated tools, including scrapers, bots, crawlers, or similar technologies, unless such\n    use is expressly permitted by AI.TV in writing.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://ai.tv/llms.txt\n\
  \  x-probed: https://ai.tv\n"
source_yaml_url: https://artifacts.apis.io/ai-tv/ai-preferences/ai-tv-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from AI.TV's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Video
- Streaming
- Entertainment
- AI-Generated
---
