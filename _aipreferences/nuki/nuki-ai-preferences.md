---
api_specs:
- filename: nuki-openapi-generated.yml
  format: yaml
  label: Nuki API
  slug: nuki-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuki/openapi/_ae-authored/nuki-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape, build databases, or otherwise create permanent copies of such content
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
    llms_txt_url: null
    x-probed: https://nuki.io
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
name: Nuki
provenance_date: '2026-11-10'
provider_name: Nuki
provider_slug: nuki
slug: nuki-ai-preferences
source_date: '2026-11-10'
source_filename: nuki-ai-preferences.yml
source_heading: AI Preferences
source_page: https://nuki.io/en/legal/terms-of-use-nuki-apis
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Nuki\naid: nuki\nurl: https://nuki.io/en/legal/terms-of-use-nuki-apis\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scrape, build databases, or otherwise create permanent copies of such content\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://nuki.io\n"
source_yaml_url: https://artifacts.apis.io/nuki/ai-preferences/nuki-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Nuki's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Smart Lock
- IoT
- Home Automation
- Security
---
