---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Engage in unauthorized web scraping, data harvesting, or systematic extraction of data from the Services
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
    stance: conditional
    text: Mutiny will not use raw or identifiable Personal Data to train, fine-tune, or improve its artificial intelligence or machine learning models without Customer’s prior written consent.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Mutiny
provenance_date: '2026-11-10'
provider_name: Mutiny
provider_slug: mutiny
slug: mutiny-ai-preferences
source_date: '2026-11-10'
source_filename: mutiny-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.mutinyhq.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Mutiny\naid: mutiny\nurl: https://www.mutinyhq.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Mutiny will not use raw or identifiable Personal Data to train, fine-tune, or improve its artificial intelligence\n    or machine learning models without Customer’s prior written consent.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Services use AI Features, including large language models provided by Mutiny and third-party AI providers\n    (including OpenAI and Anthropic), to process your inputs and Customer Content to generate content\
  \ and other\n    outputs.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Engage in unauthorized web scraping, data harvesting, or systematic extraction of data from the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.mutinyhq.com/llms.txt\n  x-probed: https://www.mutinyhq.com\n"
source_yaml_url: https://artifacts.apis.io/mutiny/ai-preferences/mutiny-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Mutiny's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Enterprise
- Sales
- Marketing
- Go-To-Market
- Artificial Intelligence
- AI Agents
- Sales Enablement
- Account Based Marketing
- Workflow Automation
- MCP
---
