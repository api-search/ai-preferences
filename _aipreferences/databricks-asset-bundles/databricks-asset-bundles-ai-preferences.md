---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, crawler, scraper, deep-link, page-scrape, site search/retrieval application or other manual or automated device, program, algorithm or methodology or interface not provided by us to access, acquire, copy, retrieve, index, scrape, data mine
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
    llms_txt_url: https://www.databricks.com/llms.txt
    x-probed: https://www.databricks.com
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
name: Databricks Asset Bundles
provenance_date: '2026-11-09'
provider_name: Databricks Asset Bundles
provider_slug: databricks-asset-bundles
slug: databricks-asset-bundles-ai-preferences
source_date: '2026-11-09'
source_filename: databricks-asset-bundles-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.databricks.com/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Databricks Asset Bundles\naid: databricks-asset-bundles\nurl: https://www.databricks.com/legal/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, crawler, scraper, deep-link, page-scrape, site search/retrieval application or other\n    manual or automated device, program, algorithm or methodology or interface not provided by us to access, acquire,\n    copy, retrieve,\
  \ index, scrape, data mine\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.databricks.com/llms.txt\n  x-probed: https://www.databricks.com\n"
source_yaml_url: https://artifacts.apis.io/databricks-asset-bundles/ai-preferences/databricks-asset-bundles-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Databricks Asset Bundles's own page on 2026-11-09.
synthetic: false
tags:
- CI/CD
- Data Engineering
- Databricks
- Deployment
- Infrastructure as Code
- Job
- Machine Learning
- MLOps
- Pipelines
- Workflows
---
