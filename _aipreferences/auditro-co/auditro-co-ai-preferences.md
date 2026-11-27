---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Auditro instructs connected clients to show you a proposed change and get your approval before it runs.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: An administrator of your organisation accepts document and certificate reading once, in Settings, AI. Without acceptance, those files are not sent to a model and you enter the values yourself.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://auditro.co/llms.txt
    x-probed: https://auditro.co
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
name: Auditro
provenance_date: '2026-11-09'
provider_name: Auditro
provider_slug: auditro-co
slug: auditro-co-ai-preferences
source_date: '2026-11-09'
source_filename: auditro-co-ai-preferences.yml
source_heading: AI Preferences
source_page: https://auditro.co/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Auditro\naid: auditro-co\nurl: https://auditro.co/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: An administrator of your organisation accepts document and certificate reading once, in Settings, AI. Without\n    acceptance, those files are not sent to a model and you enter the values yourself.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Auditro instructs connected clients to show you a proposed change and get your approval before it\
  \ runs.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://auditro.co/llms.txt\n  x-probed: https://auditro.co\n"
source_yaml_url: https://artifacts.apis.io/auditro-co/ai-preferences/auditro-co-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Auditro's own page on 2026-11-09.
synthetic: false
tags:
- ICV
- Emiratisation
- Procurement
- Finance
- Human Resources
- United Arab Emirates
- Score Planning
---
