---
api_specs:
- filename: xbow-assessments-api-openapi.yml
  format: yaml
  label: Xbow Assessments API
  slug: xbow-assessments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xbow/openapi/xbow-assessments-api-openapi.yml
- filename: xbow-assets-api-openapi.yml
  format: yaml
  label: Xbow Assets API
  slug: xbow-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xbow/openapi/xbow-assets-api-openapi.yml
- filename: xbow-findings-api-openapi.yml
  format: yaml
  label: Xbow Findings API
  slug: xbow-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xbow/openapi/xbow-findings-api-openapi.yml
- filename: xbow-lightspeed-api-openapi.yml
  format: yaml
  label: Xbow Lightspeed API
  slug: xbow-lightspeed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xbow/openapi/xbow-lightspeed-api-openapi.yml
- filename: xbow-meta-api-openapi.yml
  format: yaml
  label: Xbow Meta API
  slug: xbow-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xbow/openapi/xbow-meta-api-openapi.yml
- filename: xbow-organizations-api-openapi.yml
  format: yaml
  label: Xbow Organizations API
  slug: xbow-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xbow/openapi/xbow-organizations-api-openapi.yml
- filename: xbow-reports-api-openapi.yml
  format: yaml
  label: Xbow Reports API
  slug: xbow-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xbow/openapi/xbow-reports-api-openapi.yml
- filename: xbow-resources-api-openapi.yml
  format: yaml
  label: Xbow Resources API
  slug: xbow-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xbow/openapi/xbow-resources-api-openapi.yml
- filename: xbow-webhooks-api-openapi.yml
  format: yaml
  label: Xbow Webhooks API
  slug: xbow-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xbow/openapi/xbow-webhooks-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: “crawls,” “scrapes,” or “spiders” any page, data, or portion of the Site (through use of manual or automated means).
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
    llms_txt_url: https://xbow.com/llms.txt
    x-probed: https://xbow.com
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
name: Xbow
provenance_date: '2026-11-10'
provider_name: Xbow
provider_slug: xbow
slug: xbow-ai-preferences
source_date: '2026-11-10'
source_filename: xbow-ai-preferences.yml
source_heading: AI Preferences
source_page: https://xbow.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Xbow\naid: xbow\nurl: https://xbow.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: “crawls,” “scrapes,” or “spiders” any page, data, or portion of the Site (through use of manual or automated\n    means).\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://xbow.com/llms.txt\n\
  \  x-probed: https://xbow.com\n"
source_yaml_url: https://artifacts.apis.io/xbow/ai-preferences/xbow-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Xbow's own page on 2026-11-10.
synthetic: false
tags:
- Security
- Penetration Testing
- Offensive Security
- Artificial Intelligence
- Vulnerability Management
- Cybersecurity
- Application Security
---
