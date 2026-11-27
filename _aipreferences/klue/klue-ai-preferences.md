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
    x-probed: https://klue.com
  train_ai:
    stance: conditional
    text: Customer Data will not be (a) used to train, validate or enhance any AI Features except solely for the benefit of the Customer and as permitted in this Agreement; (b) used to train any publicly available AI systems or public large language models
  train_genai:
    stance: conditional
    text: Customer Data will not be (a) used to train, validate or enhance any AI Features except solely for the benefit of the Customer and as permitted in this Agreement; (b) used to train any publicly available AI systems or public large language models
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Klue
provenance_date: '2026-11-09'
provider_name: Klue
provider_slug: klue
slug: klue-ai-preferences
source_date: '2026-11-09'
source_filename: klue-ai-preferences.yml
source_heading: AI Preferences
source_page: https://klue.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Klue\naid: klue\nurl: https://klue.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: Customer Data will not be (a) used to train, validate or enhance any AI Features except solely for the benefit\n    of the Customer and as permitted in this Agreement; (b) used to train any publicly available AI systems or public\n    large language models\ntrain_genai:\n  stance: conditional\n  text: Customer Data will not be (a) used to train, validate or enhance any AI Features except solely for the benefit\n    of the Customer and as permitted in this Agreement; (b) used\
  \ to train any publicly available AI systems or public\n    large language models\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://klue.com\n"
source_yaml_url: https://artifacts.apis.io/klue/ai-preferences/klue-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from Klue's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Software-as-a-Service
- Competitive Intelligence
- Competitive Enablement
- Sales Enablement
- Win-Loss Analysis
- Market Intelligence
- Battlecards
- Agents
- MCP
---
