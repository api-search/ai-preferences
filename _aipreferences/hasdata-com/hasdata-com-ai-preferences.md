---
api_specs:
- filename: hasdata-com-amazon-openapi-generated.yml
  format: yaml
  label: hasdata-com amazon API
  slug: amazon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hasdata-com/openapi/_ae-authored/hasdata-com-amazon-openapi-generated.yml
- filename: hasdata-com-core-openapi-generated.yml
  format: yaml
  label: hasdata-com core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hasdata-com/openapi/_ae-authored/hasdata-com-core-openapi-generated.yml
- filename: hasdata-com-tiktok-openapi-generated.yml
  format: yaml
  label: hasdata-com tiktok API
  slug: tiktok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hasdata-com/openapi/_ae-authored/hasdata-com-tiktok-openapi-generated.yml
- filename: hasdata-com-walmart-openapi-generated.yml
  format: yaml
  label: hasdata-com walmart API
  slug: walmart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hasdata-com/openapi/_ae-authored/hasdata-com-walmart-openapi-generated.yml
- filename: hasdata-com-yelp-openapi-generated.yml
  format: yaml
  label: hasdata-com yelp API
  slug: yelp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hasdata-com/openapi/_ae-authored/hasdata-com-yelp-openapi-generated.yml
- filename: hasdata-com-youtube-openapi-generated.yml
  format: yaml
  label: hasdata-com youtube API
  slug: youtube-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hasdata-com/openapi/_ae-authored/hasdata-com-youtube-openapi-generated.yml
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
    llms_txt_url: https://hasdata.com/llms.txt
    x-probed: https://hasdata.com
  train_ai:
    stance: conditional
    text: To train, develop, or improve artificial intelligence or machine learning models in violation of applicable law, including but not limited to requirements under the EU AI Act;
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: hasdata-com
provenance_date: '2026-11-09'
provider_name: hasdata-com
provider_slug: hasdata-com
slug: hasdata-com-ai-preferences
source_date: '2026-11-09'
source_filename: hasdata-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://hasdata.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: hasdata-com\naid: hasdata-com\nurl: https://hasdata.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: To train, develop, or improve artificial intelligence or machine learning models in violation of applicable\n    law, including but not limited to requirements under the EU AI Act;\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://hasdata.com/llms.txt\n  x-probed: https://hasdata.com\n"
source_yaml_url: https://artifacts.apis.io/hasdata-com/ai-preferences/hasdata-com-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from hasdata-com's own page on 2026-11-09.
synthetic: false
tags:
- Web Scraping
- Data Pipeline
- Artificial Intelligence
- Automation
---
