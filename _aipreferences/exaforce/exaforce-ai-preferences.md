---
claim_count: 3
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
    stance: conditional
    text: Customer Data processed using the AI Systems (“ Inputs ”) will be used by Exaforce or third parties solely as necessary (i) to provide Customer the Services, (ii) as may be required by Applicable Laws, and (iii) as necessary to enforce any AI Policies.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://exaforce.com
  train_ai:
    stance: prohibited
    text: Inputs will not be used by Exaforce or any third party to train, retrain, or fine-tune an Exaforce or third-party AI System.
  train_genai:
    stance: prohibited
    text: Inputs will not be used by Exaforce or any third party to train, retrain, or fine-tune an Exaforce or third-party AI System.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Exaforce
provenance_date: '2026-11-09'
provider_name: Exaforce
provider_slug: exaforce
slug: exaforce-ai-preferences
source_date: '2026-11-09'
source_filename: exaforce-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.exaforce.com/policy-archive/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Exaforce\naid: exaforce\nurl: https://www.exaforce.com/policy-archive/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: Inputs will not be used by Exaforce or any third party to train, retrain, or fine-tune an Exaforce or third-party\n    AI System.\ntrain_genai:\n  stance: prohibited\n  text: Inputs will not be used by Exaforce or any third party to train, retrain, or fine-tune an Exaforce or third-party\n    AI System.\nai_use:\n  stance: conditional\n  text: Customer Data processed using the AI Systems (“ Inputs ”) will be used by Exaforce or third\
  \ parties solely\n    as necessary (i) to provide Customer the Services, (ii) as may be required by Applicable Laws, and (iii) as\n    necessary to enforce any AI Policies.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://exaforce.com\n"
source_yaml_url: https://artifacts.apis.io/exaforce/ai-preferences/exaforce-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from Exaforce's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Security
- Cybersecurity
- Security Operations
- SOC
- SIEM
- Threat Detection
- Incident Response
- Artificial Intelligence
- AI Agents
- Managed Detection and Response
- Cloud Security
---
