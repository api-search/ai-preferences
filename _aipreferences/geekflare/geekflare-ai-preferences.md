---
api_specs:
- filename: geekflare-api-tool-api-openapi.yml
  format: yaml
  label: Geekflare API Tool API
  slug: geekflare-api-tool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geekflare/openapi/geekflare-api-tool-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Bypass authentication, paywalls, or any access control, or defeat a measure a site uses to restrict automated access beyond the ordinary operation of our Services.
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
    llms_txt_url: https://geekflare.com/llms.txt
    x-probed: https://geekflare.com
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
name: Geekflare
provenance_date: '2026-11-09'
provider_name: Geekflare
provider_slug: geekflare
slug: geekflare-ai-preferences
source_date: '2026-11-09'
source_filename: geekflare-ai-preferences.yml
source_heading: AI Preferences
source_page: https://geekflare.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Geekflare\naid: geekflare\nurl: https://geekflare.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Bypass authentication, paywalls, or any access control, or defeat a measure a site uses to restrict automated\n    access beyond the ordinary operation of our Services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://geekflare.com/llms.txt\n  x-probed: https://geekflare.com\n"
source_yaml_url: https://artifacts.apis.io/geekflare/ai-preferences/geekflare-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Geekflare's own page on 2026-11-09.
synthetic: false
tags:
- Development
- Public APIs
- Web Scraping
- Search
- Screenshots
- DNS
- Website Monitoring
- Security Testing
- AI Agents
- MCP
---
