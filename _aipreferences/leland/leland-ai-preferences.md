---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access, search, or otherwise use any portion of the Service through the use of any engine, software, tool, agent, device, or mechanism (including spiders, robots, crawlers, and data mining tools) other than the software or search agents provided by Leland
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Leland may use AI Technologies to analyze User Content and Transcriptions
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.joinleland.com
  train_ai:
    stance: allowed
    text: Leland may use User Content (including Transcriptions and Collaborative Content) and Derived Data to develop, provide, maintain, improve, and commercialize the Service and AI Technologies, including for model training
  train_genai:
    stance: allowed
    text: generative artificial intelligence models, recommendation systems
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Leland
provenance_date: '2026-11-09'
provider_name: Leland
provider_slug: leland
slug: leland-ai-preferences
source_date: '2026-11-09'
source_filename: leland-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.joinleland.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Leland\naid: leland\nurl: https://www.joinleland.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: Leland may use User Content (including Transcriptions and Collaborative Content) and Derived Data to develop,\n    provide, maintain, improve, and commercialize the Service and AI Technologies, including for model training\ntrain_genai:\n  stance: allowed\n  text: generative artificial intelligence models, recommendation systems\nai_use:\n  stance: allowed\n  text: Leland may use AI Technologies to analyze User Content and Transcriptions\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access, search, or otherwise use any portion of the Service through the use of any engine, software, tool,\n    agent, device, or mechanism (including spiders, robots, crawlers, and data mining tools) other than the software\n    or search agents provided by Leland\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.joinleland.com\n"
source_yaml_url: https://artifacts.apis.io/leland/ai-preferences/leland-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Leland's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Education
- Coaching
- Career Development
- Admissions
- Test Preparation
- Marketplace
- E-Learning
- Talent
- Artificial Intelligence
---
