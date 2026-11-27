---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use any automated process or service (such as a bot, a spider, or periodic caching of information stored by Autron) to access or use the Services, other than through an interface Autron provides for that purpose and that you are authorised to use, including our API and our MCP server
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Agent is powered by large language models operated by third parties
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://autron.ai/llms.txt
    x-probed: https://autron.ai
  train_ai:
    stance: prohibited
    text: Autron does not use the content of your conversations with the Agent to train models of its own for use by other customers, and does not sell that content.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Autron
provenance_date: '2026-11-09'
provider_name: Autron
provider_slug: autron-ai
slug: autron-ai-ai-preferences
source_date: '2026-11-09'
source_filename: autron-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://autron.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Autron\naid: autron-ai\nurl: https://autron.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Autron does not use the content of your conversations with the Agent to train models of its own for use\n    by other customers, and does not sell that content.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Agent is powered by large language models operated by third parties\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: use any automated process or service (such as a bot, a spider, or periodic\
  \ caching of information stored\n    by Autron) to access or use the Services, other than through an interface Autron provides for that purpose and\n    that you are authorised to use, including our API and our MCP server\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://autron.ai/llms.txt\n  x-probed: https://autron.ai\n"
source_yaml_url: https://artifacts.apis.io/autron-ai/ai-preferences/autron-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Autron's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Advertising
- Amazon
- Automation
- Software-as-a-Service
- Marketing
---
