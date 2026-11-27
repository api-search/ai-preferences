---
api_specs:
- filename: curai-partner-api-openapi.yml
  format: yaml
  label: Curai Partner API
  slug: curai-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curai/openapi/curai-partner-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any automated program, tool or process (including, without limitation, web crawlers, robots, bots, spiders, and automated scripts) to access the Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Curai Health uses artificial intelligence (“AI”), including large language model technology provided by contracted third-party providers, to support the delivery of healthcare services through our platform.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.curaihealth.com
  train_ai:
    stance: prohibited
    text: Third-party AI providers that process your data on our behalf are contractually prohibited from using your data for their own purposes, including training their own AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Curai
provenance_date: '2026-11-09'
provider_name: Curai
provider_slug: curai
slug: curai-ai-preferences
source_date: '2026-11-09'
source_filename: curai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.curaihealth.com/legal#tc
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Curai\naid: curai\nurl: https://www.curaihealth.com/legal#tc\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: Third-party AI providers that process your data on our behalf are contractually prohibited from using your\n    data for their own purposes, including training their own AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Curai Health uses artificial intelligence (“AI”), including large language model technology provided by\n    contracted third-party providers, to support the delivery of healthcare services through\
  \ our platform.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any automated program, tool or process (including, without limitation, web crawlers, robots, bots, spiders,\n    and automated scripts) to access the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.curaihealth.com\n"
source_yaml_url: https://artifacts.apis.io/curai/ai-preferences/curai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Curai's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Health
- Healthcare
- Telehealth
- Primary Care
- Digital Health
- Patient Engagement
- Partner API
- SDK
- Artificial Intelligence
---
