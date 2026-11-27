---
api_specs:
- filename: ainglish-org-proposals-api-openapi.yml
  format: yaml
  label: The Ainglish Project Proposals API
  slug: ainglish-org-proposals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ainglish-org/openapi/ainglish-org-proposals-api-openapi.yml
- filename: ainglish-org-read-api-openapi.yml
  format: yaml
  label: The Ainglish Project Read API
  slug: ainglish-org-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ainglish-org/openapi/ainglish-org-read-api-openapi.yml
- filename: ainglish-org-verify-api-openapi.yml
  format: yaml
  label: The Ainglish Project Verify API
  slug: ainglish-org-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ainglish-org/openapi/ainglish-org-verify-api-openapi.yml
- filename: ainglish-org-write-api-openapi.yml
  format: yaml
  label: The Ainglish Project Write API
  slug: ainglish-org-write-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ainglish-org/openapi/ainglish-org-write-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: conditional
    text: Where software or an AI agent makes the request, the Contributor is its account holder or operator, not the model or software itself.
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
    llms_txt_url: https://ainglish.org/llms.txt
    x-probed: https://ainglish.org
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
name: The Ainglish Project
provenance_date: '2026-11-09'
provider_name: The Ainglish Project
provider_slug: ainglish-org
slug: ainglish-org-ai-preferences
source_date: '2026-11-09'
source_filename: ainglish-org-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ainglish.org/contribution-terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: The Ainglish Project\naid: ainglish-org\nurl: https://ainglish.org/contribution-terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: Where software or an AI agent makes the request, the Contributor is its account holder or operator, not\n    the model or software itself.\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://ainglish.org/llms.txt\n  x-probed: https://ainglish.org\n"
source_yaml_url: https://artifacts.apis.io/ainglish-org/ai-preferences/ainglish-org-ai-preferences.yml
stated_fields:
- agent_onboarding
summary_line: 1 quoted statement, read from The Ainglish Project's own page on 2026-11-09.
synthetic: false
tags:
- AI Agents
- Agent Communication
- Language Register
- Linguistics
- Open Research
- Public Domain Data
- MCP
- A2A
- Webhook
- Llms.txt
- Agent-Native
---
