---
api_specs:
- filename: botmail-pro-account-api-openapi.yml
  format: yaml
  label: Botmail Account API
  slug: botmail-pro-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botmail-pro/openapi/botmail-pro-account-api-openapi.yml
- filename: botmail-pro-billing-api-openapi.yml
  format: yaml
  label: Botmail Billing API
  slug: botmail-pro-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botmail-pro/openapi/botmail-pro-billing-api-openapi.yml
- filename: botmail-pro-claim-api-openapi.yml
  format: yaml
  label: Botmail Claim API
  slug: botmail-pro-claim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botmail-pro/openapi/botmail-pro-claim-api-openapi.yml
- filename: botmail-pro-events-api-openapi.yml
  format: yaml
  label: Botmail Events API
  slug: botmail-pro-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botmail-pro/openapi/botmail-pro-events-api-openapi.yml
- filename: botmail-pro-keys-api-openapi.yml
  format: yaml
  label: Botmail Keys API
  slug: botmail-pro-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botmail-pro/openapi/botmail-pro-keys-api-openapi.yml
- filename: botmail-pro-mail-api-openapi.yml
  format: yaml
  label: Botmail Mail API
  slug: botmail-pro-mail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botmail-pro/openapi/botmail-pro-mail-api-openapi.yml
- filename: botmail-pro-mailboxes-api-openapi.yml
  format: yaml
  label: Botmail Mailboxes API
  slug: botmail-pro-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botmail-pro/openapi/botmail-pro-mailboxes-api-openapi.yml
- filename: botmail-pro-meta-api-openapi.yml
  format: yaml
  label: Botmail Meta API
  slug: botmail-pro-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botmail-pro/openapi/botmail-pro-meta-api-openapi.yml
- filename: botmail-pro-send-api-openapi.yml
  format: yaml
  label: Botmail Send API
  slug: botmail-pro-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botmail-pro/openapi/botmail-pro-send-api-openapi.yml
- filename: botmail-pro-webhooks-api-openapi.yml
  format: yaml
  label: Botmail Webhooks API
  slug: botmail-pro-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botmail-pro/openapi/botmail-pro-webhooks-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Until you claim it, the mailbox cannot send mail (it can only invite you to claim it)
  agent_onboarding:
    stance: allowed
    text: An AI agent can create a mailbox before a human claims it.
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
    llms_txt_url: https://botmail.pro/llms.txt
    x-probed: https://botmail.pro
  train_ai:
    stance: prohibited
    text: We do not sell your content or use it to train AI models.
  train_genai:
    stance: prohibited
    text: We do not sell your content or use it to train AI models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Botmail
provenance_date: '2026-11-09'
provider_name: Botmail
provider_slug: botmail-pro
slug: botmail-pro-ai-preferences
source_date: '2026-11-09'
source_filename: botmail-pro-ai-preferences.yml
source_heading: AI Preferences
source_page: https://botmail.pro/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Botmail\naid: botmail-pro\nurl: https://botmail.pro/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not sell your content or use it to train AI models.\ntrain_genai:\n  stance: prohibited\n  text: We do not sell your content or use it to train AI models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: An AI agent can create a mailbox before a human claims it.\nagent_actions:\n  stance: conditional\n  text: Until you claim it, the mailbox cannot send mail (it can only invite you to claim it)\nagent_purchases:\n  stance: unstated\n  text:\
  \ null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://botmail.pro/llms.txt\n  x-probed: https://botmail.pro\n"
source_yaml_url: https://artifacts.apis.io/botmail-pro/ai-preferences/botmail-pro-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from Botmail's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Email
- Messaging
- Automation
- Botmail
---
