---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: interfere with, disrupt, or attempt to gain unauthorized access to the Interface or its underlying infrastructure, including through denial-of-service attacks, malware, scraping, or circumvention of security or access-control measures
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://compoundlabs.xyz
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
name: Compound Finance
provenance_date: '2026-11-09'
provider_name: Compound Finance
provider_slug: compound-finance
slug: compound-finance-ai-preferences
source_date: '2026-11-09'
source_filename: compound-finance-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.compound.xyz/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Compound Finance\naid: compound-finance\nurl: https://www.compound.xyz/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: interfere with, disrupt, or attempt to gain unauthorized access to the Interface or its underlying infrastructure,\n    including through denial-of-service attacks, malware, scraping, or circumvention of security or access-control\n    measures\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://compoundlabs.xyz\n"
source_yaml_url: https://artifacts.apis.io/compound-finance/ai-preferences/compound-finance-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Compound Finance's own page on 2026-11-09.
synthetic: false
tags:
- DeFi
- Finance
- Lending
- Cryptocurrency
- Blockchain
---
