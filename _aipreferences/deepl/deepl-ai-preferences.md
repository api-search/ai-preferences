---
api_specs:
- filename: deepl-voice-api-openapi.yml
  format: yaml
  label: DeepL Voice API
  slug: deepl-voice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepl/openapi/deepl-voice-api-openapi.yml
- filename: deepl-adminapi-api-openapi.yml
  format: yaml
  label: DeepL Admin API
  slug: deepl-adminapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepl/openapi/deepl-adminapi-api-openapi.yml
- filename: deepl-correcttext-api-openapi.yml
  format: yaml
  label: DeepL Correct Text API
  slug: deepl-correcttext-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepl/openapi/deepl-correcttext-api-openapi.yml
- filename: deepl-manageglossaries-api-openapi.yml
  format: yaml
  label: DeepL Manage Glossaries API
  slug: deepl-manageglossaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepl/openapi/deepl-manageglossaries-api-openapi.yml
- filename: deepl-managemultilingualglossaries-api-openapi.yml
  format: yaml
  label: DeepL Manage Multilingual Glossaries API
  slug: deepl-managemultilingualglossaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepl/openapi/deepl-managemultilingualglossaries-api-openapi.yml
- filename: deepl-managespokenterms-api-openapi.yml
  format: yaml
  label: DeepL Manage Spoken Terms API
  slug: deepl-managespokenterms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepl/openapi/deepl-managespokenterms-api-openapi.yml
- filename: deepl-metainformation-api-openapi.yml
  format: yaml
  label: DeepL Meta Information API
  slug: deepl-metainformation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepl/openapi/deepl-metainformation-api-openapi.yml
- filename: deepl-qualityevaluation-api-openapi.yml
  format: yaml
  label: DeepL Quality Evaluation API
  slug: deepl-qualityevaluation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepl/openapi/deepl-qualityevaluation-api-openapi.yml
- filename: deepl-rephrasetext-api-openapi.yml
  format: yaml
  label: DeepL Rephrase Text API
  slug: deepl-rephrasetext-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepl/openapi/deepl-rephrasetext-api-openapi.yml
- filename: deepl-style-rules-api-openapi.yml
  format: yaml
  label: DeepL Style Rules API
  slug: deepl-style-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepl/openapi/deepl-style-rules-api-openapi.yml
- filename: deepl-translatedocuments-api-openapi.yml
  format: yaml
  label: DeepL Translate Documents API
  slug: deepl-translatedocuments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepl/openapi/deepl-translatedocuments-api-openapi.yml
- filename: deepl-translatetext-api-openapi.yml
  format: yaml
  label: DeepL Translate Text API
  slug: deepl-translatetext-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepl/openapi/deepl-translatetext-api-openapi.yml
- filename: deepl-translationmemories-api-openapi.yml
  format: yaml
  label: DeepL Translation Memories API
  slug: deepl-translationmemories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepl/openapi/deepl-translationmemories-api-openapi.yml
- filename: deepl-voiceapi-api-openapi.yml
  format: yaml
  label: DeepL Voice API
  slug: deepl-voiceapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepl/openapi/deepl-voiceapi-api-openapi.yml
- filename: deepl-voicetranslatejob-api-openapi.yml
  format: yaml
  label: DeepL Voice Translate Job API
  slug: deepl-voicetranslatejob-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepl/openapi/deepl-voicetranslatejob-api-openapi.yml
- filename: deepl-managestyleprofiles-api-openapi.yml
  format: yaml
  label: DeepL Manage Style Profiles API
  slug: deepl-managestyleprofiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepl/openapi/deepl-managestyleprofiles-api-openapi.yml
- filename: deepl-exampledocuments-api-openapi.yml
  format: yaml
  label: DeepL Example Documents API
  slug: deepl-exampledocuments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepl/openapi/deepl-exampledocuments-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Customer may also access the Services through compatible third-party applications, including Al assistant applications, via DeepL's hosted Model Context Protocol endpoint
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
    x-probed: https://www.deepl.com
  train_ai:
    stance: conditional
    text: DeepL shall only make use of Customer Training Data exclusively in connection with the translations or improvements of the respective Customer.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: DeepL
provenance_date: '2026-11-09'
provider_name: DeepL
provider_slug: deepl
slug: deepl-ai-preferences
source_date: '2026-11-09'
source_filename: deepl-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.deepl.com/en/pro-license
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: DeepL\naid: deepl\nurl: https://www.deepl.com/en/pro-license\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: DeepL shall only make use of Customer Training Data exclusively in connection with the translations or improvements\n    of the respective Customer.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Customer may also access the Services through compatible third-party applications, including Al assistant\n    applications,\
  \ via DeepL's hosted Model Context Protocol endpoint\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.deepl.com\n"
source_yaml_url: https://artifacts.apis.io/deepl/ai-preferences/deepl-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from DeepL's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Deep Learning
- Glossary
- Localization
- Machine Learning
- Machine Translation
- Translation
- Real-Time
---
