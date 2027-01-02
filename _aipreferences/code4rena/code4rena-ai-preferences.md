---
api_specs:
- filename: code4rena-openapi-generated.yml
  format: yaml
  label: Code4rena API
  slug: code4rena-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/code4rena/openapi/_ae-authored/code4rena-openapi-generated.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not, and may not permit any third party, bot, or agent, to, access, search, scrape, crawl, or index the Services or any C4 Content by automated means (including bots, AI agents, or similar tools)
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: create embeddings, feature vectors, or other derived datasets from the Services, any C4 Content, or any Submissions for use with such models
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://code4rena.com
  train_ai:
    stance: prohibited
    text: 'you may not, and may not permit any third party to: (i) use the Services, any C4 Content, or any Submissions to train, fine-tune, evaluate, or otherwise improve any machine-learning, large-language, foundation, or similar artificial-intelligence model'
  train_genai:
    stance: prohibited
    text: use the Services, any C4 Content, or any Submissions to train, fine-tune, evaluate, or otherwise improve any machine-learning, large-language, foundation, or similar artificial-intelligence model
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Code4rena
provenance_date: '2026-11-09'
provider_name: Code4rena
provider_slug: code4rena
slug: code4rena-ai-preferences
source_date: '2026-11-09'
source_filename: code4rena-ai-preferences.yml
source_heading: AI Preferences
source_page: https://docs.code4rena.com/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Code4rena\naid: code4rena\nurl: https://docs.code4rena.com/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: 'you may not, and may not permit any third party to: (i) use the Services, any C4 Content, or any Submissions\n    to train, fine-tune, evaluate, or otherwise improve any machine-learning, large-language, foundation, or similar\n    artificial-intelligence model'\ntrain_genai:\n  stance: prohibited\n  text: use the Services, any C4 Content, or any Submissions to train, fine-tune, evaluate, or otherwise improve\n    any machine-learning, large-language, foundation,\
  \ or similar artificial-intelligence model\nai_use:\n  stance: prohibited\n  text: create embeddings, feature vectors, or other derived datasets from the Services, any C4 Content, or any\n    Submissions for use with such models\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not, and may not permit any third party, bot, or agent, to, access, search, scrape, crawl, or index\n    the Services or any C4 Content by automated means (including bots, AI agents, or similar tools)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://code4rena.com\n"
source_yaml_url: https://artifacts.apis.io/code4rena/ai-preferences/code4rena-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Code4rena's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Security
- Smart Contracts
- Web3
- DeFi
- Auditing
- Bug Bounty
- Blockchain
---
