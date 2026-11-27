---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Engage in unauthorized web scraping, data harvesting, or systematic extraction of data from the Services;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Services use AI Features, including large language models provided by Mutiny and third-party AI providers (including OpenAI and Anthropic), to process your inputs and Customer Content to generate content and other outputs.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.mutinyhq.com/llms.txt
    x-probed: https://www.mutinyhq.com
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
name: Mutiny HQ
provenance_date: '2026-11-10'
provider_name: Mutiny HQ
provider_slug: mutiny-hq
slug: mutiny-hq-ai-preferences
source_date: '2026-11-10'
source_filename: mutiny-hq-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.mutinyhq.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Mutiny HQ\naid: mutiny-hq\nurl: https://www.mutinyhq.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Services use AI Features, including large language models provided by Mutiny and third-party AI providers\n    (including OpenAI and Anthropic), to process your inputs and Customer Content to generate content and other\n    outputs.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Engage in unauthorized web scraping, data harvesting, or\
  \ systematic extraction of data from the Services;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.mutinyhq.com/llms.txt\n  x-probed: https://www.mutinyhq.com\n"
source_yaml_url: https://artifacts.apis.io/mutiny-hq/ai-preferences/mutiny-hq-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Mutiny HQ's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Go-To-Market
- Sales Enablement
- Marketing
- Website Personalization
- Artificial Intelligence
- Agents
- MCP
- Account Based Marketing
- Content Generation
---
