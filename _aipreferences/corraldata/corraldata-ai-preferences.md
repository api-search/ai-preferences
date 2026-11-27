---
api_specs:
- filename: corraldata-openapi-generated.yml
  format: yaml
  label: CorralData API
  slug: corraldata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corraldata/openapi/_ae-authored/corraldata-openapi-generated.yml
- filename: corraldata-kb-api-openapi.yml
  format: yaml
  label: CorralData Kb API
  slug: corraldata-kb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corraldata/openapi/corraldata-kb-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Access the Service with bots, crawlers, scrapers or scripts unless we have authorized it in writing or the Service supports it (for example, our published APIs).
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
    llms_txt_url: https://corraldata.com/llms.txt
    x-probed: https://corraldata.com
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
name: CorralData
provenance_date: '2026-11-09'
provider_name: CorralData
provider_slug: corraldata
slug: corraldata-ai-preferences
source_date: '2026-11-09'
source_filename: corraldata-ai-preferences.yml
source_heading: AI Preferences
source_page: https://corraldata.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CorralData\naid: corraldata\nurl: https://corraldata.com/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Access the Service with bots, crawlers, scrapers or scripts unless we have authorized it in writing or the\n    Service supports it (for example, our published APIs).\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: https://corraldata.com/llms.txt\n  x-probed: https://corraldata.com\n"
source_yaml_url: https://artifacts.apis.io/corraldata/ai-preferences/corraldata-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from CorralData's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Data
- Analytics
- Healthcare
- Artificial Intelligence
- Platform
---
