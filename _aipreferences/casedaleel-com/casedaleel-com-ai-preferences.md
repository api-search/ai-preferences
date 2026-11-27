---
api_specs:
- filename: casedaleel-com-public-api-openapi.yml
  format: yaml
  label: CaseDaleel Public API
  slug: casedaleel-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casedaleel-com/openapi/casedaleel-com-public-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape, crawl or bulk-extract content, or use automated means to create accounts or submit cases;
  agent_onboarding:
    stance: prohibited
    text: use automated means to create accounts or submit cases;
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
    llms_txt_url: https://casedaleel.com/llms.txt
    x-probed: https://casedaleel.com
  train_ai:
    stance: prohibited
    text: We do not use your content to train AI models,
  train_genai:
    stance: prohibited
    text: We do not use your content to train AI models,
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: CaseDaleel
provenance_date: '2026-11-09'
provider_name: CaseDaleel
provider_slug: casedaleel-com
slug: casedaleel-com-ai-preferences
source_date: '2026-11-09'
source_filename: casedaleel-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://casedaleel.com/en/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CaseDaleel\naid: casedaleel-com\nurl: https://casedaleel.com/en/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your content to train AI models,\ntrain_genai:\n  stance: prohibited\n  text: We do not use your content to train AI models,\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: use automated means to create accounts or submit cases;\nagent_actions:\n  stance: prohibited\n  text: scrape, crawl or bulk-extract content, or use automated means to create accounts or submit cases;\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://casedaleel.com/llms.txt\n  x-probed: https://casedaleel.com\n"
source_yaml_url: https://artifacts.apis.io/casedaleel-com/ai-preferences/casedaleel-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from CaseDaleel's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Legal
- Legal Tech
- United Arab Emirates
- Lawyer Matching
- Artificial Intelligence
- Employment Law
- MCP
---
