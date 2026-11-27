---
api_specs:
- filename: skillsdirectory-com-categories-api-openapi.yml
  format: yaml
  label: Skills Directory Categories API
  slug: skillsdirectory-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsdirectory-com/openapi/skillsdirectory-com-categories-api-openapi.yml
- filename: skillsdirectory-com-registry-api-openapi.yml
  format: yaml
  label: Skills Directory Registry API
  slug: skillsdirectory-com-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsdirectory-com/openapi/skillsdirectory-com-registry-api-openapi.yml
- filename: skillsdirectory-com-scan-api-openapi.yml
  format: yaml
  label: Skills Directory Scan API
  slug: skillsdirectory-com-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsdirectory-com/openapi/skillsdirectory-com-scan-api-openapi.yml
- filename: skillsdirectory-com-skills-api-openapi.yml
  format: yaml
  label: Skills Directory Skills API
  slug: skillsdirectory-com-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsdirectory-com/openapi/skillsdirectory-com-skills-api-openapi.yml
- filename: skillsdirectory-com-stats-api-openapi.yml
  format: yaml
  label: Skills Directory Stats API
  slug: skillsdirectory-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsdirectory-com/openapi/skillsdirectory-com-stats-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Don't scrape the site in bulk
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
    llms_txt_url: https://www.skillsdirectory.com/llms.txt
    x-probed: https://www.skillsdirectory.com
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
name: Skills Directory
provenance_date: '2026-11-10'
provider_name: Skills Directory
provider_slug: skillsdirectory-com
slug: skillsdirectory-com-ai-preferences
source_date: '2026-11-10'
source_filename: skillsdirectory-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.skillsdirectory.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Skills Directory\naid: skillsdirectory-com\nurl: https://www.skillsdirectory.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Don't scrape the site in bulk\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.skillsdirectory.com/llms.txt\n  x-probed: https://www.skillsdirectory.com\n"
source_yaml_url: https://artifacts.apis.io/skillsdirectory-com/ai-preferences/skillsdirectory-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Skills Directory's own page on 2026-11-10.
synthetic: false
tags:
- Agent Skills
- AI Agents
- Claude
- Directory
- Security Scanning
---
