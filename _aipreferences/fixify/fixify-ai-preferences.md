---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: “crawl,” “scrape,” or “spider” any information, data, or content available through the Platform
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Platform may utilize certain third-party subprocessors listed at the Trust Center, as well as proprietary and existing large language models trained and improved by machine learning, to access and process Customer Data.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.fixify.com/llms.txt
    x-probed: https://www.fixify.com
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
name: Fixify
provenance_date: '2026-11-09'
provider_name: Fixify
provider_slug: fixify
slug: fixify-ai-preferences
source_date: '2026-11-09'
source_filename: fixify-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.fixify.com/msa
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Fixify\naid: fixify\nurl: https://www.fixify.com/msa\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Platform may utilize certain third-party subprocessors listed at the Trust Center, as well as proprietary\n    and existing large language models trained and improved by machine learning, to access and process Customer\n    Data.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: “crawl,” “scrape,” or “spider” any information, data, or content available\
  \ through the Platform\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.fixify.com/llms.txt\n  x-probed: https://www.fixify.com\n"
source_yaml_url: https://artifacts.apis.io/fixify/ai-preferences/fixify-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Fixify's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Infrastructure
- ITSM
- Help Desk
- IT Automation
- Artificial Intelligence
- Support
- Software-as-a-Service
---
