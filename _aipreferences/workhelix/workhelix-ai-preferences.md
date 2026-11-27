---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: the Services may not be accessed for purposes of monitoring their availability, performance or functionality, or for any other benchmarking or competitive purposes.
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
    x-probed: https://workhelix.com
  train_ai:
    stance: conditional
    text: No Customer Data, except for aggregated and anonymized Customer Data, will be used to develop, train, or enhance artificial intelligence or machine learning models that are part of Provider’s products and services.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Workhelix
provenance_date: '2026-11-10'
provider_name: Workhelix
provider_slug: workhelix
slug: workhelix-ai-preferences
source_date: '2026-11-10'
source_filename: workhelix-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.workhelix.com/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Workhelix\naid: workhelix\nurl: https://www.workhelix.com/legal/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: No Customer Data, except for aggregated and anonymized Customer Data, will be used to develop, train, or\n    enhance artificial intelligence or machine learning models that are part of Provider’s products and services.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: the Services may not be accessed for purposes of monitoring\
  \ their availability, performance or functionality,\n    or for any other benchmarking or competitive purposes.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://workhelix.com\n"
source_yaml_url: https://artifacts.apis.io/workhelix/ai-preferences/workhelix-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Workhelix's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Workforce Analytics
- AI ROI
- Enterprise Software
- Productivity
- Task Analysis
---
