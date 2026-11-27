---
api_specs:
- filename: latchkey-jobs-api-openapi.yml
  format: yaml
  label: Latchkey Jobs API Jobs API
  slug: latchkey-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latchkey/openapi/latchkey-jobs-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Our Service uses AI in several places, including optimization recommendations surfaced on the dashboard
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://latchkey.dev/llms.txt
    x-probed: https://latchkey.dev
  train_ai:
    stance: conditional
    text: we may use anonymized metadata (such as job durations and failure patterns) for model training, provided such data cannot be traced back to you or your workspace.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Latchkey Jobs API
provenance_date: '2026-11-09'
provider_name: Latchkey Jobs API
provider_slug: latchkey
slug: latchkey-ai-preferences
source_date: '2026-11-09'
source_filename: latchkey-ai-preferences.yml
source_heading: AI Preferences
source_page: https://latchkey.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Latchkey Jobs API\naid: latchkey\nurl: https://latchkey.dev/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: we may use anonymized metadata (such as job durations and failure patterns) for model training, provided\n    such data cannot be traced back to you or your workspace.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Our Service uses AI in several places, including optimization recommendations surfaced on the dashboard\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://latchkey.dev/llms.txt\n  x-probed: https://latchkey.dev\n"
source_yaml_url: https://artifacts.apis.io/latchkey/ai-preferences/latchkey-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Latchkey Jobs API's own page on 2026-11-09.
synthetic: false
tags:
- CI/CD
- DevOps
- GitHub Actions
- Ephemeral Compute
- Build & Test Infrastructure
- Agent-Native
- AI Coding Agents
- Developer Tools
---
