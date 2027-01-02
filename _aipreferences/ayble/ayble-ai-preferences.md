---
api_specs:
- filename: ayble-openapi-generated.yml
  format: yaml
  label: Ayble API
  slug: ayble-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ayble/openapi/_ae-authored/ayble-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access, search, or otherwise use any portion of the Service through the use of any engine, software, tool, agent, device, or mechanism (including spiders, robots, crawlers, and data mining tools) other than the software or search agents provided by Ayble Health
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
    x-probed: https://www.ayblehealth.com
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
name: Ayble
provenance_date: '2026-11-09'
provider_name: Ayble
provider_slug: ayble
slug: ayble-ai-preferences
source_date: '2026-11-09'
source_filename: ayble-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.ayblehealth.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ayble\naid: ayble\nurl: https://www.ayblehealth.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access, search, or otherwise use any portion of the Service through the use of any engine, software, tool,\n    agent, device, or mechanism (including spiders, robots, crawlers, and data mining tools) other than the software\n    or search agents provided by Ayble\
  \ Health\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.ayblehealth.com\n"
source_yaml_url: https://artifacts.apis.io/ayble/ai-preferences/ayble-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Ayble's own page on 2026-11-09.
synthetic: false
tags:
- Health
- Telehealth
- Digestive Health
- Virtual Clinic
- Employer Benefits
- Healthcare
---
