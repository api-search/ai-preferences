---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 2) navigate or search the Mobile App, trybeem.com or Services with any tool, software, agent, engine or other means (including bots, avatars, intelligent agents, or spiders)
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Services include AI-powered features ("AI Features") powered by various large language models including OpenAI models, Anthropic models and other AI providers models.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://trybeem.com
  train_ai:
    stance: conditional
    text: May be used to improve AI model performance
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Beem
provenance_date: '2026-11-09'
provider_name: Beem
provider_slug: beem
slug: beem-ai-preferences
source_date: '2026-11-09'
source_filename: beem-ai-preferences.yml
source_heading: AI Preferences
source_page: https://trybeem.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Beem\naid: beem\nurl: https://trybeem.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: May be used to improve AI model performance\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Services include AI-powered features (\"AI Features\") powered by various large language models including\n    OpenAI models, Anthropic models and other AI providers models.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: 2) navigate or search the Mobile App, trybeem.com or Services with any\
  \ tool, software, agent, engine or\n    other means (including bots, avatars, intelligent agents, or spiders)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://trybeem.com\n"
source_yaml_url: https://artifacts.apis.io/beem/ai-preferences/beem-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Beem's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Financial Services
- Fintech
- Consumer Finance
- Cash Advance
- Personal Loans
- Banking
- Payments
- Mobile App
---
