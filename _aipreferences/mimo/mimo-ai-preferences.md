---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: agree not to use, or cause to be used, any manual or automated program, tool, or process, (including any scraper or spider robot), to extract, scrape, data mine, transmit, or publish, any part of the Mimo Platform
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: some output of the Mimo Platform and Services rely upon artificial intelligence systems
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.mimohq.com
  train_ai:
    stance: conditional
    text: Mimo shall not without your prior consent use Your Content to train large language models.
  train_genai:
    stance: conditional
    text: Mimo shall not without your prior consent use Your Content to train large language models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Mimo
provenance_date: '2026-11-10'
provider_name: Mimo
provider_slug: mimo
slug: mimo-ai-preferences
source_date: '2026-11-10'
source_filename: mimo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://info.mimohq.com/hubfs/Mimo%20Terms%20of%20Service%20(03.03.26)%20.docx.pdf
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Mimo\naid: mimo\nurl: https://info.mimohq.com/hubfs/Mimo%20Terms%20of%20Service%20(03.03.26)%20.docx.pdf\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: Mimo shall not without your prior consent use Your Content to train large language models.\ntrain_genai:\n  stance: conditional\n  text: Mimo shall not without your prior consent use Your Content to train large language models.\nai_use:\n  stance: allowed\n  text: some output of the Mimo Platform and Services rely upon artificial intelligence systems\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n\
  \  stance: prohibited\n  text: agree not to use, or cause to be used, any manual or automated program, tool, or process, (including any\n    scraper or spider robot), to extract, scrape, data mine, transmit, or publish, any part of the Mimo Platform\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.mimohq.com\n"
source_yaml_url: https://artifacts.apis.io/mimo/ai-preferences/mimo-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Mimo's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Fintech
- Payments
- Cash Flow Management
- Accounting
- Bookkeeping
- Small Business
- B2B
---
