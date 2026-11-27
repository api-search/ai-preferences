---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: prevent unauthorised access to or use of the Access Credentials and Services (including, without limitation, through screen-scraping, crawlers, scrapers, or other robots)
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
    llms_txt_url: https://clarity.ai/llms.txt
    x-probed: https://clarity.ai
  train_ai:
    stance: prohibited
    text: including using the Services or allowing any third party to use the Services to train any artificial intelligence software or model
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Clarity AI
provenance_date: '2026-11-09'
provider_name: Clarity AI
provider_slug: clarity-ai
slug: clarity-ai-ai-preferences
source_date: '2026-11-09'
source_filename: clarity-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://clarity.ai/services-terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Clarity AI\naid: clarity-ai\nurl: https://clarity.ai/services-terms-and-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: including using the Services or allowing any third party to use the Services to train any artificial intelligence\n    software or model\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: prevent unauthorised access to or use of the Access Credentials and Services (including, without limitation,\n  \
  \  through screen-scraping, crawlers, scrapers, or other robots)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://clarity.ai/llms.txt\n  x-probed: https://clarity.ai\n"
source_yaml_url: https://artifacts.apis.io/clarity-ai/ai-preferences/clarity-ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Clarity AI's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Enterprise
- Sustainability
- ESG
- Climate
- Fintech
- Regulatory Compliance
- Data
---
