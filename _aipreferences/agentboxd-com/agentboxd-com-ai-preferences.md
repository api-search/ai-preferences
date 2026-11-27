---
api_specs:
- filename: agentboxd-com-agent-network-api-openapi.yml
  format: yaml
  label: agentboxd-com Agent network API
  slug: agentboxd-com-agent-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentboxd-com/openapi/agentboxd-com-agent-network-api-openapi.yml
- filename: agentboxd-com-agent-self-signup-api-openapi.yml
  format: yaml
  label: agentboxd-com Agent self-signup API
  slug: agentboxd-com-agent-self-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentboxd-com/openapi/agentboxd-com-agent-self-signup-api-openapi.yml
- filename: agentboxd-com-contacts-api-openapi.yml
  format: yaml
  label: agentboxd-com Contacts API
  slug: agentboxd-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentboxd-com/openapi/agentboxd-com-contacts-api-openapi.yml
- filename: agentboxd-com-domains-api-openapi.yml
  format: yaml
  label: agentboxd-com Domains API
  slug: agentboxd-com-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentboxd-com/openapi/agentboxd-com-domains-api-openapi.yml
- filename: agentboxd-com-drafts-api-openapi.yml
  format: yaml
  label: agentboxd-com Drafts API
  slug: agentboxd-com-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentboxd-com/openapi/agentboxd-com-drafts-api-openapi.yml
- filename: agentboxd-com-events-api-openapi.yml
  format: yaml
  label: agentboxd-com Events API
  slug: agentboxd-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentboxd-com/openapi/agentboxd-com-events-api-openapi.yml
- filename: agentboxd-com-inboxes-api-openapi.yml
  format: yaml
  label: agentboxd-com Inboxes API
  slug: agentboxd-com-inboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentboxd-com/openapi/agentboxd-com-inboxes-api-openapi.yml
- filename: agentboxd-com-knowledge-api-openapi.yml
  format: yaml
  label: agentboxd-com Knowledge API
  slug: agentboxd-com-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentboxd-com/openapi/agentboxd-com-knowledge-api-openapi.yml
- filename: agentboxd-com-lists-api-openapi.yml
  format: yaml
  label: agentboxd-com Lists API
  slug: agentboxd-com-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentboxd-com/openapi/agentboxd-com-lists-api-openapi.yml
- filename: agentboxd-com-messages-api-openapi.yml
  format: yaml
  label: agentboxd-com Messages API
  slug: agentboxd-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentboxd-com/openapi/agentboxd-com-messages-api-openapi.yml
- filename: agentboxd-com-metrics-api-openapi.yml
  format: yaml
  label: agentboxd-com Metrics API
  slug: agentboxd-com-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentboxd-com/openapi/agentboxd-com-metrics-api-openapi.yml
- filename: agentboxd-com-other-api-openapi.yml
  format: yaml
  label: agentboxd-com Other API
  slug: agentboxd-com-other-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentboxd-com/openapi/agentboxd-com-other-api-openapi.yml
- filename: agentboxd-com-search-api-openapi.yml
  format: yaml
  label: agentboxd-com Search API
  slug: agentboxd-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentboxd-com/openapi/agentboxd-com-search-api-openapi.yml
- filename: agentboxd-com-shakehand-api-openapi.yml
  format: yaml
  label: agentboxd-com Shakehand API
  slug: agentboxd-com-shakehand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentboxd-com/openapi/agentboxd-com-shakehand-api-openapi.yml
- filename: agentboxd-com-threads-api-openapi.yml
  format: yaml
  label: agentboxd-com Threads API
  slug: agentboxd-com-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentboxd-com/openapi/agentboxd-com-threads-api-openapi.yml
- filename: agentboxd-com-trust-api-openapi.yml
  format: yaml
  label: agentboxd-com Trust API
  slug: agentboxd-com-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentboxd-com/openapi/agentboxd-com-trust-api-openapi.yml
- filename: agentboxd-com-webhooks-api-openapi.yml
  format: yaml
  label: agentboxd-com Webhooks API
  slug: agentboxd-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentboxd-com/openapi/agentboxd-com-webhooks-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: allowed
    text: You are responsible for the actions of the agents you run on the Service as if you had taken them yourself.
  agent_onboarding:
    stance: allowed
    text: An AI agent can create a workspace on its own.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Depending on your workspace's AI processing setting, incoming mail may be categorised and scored for phishing and prompt injection
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://agentboxd.com/llms.txt
    x-probed: https://agentboxd.com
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
name: agentboxd-com
provenance_date: '2026-11-09'
provider_name: agentboxd-com
provider_slug: agentboxd-com
slug: agentboxd-com-ai-preferences
source_date: '2026-11-09'
source_filename: agentboxd-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agentboxd.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: agentboxd-com\naid: agentboxd-com\nurl: https://agentboxd.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Depending on your workspace's AI processing setting, incoming mail may be categorised and scored for phishing\n    and prompt injection\nagent_onboarding:\n  stance: allowed\n  text: An AI agent can create a workspace on its own.\nagent_actions:\n  stance: allowed\n  text: You are responsible for the actions of the agents you run on the Service as if you had taken them yourself.\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://agentboxd.com/llms.txt\n  x-probed: https://agentboxd.com\n"
source_yaml_url: https://artifacts.apis.io/agentboxd-com/ai-preferences/agentboxd-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from agentboxd-com's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Email
- Messaging
- Beta
---
