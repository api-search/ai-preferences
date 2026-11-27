---
api_specs:
- filename: evaboot-com-account-api-openapi.yml
  format: yaml
  label: Evaboot Account API
  slug: evaboot-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evaboot-com/openapi/evaboot-com-account-api-openapi.yml
- filename: evaboot-com-email-finder-api-openapi.yml
  format: yaml
  label: Evaboot Email Finder API
  slug: evaboot-com-email-finder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evaboot-com/openapi/evaboot-com-email-finder-api-openapi.yml
- filename: evaboot-com-email-verifier-api-openapi.yml
  format: yaml
  label: Evaboot Email Verifier API
  slug: evaboot-com-email-verifier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evaboot-com/openapi/evaboot-com-email-verifier-api-openapi.yml
- filename: evaboot-com-linkedin-extraction-api-openapi.yml
  format: yaml
  label: Evaboot LinkedIn Extraction API
  slug: evaboot-com-linkedin-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evaboot-com/openapi/evaboot-com-linkedin-extraction-api-openapi.yml
- filename: evaboot-com-search-builder-api-openapi.yml
  format: yaml
  label: Evaboot Search Builder API
  slug: evaboot-com-search-builder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evaboot-com/openapi/evaboot-com-search-builder-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Using any technology to copy or use the Services or the Data for any other purpose than that authorised by Nademode OÜ;
  agent_onboarding:
    stance: prohibited
    text: The Customer must be a human. Accounts registered by "bots" or other automated methods are not permitted.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://evaboot.com/llms.txt
    x-probed: https://evaboot.com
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
name: Evaboot
provenance_date: '2026-11-09'
provider_name: Evaboot
provider_slug: evaboot-com
slug: evaboot-com-ai-preferences
source_date: '2026-11-09'
source_filename: evaboot-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://evaboot.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Evaboot\naid: evaboot-com\nurl: https://evaboot.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: The Customer must be a human. Accounts registered by \"bots\" or other automated methods are not permitted.\nagent_actions:\n  stance: conditional\n  text: Using any technology to copy or use the Services or the Data for any other purpose than that authorised\n    by Nademode OÜ;\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://evaboot.com/llms.txt\n  x-probed: https://evaboot.com\n"
source_yaml_url: https://artifacts.apis.io/evaboot-com/ai-preferences/evaboot-com-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Evaboot's own page on 2026-11-09.
synthetic: false
tags:
- Lead Generation
- Sales
- Data Cleaning
- Email Verification
- Chrome Extension
---
