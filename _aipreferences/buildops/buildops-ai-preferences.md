---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (d) scrape, data mine, reverse engineer, decompile, disassemble or seek to access the source code or non-public APIs to or unauthorized data from the Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Services include AI Features that allow Customer to generate text, images, audio, video, and other content based on user Input.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://buildops.com
  train_ai:
    stance: conditional
    text: BuildOps may use Customer Data, including Input or Output, to train its local version of the AI or machine learning models so long as Customer has not opted out of permitting BuildOps to use its Customer Data for this purpose
  train_genai:
    stance: conditional
    text: BuildOps may use Customer Data, including Input or Output, to train its local version of the AI or machine learning models so long as Customer has not opted out of permitting BuildOps to use its Customer Data for this purpose
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: BuildOps
provenance_date: '2026-11-09'
provider_name: BuildOps
provider_slug: buildops
slug: buildops-ai-preferences
source_date: '2026-11-09'
source_filename: buildops-ai-preferences.yml
source_heading: AI Preferences
source_page: https://buildops.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BuildOps\naid: buildops\nurl: https://buildops.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: BuildOps may use Customer Data, including Input or Output, to train its local version of the AI or machine\n    learning models so long as Customer has not opted out of permitting BuildOps to use its Customer Data for this\n    purpose\ntrain_genai:\n  stance: conditional\n  text: BuildOps may use Customer Data, including Input or Output, to train its local version of the AI or machine\n    learning models so long as Customer has not opted out of permitting BuildOps to use\
  \ its Customer Data for this\n    purpose\nai_use:\n  stance: allowed\n  text: The Services include AI Features that allow Customer to generate text, images, audio, video, and other content\n    based on user Input.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (d) scrape, data mine, reverse engineer, decompile, disassemble or seek to access the source code or non-public\n    APIs to or unauthorized data from the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://buildops.com\n"
source_yaml_url: https://artifacts.apis.io/buildops/ai-preferences/buildops-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from BuildOps's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Construction Software
- Field Service Management
- Contractor Management
- Commercial Services
- HVAC
- ERP Integration
- CRM
---
