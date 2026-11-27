---
api_specs:
- filename: moonbounce-batch-processing-api-openapi.yml
  format: yaml
  label: Moonbounce Batch Processing API
  slug: moonbounce-batch-processing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moonbounce/openapi/moonbounce-batch-processing-api-openapi.yml
- filename: moonbounce-create-jobs-api-openapi.yml
  format: yaml
  label: Moonbounce Create Jobs API
  slug: moonbounce-create-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moonbounce/openapi/moonbounce-create-jobs-api-openapi.yml
- filename: moonbounce-get-jobs-api-openapi.yml
  format: yaml
  label: Moonbounce Get Jobs API
  slug: moonbounce-get-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moonbounce/openapi/moonbounce-get-jobs-api-openapi.yml
- filename: moonbounce-labels-api-openapi.yml
  format: yaml
  label: Moonbounce Labels API
  slug: moonbounce-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moonbounce/openapi/moonbounce-labels-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: “crawls,” “scrapes,” or “spiders” any page, data, or portion of or relating to the Website or Content (through use of manual or automated means);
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
    x-probed: https://moonbounce.io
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
name: Moonbounce
provenance_date: '2026-11-10'
provider_name: Moonbounce
provider_slug: moonbounce
slug: moonbounce-ai-preferences
source_date: '2026-11-10'
source_filename: moonbounce-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.moonbounce.ai/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Moonbounce\naid: moonbounce\nurl: https://www.moonbounce.ai/legal/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: “crawls,” “scrapes,” or “spiders” any page, data, or portion of or relating to the Website or Content (through\n    use of manual or automated means);\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: null\n  x-probed: https://moonbounce.io\n"
source_yaml_url: https://artifacts.apis.io/moonbounce/ai-preferences/moonbounce-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Moonbounce's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Content Moderation
- Trust and Safety
- AI Governance
- Policy Enforcement
- Content Evaluation
---
