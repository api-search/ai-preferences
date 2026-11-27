---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: scrape, harvest, or extract data except as permitted by the Service or our written authorization
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: your prompts, instructions, uploaded content, workspace context, retrieved data, and generated outputs may be processed by us and by third-party AI providers to provide the requested feature
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: https://capital-workbench.com/llms.txt
    x-probed: https://capital-workbench.com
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
name: Capital Workbench
provenance_date: '2026-11-09'
provider_name: Capital Workbench
provider_slug: capital-workbench-com
slug: capital-workbench-com-ai-preferences
source_date: '2026-11-09'
source_filename: capital-workbench-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://capital-workbench.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Capital Workbench\naid: capital-workbench-com\nurl: https://capital-workbench.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: your prompts, instructions, uploaded content, workspace context, retrieved data, and generated outputs may\n    be processed by us and by third-party AI providers to provide the requested feature\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: scrape, harvest, or extract data except as permitted by the Service\
  \ or our written authorization\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: https://capital-workbench.com/llms.txt\n  x-probed: https://capital-workbench.com\n"
source_yaml_url: https://artifacts.apis.io/capital-workbench-com/ai-preferences/capital-workbench-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Capital Workbench's own page on 2026-11-09.
synthetic: false
tags:
- Finance
- Analytics
- Public Companies
- Data
- Platform
---
