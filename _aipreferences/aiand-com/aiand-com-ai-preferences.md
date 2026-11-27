---
api_specs:
- filename: aiand-com-files-api-openapi.yml
  format: yaml
  label: ai& Files API
  slug: aiand-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiand-com/openapi/aiand-com-files-api-openapi.yml
- filename: aiand-com-logs-api-openapi.yml
  format: yaml
  label: ai& Logs API
  slug: aiand-com-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiand-com/openapi/aiand-com-logs-api-openapi.yml
- filename: aiand-com-openai-api-openapi.yml
  format: yaml
  label: ai& Openai API
  slug: aiand-com-openai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiand-com/openapi/aiand-com-openai-api-openapi.yml
- filename: aiand-com-uploads-api-openapi.yml
  format: yaml
  label: ai& Uploads API
  slug: aiand-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiand-com/openapi/aiand-com-uploads-api-openapi.yml
- filename: aiand-com-videos-api-openapi.yml
  format: yaml
  label: ai& Videos API
  slug: aiand-com-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiand-com/openapi/aiand-com-videos-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: scrape, crawl, index, harvest, or systematically extract content or data from the Website by automated means, except as authorized by us or permitted by applicable law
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
    llms_txt_url: https://www.aiand.com/llms.txt
    x-probed: https://www.aiand.com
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
name: ai&
provenance_date: '2026-11-09'
provider_name: ai&
provider_slug: aiand-com
slug: aiand-com-ai-preferences
source_date: '2026-11-09'
source_filename: aiand-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.aiand.com/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ai&\naid: aiand-com\nurl: https://www.aiand.com/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: scrape, crawl, index, harvest, or systematically extract content or data from the Website by automated means,\n    except as authorized by us or permitted by applicable law\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://www.aiand.com/llms.txt\n  x-probed: https://www.aiand.com\n"
source_yaml_url: https://artifacts.apis.io/aiand-com/ai-preferences/aiand-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from ai&'s own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Japan
- Inference
- Machine Learning
- Startups
---
