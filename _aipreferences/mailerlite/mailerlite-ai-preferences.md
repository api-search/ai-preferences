---
api_specs:
- filename: mailerlite-webhook-api-openapi.yml
  format: yaml
  label: MailerLite Webhook API
  slug: mailerlite-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailerlite/openapi/mailerlite-webhook-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: When you connect an AI Agent via the MCP, you explicitly authorize that AI Agent to access, read, and potentially modify data within your MailerLite account.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: MailerLite may provide or integrate with certain artificial intelligence-powered features
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://www.mailerlite.com/llms.txt
    x-probed: https://www.mailerlite.com
  train_ai:
    stance: allowed
    text: You grant MailerLite a license to use your Inputs and Outputs to improve AI models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: MailerLite
provenance_date: '2026-11-10'
provider_name: MailerLite
provider_slug: mailerlite
slug: mailerlite-ai-preferences
source_date: '2026-11-10'
source_filename: mailerlite-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.mailerlite.com/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: MailerLite\naid: mailerlite\nurl: https://www.mailerlite.com/legal/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: You grant MailerLite a license to use your Inputs and Outputs to improve AI models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: MailerLite may provide or integrate with certain artificial intelligence-powered features\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: When you connect an AI Agent via the MCP, you explicitly authorize that AI Agent to access, read, and potentially\n\
  \    modify data within your MailerLite account.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.mailerlite.com/llms.txt\n  x-probed: https://www.mailerlite.com\n"
source_yaml_url: https://artifacts.apis.io/mailerlite/ai-preferences/mailerlite-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from MailerLite's own page on 2026-11-10.
synthetic: false
tags:
- Email Marketing
- Automation
- Newsletters
- Subscribers
- Campaigns
- Webhook
- E-Commerce
- Segmentation
- Transactional Email
- MCP
- Email
---
