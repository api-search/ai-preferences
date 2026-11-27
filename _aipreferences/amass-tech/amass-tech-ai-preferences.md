---
api_specs:
- filename: amass-tech-cores-biomedcore-api-openapi.yml
  format: yaml
  label: Amass Cores/biomedcore API
  slug: amass-tech-cores-biomedcore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amass-tech/openapi/amass-tech-cores-biomedcore-api-openapi.yml
- filename: amass-tech-cores-drugcore-api-openapi.yml
  format: yaml
  label: Amass Cores/drugcore API
  slug: amass-tech-cores-drugcore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amass-tech/openapi/amass-tech-cores-drugcore-api-openapi.yml
- filename: amass-tech-cores-genecore-api-openapi.yml
  format: yaml
  label: Amass Cores/genecore API
  slug: amass-tech-cores-genecore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amass-tech/openapi/amass-tech-cores-genecore-api-openapi.yml
- filename: amass-tech-cores-patentcore-api-openapi.yml
  format: yaml
  label: Amass Cores/patentcore API
  slug: amass-tech-cores-patentcore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amass-tech/openapi/amass-tech-cores-patentcore-api-openapi.yml
- filename: amass-tech-cores-regulatorycore-api-openapi.yml
  format: yaml
  label: Amass Cores/regulatorycore API
  slug: amass-tech-cores-regulatorycore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amass-tech/openapi/amass-tech-cores-regulatorycore-api-openapi.yml
- filename: amass-tech-cores-trialcore-api-openapi.yml
  format: yaml
  label: Amass Cores/trialcore API
  slug: amass-tech-cores-trialcore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amass-tech/openapi/amass-tech-cores-trialcore-api-openapi.yml
- filename: amass-tech-credits-api-openapi.yml
  format: yaml
  label: Amass Credits API
  slug: amass-tech-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amass-tech/openapi/amass-tech-credits-api-openapi.yml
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
    llms_txt_url: https://amass.tech/llms.txt
    x-probed: https://amass.tech
  train_ai:
    stance: prohibited
    text: use the Services to build or train a competing product or service;
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Amass
provenance_date: '2026-11-09'
provider_name: Amass
provider_slug: amass-tech
slug: amass-tech-ai-preferences
source_date: '2026-11-09'
source_filename: amass-tech-ai-preferences.yml
source_heading: AI Preferences
source_page: https://amass.tech/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amass\naid: amass-tech\nurl: https://amass.tech/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use the Services to build or train a competing product or service;\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://amass.tech/llms.txt\n  x-probed: https://amass.tech\n"
source_yaml_url: https://artifacts.apis.io/amass-tech/ai-preferences/amass-tech-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Amass's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Life Sciences
- Data Intelligence
- MCP
---
