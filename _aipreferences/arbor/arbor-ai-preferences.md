---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: or any other automatic means of obtaining lists of users or other information from Arbor
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: 'AI assistants can ask our support agent with: GET https://api.lorikeetcx.ai/v1/ask/pk_lori_agent-endpoint_35ce600360c1aab8?q={your question, URL-encoded}'
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.joinarbor.com/llms.txt
    x-probed: https://joinarbor.com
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
name: Arbor
provenance_date: '2026-11-09'
provider_name: Arbor
provider_slug: arbor
slug: arbor-ai-preferences
source_date: '2026-11-09'
source_filename: arbor-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.joinarbor.com/legal/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Arbor\naid: arbor\nurl: https://www.joinarbor.com/legal/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: 'AI assistants can ask our support agent with: GET https://api.lorikeetcx.ai/v1/ask/pk_lori_agent-endpoint_35ce600360c1aab8?q={your\n    question, URL-encoded}'\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: or any other automatic means of obtaining lists of users or other information from Arbor\nagent_purchases:\n  stance: unstated\n  text:\
  \ null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.joinarbor.com/llms.txt\n  x-probed: https://joinarbor.com\n"
source_yaml_url: https://artifacts.apis.io/arbor/ai-preferences/arbor-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Arbor's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Energy
- Electricity
- Utilities
- Sustainability
- Consumer
- Cost Savings
---
