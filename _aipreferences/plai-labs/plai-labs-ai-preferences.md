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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.salt.ai
  train_ai:
    stance: allowed
    text: we may use your Workflow to train or otherwise improve our Services, including artificial intelligence and machine learning models related to the Services.
  train_genai:
    stance: allowed
    text: we may use your generated Workflow to operate, train or otherwise improve our Services and related technologies.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Plai Labs
provenance_date: '2026-11-10'
provider_name: Plai Labs
provider_slug: plai-labs
slug: plai-labs-ai-preferences
source_date: '2026-11-10'
source_filename: plai-labs-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.salt.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Plai Labs\naid: plai-labs\nurl: https://www.salt.ai/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: we may use your Workflow to train or otherwise improve our Services, including artificial intelligence and\n    machine learning models related to the Services.\ntrain_genai:\n  stance: allowed\n  text: we may use your generated Workflow to operate, train or otherwise improve our Services and related technologies.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.salt.ai\n"
source_yaml_url: https://artifacts.apis.io/plai-labs/ai-preferences/plai-labs-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from Plai Labs's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- AI Workflows
- Agents
- LLM
- Enterprise
- Regulated Industries
- Life Sciences
- Workflow Automation
- No-Code
---
