---
api_specs:
- filename: fabric-so-openapi-generated.yml
  format: yaml
  label: Fabric API
  slug: fabric-so-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fabric-so/openapi/_ae-authored/fabric-so-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Automatically or programmatically extract data from Fabric.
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
    llms_txt_url: https://fabric.so/llms.txt
    x-probed: https://fabric.so
  train_ai:
    stance: conditional
    text: Fabric may also use anonymized and aggregated data, including from the content of non-opted-out Customer Materials, to maintain, improve, develop, and enhance the Services and related technologies, including in collaboration with third-party partners.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Fabric
provenance_date: '2026-11-09'
provider_name: Fabric
provider_slug: fabric-so
slug: fabric-so-ai-preferences
source_date: '2026-11-09'
source_filename: fabric-so-ai-preferences.yml
source_heading: AI Preferences
source_page: https://fabric.so/info/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Fabric\naid: fabric-so\nurl: https://fabric.so/info/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: Fabric may also use anonymized and aggregated data, including from the content of non-opted-out Customer\n    Materials, to maintain, improve, develop, and enhance the Services and related technologies, including in collaboration\n    with third-party partners.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Automatically or\
  \ programmatically extract data from Fabric.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://fabric.so/llms.txt\n  x-probed: https://fabric.so\n"
source_yaml_url: https://artifacts.apis.io/fabric-so/ai-preferences/fabric-so-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Fabric's own page on 2026-11-09.
synthetic: false
tags:
- AI Workspace
- File Storage
- Integration
---
