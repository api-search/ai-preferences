---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: using software, automated agents, or scripts to create multiple Accounts, to generate automated searches or requests, or to scrape or mine data from the Services.
  agent_onboarding:
    stance: prohibited
    text: use bots, scripts, or other automated means to register Accounts or to access the Services;
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Vizcom processes them only as needed to provide the Services to you (for example, generating and storing your Designs).
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://vizcom.com
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: conditional
    text: Vizcom may use your User Content and Designs to develop, train, fine-tune, and evaluate its AI models and features.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Vizcom
provenance_date: '2026-11-10'
provider_name: Vizcom
provider_slug: vizcom
slug: vizcom-ai-preferences
source_date: '2026-11-10'
source_filename: vizcom-ai-preferences.yml
source_heading: AI Preferences
source_page: https://vizcom.com/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Vizcom\naid: vizcom\nurl: https://vizcom.com/legal/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: conditional\n  text: Vizcom may use your User Content and Designs to develop, train, fine-tune, and evaluate its AI models and\n    features.\nai_use:\n  stance: allowed\n  text: Vizcom processes them only as needed to provide the Services to you (for example, generating and storing\n    your Designs).\nagent_onboarding:\n  stance: prohibited\n  text: use bots, scripts, or other automated means to register Accounts or to access the Services;\n\
  agent_actions:\n  stance: prohibited\n  text: using software, automated agents, or scripts to create multiple Accounts, to generate automated searches\n    or requests, or to scrape or mine data from the Services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://vizcom.com\n"
source_yaml_url: https://artifacts.apis.io/vizcom/ai-preferences/vizcom-ai-preferences.yml
stated_fields:
- train_genai
- ai_use
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from Vizcom's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Business Applications
- Design
- Generative AI
- 3D Rendering
- Product Design
- Industrial Design
- Creative Tools
---
