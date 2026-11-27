---
api_specs:
- filename: postman.yaml
  format: yaml
  label: LeadSquared REST API
  slug: rest-api
  spec_type: Postman
  url: https://apidocs.leadsquared.com/leadsquared-run-in-postman/
- filename: leadsquared-activities-api-openapi.yml
  format: yaml
  label: LeadSquared Activities API
  slug: leadsquared-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadsquared/openapi/leadsquared-activities-api-openapi.yml
- filename: leadsquared-leads-api-openapi.yml
  format: yaml
  label: LeadSquared Leads API
  slug: leadsquared-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadsquared/openapi/leadsquared-leads-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: For any AI Enabled LeadSquared Services that you use for the duration of the Subscription term, the terms available at – https://www.leadsquared.com/ai-terms-of-service/ shall apply in addition to this LeadSquared Terms of Service.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.leadsquared.com/llms.txt
    x-probed: https://www.leadsquared.com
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
name: LeadSquared
provenance_date: '2026-11-09'
provider_name: LeadSquared
provider_slug: leadsquared
slug: leadsquared-ai-preferences
source_date: '2026-11-09'
source_filename: leadsquared-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.leadsquared.com/leadsquared-terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: LeadSquared\naid: leadsquared\nurl: https://www.leadsquared.com/leadsquared-terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: For any AI Enabled LeadSquared Services that you use for the duration of the Subscription term, the terms\n    available at – https://www.leadsquared.com/ai-terms-of-service/ shall apply in addition to this LeadSquared\n    Terms of Service.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.leadsquared.com/llms.txt\n  x-probed: https://www.leadsquared.com\n"
source_yaml_url: https://artifacts.apis.io/leadsquared/ai-preferences/leadsquared-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from LeadSquared's own page on 2026-11-09.
synthetic: false
tags:
- Marketing Automation
- CRM
- Sales Automation
- Lead Management
- Customer Engagement
- Field Force Automation
---
