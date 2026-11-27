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
    stance: allowed
    text: The Services will attempt to process audio transcripts, calendar data, and other information available through Third Party Integrations to provide value to the Customer through Stilla's AI capabilities.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://stilla.ai/llms.txt
    x-probed: https://www.stilla.ai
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
name: Stilla
provenance_date: '2026-11-10'
provider_name: Stilla
provider_slug: stilla
slug: stilla-ai-preferences
source_date: '2026-11-10'
source_filename: stilla-ai-preferences.yml
source_heading: AI Preferences
source_page: https://stilla.ai/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Stilla\naid: stilla\nurl: https://stilla.ai/legal/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Services will attempt to process audio transcripts, calendar data, and other information available through\n    Third Party Integrations to provide value to the Customer through Stilla's AI capabilities.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://stilla.ai/llms.txt\n  x-probed: https://www.stilla.ai\n"
source_yaml_url: https://artifacts.apis.io/stilla/ai-preferences/stilla-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Stilla's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- AI Agents
- Productivity
- Collaboration
- MCP
- Automation
- Developer Tools
- Enterprise
---
