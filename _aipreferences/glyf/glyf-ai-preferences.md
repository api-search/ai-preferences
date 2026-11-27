---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: '"crawls," "scrapes," or "spiders" any page, data, or portion of the Service or Content (through manual or automated means);'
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
    x-probed: https://www.styleframe.ai
  train_ai:
    stance: prohibited
    text: Regardless of plan, the Company does not use your User Submissions or your Outputs to train artificial intelligence or machine learning models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Glyf
provenance_date: '2026-11-09'
provider_name: Glyf
provider_slug: glyf
slug: glyf-ai-preferences
source_date: '2026-11-09'
source_filename: glyf-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.styleframe.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Glyf\naid: glyf\nurl: https://www.styleframe.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: Regardless of plan, the Company does not use your User Submissions or your Outputs to train artificial intelligence\n    or machine learning models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: '\"crawls,\" \"scrapes,\" or \"spiders\" any page, data, or portion of the Service or Content (through manual\n    or automated means);'\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.styleframe.ai\n"
source_yaml_url: https://artifacts.apis.io/glyf/ai-preferences/glyf-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Glyf's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Creative Tools
- Motion Graphics
- Video Generation
- Generative AI
- Design
---
