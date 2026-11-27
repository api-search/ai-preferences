---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You agree to prohibit automated data extraction, unauthorized bots or scripts, and use of the Service with high-risk AI systems.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Service acts as an interface to selected LLMs, transmitting your inputs ("Prompts") to the chosen LLM and returning the LLM-generated response ("Output").
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://juma.ai/llms.txt
    x-probed: https://juma.ai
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
name: Juma
provenance_date: '2026-11-09'
provider_name: Juma
provider_slug: juma
slug: juma-ai-preferences
source_date: '2026-11-09'
source_filename: juma-ai-preferences.yml
source_heading: AI Preferences
source_page: https://juma.ai/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Juma\naid: juma\nurl: https://juma.ai/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Service acts as an interface to selected LLMs, transmitting your inputs (\"Prompts\") to the chosen LLM\n    and returning the LLM-generated response (\"Output\").\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You agree to prohibit automated data extraction, unauthorized bots or scripts, and use of the Service with\n    high-risk AI systems.\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://juma.ai/llms.txt\n  x-probed: https://juma.ai\n"
source_yaml_url: https://artifacts.apis.io/juma/ai-preferences/juma-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Juma's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Marketing
- Automation
- Software-as-a-Service
- Advertising
---
