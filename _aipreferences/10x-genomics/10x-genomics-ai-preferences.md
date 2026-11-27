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
    stance: conditional
    text: Do not enter personal information/data into any AI Features.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.10xgenomics.com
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
name: 10x Genomics
provenance_date: '2026-11-09'
provider_name: 10x Genomics
provider_slug: 10x-genomics
slug: 10x-genomics-ai-preferences
source_date: '2026-11-09'
source_filename: 10x-genomics-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.10xgenomics.com/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: 10x Genomics\naid: 10x-genomics\nurl: https://www.10xgenomics.com/legal/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Do not enter personal information/data into any AI Features.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.10xgenomics.com\n"
source_yaml_url: https://artifacts.apis.io/10x-genomics/ai-preferences/10x-genomics-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from 10x Genomics's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Health Tech
- Genomics
- Single Cell
- Spatial Biology
- Bioinformatics
- Life Sciences
- Sequencing
---
