---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Nothing in clause 14.1 prevents the Licensee from connecting a supported AI Client to Blend MCP in accordance with Schedule 4.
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
    llms_txt_url: https://blend-ai.com/llms.txt
    x-probed: https://blend-ai.com
  train_ai:
    stance: conditional
    text: Blend may use Licensee Data for the purpose of improving the predictive capabilities of the Blend model and will ensure that Licensee Data use in this context is compliant with applicable data protection laws
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Blend AI
provenance_date: '2026-11-09'
provider_name: Blend AI
provider_slug: blend-ai-com
slug: blend-ai-com-ai-preferences
source_date: '2026-11-09'
source_filename: blend-ai-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://blend-ai.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Blend AI\naid: blend-ai-com\nurl: https://blend-ai.com/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: Blend may use Licensee Data for the purpose of improving the predictive capabilities of the Blend model\n    and will ensure that Licensee Data use in this context is compliant with applicable data protection laws\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Nothing in clause 14.1 prevents the Licensee\
  \ from connecting a supported AI Client to Blend MCP in accordance\n    with Schedule 4.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://blend-ai.com/llms.txt\n  x-probed: https://blend-ai.com\n"
source_yaml_url: https://artifacts.apis.io/blend-ai-com/ai-preferences/blend-ai-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Blend AI's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Advertising
- Artificial Intelligence
- Marketing
- Automation
---
