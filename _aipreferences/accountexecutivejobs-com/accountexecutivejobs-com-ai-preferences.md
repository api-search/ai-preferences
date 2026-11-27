---
api_specs:
- filename: accountexecutivejobs-com-jobs-api-openapi.yml
  format: yaml
  label: AccountExecutiveJobs.com Jobs API
  slug: accountexecutivejobs-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountexecutivejobs-com/openapi/accountexecutivejobs-com-jobs-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: The app can act only within the permissions of the connected Account Executive Jobs account.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Applications submitted through an AI assistant are limited to three new applications per hour per account, and the assistant must not be used to apply to jobs in bulk.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://accountexecutivejobs.com/llms.txt
    x-probed: https://accountexecutivejobs.com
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
name: AccountExecutiveJobs.com
provenance_date: '2026-11-09'
provider_name: AccountExecutiveJobs.com
provider_slug: accountexecutivejobs-com
slug: accountexecutivejobs-com-ai-preferences
source_date: '2026-11-09'
source_filename: accountexecutivejobs-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://accountexecutivejobs.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AccountExecutiveJobs.com\naid: accountexecutivejobs-com\nurl: https://accountexecutivejobs.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Applications submitted through an AI assistant are limited to three new applications per hour per account,\n    and the assistant must not be used to apply to jobs in bulk.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: The app can act only within the permissions of the connected Account Executive\
  \ Jobs account.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://accountexecutivejobs.com/llms.txt\n  x-probed: https://accountexecutivejobs.com\n"
source_yaml_url: https://artifacts.apis.io/accountexecutivejobs-com/ai-preferences/accountexecutivejobs-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from AccountExecutiveJobs.com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Job Board
- Sales
- Hiring
- Software-as-a-Service
- B2B
---
