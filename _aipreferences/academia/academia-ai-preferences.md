---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use bots or other automated methods to access the Services, add or download contacts or profile information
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
    x-probed: https://www.academia.edu
  train_ai:
    stance: prohibited
    text: Utilize the Services (including any AI functionality), documentation, input or Output to train, improve or have trained or improved an AI model (e.g., engage in "model scraping")
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Academia
provenance_date: '2026-11-09'
provider_name: Academia
provider_slug: academia
slug: academia-ai-preferences
source_date: '2026-11-09'
source_filename: academia-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.academia.edu/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Academia\naid: academia\nurl: https://www.academia.edu/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Utilize the Services (including any AI functionality), documentation, input or Output to train, improve\n    or have trained or improved an AI model (e.g., engage in \"model scraping\")\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use bots or other automated methods to access the Services, add or download contacts or profile information\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.academia.edu\n"
source_yaml_url: https://artifacts.apis.io/academia/ai-preferences/academia-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Academia's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Academic Research
- research-papers
- Scholarly Publishing
- Higher Education
- Open Access
- academic-social-network
- Preprints
- research-discovery
---
