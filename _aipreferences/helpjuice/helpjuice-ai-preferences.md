---
api_specs:
- filename: helpjuice-openapi-generated.yml
  format: yaml
  label: Helpjuice API
  slug: helpjuice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpjuice/openapi/_ae-authored/helpjuice-openapi-generated.yml
- filename: helpjuice-categories-api-openapi.yml
  format: yaml
  label: Helpjuice Categories API
  slug: helpjuice-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpjuice/openapi/helpjuice-categories-api-openapi.yml
- filename: helpjuice-questions-api-openapi.yml
  format: yaml
  label: Helpjuice Questions API
  slug: helpjuice-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpjuice/openapi/helpjuice-questions-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated scraping, excessive API calls, bots, or other non-standard usage in a way that exceeds ordinary business use or burdens the Service
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: AI Features may utilize third-party artificial intelligence services to process your knowledge base content and generate responses. When AI Features are enabled, Customer Content, knowledge base articles, prompts, queries, related instructions, and minimal authentication or access-control metadata may be processed by Helpjuice and its AI subprocessors solely to provide the requested functionality.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://helpjuice.com
  train_ai:
    stance: conditional
    text: Unless expressly stated otherwise in our Privacy Policy, DPA, or product documentation, your identifiable Customer Content submitted through paid customer accounts is not used to train or improve third-party general-purpose AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Helpjuice
provenance_date: '2026-11-09'
provider_name: Helpjuice
provider_slug: helpjuice
slug: helpjuice-ai-preferences
source_date: '2026-11-09'
source_filename: helpjuice-ai-preferences.yml
source_heading: AI Preferences
source_page: https://help.helpjuice.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Helpjuice\naid: helpjuice\nurl: https://help.helpjuice.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Unless expressly stated otherwise in our Privacy Policy, DPA, or product documentation, your identifiable\n    Customer Content submitted through paid customer accounts is not used to train or improve third-party general-purpose\n    AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: AI Features may utilize third-party artificial intelligence services to process your knowledge base content\n    and generate responses.\
  \ When AI Features are enabled, Customer Content, knowledge base articles, prompts, queries,\n    related instructions, and minimal authentication or access-control metadata may be processed by Helpjuice and\n    its AI subprocessors solely to provide the requested functionality.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated scraping, excessive API calls, bots, or other non-standard usage in a way that exceeds ordinary\n    business use or burdens the Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://helpjuice.com\n"
source_yaml_url: https://artifacts.apis.io/helpjuice/ai-preferences/helpjuice-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Helpjuice's own page on 2026-11-09.
synthetic: false
tags:
- Knowledge Base
- Software-as-a-Service
- Customer Service
- Artificial Intelligence
- Documentation
---
