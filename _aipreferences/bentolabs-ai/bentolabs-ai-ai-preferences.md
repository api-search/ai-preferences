---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: develop any scripts or software applications that interact with or integrate with the Services unless first authorized in writing by Bento Labs
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Bento Labs will process Input and Output solely to provide the Services and solely through AI Tools that Customer selects or enables.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://bentolabs.ai/llms.txt
    x-probed: https://bentolabs.ai
  train_ai:
    stance: prohibited
    text: Bento Labs will not use Customer Data for product development or model training
  train_genai:
    stance: prohibited
    text: Bento Labs will not use Input or Output to train or improve Bento Labs's or any third party's models, except as required to provide the Services.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Bentolabs AI
provenance_date: '2026-11-09'
provider_name: Bentolabs AI
provider_slug: bentolabs-ai
slug: bentolabs-ai-ai-preferences
source_date: '2026-11-09'
source_filename: bentolabs-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bentolabs.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bentolabs AI\naid: bentolabs-ai\nurl: https://bentolabs.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Bento Labs will not use Customer Data for product development or model training\ntrain_genai:\n  stance: prohibited\n  text: Bento Labs will not use Input or Output to train or improve Bento Labs's or any third party's models, except\n    as required to provide the Services.\nai_use:\n  stance: conditional\n  text: Bento Labs will process Input and Output solely to provide the Services and solely through AI Tools that\n    Customer selects or enables.\nagent_onboarding:\n  stance:\
  \ unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: develop any scripts or software applications that interact with or integrate with the Services unless first\n    authorized in writing by Bento Labs\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://bentolabs.ai/llms.txt\n  x-probed: https://bentolabs.ai\n"
source_yaml_url: https://artifacts.apis.io/bentolabs-ai/ai-preferences/bentolabs-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Bentolabs AI's own page on 2026-11-09.
synthetic: false
tags:
- Company
- AI Agents
- Observability
- OpenTelemetry
- Tracing
- LLM Monitoring
- Evaluation
- Agent Infrastructure
- Developer Tools
---
