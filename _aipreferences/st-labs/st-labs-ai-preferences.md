---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape, crawl, or use automated means to extract content from our website or Services for the purpose of training, fine-tuning, or building machine learning or AI models
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: AI systems may access and reference our publicly available content for the purpose of answering user queries, provided that responses clearly attribute the source to STLabs and link to the original content where possible.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://stlabs.com/llms.txt
    x-probed: https://stlabs.com
  train_ai:
    stance: prohibited
    text: You may not use content from our website or Services to train, fine-tune, or otherwise build machine learning or artificial intelligence models without our prior written consent.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ST Labs
provenance_date: '2026-11-10'
provider_name: ST Labs
provider_slug: st-labs
slug: st-labs-ai-preferences
source_date: '2026-11-10'
source_filename: st-labs-ai-preferences.yml
source_heading: AI Preferences
source_page: https://stlabs.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ST Labs\naid: st-labs\nurl: https://stlabs.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You may not use content from our website or Services to train, fine-tune, or otherwise build machine learning\n    or artificial intelligence models without our prior written consent.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: AI systems may access and reference our publicly available content for the purpose of answering user queries,\n    provided that responses clearly attribute the source to STLabs and link to the original content where possible.\n\
  agent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scrape, crawl, or use automated means to extract content from our website or Services for the purpose of\n    training, fine-tuning, or building machine learning or AI models\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://stlabs.com/llms.txt\n  x-probed: https://stlabs.com\n"
source_yaml_url: https://artifacts.apis.io/st-labs/ai-preferences/st-labs-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from ST Labs's own page on 2026-11-10.
synthetic: false
tags:
- Company
- ITSM
- IT Operations
- AI Agents
- Workflow Automation
- Service Desk
- Digital Twin
- Enterprise Software
---
