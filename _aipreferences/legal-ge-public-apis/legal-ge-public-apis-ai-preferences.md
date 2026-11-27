---
api_specs:
- filename: legal-ge-public-apis-directory-api-openapi.yml
  format: yaml
  label: legal.ge Public APIs Directory API
  slug: legal-ge-public-apis-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legal-ge-public-apis/openapi/legal-ge-public-apis-directory-api-openapi.yml
- filename: legal-ge-public-apis-matching-api-openapi.yml
  format: yaml
  label: legal.ge Public APIs Matching API
  slug: legal-ge-public-apis-matching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legal-ge-public-apis/openapi/legal-ge-public-apis-matching-api-openapi.yml
- filename: legal-ge-public-apis-law-api-openapi.yml
  format: yaml
  label: legal.ge Public APIs Law API
  slug: legal-ge-public-apis-law-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legal-ge-public-apis/openapi/legal-ge-public-apis-law-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: გამოიყენოთ ავტომატური სისტემები (ბოტები, სქრეიპერები) უფლებამოსილების გარეშე;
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
    llms_txt_url: https://legal.ge/llms.txt
    x-probed: https://www.legal.ge
  train_ai:
    stance: prohibited
    text: იგი არ მოიცავს თქვენი კონტენტის გამოყენების უფლებას პროდუქტის შემუშავების, სატრენინგო მონაცემების, ანალიტიკის
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: legal.ge Public APIs
provenance_date: '2026-11-09'
provider_name: legal.ge Public APIs
provider_slug: legal-ge-public-apis
slug: legal-ge-public-apis-ai-preferences
source_date: '2026-11-09'
source_filename: legal-ge-public-apis-ai-preferences.yml
source_heading: AI Preferences
source_page: https://legal.ge/ka/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: legal.ge Public APIs\naid: legal-ge-public-apis\nurl: https://legal.ge/ka/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: იგი არ მოიცავს თქვენი კონტენტის გამოყენების უფლებას პროდუქტის შემუშავების, სატრენინგო მონაცემების, ანალიტიკის\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: გამოიყენოთ ავტომატური სისტემები (ბოტები, სქრეიპერები) უფლებამოსილების გარეშე;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://legal.ge/llms.txt\n  x-probed: https://www.legal.ge\n"
source_yaml_url: https://artifacts.apis.io/legal-ge-public-apis/ai-preferences/legal-ge-public-apis-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from legal.ge Public APIs's own page on 2026-11-09.
synthetic: false
tags:
- Legal
- Law
- Legal Services
- Directory
- Georgia
- AI Agents
- MCP
- Specialists
- Professional Services
- Marketplace
- Multilingual
- Legal Tech
---
