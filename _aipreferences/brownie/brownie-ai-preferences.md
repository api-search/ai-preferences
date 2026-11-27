---
claim_count: 2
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
    stance: allowed
    text: Anthropic Claude is used for natural language understanding and investigation reasoning
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.incidentfox.ai
  train_ai:
    stance: prohibited
    text: 'No Training: Your data is never used to train AI models.'
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: IncidentFox (Brownie)
provenance_date: '2026-11-09'
provider_name: IncidentFox (Brownie)
provider_slug: brownie
slug: brownie-ai-preferences
source_date: '2026-11-09'
source_filename: brownie-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.incidentfox.ai/terms.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: IncidentFox (Brownie)\naid: brownie\nurl: https://www.incidentfox.ai/terms.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: 'No Training: Your data is never used to train AI models.'\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Anthropic Claude is used for natural language understanding and investigation reasoning\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n\
  \  llms_txt_url: null\n  x-probed: https://www.incidentfox.ai\n"
source_yaml_url: https://artifacts.apis.io/brownie/ai-preferences/brownie-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from IncidentFox (Brownie)'s own page on 2026-11-09.
synthetic: false
tags:
- Company
- Incident Response
- SRE
- AIOps
- Observability
- DevOps
- Artificial Intelligence
- Developer Tools
- Automation
- Open Source
- Incident Management
---
