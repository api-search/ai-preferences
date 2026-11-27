---
api_specs:
- filename: virtuoso-qa-openapi-generated.yml
  format: yaml
  label: Virtuoso QA API
  slug: virtuoso-qa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtuoso-qa/openapi/_ae-authored/virtuoso-qa-openapi-generated.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape, crawl, harvest, index or systematically collect content or data from the Services except through APIs or integrations expressly authorised by Virtuoso
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Customer may use the AI Services solely as part of its authorised use of the Services and in accordance with the Agreement, the Documentation, the Acceptable Use Policy and this Schedule.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.virtuosoqa.com
  train_ai:
    stance: prohibited
    text: Virtuoso shall not use Customer Data, Customer Test Execution Data, AI Inputs, AI Outputs or Usage Data to train, fine-tune or improve any third-party large language model, foundation model or generative AI model.
  train_genai:
    stance: prohibited
    text: Virtuoso shall not permit AI Providers to use Customer Data, Customer Test Execution Data, AI Inputs, AI Outputs or Usage Data to train, fine-tune or improve their large language models, foundation models or generative AI models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Virtuoso QA
provenance_date: '2026-11-10'
provider_name: Virtuoso QA
provider_slug: virtuoso-qa
slug: virtuoso-qa-ai-preferences
source_date: '2026-11-10'
source_filename: virtuoso-qa-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.virtuosoqa.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Virtuoso QA\naid: virtuoso-qa\nurl: https://www.virtuosoqa.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: Virtuoso shall not use Customer Data, Customer Test Execution Data, AI Inputs, AI Outputs or Usage Data\n    to train, fine-tune or improve any third-party large language model, foundation model or generative AI model.\ntrain_genai:\n  stance: prohibited\n  text: Virtuoso shall not permit AI Providers to use Customer Data, Customer Test Execution Data, AI Inputs, AI\n    Outputs or Usage Data to train, fine-tune or improve their large language\
  \ models, foundation models or generative\n    AI models.\nai_use:\n  stance: conditional\n  text: Customer may use the AI Services solely as part of its authorised use of the Services and in accordance\n    with the Agreement, the Documentation, the Acceptable Use Policy and this Schedule.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: scrape, crawl, harvest, index or systematically collect content or data from the Services except through\n    APIs or integrations expressly authorised by Virtuoso\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.virtuosoqa.com\n"
source_yaml_url: https://artifacts.apis.io/virtuoso-qa/ai-preferences/virtuoso-qa-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Virtuoso QA's own page on 2026-11-10.
synthetic: false
tags:
- Company
- QA
- Test Automation
- Artificial Intelligence
- Enterprise
---
