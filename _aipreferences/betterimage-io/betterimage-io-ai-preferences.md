---
api_specs:
- filename: betterimage-io-openapi-generated.yml
  format: yaml
  label: BetterImage.io API
  slug: betterimage-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/betterimage-io/openapi/_ae-authored/betterimage-io-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Do not try to disable or overwhelm the service, bypass its authentication, rate limits or watermark, scrape it
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: an MCP server through which AI assistants can use the presets, the checker and the tag generator
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://betterimage.io/llms.txt
    x-probed: https://betterimage.io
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
name: BetterImage.io
provenance_date: '2026-11-09'
provider_name: BetterImage.io
provider_slug: betterimage-io
slug: betterimage-io-ai-preferences
source_date: '2026-11-09'
source_filename: betterimage-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://betterimage.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BetterImage.io\naid: betterimage-io\nurl: https://betterimage.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: an MCP server through which AI assistants can use the presets, the checker and the tag generator\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Do not try to disable or overwhelm the service, bypass its authentication, rate limits or watermark, scrape\n    it\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://betterimage.io/llms.txt\n  x-probed: https://betterimage.io\n"
source_yaml_url: https://artifacts.apis.io/betterimage-io/ai-preferences/betterimage-io-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from BetterImage.io's own page on 2026-11-09.
synthetic: false
tags:
- Social Media
- Image Generation
- No Sign Up
---
