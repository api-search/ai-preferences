---
api_specs:
- filename: disqus-categories-api-openapi.yml
  format: yaml
  label: Disqus Categories API
  slug: disqus-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disqus/openapi/disqus-categories-api-openapi.yml
- filename: disqus-forums-api-openapi.yml
  format: yaml
  label: Disqus Forums API
  slug: disqus-forums-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disqus/openapi/disqus-forums-api-openapi.yml
- filename: disqus-posts-api-openapi.yml
  format: yaml
  label: Disqus Posts API
  slug: disqus-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disqus/openapi/disqus-posts-api-openapi.yml
- filename: disqus-threads-api-openapi.yml
  format: yaml
  label: Disqus Threads API
  slug: disqus-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disqus/openapi/disqus-threads-api-openapi.yml
- filename: disqus-users-api-openapi.yml
  format: yaml
  label: Disqus Users API
  slug: disqus-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disqus/openapi/disqus-users-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: accessing any content on the Service through any technology or means other than those provided or authorized by the Service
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
    x-probed: https://disqus.com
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
name: Disqus
provenance_date: '2026-11-09'
provider_name: Disqus
provider_slug: disqus
slug: disqus-ai-preferences
source_date: '2026-11-09'
source_filename: disqus-ai-preferences.yml
source_heading: AI Preferences
source_page: https://help.disqus.com/en/articles/1717102-terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Disqus\naid: disqus\nurl: https://help.disqus.com/en/articles/1717102-terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: accessing any content on the Service through any technology or means other than those provided or authorized\n    by the Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: null\n  x-probed: https://disqus.com\n"
source_yaml_url: https://artifacts.apis.io/disqus/ai-preferences/disqus-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Disqus's own page on 2026-11-09.
synthetic: false
tags:
- Comments
- Community
- Discussions
- Publishing
- Audience Engagement
- Social
---
