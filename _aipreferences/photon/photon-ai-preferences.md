---
api_specs:
- filename: photon-agent-discovery-api-openapi.yml
  format: yaml
  label: Photon Agent discovery API
  slug: photon-agent-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photon/openapi/photon-agent-discovery-api-openapi.yml
- filename: photon-newsletter-api-openapi.yml
  format: yaml
  label: Photon Newsletter API
  slug: photon-newsletter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photon/openapi/photon-newsletter-api-openapi.yml
- filename: photon-onboarding-api-openapi.yml
  format: yaml
  label: Photon Onboarding API
  slug: photon-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photon/openapi/photon-onboarding-api-openapi.yml
- filename: photon-graph-ql-api-openapi.yml
  format: yaml
  label: Photon Graph QL API
  slug: photon-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photon/openapi/photon-graph-ql-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any automated software, devices, or other processes to “scrape,” extract, or download content or data from the Photon Technology (other than Customer Data) without the prior written consent of Photon;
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
    content_signals: true
    llms_txt_url: https://photonhealth.com/llms.txt
    x-probed: https://photonhealth.com
  train_ai:
    stance: prohibited
    text: Customer shall not, and shall ensure that no Users, aggregate, share, disclose, or distribute any Third-Party Content, including but not limited to, use for any AI training, machine learning or content generation purposes.
  train_genai:
    stance: prohibited
    text: Customer shall not, and shall ensure that no Users, aggregate, share, disclose, or distribute any Third-Party Content, including but not limited to, use for any AI training, machine learning or content generation purposes.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Photon
provenance_date: '2026-11-10'
provider_name: Photon Health
provider_slug: photon
slug: photon-ai-preferences
source_date: '2026-11-10'
source_filename: photon-ai-preferences.yml
source_heading: AI Preferences
source_page: https://photonhealth.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Photon\naid: photon\nurl: https://photonhealth.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Customer shall not, and shall ensure that no Users, aggregate, share, disclose, or distribute any Third-Party\n    Content, including but not limited to, use for any AI training, machine learning or content generation purposes.\ntrain_genai:\n  stance: prohibited\n  text: Customer shall not, and shall ensure that no Users, aggregate, share, disclose, or distribute any Third-Party\n    Content, including but not limited to, use for any AI training, machine learning or content generation\
  \ purposes.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any automated software, devices, or other processes to “scrape,” extract, or download content or data\n    from the Photon Technology (other than Customer Data) without the prior written consent of Photon;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://photonhealth.com/llms.txt\n  x-probed: https://photonhealth.com\n"
source_yaml_url: https://artifacts.apis.io/photon/ai-preferences/photon-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Photon's own page on 2026-11-10.
synthetic: false
tags:
- Healthcare
- United States
- e-Prescribing
- Pharmacy
- Prescription Routing
- GraphQL
- Clinical API
- Digital Health
- Benefit Check
- OAuth
- Authentication
---
