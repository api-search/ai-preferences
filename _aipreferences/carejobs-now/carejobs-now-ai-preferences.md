---
api_specs:
- filename: carejobs-now-pay-api-openapi.yml
  format: yaml
  label: CareJobs.Now Pay API
  slug: carejobs-now-pay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carejobs-now/openapi/carejobs-now-pay-api-openapi.yml
- filename: carejobs-now-roles-api-openapi.yml
  format: yaml
  label: CareJobs.Now Roles API
  slug: carejobs-now-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carejobs-now/openapi/carejobs-now-roles-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any automated means, such as bots, scrapers, or crawlers, to access or collect data from the Service, except as expressly permitted by us or by applicable law
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Service may be operated, curated, or generated, in whole or in part, using automated and AI-assisted tools.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://carejobs.now/llms.txt
    x-probed: https://carejobs.now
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
name: CareJobs.Now
provenance_date: '2026-11-09'
provider_name: CareJobs.Now
provider_slug: carejobs-now
slug: carejobs-now-ai-preferences
source_date: '2026-11-09'
source_filename: carejobs-now-ai-preferences.yml
source_heading: AI Preferences
source_page: https://carejobs.now/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CareJobs.Now\naid: carejobs-now\nurl: https://carejobs.now/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Service may be operated, curated, or generated, in whole or in part, using automated and AI-assisted\n    tools.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any automated means, such as bots, scrapers, or crawlers, to access or collect data from the Service,\n    except as expressly permitted by us or by applicable law\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://carejobs.now/llms.txt\n  x-probed: https://carejobs.now\n"
source_yaml_url: https://artifacts.apis.io/carejobs-now/ai-preferences/carejobs-now-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from CareJobs.Now's own page on 2026-11-09.
synthetic: false
tags:
- Healthcare
- Job
- Data
- Transparency
- US
---
