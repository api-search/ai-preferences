---
api_specs:
- filename: application-platform-doppelt-digital-api-api-openapi.yml
  format: yaml
  label: doppelt.digital Doppelt.digital API
  slug: application-platform-doppelt-digital-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/application-platform/openapi/application-platform-doppelt-digital-api-api-openapi.yml
- filename: application-platform-install-api-openapi.yml
  format: yaml
  label: doppelt.digital Install API
  slug: application-platform-install-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/application-platform/openapi/application-platform-install-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use automated access in a way that unreasonably burdens operations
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
    llms_txt_url: https://www.mainpath.ai/llms.txt
    x-probed: https://application-platform.com
  train_ai:
    stance: conditional
    text: The Provider does not use such materials beyond that unless separately agreed.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: doppelt.digital
provenance_date: '2026-11-09'
provider_name: doppelt.digital
provider_slug: application-platform
slug: application-platform-ai-preferences
source_date: '2026-11-09'
source_filename: application-platform-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.mainpath.ai/en/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: doppelt.digital\naid: application-platform\nurl: https://www.mainpath.ai/en/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: The Provider does not use such materials beyond that unless separately agreed.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: use automated access in a way that unreasonably burdens operations\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://www.mainpath.ai/llms.txt\n  x-probed: https://application-platform.com\n"
source_yaml_url: https://artifacts.apis.io/application-platform/ai-preferences/application-platform-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from doppelt.digital's own page on 2026-11-09.
synthetic: false
tags:
- Low-Code
- Development Platform
- Cloud Hosting
- European SaaS
- Automation
---
