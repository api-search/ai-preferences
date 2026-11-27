---
api_specs:
- filename: general-translation-context-api-openapi.yml
  format: yaml
  label: General Translation Context API
  slug: general-translation-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/general-translation/openapi/general-translation-context-api-openapi.yml
- filename: general-translation-files-api-openapi.yml
  format: yaml
  label: General Translation Files API
  slug: general-translation-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/general-translation/openapi/general-translation-files-api-openapi.yml
- filename: general-translation-project-api-openapi.yml
  format: yaml
  label: General Translation Project API
  slug: general-translation-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/general-translation/openapi/general-translation-project-api-openapi.yml
- filename: general-translation-translation-api-openapi.yml
  format: yaml
  label: General Translation API
  slug: general-translation-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/general-translation/openapi/general-translation-translation-api-openapi.yml
- filename: general-translation-context-management-api-openapi.yml
  format: yaml
  label: General Translation Context Management API
  slug: general-translation-context-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/general-translation/openapi/general-translation-context-management-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: YOU ARE SOLELY RESPONSIBLE FOR SETTING ANY PARAMETERS AND GUIDELINES FOR AGENTIC ASPECTS OF THE GT TECHNOLOGY
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Process and generate artificial intelligence outputs through the GT Platform (“ Outputs ”)
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://generaltranslation.com/llms.txt
    x-probed: https://generaltranslation.com
  train_ai:
    stance: prohibited
    text: We will not use Your Data or Outputs, including aggregated, anonymized, or de-identified forms of either, to train or fine-tune artificial intelligence or machine-learning models
  train_genai:
    stance: prohibited
    text: We will not use Your Data or Outputs, including aggregated, anonymized, or de-identified forms of either, to train or fine-tune artificial intelligence or machine-learning models
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: General Translation
provenance_date: '2026-11-09'
provider_name: General Translation
provider_slug: general-translation
slug: general-translation-ai-preferences
source_date: '2026-11-09'
source_filename: general-translation-ai-preferences.yml
source_heading: AI Preferences
source_page: https://generaltranslation.com/en-US/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: General Translation\naid: general-translation\nurl: https://generaltranslation.com/en-US/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We will not use Your Data or Outputs, including aggregated, anonymized, or de-identified forms of either,\n    to train or fine-tune artificial intelligence or machine-learning models\ntrain_genai:\n  stance: prohibited\n  text: We will not use Your Data or Outputs, including aggregated, anonymized, or de-identified forms of either,\n    to train or fine-tune artificial intelligence or machine-learning models\nai_use:\n  stance: allowed\n\
  \  text: Process and generate artificial intelligence outputs through the GT Platform (“ Outputs ”)\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: YOU ARE SOLELY RESPONSIBLE FOR SETTING ANY PARAMETERS AND GUIDELINES FOR AGENTIC ASPECTS OF THE GT TECHNOLOGY\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://generaltranslation.com/llms.txt\n  x-probed: https://generaltranslation.com\n"
source_yaml_url: https://artifacts.apis.io/general-translation/ai-preferences/general-translation-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from General Translation's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Internationalization
- Localization
- Translation
- Developer Tools
- Artificial Intelligence
- i18n
- SDK
- Machine Translation
---
