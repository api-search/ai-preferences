---
api_specs:
- filename: testerarmy-groups-api-openapi.yml
  format: yaml
  label: Testerarmy Groups API
  slug: testerarmy-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/testerarmy/openapi/testerarmy-groups-api-openapi.yml
- filename: testerarmy-projects-api-openapi.yml
  format: yaml
  label: Testerarmy Projects API
  slug: testerarmy-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/testerarmy/openapi/testerarmy-projects-api-openapi.yml
- filename: testerarmy-test-runs-api-openapi.yml
  format: yaml
  label: Testerarmy Test Runs API
  slug: testerarmy-test-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/testerarmy/openapi/testerarmy-test-runs-api-openapi.yml
- filename: testerarmy-tests-api-openapi.yml
  format: yaml
  label: Testerarmy Tests API
  slug: testerarmy-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/testerarmy/openapi/testerarmy-tests-api-openapi.yml
- filename: testerarmy-webhooks-api-openapi.yml
  format: yaml
  label: Testerarmy Webhooks API
  slug: testerarmy-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/testerarmy/openapi/testerarmy-webhooks-api-openapi.yml
claim_count: 3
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
    stance: allowed
    text: The Service uses AI models to generate test results, identify potential bugs, and provide QA insights.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://e2e.com/docs/llms.txt
    x-probed: https://www.tester.army
  train_ai:
    stance: prohibited
    text: We do not use your repository code, credentials, screenshots, pull request data, code diffs, test instructions, or test results to train generalized or foundation AI models.
  train_genai:
    stance: prohibited
    text: We do not use your repository code, credentials, screenshots, pull request data, code diffs, test instructions, or test results to train generalized or foundation AI models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Testerarmy
provenance_date: '2026-11-10'
provider_name: Testerarmy
provider_slug: testerarmy
slug: testerarmy-ai-preferences
source_date: '2026-11-10'
source_filename: testerarmy-ai-preferences.yml
source_heading: AI Preferences
source_page: https://tester.army/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Testerarmy\naid: testerarmy\nurl: https://tester.army/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your repository code, credentials, screenshots, pull request data, code diffs, test instructions,\n    or test results to train generalized or foundation AI models.\ntrain_genai:\n  stance: prohibited\n  text: We do not use your repository code, credentials, screenshots, pull request data, code diffs, test instructions,\n    or test results to train generalized or foundation AI models.\nai_use:\n  stance: allowed\n  text: The Service uses AI models to generate test\
  \ results, identify potential bugs, and provide QA insights.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://e2e.com/docs/llms.txt\n  x-probed: https://www.tester.army\n"
source_yaml_url: https://artifacts.apis.io/testerarmy/ai-preferences/testerarmy-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from Testerarmy's own page on 2026-11-10.
synthetic: false
tags:
- Company
- QA
- Software Testing
- Browser Automation
- AI Agents
- Developer Tools
- CI/CD
- End-to-End Testing
- Mobile Testing
---
