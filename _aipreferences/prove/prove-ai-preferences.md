---
api_specs:
- filename: prove-auth-api-openapi.yml
  format: yaml
  label: Prove Auth API
  slug: prove-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prove/openapi/prove-auth-api-openapi.yml
- filename: prove-authentication-api-openapi.yml
  format: yaml
  label: Prove Authentication API
  slug: prove-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prove/openapi/prove-authentication-api-openapi.yml
- filename: prove-domain-api-openapi.yml
  format: yaml
  label: Prove Domain API
  slug: prove-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prove/openapi/prove-domain-api-openapi.yml
- filename: prove-identity-api-openapi.yml
  format: yaml
  label: Prove Identity API
  slug: prove-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prove/openapi/prove-identity-api-openapi.yml
- filename: prove-identity-verification-api-openapi.yml
  format: yaml
  label: Prove Identity Verification API
  slug: prove-identity-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prove/openapi/prove-identity-verification-api-openapi.yml
- filename: prove-pre-fill-api-openapi.yml
  format: yaml
  label: Prove Pre-Fill API
  slug: prove-pre-fill-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prove/openapi/prove-pre-fill-api-openapi.yml
- filename: prove-trust-score-api-openapi.yml
  format: yaml
  label: Prove Trust Score API
  slug: prove-trust-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prove/openapi/prove-trust-score-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, scraper, crawler, or other automated means to access, harvest, index, scrape, or collect content or data from the Site
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: including for the purpose of training, fine-tuning, grounding, or providing input to any artificial intelligence or machine-learning model or system
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.prove.com/llms.txt
    x-probed: https://www.prove.com
  train_ai:
    stance: prohibited
    text: use any robot, spider, scraper, crawler, or other automated means to access, harvest, index, scrape, or collect content or data from the Site, including for the purpose of training, fine-tuning, grounding, or providing input to any artificial intelligence or machine-learning model or system
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Prove
provenance_date: '2026-11-10'
provider_name: Prove
provider_slug: prove
slug: prove-ai-preferences
source_date: '2026-11-10'
source_filename: prove-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.prove.com/legal/prove-terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Prove\naid: prove\nurl: https://www.prove.com/legal/prove-terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use any robot, spider, scraper, crawler, or other automated means to access, harvest, index, scrape, or\n    collect content or data from the Site, including for the purpose of training, fine-tuning, grounding, or providing\n    input to any artificial intelligence or machine-learning model or system\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: including for the purpose of training, fine-tuning, grounding, or providing input\
  \ to any artificial intelligence\n    or machine-learning model or system\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, scraper, crawler, or other automated means to access, harvest, index, scrape, or\n    collect content or data from the Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.prove.com/llms.txt\n  x-probed: https://www.prove.com\n"
source_yaml_url: https://artifacts.apis.io/prove/ai-preferences/prove-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Prove's own page on 2026-11-10.
synthetic: false
tags:
- Identity Verification
- Authentication
- Phone Intelligence
- KYC
- Fraud Prevention
---
