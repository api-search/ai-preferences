---
api_specs:
- filename: ip-sb-openapi-generated.yml
  format: yaml
  label: IP.SB API
  slug: ip-sb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ip-sb/openapi/_ae-authored/ip-sb-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 'You must not: send automated, scripted, or bulk requests to the website (use the API at api.ip.sb for programmatic access instead)'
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
    llms_txt_url: https://ip.sb/llms.txt
    x-probed: https://ip.sb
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
name: IP.SB
provenance_date: '2026-11-09'
provider_name: IP.SB
provider_slug: ip-sb
slug: ip-sb-ai-preferences
source_date: '2026-11-09'
source_filename: ip-sb-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ip.sb/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: IP.SB\naid: ip-sb\nurl: https://ip.sb/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: 'You must not: send automated, scripted, or bulk requests to the website (use the API at api.ip.sb for programmatic\n    access instead)'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://ip.sb/llms.txt\n\
  \  x-probed: https://ip.sb\n"
source_yaml_url: https://artifacts.apis.io/ip-sb/ai-preferences/ip-sb-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from IP.SB's own page on 2026-11-09.
synthetic: false
tags:
- Company
- IP
- GeoIP
- DNS
---
