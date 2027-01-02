---
api_specs:
- filename: perplexity-asyncapi.yml
  format: yaml
  label: Perplexity Async Chat Completions API
  slug: async-chat-completions-api
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/perplexity/refs/heads/main/asyncapi/perplexity-asyncapi.yml
- filename: perplexity-asyncapi.yml
  format: yaml
  label: Perplexity Responses API
  slug: responses-api
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/perplexity/refs/heads/main/asyncapi/perplexity-asyncapi.yml
- filename: perplexity-agent-api-openapi.yml
  format: yaml
  label: Perplexity Agent API
  slug: perplexity-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perplexity/openapi/perplexity-agent-api-openapi.yml
- filename: perplexity-async-api-openapi.yml
  format: yaml
  label: Perplexity Async API
  slug: perplexity-async-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perplexity/openapi/perplexity-async-api-openapi.yml
- filename: perplexity-contextualizedembeddings-api-openapi.yml
  format: yaml
  label: Perplexity Contextualizedembeddings API
  slug: perplexity-contextualizedembeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perplexity/openapi/perplexity-contextualizedembeddings-api-openapi.yml
- filename: perplexity-embeddings-api-openapi.yml
  format: yaml
  label: Perplexity Embeddings API
  slug: perplexity-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perplexity/openapi/perplexity-embeddings-api-openapi.yml
- filename: perplexity-models-api-openapi.yml
  format: yaml
  label: Perplexity Models API
  slug: perplexity-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perplexity/openapi/perplexity-models-api-openapi.yml
- filename: perplexity-search-api-openapi.yml
  format: yaml
  label: Perplexity Search API
  slug: perplexity-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perplexity/openapi/perplexity-search-api-openapi.yml
- filename: perplexity-decisions-api-openapi.yml
  format: yaml
  label: Perplexity Decisions API
  slug: perplexity-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perplexity/openapi/perplexity-decisions-api-openapi.yml
- filename: perplexity-sonar-api-openapi.yml
  format: yaml
  label: Perplexity Sonar API
  slug: perplexity-sonar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perplexity/openapi/perplexity-sonar-api-openapi.yml
- filename: perplexity-admin-api-openapi.yml
  format: yaml
  label: Perplexity Admin API
  slug: perplexity-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perplexity/openapi/perplexity-admin-api-openapi.yml
- filename: perplexity-analytics-api-openapi.yml
  format: yaml
  label: Perplexity Analytics API
  slug: perplexity-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perplexity/openapi/perplexity-analytics-api-openapi.yml
- filename: perplexity-batches-api-openapi.yml
  format: yaml
  label: Perplexity Batches API
  slug: perplexity-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perplexity/openapi/perplexity-batches-api-openapi.yml
- filename: perplexity-skills-api-openapi.yml
  format: yaml
  label: Perplexity Skills API
  slug: perplexity-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perplexity/openapi/perplexity-skills-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    source: https://www.perplexity.ai/hub/legal/terms-of-service
    stance: prohibited
    text: use any robot, spider, crawlers, scraper, or other automatic device, process, software or queries that intercepts, “mines,” scrapes, extracts, or otherwise accesses the Services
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
    llms_txt_url: null
    x-probed: https://www.perplexity.ai
  train_ai:
    stance: prohibited
    text: Perplexity shall not use (or authorize third parties to use) Customer Content to train, retrain, fine-tune or otherwise improve any generative artificial intelligence models.
  train_genai:
    stance: prohibited
    text: Perplexity shall not use (or authorize third parties to use) Customer Content to train, retrain, fine-tune or otherwise improve any generative artificial intelligence models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Perplexity
provenance_date: '2026-11-10'
provider_name: Perplexity
provider_slug: perplexity
slug: perplexity-ai-preferences
source_date: '2026-11-10'
source_filename: perplexity-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.perplexity.ai/hub/legal/perplexity-api-terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Perplexity\naid: perplexity\nurl: https://www.perplexity.ai/hub/legal/perplexity-api-terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://www.perplexity.ai/hub/legal/perplexity-api-terms-of-service\n  - https://www.perplexity.ai/hub/legal/terms-of-service\ntrain_ai:\n  stance: prohibited\n  text: Perplexity shall not use (or authorize third parties to use) Customer Content to train, retrain, fine-tune\n    or otherwise improve any generative artificial intelligence models.\ntrain_genai:\n  stance: prohibited\n  text: Perplexity shall not use (or authorize third parties to use) Customer Content\
  \ to train, retrain, fine-tune\n    or otherwise improve any generative artificial intelligence models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, crawlers, scraper, or other automatic device, process, software or queries that intercepts,\n    “mines,” scrapes, extracts, or otherwise accesses the Services\n  source: https://www.perplexity.ai/hub/legal/terms-of-service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.perplexity.ai\n"
source_yaml_url: https://artifacts.apis.io/perplexity/ai-preferences/perplexity-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Perplexity's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- LLM
- Search
- Agents
- Embeddings
- Research
- Agentic Commerce
- Foundation Models
---
