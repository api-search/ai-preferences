---
api_specs:
- filename: getminds-agent-runs-api-openapi.yml
  format: yaml
  label: Minds Agent Runs API
  slug: getminds-agent-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-agent-runs-api-openapi.yml
- filename: getminds-api-keys-api-openapi.yml
  format: yaml
  label: Minds API Keys API
  slug: getminds-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-api-keys-api-openapi.yml
- filename: getminds-audiences-api-openapi.yml
  format: yaml
  label: Minds Audiences API
  slug: getminds-audiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-audiences-api-openapi.yml
- filename: getminds-auth-api-openapi.yml
  format: yaml
  label: Minds Auth API
  slug: getminds-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-auth-api-openapi.yml
- filename: getminds-chat-api-openapi.yml
  format: yaml
  label: Minds Chat API
  slug: getminds-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-chat-api-openapi.yml
- filename: getminds-knowledge-api-openapi.yml
  format: yaml
  label: Minds Knowledge API
  slug: getminds-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-knowledge-api-openapi.yml
- filename: getminds-meta-api-openapi.yml
  format: yaml
  label: Minds Meta API
  slug: getminds-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-meta-api-openapi.yml
- filename: getminds-minds-api-openapi.yml
  format: yaml
  label: Minds Minds API
  slug: getminds-minds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-minds-api-openapi.yml
- filename: getminds-models-api-openapi.yml
  format: yaml
  label: Minds Models API
  slug: getminds-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-models-api-openapi.yml
- filename: getminds-research-api-openapi.yml
  format: yaml
  label: Minds Research API
  slug: getminds-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-research-api-openapi.yml
- filename: getminds-studies-api-openapi.yml
  format: yaml
  label: Minds Studies API
  slug: getminds-studies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-studies-api-openapi.yml
- filename: getminds-study-drafts-api-openapi.yml
  format: yaml
  label: Minds Study Drafts API
  slug: getminds-study-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-study-drafts-api-openapi.yml
- filename: getminds-study-runs-api-openapi.yml
  format: yaml
  label: Minds Study Runs API
  slug: getminds-study-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-study-runs-api-openapi.yml
- filename: getminds-study-templates-api-openapi.yml
  format: yaml
  label: Minds Study Templates API
  slug: getminds-study-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-study-templates-api-openapi.yml
- filename: getminds-acp-api-openapi.yml
  format: yaml
  label: Minds ACP API
  slug: getminds-acp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-acp-api-openapi.yml
- filename: getminds-billing-api-openapi.yml
  format: yaml
  label: Minds Billing API
  slug: getminds-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-billing-api-openapi.yml
- filename: getminds-events-api-openapi.yml
  format: yaml
  label: Minds Events API
  slug: getminds-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-events-api-openapi.yml
- filename: getminds-integrations-api-openapi.yml
  format: yaml
  label: Minds Integrations API
  slug: getminds-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-integrations-api-openapi.yml
- filename: getminds-support-api-openapi.yml
  format: yaml
  label: Minds Support API
  slug: getminds-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-support-api-openapi.yml
- filename: getminds-uploads-api-openapi.yml
  format: yaml
  label: Minds Uploads API
  slug: getminds-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-uploads-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: User-selected external clients connected through API/MCP, widgets, browser-extension features, or optional third-party accounts are independent services unless Minds engages them on the Customer's behalf.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: We use approved third-party AI, voice, source-extraction, messaging, and infrastructure providers listed in our Privacy Notice and Subprocessors page to process prompts, generate outputs, create embeddings
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://getminds.ai/llms.txt
    x-probed: https://getminds.ai
  train_ai:
    stance: prohibited
    text: Minds does not use, and does not permit its subprocessors to use, User Content, prompts, files, outputs, embeddings, or other Customer data to train, fine-tune, or improve a foundation model, generalized model, shared model, or generalized dataset.
  train_genai:
    stance: prohibited
    text: Minds does not use, and does not permit its subprocessors to use, User Content, prompts, files, outputs, embeddings, or other Customer data to train, fine-tune, or improve a foundation model, generalized model, shared model, or generalized dataset.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Minds
provenance_date: '2026-11-09'
provider_name: Minds
provider_slug: getminds
slug: getminds-ai-preferences
source_date: '2026-11-09'
source_filename: getminds-ai-preferences.yml
source_heading: AI Preferences
source_page: https://getminds.ai/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Minds\naid: getminds\nurl: https://getminds.ai/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Minds does not use, and does not permit its subprocessors to use, User Content, prompts, files, outputs,\n    embeddings, or other Customer data to train, fine-tune, or improve a foundation model, generalized model, shared\n    model, or generalized dataset.\ntrain_genai:\n  stance: prohibited\n  text: Minds does not use, and does not permit its subprocessors to use, User Content, prompts, files, outputs,\n    embeddings, or other Customer data to train, fine-tune, or improve a foundation\
  \ model, generalized model, shared\n    model, or generalized dataset.\nai_use:\n  stance: allowed\n  text: We use approved third-party AI, voice, source-extraction, messaging, and infrastructure providers listed\n    in our Privacy Notice and Subprocessors page to process prompts, generate outputs, create embeddings\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: User-selected external clients connected through API/MCP, widgets, browser-extension features, or optional\n    third-party accounts are independent services unless Minds engages them on the Customer's behalf.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://getminds.ai/llms.txt\n  x-probed: https://getminds.ai\n"
source_yaml_url: https://artifacts.apis.io/getminds/ai-preferences/getminds-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Minds's own page on 2026-11-09.
synthetic: false
tags:
- Synthetic Research
- Market Research
- Surveys
- User Research
- Marketing Analytics
- ai-personas
- MCP
- Agent-Native
- GDPR
---
