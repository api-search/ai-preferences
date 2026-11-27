---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: store or transmit any robot, malware, Trojan horse, spyware, or similar malicious item intended (or that has the potential) to damage or disrupt the Service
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
    llms_txt_url: https://lumigo.io/llms.txt
    x-probed: https://lumigo.io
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
name: Lumigo
provenance_date: '2026-11-10'
provider_name: Lumigo
provider_slug: lumigo
slug: lumigo-ai-preferences
source_date: '2026-11-10'
source_filename: lumigo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://lumigo.io/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Lumigo\naid: lumigo\nurl: https://lumigo.io/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: store or transmit any robot, malware, Trojan horse, spyware, or similar malicious item intended (or that\n    has the potential) to damage or disrupt the Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://lumigo.io/llms.txt\n  x-probed: https://lumigo.io\n"
source_yaml_url: https://artifacts.apis.io/lumigo/ai-preferences/lumigo-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Lumigo's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Observability
- Monitoring
- Serverless
- Distributed Tracing
- OpenTelemetry
- AWS Lambda
- Microservices
- Logs
---
