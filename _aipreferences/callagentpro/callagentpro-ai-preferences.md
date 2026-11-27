---
api_specs:
- filename: agent-api.yaml
  format: yaml
  label: callagent.pro Agent API
  slug: agent-api
  spec_type: OpenAPI
  url: https://www.callagent.pro/openapi/agent-api.yaml
claim_count: 1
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.callagent.pro/llms.txt
    x-probed: https://www.callagent.pro
  train_ai:
    stance: prohibited
    text: 'This licence does not extend to training our AI models: your recordings, transcripts and knowledge-base content are not used as training data.'
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: callagent.pro
provenance_date: '2026-11-09'
provider_name: callagent.pro
provider_slug: callagentpro
slug: callagentpro-ai-preferences
source_date: '2026-11-09'
source_filename: callagentpro-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.callagent.pro/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: callagent.pro\naid: callagentpro\nurl: https://www.callagent.pro/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: 'This licence does not extend to training our AI models: your recordings, transcripts and knowledge-base\n    content are not used as training data.'\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: https://www.callagent.pro/llms.txt\n  x-probed: https://www.callagent.pro\n"
source_yaml_url: https://artifacts.apis.io/callagentpro/ai-preferences/callagentpro-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from callagent.pro's own page on 2026-11-09.
synthetic: false
tags:
- AI Agents
- Voice
- Telephony
- Phone Agents
- SIP
- x402
- Call Automation
---
