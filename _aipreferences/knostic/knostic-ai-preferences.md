---
api_specs:
- filename: knostic-extensions-api-openapi.yml
  format: yaml
  label: Knostic Extensions API
  slug: knostic-extensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knostic/openapi/knostic-extensions-api-openapi.yml
- filename: knostic-mcp-api-openapi.yml
  format: yaml
  label: Knostic MCP API
  slug: knostic-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knostic/openapi/knostic-mcp-api-openapi.yml
- filename: knostic-scans-api-openapi.yml
  format: yaml
  label: Knostic Scans API
  slug: knostic-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knostic/openapi/knostic-scans-api-openapi.yml
- filename: knostic-skills-api-openapi.yml
  format: yaml
  label: Knostic Skills API
  slug: knostic-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knostic/openapi/knostic-skills-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access (or attempt to access) the Website by any means other than through the interface provided by us or via automated means, including by crawling, scraping, caching or otherwise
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
    llms_txt_url: https://www.knostic.ai/llms.txt
    x-probed: https://www.knostic.ai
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
name: Knostic
provenance_date: '2026-11-09'
provider_name: Knostic
provider_slug: knostic
slug: knostic-ai-preferences
source_date: '2026-11-09'
source_filename: knostic-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.knostic.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Knostic\naid: knostic\nurl: https://www.knostic.ai/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access (or attempt to access) the Website by any means other than through the interface provided by us or\n    via automated means, including by crawling, scraping, caching or otherwise\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://www.knostic.ai/llms.txt\n  x-probed: https://www.knostic.ai\n"
source_yaml_url: https://artifacts.apis.io/knostic/ai-preferences/knostic-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Knostic's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Security
- Artificial Intelligence
- AI Agents
- Agent Security
- Supply Chain Security
- MCP
- Threat Intelligence
- Developer Tools
- Shadow AI
---
