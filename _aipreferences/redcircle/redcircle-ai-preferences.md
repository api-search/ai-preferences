---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use a robot, spider, manual and/or automatic processes, or devices to data-mine, data-crawl, scrape or index the Platform
  agent_onboarding:
    stance: prohibited
    text: You agree not to create an Account using a “bot” or any other form of automated fake profile creation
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
    x-probed: https://redcircle.com
  train_ai:
    stance: prohibited
    text: Access, copy, reproduce, use, or create derivative works of any Platform Content or User Content for purposes of training, any machine learning or artificial intelligence (AI) or similar technologies now known or hereafter devised
  train_genai:
    stance: prohibited
    text: technologies that are capable of generating works in the same style or genre as any of the foregoing (i.e., “generative AI”), whether for personal use, commercial use, or otherwise
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: RedCircle
provenance_date: '2026-11-10'
provider_name: RedCircle
provider_slug: redcircle
slug: redcircle-ai-preferences
source_date: '2026-11-10'
source_filename: redcircle-ai-preferences.yml
source_heading: AI Preferences
source_page: https://redcircle.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: RedCircle\naid: redcircle\nurl: https://redcircle.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: Access, copy, reproduce, use, or create derivative works of any Platform Content or User Content for purposes\n    of training, any machine learning or artificial intelligence (AI) or similar technologies now known or hereafter\n    devised\ntrain_genai:\n  stance: prohibited\n  text: technologies that are capable of generating works in the same style or genre as any of the foregoing (i.e.,\n    “generative AI”), whether for personal use, commercial use, or otherwise\n\
  ai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: You agree not to create an Account using a “bot” or any other form of automated fake profile creation\nagent_actions:\n  stance: prohibited\n  text: Use a robot, spider, manual and/or automatic processes, or devices to data-mine, data-crawl, scrape or index\n    the Platform\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://redcircle.com\n"
source_yaml_url: https://artifacts.apis.io/redcircle/ai-preferences/redcircle-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from RedCircle's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Podcasts
- Podcast Hosting
- Podcast Advertising
- Advertising
- Monetization
- Dynamic Ad Insertion
- Creator Economy
- Media
---
