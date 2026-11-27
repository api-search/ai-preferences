---
api_specs:
- filename: scribe-documents-api-openapi.yml
  format: yaml
  label: Scribe Documents API
  slug: scribe-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribe/openapi/scribe-documents-api-openapi.yml
- filename: scribe-search-api-openapi.yml
  format: yaml
  label: Scribe Search API
  slug: scribe-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribe/openapi/scribe-search-api-openapi.yml
- filename: scribe-teams-api-openapi.yml
  format: yaml
  label: Scribe Teams API
  slug: scribe-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribe/openapi/scribe-teams-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any manual or automated software, agents, devices or other processes (including but not limited to spiders, robots, scrapers, crawlers, avatars, data mining tools or the like) to “scrape” or download data from any Company Properties
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: as prompts, completions, training data, evaluation data, synthetic data, test cases, labels, reward signals, or retrieval corpus for any such system
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://scribe.com
  train_ai:
    stance: prohibited
    text: to develop, maintain, train, fine-tune, distill, ground, augment, evaluate, validate, or improve any machine learning model, large language model, foundation model, agent, or other artificial intelligence or machine-learning system, or as prompts, completions, training data, evaluation data, synthetic data, test cases, labels, reward signals, or retrieval corpus for any such system, except solely as expressly authorized in writing by Scribe
  train_genai:
    stance: prohibited
    text: to develop, maintain, train, fine-tune, distill, ground, augment, evaluate, validate, or improve any machine learning model, large language model, foundation model
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Scribe
provenance_date: '2026-11-10'
provider_name: Scribe
provider_slug: scribe
slug: scribe-ai-preferences
source_date: '2026-11-10'
source_filename: scribe-ai-preferences.yml
source_heading: AI Preferences
source_page: https://scribe.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Scribe\naid: scribe\nurl: https://scribe.com/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: to develop, maintain, train, fine-tune, distill, ground, augment, evaluate, validate, or improve any machine\n    learning model, large language model, foundation model, agent, or other artificial intelligence or machine-learning\n    system, or as prompts, completions, training data, evaluation data, synthetic data, test cases, labels, reward\n    signals, or retrieval corpus for any such system, except solely as expressly authorized in writing by Scribe\ntrain_genai:\n\
  \  stance: prohibited\n  text: to develop, maintain, train, fine-tune, distill, ground, augment, evaluate, validate, or improve any machine\n    learning model, large language model, foundation model\nai_use:\n  stance: prohibited\n  text: as prompts, completions, training data, evaluation data, synthetic data, test cases, labels, reward signals,\n    or retrieval corpus for any such system\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any manual or automated software, agents, devices or other processes (including but not limited to spiders,\n    robots, scrapers, crawlers, avatars, data mining tools or the like) to “scrape” or download data from any Company\n    Properties\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://scribe.com\n"
source_yaml_url: https://artifacts.apis.io/scribe/ai-preferences/scribe-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Scribe's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Documentation
- Knowledge Management
- Search
- Workflows
- Process Documentation
- Enterprise
---
