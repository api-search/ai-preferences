---
api_specs:
- filename: color-eligibility-api-openapi.yml
  format: yaml
  label: Color Eligibility API
  slug: color-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/color/openapi/color-eligibility-api-openapi.yml
- filename: color-populations-api-openapi.yml
  format: yaml
  label: Color Populations API
  slug: color-populations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/color/openapi/color-populations-api-openapi.yml
- filename: color-samples-api-openapi.yml
  format: yaml
  label: Color Samples API
  slug: color-samples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/color/openapi/color-samples-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Attempt to access or search the Services or download content from the Services using any engine, software, tool, agent, device, or mechanism (including spiders, robots, crawlers, data mining tools or the like) other than the software and/or search agents provided by Color or other generally available third-party web browsers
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
    x-probed: https://www.color.com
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
name: Color
provenance_date: '2026-11-09'
provider_name: Color
provider_slug: color
slug: color-ai-preferences
source_date: '2026-11-09'
source_filename: color-ai-preferences.yml
source_heading: AI Preferences
source_page: https://color.com/policies/tos/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Color\naid: color\nurl: https://color.com/policies/tos/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Attempt to access or search the Services or download content from the Services using any engine, software,\n    tool, agent, device, or mechanism (including spiders, robots, crawlers, data mining tools or the like) other\n    than the software and/or search agents provided by Color or other generally\
  \ available third-party web browsers\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.color.com\n"
source_yaml_url: https://artifacts.apis.io/color/ai-preferences/color-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Color's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Health
- Healthcare
- Genomics
- Oncology
- Cancer Care
- Preventive Health
- Eligibility
- Virtual Care
- Diagnostics
- Laboratory
- Employee Benefits
---
