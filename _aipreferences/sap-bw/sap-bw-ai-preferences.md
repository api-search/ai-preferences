---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any automated data gathering or extraction methods or similar or related technologies designed to scrape or extract data from SAP Websites
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: Cache, store or redistribute SAP Websites, SAP Materials and/or User Content or make them available to any third party, including any data broker or AI provider.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.sap.com/llms.txt
    x-probed: https://www.sap.com
  train_ai:
    stance: prohibited
    text: including, but not limited, for text and data mining purposes or artificial intelligence training, improvement or evaluation, and/or commercial data aggregation and/or competitive analysis.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: SAP BW
provenance_date: '2026-11-10'
provider_name: SAP BW
provider_slug: sap-bw
slug: sap-bw-ai-preferences
source_date: '2026-11-10'
source_filename: sap-bw-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.sap.com/about/legal/terms-of-use.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SAP BW\naid: sap-bw\nurl: https://www.sap.com/about/legal/terms-of-use.html\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: including, but not limited, for text and data mining purposes or artificial intelligence training, improvement\n    or evaluation, and/or commercial data aggregation and/or competitive analysis.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: Cache, store or redistribute SAP Websites, SAP Materials and/or User Content or make them available to any\n    third party, including any data broker or AI provider.\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any automated data gathering or extraction methods or similar or related technologies designed to scrape\n    or extract data from SAP Websites\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.sap.com/llms.txt\n  x-probed: https://www.sap.com\n"
source_yaml_url: https://artifacts.apis.io/sap-bw/ai-preferences/sap-bw-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from SAP BW's own page on 2026-11-10.
synthetic: false
tags:
- Business Intelligence
- Data Warehousing
- Enterprise
- ETL
- SAP
---
