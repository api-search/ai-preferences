---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: shall not use any automated or programmatic method to extract data or output from Pecan, the Platform and the Model, including scraping, web harvesting, or web-data extraction (except as permitted in this Agreement)
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: If User chooses to allow the Platform review of Data while using the chat feature, the license to use the input which is given in the above section (Data) shall apply here as well
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.pecan.ai/llms.txt
    x-probed: https://www.pecan.ai
  train_ai:
    stance: prohibited
    text: Pecan will not use User Data, including any inputs or Outputs, to train, re-train or fine-tune any Model or for any other purpose other than enabling the Chat Features, related capabilities and operation of the Platform.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Pecan
provenance_date: '2026-11-10'
provider_name: Pecan
provider_slug: pecan
slug: pecan-ai-preferences
source_date: '2026-11-10'
source_filename: pecan-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.pecan.ai/license-agreement/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Pecan\naid: pecan\nurl: https://www.pecan.ai/license-agreement/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Pecan will not use User Data, including any inputs or Outputs, to train, re-train or fine-tune any Model\n    or for any other purpose other than enabling the Chat Features, related capabilities and operation of the Platform.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: If User chooses to allow the Platform review of Data while using the chat feature, the license to use the\n    input which is given in the above section (Data) shall\
  \ apply here as well\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: shall not use any automated or programmatic method to extract data or output from Pecan, the Platform and\n    the Model, including scraping, web harvesting, or web-data extraction (except as permitted in this Agreement)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.pecan.ai/llms.txt\n  x-probed: https://www.pecan.ai\n"
source_yaml_url: https://artifacts.apis.io/pecan/ai-preferences/pecan-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Pecan's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Predictive Analytics
- Machine Learning
- Data Science
- Forecasting
- Business Intelligence
---
