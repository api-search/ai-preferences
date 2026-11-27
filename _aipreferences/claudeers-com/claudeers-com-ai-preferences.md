---
api_specs:
- filename: claudeers-com-openapi-generated.yml
  format: yaml
  label: Claudeers API
  slug: claudeers-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claudeers-com/openapi/_ae-authored/claudeers-com-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape, overload, probe, or attempt to gain unauthorized access to the Service or its infrastructure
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
    llms_txt_url: https://claudeers.com/llms.txt
    x-probed: https://claudeers.com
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
name: Claudeers
provenance_date: '2026-11-09'
provider_name: Claudeers
provider_slug: claudeers-com
slug: claudeers-com-ai-preferences
source_date: '2026-11-09'
source_filename: claudeers-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://claudeers.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Claudeers\naid: claudeers-com\nurl: https://claudeers.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: scrape, overload, probe, or attempt to gain unauthorized access to the Service or its infrastructure\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://claudeers.com/llms.txt\n  x-probed:\
  \ https://claudeers.com\n"
source_yaml_url: https://artifacts.apis.io/claudeers-com/ai-preferences/claudeers-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Claudeers's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Registry
- Community
- Project
- Claude
---
