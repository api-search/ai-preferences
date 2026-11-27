---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use bots or other automated methods to access BenchPrep, add or download contacts, send or redirect messages, or perform other activities through BenchPrep, unless explicitly permitted by BenchPrep;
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
    llms_txt_url: null
    x-probed: https://www.benchprep.com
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
name: BenchPrep
provenance_date: '2026-11-09'
provider_name: BenchPrep
provider_slug: benchprep
slug: benchprep-ai-preferences
source_date: '2026-11-09'
source_filename: benchprep-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.benchprep.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BenchPrep\naid: benchprep\nurl: https://www.benchprep.com/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use bots or other automated methods to access BenchPrep, add or download contacts, send or redirect messages,\n    or perform other activities through BenchPrep, unless explicitly permitted by BenchPrep;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.benchprep.com\n"
source_yaml_url: https://artifacts.apis.io/benchprep/ai-preferences/benchprep-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from BenchPrep's own page on 2026-11-09.
synthetic: false
tags:
- Company
- LMS
- Education
- Training
- Software-as-a-Service
---
