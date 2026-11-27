---
api_specs:
- filename: ovh-cloud-cloud-api-openapi.yml
  format: yaml
  label: OVH Cloud API
  slug: ovh-cloud-cloud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ovh-cloud/openapi/ovh-cloud-cloud-api-openapi.yml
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://us.ovhcloud.com
  train_ai:
    stance: prohibited
    text: Customer hereby grants to OVHcloud a royalty-free, fully paid up, worldwide, sublicensable, non-transferable (except as set forth in Section 19(j)) right and license to copy, display, distribute, modify and otherwise use the Content Data, solely as necessary to provide the OVHcloud Services to Customer.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: OVH Cloud
provenance_date: '2026-11-10'
provider_name: OVH Cloud
provider_slug: ovh-cloud
slug: ovh-cloud-ai-preferences
source_date: '2026-11-10'
source_filename: ovh-cloud-ai-preferences.yml
source_heading: AI Preferences
source_page: https://us.ovhcloud.com/legal/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: OVH Cloud\naid: ovh-cloud\nurl: https://us.ovhcloud.com/legal/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: Customer hereby grants to OVHcloud a royalty-free, fully paid up, worldwide, sublicensable, non-transferable\n    (except as set forth in Section 19(j)) right and license to copy, display, distribute, modify and otherwise\n    use the Content Data, solely as necessary to provide the OVHcloud Services to Customer.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n\
  \  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://us.ovhcloud.com\n"
source_yaml_url: https://artifacts.apis.io/ovh-cloud/ai-preferences/ovh-cloud-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from OVH Cloud's own page on 2026-11-10.
synthetic: false
tags:
- Cloud
- Compute
- Servers
- Hosting
---
