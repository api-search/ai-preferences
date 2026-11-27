---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You agree that you will not use any robot, spider, or other automatic or manual device or process intended to interfere or compromise the proper working of any of the Licensed Materials.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: analyzed by Inverite, which may include performance of statistical analysis and machine learning algorithms.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://inveriteinsights.com/llms.txt
    x-probed: https://inveriteinsights.com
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
name: Inverite Verification
provenance_date: '2026-11-09'
provider_name: Inverite Verification
provider_slug: inverite
slug: inverite-ai-preferences
source_date: '2026-11-09'
source_filename: inverite-ai-preferences.yml
source_heading: AI Preferences
source_page: https://inveriteinsights.com/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Inverite Verification\naid: inverite\nurl: https://inveriteinsights.com/terms-and-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: analyzed by Inverite, which may include performance of statistical analysis and machine learning algorithms.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You agree that you will not use any robot, spider, or other automatic or manual device or process intended\n    to interfere or compromise the proper working\
  \ of any of the Licensed Materials.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://inveriteinsights.com/llms.txt\n  x-probed: https://inveriteinsights.com\n"
source_yaml_url: https://artifacts.apis.io/inverite/ai-preferences/inverite-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Inverite Verification's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Fintech
- Verification
- Risk Scoring
---
