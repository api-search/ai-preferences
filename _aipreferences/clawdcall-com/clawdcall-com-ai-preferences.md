---
api_specs:
- filename: clawdcall-com-cc-api-openapi.yml
  format: yaml
  label: ClawdCall Cc API
  slug: clawdcall-com-cc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clawdcall-com/openapi/clawdcall-com-cc-api-openapi.yml
- filename: clawdcall-com-external-api-openapi.yml
  format: yaml
  label: ClawdCall External API
  slug: clawdcall-com-external-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clawdcall-com/openapi/clawdcall-com-external-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Additional safeguards may be applied to restrict excessive or suspicious calling activity.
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
    llms_txt_url: https://clawdcall.com/llms.txt
    x-probed: https://clawdcall.com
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
name: ClawdCall
provenance_date: '2026-11-09'
provider_name: ClawdCall
provider_slug: clawdcall-com
slug: clawdcall-com-ai-preferences
source_date: '2026-11-09'
source_filename: clawdcall-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://clawdcall.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ClawdCall\naid: clawdcall-com\nurl: https://clawdcall.com/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Additional safeguards may be applied to restrict excessive or suspicious calling activity.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://clawdcall.com/llms.txt\n \
  \ x-probed: https://clawdcall.com\n"
source_yaml_url: https://artifacts.apis.io/clawdcall-com/ai-preferences/clawdcall-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from ClawdCall's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Voice
- Automation
- Agents
- Telephony
---
