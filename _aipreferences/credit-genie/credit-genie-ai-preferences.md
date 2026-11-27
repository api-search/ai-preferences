---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: navigate or search the Platform or Services with any tool, software, agent, engine or other means (including bots, avatars, intelligent agents, or spiders)
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: Ask Genie Service – An AI-based tool that allows Members to receive personalized financial information.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.creditgenie.com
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
name: Credit Genie
provenance_date: '2026-11-09'
provider_name: Credit Genie
provider_slug: credit-genie
slug: credit-genie-ai-preferences
source_date: '2026-11-09'
source_filename: credit-genie-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.creditgenie.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Credit Genie\naid: credit-genie\nurl: https://www.creditgenie.com/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: Ask Genie Service – An AI-based tool that allows Members to receive personalized financial information.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: navigate or search the Platform or Services with any tool, software, agent, engine or other means (including\n    bots, avatars, intelligent agents,\
  \ or spiders)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.creditgenie.com\n"
source_yaml_url: https://artifacts.apis.io/credit-genie/ai-preferences/credit-genie-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Credit Genie's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Financial Services
- Fintech
- Consumer Finance
- Lending
- Cash Advance
- Personal Finance
- Mobile App
---
