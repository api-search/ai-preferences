---
claim_count: 3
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
    text: Customer may submit prompts, queries, files, records, or other input to those AI Features ("AI Inputs") and may receive generated responses, summaries, recommendations, classifications, or other output from those AI Features
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.backstory.ai/llms.txt
    x-probed: https://www.backstory.ai
  train_ai:
    stance: conditional
    text: develop, train, tune, validate, and improve machine learning and artificial intelligence capabilities used in connection with the Services
  train_genai:
    stance: prohibited
    text: 'Backstory will not use Customer Data, or permit Customer Data to be used: (i) to improve a third party''s generative artificial intelligence model or large language model'
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Backstory
provenance_date: '2026-11-09'
provider_name: Backstory
provider_slug: backstory
slug: backstory-ai-preferences
source_date: '2026-11-09'
source_filename: backstory-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.backstory.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Backstory\naid: backstory\nurl: https://www.backstory.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: develop, train, tune, validate, and improve machine learning and artificial intelligence capabilities used\n    in connection with the Services\ntrain_genai:\n  stance: prohibited\n  text: 'Backstory will not use Customer Data, or permit Customer Data to be used: (i) to improve a third party''s\n    generative artificial intelligence model or large language model'\nai_use:\n  stance: allowed\n  text: Customer may submit prompts, queries, files, records, or\
  \ other input to those AI Features (\"AI Inputs\")\n    and may receive generated responses, summaries, recommendations, classifications, or other output from those\n    AI Features\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.backstory.ai/llms.txt\n  x-probed: https://www.backstory.ai\n"
source_yaml_url: https://artifacts.apis.io/backstory/ai-preferences/backstory-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from Backstory's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Revenue Intelligence
- Sales
- CRM
- Sales Analytics
- Forecasting
- Revenue Operations
- MCP
- AI Agents
---
