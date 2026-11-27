---
api_specs:
- filename: coasty-keys-api-openapi.yml
  format: yaml
  label: Coasty Keys API
  slug: coasty-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coasty/openapi/coasty-keys-api-openapi.yml
- filename: coasty-machines-api-openapi.yml
  format: yaml
  label: Coasty Machines API
  slug: coasty-machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coasty/openapi/coasty-machines-api-openapi.yml
- filename: coasty-predict-api-openapi.yml
  format: yaml
  label: Coasty Predict API
  slug: coasty-predict-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coasty/openapi/coasty-predict-api-openapi.yml
- filename: coasty-runs-api-openapi.yml
  format: yaml
  label: Coasty Runs API
  slug: coasty-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coasty/openapi/coasty-runs-api-openapi.yml
- filename: coasty-schedules-api-openapi.yml
  format: yaml
  label: Coasty Schedules API
  slug: coasty-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coasty/openapi/coasty-schedules-api-openapi.yml
- filename: coasty-sessions-api-openapi.yml
  format: yaml
  label: Coasty Sessions API
  slug: coasty-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coasty/openapi/coasty-sessions-api-openapi.yml
- filename: coasty-triggers-api-openapi.yml
  format: yaml
  label: Coasty Triggers API
  slug: coasty-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coasty/openapi/coasty-triggers-api-openapi.yml
- filename: coasty-workflows-api-openapi.yml
  format: yaml
  label: Coasty Workflows API
  slug: coasty-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coasty/openapi/coasty-workflows-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Automated actions must comply with these Terms and all applicable laws.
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
    llms_txt_url: https://coasty.ai/llms.txt
    x-probed: https://coasty.ai
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: prohibited
    text: we do not use your private content to train third-party foundation models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Coasty
provenance_date: '2026-11-09'
provider_name: Coasty
provider_slug: coasty
slug: coasty-ai-preferences
source_date: '2026-11-09'
source_filename: coasty-ai-preferences.yml
source_heading: AI Preferences
source_page: https://coasty.ai/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Coasty\naid: coasty\nurl: https://coasty.ai/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: prohibited\n  text: we do not use your private content to train third-party foundation models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Automated actions must comply with these Terms and all applicable laws.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://coasty.ai/llms.txt\n\
  \  x-probed: https://coasty.ai\n"
source_yaml_url: https://artifacts.apis.io/coasty/ai-preferences/coasty-ai-preferences.yml
stated_fields:
- train_genai
- agent_actions
summary_line: 2 quoted statements, read from Coasty's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Computer Use
- AI Agents
- Automation
- RPA
- Desktop Automation
- Browser Automation
- MCP
- Virtual Machines
- Developer Tools
---
