---
claim_count: 1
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
    llms_txt_url: https://appraisily.com/llms.txt
    x-probed: https://appraisily.com
  train_ai:
    stance: conditional
    text: we will not use customer-submitted materials in identifiable public marketing, unrelated promotional galleries, case studies, or general-purpose model training without a separate, specific permission where required.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Appraisily
provenance_date: '2026-11-09'
provider_name: Appraisily
provider_slug: appraisily-com
slug: appraisily-com-ai-preferences
source_date: '2026-11-09'
source_filename: appraisily-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://appraisily.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Appraisily\naid: appraisily-com\nurl: https://appraisily.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: we will not use customer-submitted materials in identifiable public marketing, unrelated promotional galleries,\n    case studies, or general-purpose model training without a separate, specific permission where required.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://appraisily.com/llms.txt\n  x-probed: https://appraisily.com\n"
source_yaml_url: https://artifacts.apis.io/appraisily-com/ai-preferences/appraisily-com-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Appraisily's own page on 2026-11-09.
synthetic: false
tags:
- Art
- Antiques
- Appraisal
- Valuation
- E-Commerce
---
