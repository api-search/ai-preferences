---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Anything an Agent does under Customer’s account is treated as if the Authorized User did it, and Customer is responsible for it.
  agent_onboarding:
    stance: conditional
    text: Authorized Users may access the Service through software that acts on their behalf, including AI assistants and automated agents (“Agents”), as long as the Agent uses that Authorized User’s own credentials.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Customer may use Baselayer Data through a Supported Integration solely for Customer’s permitted internal business purposes under this Agreement.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://baselayer.com
  train_ai:
    stance: prohibited
    text: Baselayer does not authorize any Approved Platform to use Baselayer Data to train AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Baselayer
provenance_date: '2026-11-09'
provider_name: Baselayer
provider_slug: baselayer
slug: baselayer-ai-preferences
source_date: '2026-11-09'
source_filename: baselayer-ai-preferences.yml
source_heading: AI Preferences
source_page: https://baselayer.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Baselayer\naid: baselayer\nurl: https://baselayer.com/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Baselayer does not authorize any Approved Platform to use Baselayer Data to train AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Customer may use Baselayer Data through a Supported Integration solely for Customer’s permitted internal\n    business purposes under this Agreement.\nagent_onboarding:\n  stance: conditional\n  text: Authorized Users may access the Service through software that acts on their behalf, including\
  \ AI assistants\n    and automated agents (“Agents”), as long as the Agent uses that Authorized User’s own credentials.\nagent_actions:\n  stance: conditional\n  text: Anything an Agent does under Customer’s account is treated as if the Authorized User did it, and Customer\n    is responsible for it.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://baselayer.com\n"
source_yaml_url: https://artifacts.apis.io/baselayer/ai-preferences/baselayer-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from Baselayer's own page on 2026-11-09.
synthetic: false
tags:
- Business
- Identity Verification
- Risk Management
- Fintech
---
