---
api_specs:
- filename: hookdeploy-openapi-generated.yml
  format: yaml
  label: HookDeploy API
  slug: hookdeploy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hookdeploy/openapi/_ae-authored/hookdeploy-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any automated means (other than authorized API use) to access the Service, scrape data, or circumvent usage limits;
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
    llms_txt_url: https://hookdeploy.dev/llms.txt
    x-probed: https://hookdeploy.dev
  train_ai:
    stance: conditional
    text: SnapStack will not use Customer Data for any other purpose without Customer's prior written consent.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: HookDeploy
provenance_date: '2026-11-09'
provider_name: HookDeploy
provider_slug: hookdeploy
slug: hookdeploy-ai-preferences
source_date: '2026-11-09'
source_filename: hookdeploy-ai-preferences.yml
source_heading: AI Preferences
source_page: https://hookdeploy.dev/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: HookDeploy\naid: hookdeploy\nurl: https://hookdeploy.dev/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: SnapStack will not use Customer Data for any other purpose without Customer's prior written consent.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any automated means (other than authorized API use) to access the Service, scrape data, or circumvent\n    usage limits;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://hookdeploy.dev/llms.txt\n  x-probed: https://hookdeploy.dev\n"
source_yaml_url: https://artifacts.apis.io/hookdeploy/ai-preferences/hookdeploy-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from HookDeploy's own page on 2026-11-09.
synthetic: false
tags:
- Webhook
- Private Infrastructure
- Security
- Integration
- Developer Tools
---
