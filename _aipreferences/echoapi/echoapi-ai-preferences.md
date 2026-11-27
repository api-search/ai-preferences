---
api_specs:
- filename: echoapi-anything-api-openapi.yml
  format: yaml
  label: EchoAPI Anything API
  slug: echoapi-anything-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echoapi/openapi/echoapi-anything-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scraping, data mining, extraction, duplication, or copying of any Content or Services, including but not limited to any ideas, concepts, inventions, utility models, systems, platforms, interfaces, designs, trade marks, tools, utilities, user interface, algorithms, logic, formula, scripts, work flows, processes, software, methodologies, databases, know-how, trade secrets and other technology and information including any and all intellectual property rights that exist therein, is strictly prohibited absent explicit authorization and written consent of EchoAPI.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: By using our AI features you consent to the use of artificial intelligence through our platform, and do so at your own risk.
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.echoapi.com
  train_ai:
    stance: prohibited
    text: Use our Services and/or Content for the purposes of developing AI applications and bots.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: EchoAPI
provenance_date: '2026-11-09'
provider_name: EchoAPI
provider_slug: echoapi
slug: echoapi-ai-preferences
source_date: '2026-11-09'
source_filename: echoapi-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.echoapi.com/wiki/docs/termsofservice
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: EchoAPI\naid: echoapi\nurl: https://www.echoapi.com/wiki/docs/termsofservice\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use our Services and/or Content for the purposes of developing AI applications and bots.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: By using our AI features you consent to the use of artificial intelligence through our platform, and do\n    so at your own risk.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: scraping, data mining, extraction, duplication, or copying\
  \ of any Content or Services, including but not\n    limited to any ideas, concepts, inventions, utility models, systems, platforms, interfaces, designs, trade marks,\n    tools, utilities, user interface, algorithms, logic, formula, scripts, work flows, processes, software, methodologies,\n    databases, know-how, trade secrets and other technology and information including any and all intellectual property\n    rights that exist therein, is strictly prohibited absent explicit authorization and written consent of EchoAPI.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.echoapi.com\n"
source_yaml_url: https://artifacts.apis.io/echoapi/ai-preferences/echoapi-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from EchoAPI's own page on 2026-11-09.
synthetic: false
tags:
- Company
- API Platform
- Integration
- Developer Tools
- Documentation
---
