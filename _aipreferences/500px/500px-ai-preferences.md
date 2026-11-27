---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: To use any robot, spider, scraper, crawler, bot, script, data-mining tool, or other automated means to access, monitor, search, copy, download, collect, extract, or otherwise interact with the Services, except as expressly authorized by us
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
    x-probed: https://500px.com
  train_ai:
    stance: prohibited
    text: To use, directly or indirectly, any Visual Content, metadata, user profile information, comments, or other materials or data obtained from the Services to develop, train, fine-tune, test, validate, evaluate, improve, or otherwise support any artificial intelligence, machine learning, generative AI, computer vision, multimodal, or other automated or computational model
  train_genai:
    stance: prohibited
    text: To use, directly or indirectly, any Visual Content, metadata, user profile information, comments, or other materials or data obtained from the Services to develop, train, fine-tune, test, validate, evaluate, improve, or otherwise support any artificial intelligence, machine learning, generative AI, computer vision, multimodal, or other automated or computational model
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: 500px
provenance_date: '2026-11-09'
provider_name: 500px
provider_slug: 500px
slug: 500px-ai-preferences
source_date: '2026-11-09'
source_filename: 500px-ai-preferences.yml
source_heading: AI Preferences
source_page: https://500px.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: 500px\naid: 500px\nurl: https://500px.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: To use, directly or indirectly, any Visual Content, metadata, user profile information, comments, or other\n    materials or data obtained from the Services to develop, train, fine-tune, test, validate, evaluate, improve,\n    or otherwise support any artificial intelligence, machine learning, generative AI, computer vision, multimodal,\n    or other automated or computational model\ntrain_genai:\n  stance: prohibited\n  text: To use, directly or indirectly, any Visual Content, metadata, user\
  \ profile information, comments, or other\n    materials or data obtained from the Services to develop, train, fine-tune, test, validate, evaluate, improve,\n    or otherwise support any artificial intelligence, machine learning, generative AI, computer vision, multimodal,\n    or other automated or computational model\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: To use any robot, spider, scraper, crawler, bot, script, data-mining tool, or other automated means to access,\n    monitor, search, copy, download, collect, extract, or otherwise interact with the Services, except as expressly\n    authorized by us\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://500px.com\n"
source_yaml_url: https://artifacts.apis.io/500px/ai-preferences/500px-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from 500px's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Photography
- Stock Photos
- Image Licensing
- Community
- Social Network
- Media
- Content
---
