---
api_specs:
- filename: agentcat-com-openapi-generated.yml
  format: yaml
  label: AgentCat API
  slug: agentcat-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentcat-com/openapi/_ae-authored/agentcat-com-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Access the service through scraping, crawlers, or other automated means not provided by us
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
    llms_txt_url: https://agentcat.com/llms.txt
    x-probed: https://agentcat.com
  train_ai:
    stance: conditional
    text: We may use Customer Data to train or fine-tune machine learning or artificial intelligence models solely for your benefit and use.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AgentCat
provenance_date: '2026-11-09'
provider_name: AgentCat
provider_slug: agentcat-com
slug: agentcat-com-ai-preferences
source_date: '2026-11-09'
source_filename: agentcat-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agentcat.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AgentCat\naid: agentcat-com\nurl: https://agentcat.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We may use Customer Data to train or fine-tune machine learning or artificial intelligence models solely\n    for your benefit and use.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Access the service through scraping, crawlers, or other automated means not provided by us\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://agentcat.com/llms.txt\n  x-probed: https://agentcat.com\n"
source_yaml_url: https://artifacts.apis.io/agentcat-com/ai-preferences/agentcat-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from AgentCat's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Analytics
- Observability
- Agent Experience
- Company
---
