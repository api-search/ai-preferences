---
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
    llms_txt_url: https://www.abstract.security/llms.txt
    x-probed: https://www.abstract.security
  train_ai:
    stance: allowed
    text: in an aggregated and deidentified form to internally improve its products and services (such as training algorithms)
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Abstract Security
provenance_date: '2026-11-09'
provider_name: Abstract Security
provider_slug: abstract-security
slug: abstract-security-ai-preferences
source_date: '2026-11-09'
source_filename: abstract-security-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.abstract.security/policies/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Abstract Security\naid: abstract-security\nurl: https://www.abstract.security/policies/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: in an aggregated and deidentified form to internally improve its products and services (such as training\n    algorithms)\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://www.abstract.security/llms.txt\n  x-probed: https://www.abstract.security\n"
source_yaml_url: https://artifacts.apis.io/abstract-security/ai-preferences/abstract-security-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Abstract Security's own page on 2026-11-09.
synthetic: false
tags:
- Security
- Cybersecurity
- SIEM
- Security Data Pipeline
- Threat Detection
- Security Operations
- Log Management
- Data Streaming
- Observability
- Threat Intelligence
- Cloud Security
- AI Security
- Detection Engineering
- Data Routing
- Compliance Retention
---
