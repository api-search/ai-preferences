---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use scrapers, crawlers, or other automated means to collect content from the Website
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
    x-probed: https://violetlabs.com
  train_ai:
    stance: prohibited
    text: Use content from the Website to develop, train, or improve any artificial intelligence or machine learning model
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Violetlabs
provenance_date: '2026-11-10'
provider_name: Violetlabs
provider_slug: violetlabs
slug: violetlabs-ai-preferences
source_date: '2026-11-10'
source_filename: violetlabs-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.violetlabs.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Violetlabs\naid: violetlabs\nurl: https://www.violetlabs.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use content from the Website to develop, train, or improve any artificial intelligence or machine learning\n    model\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use scrapers, crawlers, or other automated means to collect content from the Website\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://violetlabs.com\n"
source_yaml_url: https://artifacts.apis.io/violetlabs/ai-preferences/violetlabs-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Violetlabs's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Hardware
- Engineering
- Manufacturing
- PLM
- ERP
- Data Integration
- Requirements Management
- Aerospace
- Defense
- MCP
- Systems Engineering
---
