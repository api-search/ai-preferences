---
api_specs:
- filename: alterauth-com-openapi-generated.yml
  format: yaml
  label: Alter API
  slug: alterauth-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alterauth-com/openapi/_ae-authored/alterauth-com-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Automated and high-volume access must use the official SDKs/CLI or documented APIs and respect published limits.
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
    x-probed: https://alterauth.com
  train_ai:
    stance: prohibited
    text: Alter will not use Customer Data, Credentials, the contents of Connected Accounts, or the inputs or outputs of your Customer Application or Agents to train, fine-tune, or otherwise develop any machine-learning or artificial-intelligence model.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Alter
provenance_date: '2026-11-09'
provider_name: Alter
provider_slug: alterauth-com
slug: alterauth-com-ai-preferences
source_date: '2026-11-09'
source_filename: alterauth-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://alterauth.com/legal/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Alter\naid: alterauth-com\nurl: https://alterauth.com/legal/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Alter will not use Customer Data, Credentials, the contents of Connected Accounts, or the inputs or outputs\n    of your Customer Application or Agents to train, fine-tune, or otherwise develop any machine-learning or artificial-intelligence\n    model.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Automated and high-volume\
  \ access must use the official SDKs/CLI or documented APIs and respect published\n    limits.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://alterauth.com\n"
source_yaml_url: https://artifacts.apis.io/alterauth-com/ai-preferences/alterauth-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Alter's own page on 2026-11-09.
synthetic: false
tags:
- Security
- Artificial Intelligence
- Privileged Access Management
- Identity and Access Management
- Privileged
---
