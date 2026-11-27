---
api_specs:
- filename: busymate-dev-core-openapi-generated.yml
  format: yaml
  label: Busymate DevTools core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/busymate-dev/openapi/_ae-authored/busymate-dev-core-openapi-generated.yml
- filename: busymate-dev-federation-openapi-generated.yml
  format: yaml
  label: Busymate DevTools federation API
  slug: federation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/busymate-dev/openapi/_ae-authored/busymate-dev-federation-openapi-generated.yml
- filename: busymate-dev-mcp-openapi-generated.yml
  format: yaml
  label: Busymate DevTools mcp API
  slug: mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/busymate-dev/openapi/_ae-authored/busymate-dev-mcp-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Access is authenticated with OAuth 2.1 and is scoped to your own account and your role's permissions — an agent or script acting on your behalf can only do what you could do yourself, and destructive actions require an explicit confirmation.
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
    llms_txt_url: https://busymate.dev/llms.txt
    x-probed: https://busymate.dev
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
name: Busymate DevTools
provenance_date: '2026-11-09'
provider_name: Busymate DevTools
provider_slug: busymate-dev
slug: busymate-dev-ai-preferences
source_date: '2026-11-09'
source_filename: busymate-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://busymate.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Busymate DevTools\naid: busymate-dev\nurl: https://busymate.dev/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Access is authenticated with OAuth 2.1 and is scoped to your own account and your role's permissions — an\n    agent or script acting on your behalf can only do what you could do yourself, and destructive actions require\n    an explicit confirmation.\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://busymate.dev/llms.txt\n  x-probed: https://busymate.dev\n"
source_yaml_url: https://artifacts.apis.io/busymate-dev/ai-preferences/busymate-dev-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Busymate DevTools's own page on 2026-11-09.
synthetic: false
tags:
- Developer Tools
- Network Monitoring
- HTTPS Debugging
- AI Assistance
- Mobile Development
---
