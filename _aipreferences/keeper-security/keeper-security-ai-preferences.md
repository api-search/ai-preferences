---
api_specs:
- filename: keeper-security-bi-api-api-openapi.yml
  format: yaml
  label: Keeper Security Bi API
  slug: keeper-security-bi-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keeper-security/openapi/keeper-security-bi-api-api-openapi.yml
- filename: keeper-security-health-api-openapi.yml
  format: yaml
  label: Keeper Security Health API
  slug: keeper-security-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keeper-security/openapi/keeper-security-health-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Unauthorized access, scraping or automated data collection is prohibited.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: neither party shall make any Confidential Information received hereunder available to any artificial intelligence tools (including generative AI or large language models), except solely for the receiving party's internal use
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.keepersecurity.com/llms.txt
    x-probed: https://www.keepersecurity.com
  train_ai:
    stance: conditional
    text: except solely for the receiving party's internal use in a secure, access-controlled environment that does not result in AI model training
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Keeper Security
provenance_date: '2026-11-09'
provider_name: Keeper Security
provider_slug: keeper-security
slug: keeper-security-ai-preferences
source_date: '2026-11-09'
source_filename: keeper-security-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.keepersecurity.com/legal/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Keeper Security\naid: keeper-security\nurl: https://www.keepersecurity.com/legal/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: except solely for the receiving party's internal use in a secure, access-controlled environment that does\n    not result in AI model training\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: neither party shall make any Confidential Information received hereunder available to any artificial intelligence\n    tools (including generative AI or large language models), except solely for the\
  \ receiving party's internal use\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Unauthorized access, scraping or automated data collection is prohibited.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.keepersecurity.com/llms.txt\n  x-probed: https://www.keepersecurity.com\n"
source_yaml_url: https://artifacts.apis.io/keeper-security/ai-preferences/keeper-security-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Keeper Security's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Cybersecurity
- Secrets Management
- Password Manager
- Privileged Access Management
- Zero Knowledge
- Security
- SDK
---
