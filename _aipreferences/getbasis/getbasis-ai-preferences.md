---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use any robot, spider, scraper or other automated means to access the Site for any purpose without our express written permission;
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
    content_signals: true
    llms_txt_url: https://www.getbasis.ai/llms.txt
    x-probed: https://www.getbasis.ai
  train_ai:
    stance: prohibited
    text: Basis does not use customer data, including any data processed through the AI Services, to train, fine-tune, or improve its foundation models or any third-party models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Getbasis
provenance_date: '2026-11-09'
provider_name: Getbasis
provider_slug: getbasis
slug: getbasis-ai-preferences
source_date: '2026-11-09'
source_filename: getbasis-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.getbasis.ai/legal/website-terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Getbasis\naid: getbasis\nurl: https://www.getbasis.ai/legal/website-terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Basis does not use customer data, including any data processed through the AI Services, to train, fine-tune,\n    or improve its foundation models or any third-party models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use any robot, spider, scraper or other automated means to access the Site for any purpose without our express\n\
  \    written permission;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.getbasis.ai/llms.txt\n  x-probed: https://www.getbasis.ai\n"
source_yaml_url: https://artifacts.apis.io/getbasis/ai-preferences/getbasis-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Getbasis's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Accounting
- Artificial Intelligence
- AI Agents
- Accounting Automation
- Fintech
- Tax
- Audit
---
