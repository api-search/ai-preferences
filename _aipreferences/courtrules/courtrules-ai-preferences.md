---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use bots, scrapers, or automated tools to extract data from the website (use the API instead)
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
    llms_txt_url: https://www.courtrules.app/llms.txt
    x-probed: https://www.courtrules.app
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
name: Court Rules
provenance_date: '2026-11-09'
provider_name: Court Rules
provider_slug: courtrules
slug: courtrules-ai-preferences
source_date: '2026-11-09'
source_filename: courtrules-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.courtrules.app/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Court Rules\naid: courtrules\nurl: https://www.courtrules.app/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use bots, scrapers, or automated tools to extract data from the website (use the API instead)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.courtrules.app/llms.txt\n\
  \  x-probed: https://www.courtrules.app\n"
source_yaml_url: https://artifacts.apis.io/courtrules/ai-preferences/courtrules-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Court Rules's own page on 2026-11-09.
synthetic: false
tags:
- Legal Data
- CourtRules
- Compliance
- US Law
---
