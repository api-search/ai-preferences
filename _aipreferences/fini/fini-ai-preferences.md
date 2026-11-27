---
api_specs:
- filename: fini-agents-api-openapi.yml
  format: yaml
  label: Fini Agents API
  slug: fini-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fini/openapi/fini-agents-api-openapi.yml
- filename: fini-articles-api-openapi.yml
  format: yaml
  label: Fini Articles API
  slug: fini-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fini/openapi/fini-articles-api-openapi.yml
- filename: fini-conversations-api-openapi.yml
  format: yaml
  label: Fini Conversations API
  slug: fini-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fini/openapi/fini-conversations-api-openapi.yml
- filename: fini-knowledge-api-openapi.yml
  format: yaml
  label: Fini Knowledge API
  slug: fini-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fini/openapi/fini-knowledge-api-openapi.yml
- filename: fini-knowledge-folders-api-openapi.yml
  format: yaml
  label: Fini Knowledge Folders API
  slug: fini-knowledge-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fini/openapi/fini-knowledge-folders-api-openapi.yml
- filename: fini-prompts-api-openapi.yml
  format: yaml
  label: Fini Prompts API
  slug: fini-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fini/openapi/fini-prompts-api-openapi.yml
- filename: fini-rules-api-openapi.yml
  format: yaml
  label: Fini Rules API
  slug: fini-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fini/openapi/fini-rules-api-openapi.yml
- filename: fini-sources-api-openapi.yml
  format: yaml
  label: Fini Sources API
  slug: fini-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fini/openapi/fini-sources-api-openapi.yml
- filename: fini-tags-api-openapi.yml
  format: yaml
  label: Fini Tags API
  slug: fini-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fini/openapi/fini-tags-api-openapi.yml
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
    llms_txt_url: https://www.usefini.com/llms.txt
    x-probed: https://usefini.com
  train_ai:
    stance: conditional
    text: Fini will not use Customer Data, in raw or derived form, to train or improve any foundational or shared models. Per-instance learning is permitted only within your dedicated environment and only with your explicit written authorization.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Fini
provenance_date: '2026-11-09'
provider_name: Fini
provider_slug: fini
slug: fini-ai-preferences
source_date: '2026-11-09'
source_filename: fini-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.usefini.com/security/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Fini\naid: fini\nurl: https://www.usefini.com/security/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Fini will not use Customer Data, in raw or derived form, to train or improve any foundational or shared\n    models. Per-instance learning is permitted only within your dedicated environment and only with your explicit\n    written authorization.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.usefini.com/llms.txt\n  x-probed: https://usefini.com\n"
source_yaml_url: https://artifacts.apis.io/fini/ai-preferences/fini-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Fini's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- AI Agents
- Customer Service
- Customer Experience
- Knowledge Management
- Conversational AI
- Voice AI
- Help Desk
- Regulated Industries
---
