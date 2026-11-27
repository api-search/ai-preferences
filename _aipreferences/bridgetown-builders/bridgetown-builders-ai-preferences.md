---
api_specs:
- filename: bridgetown-builders-core-openapi-generated.yml
  format: yaml
  label: Bridge Town core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bridgetown-builders/openapi/_ae-authored/bridgetown-builders-core-openapi-generated.yml
- filename: bridgetown-builders-getting-started-openapi-generated.yml
  format: yaml
  label: Bridge Town getting started API
  slug: getting-started-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bridgetown-builders/openapi/_ae-authored/bridgetown-builders-getting-started-openapi-generated.yml
- filename: bridgetown-builders-guides-openapi-generated.yml
  format: yaml
  label: Bridge Town guides API
  slug: guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bridgetown-builders/openapi/_ae-authored/bridgetown-builders-guides-openapi-generated.yml
claim_count: 2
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
    text: Bridge Town provides MCP tools that may be used by an AI client you select.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.bridgetown.builders/llms.txt
    x-probed: https://bridgetown.builders
  train_ai:
    stance: prohibited
    text: We will not use your Content to train AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Bridge Town
provenance_date: '2026-11-09'
provider_name: Bridge Town
provider_slug: bridgetown-builders
slug: bridgetown-builders-ai-preferences
source_date: '2026-11-09'
source_filename: bridgetown-builders-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.bridgetown.builders/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bridge Town\naid: bridgetown-builders\nurl: https://www.bridgetown.builders/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We will not use your Content to train AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Bridge Town provides MCP tools that may be used by an AI client you select.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://www.bridgetown.builders/llms.txt\n  x-probed: https://bridgetown.builders\n"
source_yaml_url: https://artifacts.apis.io/bridgetown-builders/ai-preferences/bridgetown-builders-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Bridge Town's own page on 2026-11-09.
synthetic: false
tags:
- Finance
- Artificial Intelligence
- FP&A
- Collaboration
- Version Control
- Company
---
