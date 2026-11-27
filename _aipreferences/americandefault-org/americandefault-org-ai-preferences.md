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
    content_signals: true
    llms_txt_url: https://americandefault.org/llms.txt
    x-probed: https://americandefault.org
  train_ai:
    stance: conditional
    text: data that comes through FRED, the St. Louis Fed's data service, may not be used to train AI or machine-learning models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: American Default Research
provenance_date: '2026-11-09'
provider_name: American Default Research
provider_slug: americandefault-org
slug: americandefault-org-ai-preferences
source_date: '2026-11-09'
source_filename: americandefault-org-ai-preferences.yml
source_heading: AI Preferences
source_page: https://americandefault.org/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: American Default Research\naid: americandefault-org\nurl: https://americandefault.org/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: data that comes through FRED, the St. Louis Fed's data service, may not be used to train AI or machine-learning\n    models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n\
  \  llms_txt_url: https://americandefault.org/llms.txt\n  x-probed: https://americandefault.org\n"
source_yaml_url: https://artifacts.apis.io/americandefault-org/ai-preferences/americandefault-org-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from American Default Research's own page on 2026-11-09.
synthetic: false
tags:
- Finance
- Data
- Research
- Economics
- US
---
