---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: access, monitor, scrape, crawl, or copy any content or information on the Service using any robot, spider, scraper, crawler, AI agent or other automated means
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: to create and share Customer Data, in each case including by means of Supermetrics AI or Third-Party AI Features.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://supermetrics.com/llms.txt
    x-probed: https://supermetrics.com
  train_ai:
    stance: prohibited
    text: use the Service or any Supermetrics information, documentation, content or other materials to train, fine-tune or otherwise develop any artificial intelligence or machine-learning technology, or knowingly allow any third-party to do the same.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Supermetrics
provenance_date: '2026-11-10'
provider_name: Supermetrics
provider_slug: supermetrics
slug: supermetrics-ai-preferences
source_date: '2026-11-10'
source_filename: supermetrics-ai-preferences.yml
source_heading: AI Preferences
source_page: https://supermetrics.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Supermetrics\naid: supermetrics\nurl: https://supermetrics.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: use the Service or any Supermetrics information, documentation, content or other materials to train, fine-tune\n    or otherwise develop any artificial intelligence or machine-learning technology, or knowingly allow any third-party\n    to do the same.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: to create and share Customer Data, in each case including by means of Supermetrics AI or Third-Party AI\n \
  \   Features.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: access, monitor, scrape, crawl, or copy any content or information on the Service using any robot, spider,\n    scraper, crawler, AI agent or other automated means\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://supermetrics.com/llms.txt\n  x-probed: https://supermetrics.com\n"
source_yaml_url: https://artifacts.apis.io/supermetrics/ai-preferences/supermetrics-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Supermetrics's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Marketing
- Analytics
- Advertising
- Data
- Reporting
- Business Intelligence
- Data Warehouse
---
