---
api_specs:
- filename: skyramp-openapi-generated.yml
  format: yaml
  label: Skyramp API
  slug: skyramp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skyramp/openapi/_ae-authored/skyramp-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access or search the Platform through the use of any engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers or any other similar data mining tools) other than Platform features provided by Skyramp for use expressly for such purposes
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
    x-probed: https://skyramp.dev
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
name: Skyramp
provenance_date: '2026-11-10'
provider_name: Skyramp
provider_slug: skyramp
slug: skyramp-ai-preferences
source_date: '2026-11-10'
source_filename: skyramp-ai-preferences.yml
source_heading: AI Preferences
source_page: https://docs.skyramp.dev/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Skyramp\naid: skyramp\nurl: https://docs.skyramp.dev/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access or search the Platform through the use of any engine, software, tool, agent, device or mechanism\n    (including spiders, robots, crawlers or any other similar data mining tools) other than Platform features provided\n    by Skyramp for use expressly for such purposes\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://skyramp.dev\n"
source_yaml_url: https://artifacts.apis.io/skyramp/ai-preferences/skyramp-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Skyramp's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Testing
- Developer Tools
- Automation
---
