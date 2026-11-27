---
api_specs:
- filename: google-cloud-assured-workloads-organizations-api-openapi.yml
  format: yaml
  label: Google Cloud Assured Workloads Cloud Assured Workloads Organizations API
  slug: google-cloud-assured-workloads-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-assured-workloads/openapi/google-cloud-assured-workloads-organizations-api-openapi.yml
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
    text: access or use the Services or any AI Agent (i) for High Risk Activities; (ii) in violation of the AUP;
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.google.com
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
name: Google Cloud Assured Workloads
provenance_date: '2026-11-09'
provider_name: Google Cloud Assured Workloads
provider_slug: google-cloud-assured-workloads
slug: google-cloud-assured-workloads-ai-preferences
source_date: '2026-11-09'
source_filename: google-cloud-assured-workloads-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cloud.google.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Google Cloud Assured Workloads\naid: google-cloud-assured-workloads\nurl: https://cloud.google.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: access or use the Services or any AI Agent (i) for High Risk Activities; (ii) in violation of the AUP;\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: null\n  x-probed: https://www.google.com\n"
source_yaml_url: https://artifacts.apis.io/google-cloud-assured-workloads/ai-preferences/google-cloud-assured-workloads-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Google Cloud Assured Workloads's own page on 2026-11-09.
synthetic: false
tags:
- Compliance
- Data Residency
- FedRAMP
- Governance
- HIPAA
- Regulatory
---
