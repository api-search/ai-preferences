---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (11) use the Services or the Content to phish, pharm, pretext, spider, crawl, or scrape;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Customer hereby authorizes Strada to share the Customer’s Prompts, including without limitation any Customer Data contained in such Prompts, with Third-Party Models.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.getstrada.com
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
name: Strada
provenance_date: '2026-11-09'
provider_name: Strada
provider_slug: getstrada
slug: getstrada-ai-preferences
source_date: '2026-11-09'
source_filename: getstrada-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.getstrada.com/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Strada\naid: getstrada\nurl: https://www.getstrada.com/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Customer hereby authorizes Strada to share the Customer’s Prompts, including without limitation any\n    Customer Data contained in such Prompts, with Third-Party Models.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (11) use the Services or the Content to phish, pharm, pretext, spider, crawl, or scrape;\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.getstrada.com\n"
source_yaml_url: https://artifacts.apis.io/getstrada/ai-preferences/getstrada-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Strada's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Insurance
- Automation
- Platform
---
