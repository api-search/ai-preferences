---
api_specs:
- filename: anymailfinder-com-account-api-openapi.yml
  format: yaml
  label: Anymail Finder Account API
  slug: anymailfinder-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anymailfinder-com/openapi/anymailfinder-com-account-api-openapi.yml
- filename: anymailfinder-com-bulk-api-openapi.yml
  format: yaml
  label: Anymail Finder Bulk API
  slug: anymailfinder-com-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anymailfinder-com/openapi/anymailfinder-com-bulk-api-openapi.yml
- filename: anymailfinder-com-domain-api-openapi.yml
  format: yaml
  label: Anymail Finder Domain API
  slug: anymailfinder-com-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anymailfinder-com/openapi/anymailfinder-com-domain-api-openapi.yml
- filename: anymailfinder-com-find-email-api-openapi.yml
  format: yaml
  label: Anymail Finder Find Email API
  slug: anymailfinder-com-find-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anymailfinder-com/openapi/anymailfinder-com-find-email-api-openapi.yml
- filename: anymailfinder-com-geo-lead-api-openapi.yml
  format: yaml
  label: Anymail Finder Geo Lead API
  slug: anymailfinder-com-geo-lead-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anymailfinder-com/openapi/anymailfinder-com-geo-lead-api-openapi.yml
- filename: anymailfinder-com-report-api-openapi.yml
  format: yaml
  label: Anymail Finder Report API
  slug: anymailfinder-com-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anymailfinder-com/openapi/anymailfinder-com-report-api-openapi.yml
- filename: anymailfinder-com-verify-email-api-openapi.yml
  format: yaml
  label: Anymail Finder Verify Email API
  slug: anymailfinder-com-verify-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anymailfinder-com/openapi/anymailfinder-com-verify-email-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: through a third party application, integration or software agent that the Customer has authorised to act on its behalf using the Customer's own account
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
    llms_txt_url: https://anymailfinder.com/llms.txt
    x-probed: https://anymailfinder.com
  train_ai:
    stance: prohibited
    text: The Customer shall not conduct, facilitate, authorise or permit any text or data mining or web scraping in relation to the Services.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Anymail Finder
provenance_date: '2026-11-09'
provider_name: Anymail Finder
provider_slug: anymailfinder-com
slug: anymailfinder-com-ai-preferences
source_date: '2026-11-09'
source_filename: anymailfinder-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://anymailfinder.com/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Anymail Finder\naid: anymailfinder-com\nurl: https://anymailfinder.com/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: The Customer shall not conduct, facilitate, authorise or permit any text or data mining or web scraping\n    in relation to the Services.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: through a third party application, integration or software agent that the Customer has authorised to act\n    on its behalf\
  \ using the Customer's own account\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://anymailfinder.com/llms.txt\n  x-probed: https://anymailfinder.com\n"
source_yaml_url: https://artifacts.apis.io/anymailfinder-com/ai-preferences/anymailfinder-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Anymail Finder's own page on 2026-11-09.
synthetic: false
tags:
- Email Finder
- B2B
- Lead Generation
- Verification
---
