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
    stance: conditional
    text: If you use AI Builder or configure an LLM step, relevant prompts, API descriptions, schemas, configuration context, and generated results may be sent to the provider selected for that request.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://pipefork.com
  train_ai:
    stance: prohibited
    text: does not use Customer Content to train AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: pipefork-com
provenance_date: '2026-11-10'
provider_name: pipefork-com
provider_slug: pipefork-com
slug: pipefork-com-ai-preferences
source_date: '2026-11-10'
source_filename: pipefork-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.pipefork.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: pipefork-com\naid: pipefork-com\nurl: https://www.pipefork.com/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: does not use Customer Content to train AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: If you use AI Builder or configure an LLM step, relevant prompts, API descriptions, schemas, configuration\n    context, and generated results may be sent to the provider selected for that request.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://pipefork.com\n"
source_yaml_url: https://artifacts.apis.io/pipefork-com/ai-preferences/pipefork-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from pipefork-com's own page on 2026-11-10.
synthetic: false
tags:
- Company
- API Builder
- Artificial Intelligence
- MCP
- Low-Code
- Integration
---
