---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Don't use scheduled tasks, agents or automations to send commands.
  agent_onboarding:
    stance: conditional
    text: Self-serve affiliates (including AI agents acting for their owner) sign up at /agents/ or through the API described at /agents.json.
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
    llms_txt_url: https://askmyev.com/llms.txt
    x-probed: https://askmyev.com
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
name: AskMyEV
provenance_date: '2026-11-09'
provider_name: AskMyEV
provider_slug: askmyev-com
slug: askmyev-com-ai-preferences
source_date: '2026-11-09'
source_filename: askmyev-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://askmyev.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AskMyEV\naid: askmyev-com\nurl: https://askmyev.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: Self-serve affiliates (including AI agents acting for their owner) sign up at /agents/ or through the API\n    described at /agents.json.\nagent_actions:\n  stance: prohibited\n  text: Don't use scheduled tasks, agents or automations to send commands.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://askmyev.com/llms.txt\n  x-probed: https://askmyev.com\n"
source_yaml_url: https://artifacts.apis.io/askmyev-com/ai-preferences/askmyev-com-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from AskMyEV's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Tesla
- Automotive
- Assistant
---
