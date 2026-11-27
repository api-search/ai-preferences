---
api_specs:
- filename: pulselake-co-openapi-generated.yml
  format: yaml
  label: pulselake-co API
  slug: pulselake-co-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulselake-co/openapi/_ae-authored/pulselake-co-openapi-generated.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: access the Services by automated means other than the APIs, connectors and tools we provide for that purpose
  agent_onboarding:
    stance: prohibited
    text: You may not create accounts by automated means
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: AI Features use models run by us or by Third-Party Services.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.pulselake.co/llms.txt
    x-probed: https://pulselake.co
  train_ai:
    stance: conditional
    text: use it for any lawful purpose, including to operate, secure, benchmark and improve the Services, as long as it does not identify you, any Authorized User, or any Respondent or Participant.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: pulselake-co
provenance_date: '2026-11-10'
provider_name: pulselake-co
provider_slug: pulselake-co
slug: pulselake-co-ai-preferences
source_date: '2026-11-10'
source_filename: pulselake-co-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.pulselake.co/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: pulselake-co\naid: pulselake-co\nurl: https://www.pulselake.co/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: use it for any lawful purpose, including to operate, secure, benchmark and improve the Services, as long\n    as it does not identify you, any Authorized User, or any Respondent or Participant.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: AI Features use models run by us or by Third-Party Services.\nagent_onboarding:\n  stance: prohibited\n  text: You may not create accounts by automated means\nagent_actions:\n  stance: conditional\n\
  \  text: access the Services by automated means other than the APIs, connectors and tools we provide for that purpose\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.pulselake.co/llms.txt\n  x-probed: https://pulselake.co\n"
source_yaml_url: https://artifacts.apis.io/pulselake-co/ai-preferences/pulselake-co-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from pulselake-co's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Market Research
- Insights
- Analytics
- Platform
---
