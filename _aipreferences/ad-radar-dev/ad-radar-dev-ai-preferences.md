---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access it by automated means other than the documented API and MCP server within their limits
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: You may use the API and the MCP server to work with Ad Radar data inside your own tools, scripts and AI assistants for your internal business purposes.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://ad-radar.dev/llms.txt
    x-probed: https://ad-radar.dev
  train_ai:
    stance: prohibited
    text: use the Service or its data to build, train, benchmark or improve a product, dataset or model, including an AI model or an ad library, that competes with or substitutes for Ad Radar
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Ad Radar
provenance_date: '2026-11-09'
provider_name: Ad Radar
provider_slug: ad-radar-dev
slug: ad-radar-dev-ai-preferences
source_date: '2026-11-09'
source_filename: ad-radar-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ad-radar.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ad Radar\naid: ad-radar-dev\nurl: https://ad-radar.dev/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use the Service or its data to build, train, benchmark or improve a product, dataset or model, including\n    an AI model or an ad library, that competes with or substitutes for Ad Radar\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You may use the API and the MCP server to work with Ad Radar data inside your own tools, scripts and AI\n    assistants for your internal business purposes.\nagent_onboarding:\n  stance: unstated\n  text: null\n\
  agent_actions:\n  stance: prohibited\n  text: access it by automated means other than the documented API and MCP server within their limits\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://ad-radar.dev/llms.txt\n  x-probed: https://ad-radar.dev\n"
source_yaml_url: https://artifacts.apis.io/ad-radar-dev/ai-preferences/ad-radar-dev-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Ad Radar's own page on 2026-11-09.
synthetic: false
tags:
- Advertising
- Marketing
- Artificial Intelligence
- Competitive Intelligence
- Social Media
---
