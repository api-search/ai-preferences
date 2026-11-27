---
api_specs:
- filename: sourcepoint-gdpr-reporting-api-api-openapi.yml
  format: yaml
  label: Sourcepoint GDPR reporting API
  slug: sourcepoint-gdpr-reporting-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcepoint/openapi/sourcepoint-gdpr-reporting-api-api-openapi.yml
- filename: sourcepoint-gdpr-tcf-end-user-consent-status-api-openapi.yml
  format: yaml
  label: Sourcepoint GDPR TCF end-user consent status API
  slug: sourcepoint-gdpr-tcf-end-user-consent-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcepoint/openapi/sourcepoint-gdpr-tcf-end-user-consent-status-api-openapi.yml
- filename: sourcepoint-gdpr-tcf-vendor-list-api-openapi.yml
  format: yaml
  label: Sourcepoint GDPR TCF vendor list API
  slug: sourcepoint-gdpr-tcf-vendor-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcepoint/openapi/sourcepoint-gdpr-tcf-vendor-list-api-openapi.yml
- filename: sourcepoint-preferences-end-user-history-api-openapi.yml
  format: yaml
  label: Sourcepoint Preferences end-user history API
  slug: sourcepoint-preferences-end-user-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcepoint/openapi/sourcepoint-preferences-end-user-history-api-openapi.yml
- filename: sourcepoint-u-s-multi-state-privacy-end-user-consent-status-api-openapi.yml
  format: yaml
  label: Sourcepoint U.S. Multi-State Privacy end-user consent status API
  slug: sourcepoint-u-s-multi-state-privacy-end-user-consent-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcepoint/openapi/sourcepoint-u-s-multi-state-privacy-end-user-consent-status-api-openapi.yml
- filename: sourcepoint-u-s-multi-state-privacy-reporting-api-api-openapi.yml
  format: yaml
  label: Sourcepoint U.S. Multi-State Privacy reporting API
  slug: sourcepoint-u-s-multi-state-privacy-reporting-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcepoint/openapi/sourcepoint-u-s-multi-state-privacy-reporting-api-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (d) use of any data mining, robots or similar data gathering or extraction methods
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
    x-probed: https://www.sourcepoint.com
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
name: Sourcepoint
provenance_date: '2026-11-10'
provider_name: Sourcepoint
provider_slug: sourcepoint
slug: sourcepoint-ai-preferences
source_date: '2026-11-10'
source_filename: sourcepoint-ai-preferences.yml
source_heading: AI Preferences
source_page: https://sourcepoint.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sourcepoint\naid: sourcepoint\nurl: https://sourcepoint.com/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (d) use of any data mining, robots or similar data gathering or extraction methods\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.sourcepoint.com\n"
source_yaml_url: https://artifacts.apis.io/sourcepoint/ai-preferences/sourcepoint-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Sourcepoint's own page on 2026-11-10.
synthetic: false
tags:
- Privacy
- Consent Management
- Consent Management Platform
- CMP
- GDPR
- CCPA
- LGPD
- IAB TCF
- IAB GPP
- USNAT
- DSAR
- Adblock Recovery
- Compliance Monitoring
- Publisher Technology
- AdTech
- MarTech
- Privacy Engineering
- CTV
- OTT
- Mobile SDK
- Web SDK
---
