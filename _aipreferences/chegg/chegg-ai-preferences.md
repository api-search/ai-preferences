---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You agree not to view, copy, screenshot, or procure content or information from the Services by automated means (such as scripts, bots, spiders, crawlers, or scrapers)
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: incorporate the User Content into answers, replies, and other outputs from the AI-Assisted Features or Chegg's other services.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.chegg.com
  train_ai:
    stance: allowed
    text: you expressly grant to Chegg the right to use User Content submitted to such AI-Assisted Features to train Chegg's artificial intelligence (AI) and other large language model (LLM) technologies
  train_genai:
    stance: allowed
    text: you expressly grant to Chegg the right to use User Content submitted to such AI-Assisted Features to train Chegg's artificial intelligence (AI) and other large language model (LLM) technologies
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Chegg
provenance_date: '2026-11-09'
provider_name: Chegg
provider_slug: chegg
slug: chegg-ai-preferences
source_date: '2026-11-09'
source_filename: chegg-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.chegg.com/en-US/termsofuse
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Chegg\naid: chegg\nurl: https://www.chegg.com/en-US/termsofuse\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: you expressly grant to Chegg the right to use User Content submitted to such AI-Assisted Features to train\n    Chegg's artificial intelligence (AI) and other large language model (LLM) technologies\ntrain_genai:\n  stance: allowed\n  text: you expressly grant to Chegg the right to use User Content submitted to such AI-Assisted Features to train\n    Chegg's artificial intelligence (AI) and other large language model (LLM) technologies\nai_use:\n  stance: allowed\n\
  \  text: incorporate the User Content into answers, replies, and other outputs from the AI-Assisted Features or Chegg's\n    other services.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You agree not to view, copy, screenshot, or procure content or information from the Services by automated\n    means (such as scripts, bots, spiders, crawlers, or scrapers)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.chegg.com\n"
source_yaml_url: https://artifacts.apis.io/chegg/ai-preferences/chegg-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Chegg's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Consumer
- Education
- EdTech
- Learning
- Students
- Homework Help
- Textbooks
---
