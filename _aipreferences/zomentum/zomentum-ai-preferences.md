---
api_specs:
- filename: api-docs.zomentum.com
  format: yaml
  label: Zomentum API
  slug: zomentum-api
  spec_type: Postman
  url: https://api-docs.zomentum.com
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access the Service by automated means, such as scraping, except through our published APIs and integrations;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: AI Features generate output based on your inputs and Customer Data.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://zomentum.com
  train_ai:
    stance: conditional
    text: the development and training of AI models and agents by Zomentum or its licensees, during and after the Subscription Term
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Zomentum
provenance_date: '2026-11-10'
provider_name: Zomentum
provider_slug: zomentum
slug: zomentum-ai-preferences
source_date: '2026-11-10'
source_filename: zomentum-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.zomentum.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Zomentum\naid: zomentum\nurl: https://www.zomentum.com/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: the development and training of AI models and agents by Zomentum or its licensees, during and after the\n    Subscription Term\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: AI Features generate output based on your inputs and Customer Data.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access the Service by automated means, such as scraping, except through our published APIs\
  \ and integrations;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://zomentum.com\n"
source_yaml_url: https://artifacts.apis.io/zomentum/ai-preferences/zomentum-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Zomentum's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Enterprise
- MSP
- CRM
- Sales
- Proposals
- Payments
- Revenue Platform
- PSA Integration
---
