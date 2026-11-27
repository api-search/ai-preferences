---
api_specs:
- filename: ai-rudder-openapi-generated.yml
  format: yaml
  label: AI Rudder API
  slug: ai-rudder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-rudder/openapi/_ae-authored/ai-rudder-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: using any automated system, including without limitation “robots,” “spiders,” “offline readers,” etc., to access the Services in a manner that sends more request messages to the AIRUDDER servers than a human can reasonably produce in the same period of time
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
    llms_txt_url: https://airudder.com/llms.txt
    x-probed: https://airudder.com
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
name: AI Rudder
provenance_date: '2026-11-09'
provider_name: AI Rudder
provider_slug: ai-rudder
slug: ai-rudder-ai-preferences
source_date: '2026-11-09'
source_filename: ai-rudder-ai-preferences.yml
source_heading: AI Preferences
source_page: https://airudder.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AI Rudder\naid: ai-rudder\nurl: https://airudder.com/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: using any automated system, including without limitation “robots,” “spiders,” “offline readers,” etc., to\n    access the Services in a manner that sends more request messages to the AIRUDDER servers than a human can reasonably\n    produce in the same period of time\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://airudder.com/llms.txt\n  x-probed: https://airudder.com\n"
source_yaml_url: https://artifacts.apis.io/ai-rudder/ai-preferences/ai-rudder-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from AI Rudder's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Conversational AI
- Enterprise
- Automation
- Platform
---
