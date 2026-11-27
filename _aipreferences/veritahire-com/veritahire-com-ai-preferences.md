---
api_specs:
- filename: veritahire-com-account-api-openapi.yml
  format: yaml
  label: veritahire-com Account API
  slug: veritahire-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritahire-com/openapi/veritahire-com-account-api-openapi.yml
- filename: veritahire-com-employer-profile-api-openapi.yml
  format: yaml
  label: veritahire-com Employer profile API
  slug: veritahire-com-employer-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritahire-com/openapi/veritahire-com-employer-profile-api-openapi.yml
- filename: veritahire-com-free-no-key-api-openapi.yml
  format: yaml
  label: veritahire-com Free, no key API
  slug: veritahire-com-free-no-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritahire-com/openapi/veritahire-com-free-no-key-api-openapi.yml
- filename: veritahire-com-hiring-market-php-api-openapi.yml
  format: yaml
  label: veritahire-com Hiring Market.php API
  slug: veritahire-com-hiring-market-php-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritahire-com/openapi/veritahire-com-hiring-market-php-api-openapi.yml
- filename: veritahire-com-hiring-velocity-api-openapi.yml
  format: yaml
  label: veritahire-com Hiring velocity API
  slug: veritahire-com-hiring-velocity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritahire-com/openapi/veritahire-com-hiring-velocity-api-openapi.yml
- filename: veritahire-com-postings-api-openapi.yml
  format: yaml
  label: veritahire-com Postings API
  slug: veritahire-com-postings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritahire-com/openapi/veritahire-com-postings-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Don’t scrape, resell, or misuse listings or other users’ data.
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
    llms_txt_url: https://veritahire.com/llms.txt
    x-probed: https://veritahire.com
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
name: veritahire-com
provenance_date: '2026-11-10'
provider_name: veritahire-com
provider_slug: veritahire-com
slug: veritahire-com-ai-preferences
source_date: '2026-11-10'
source_filename: veritahire-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://veritahire.com/terms.php
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: veritahire-com\naid: veritahire-com\nurl: https://veritahire.com/terms.php\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Don’t scrape, resell, or misuse listings or other users’ data.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://veritahire.com/llms.txt\n  x-probed: https://veritahire.com\n"
source_yaml_url: https://artifacts.apis.io/veritahire-com/ai-preferences/veritahire-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from veritahire-com's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Job
- Hiring
- Data
---
