---
api_specs:
- filename: lawpay-openapi-generated.yml
  format: yaml
  label: LawPay API
  slug: lawpay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lawpay/openapi/_ae-authored/lawpay-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, or other automated device, process, or means to access, retrieve, scan, scrape, index the Platform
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
    llms_txt_url: https://www.lawpay.com/llms.txt
    x-probed: https://www.lawpay.com
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: LawPay
provenance_date: '2026-11-09'
provider_name: LawPay
provider_slug: lawpay
slug: lawpay-ai-preferences
source_date: '2026-11-09'
source_filename: lawpay-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.8am.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: LawPay\naid: lawpay\nurl: https://www.8am.com/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, or other automated device, process, or means to access, retrieve, scan, scrape, index\n    the Platform\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://www.lawpay.com/llms.txt\n  x-probed: https://www.lawpay.com\n"
source_yaml_url: https://artifacts.apis.io/lawpay/ai-preferences/lawpay-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from LawPay's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Payments
- Legal Tech
- Fintech
- Software-as-a-Service
---
