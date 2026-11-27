---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You will not crawl, scrape, cache, or otherwise access any content or information (including User Content) on the Services via automated means.
  agent_onboarding:
    stance: prohibited
    text: You will not create an Account through any unauthorized means, including but not limited to, by using an automated device, script, bot, spider, crawler, or scraper.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.iconichearts.com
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
name: Iconic Hearts
provenance_date: '2026-11-09'
provider_name: Iconic Hearts
provider_slug: iconic-hearts
slug: iconic-hearts-ai-preferences
source_date: '2026-11-09'
source_filename: iconic-hearts-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.iconichearts.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Iconic Hearts\naid: iconic-hearts\nurl: https://www.iconichearts.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: You will not create an Account through any unauthorized means, including but not limited to, by using an\n    automated device, script, bot, spider, crawler, or scraper.\nagent_actions:\n  stance: prohibited\n  text: You will not crawl, scrape, cache, or otherwise access any content or information (including User Content)\n\
  \    on the Services via automated means.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.iconichearts.com\n"
source_yaml_url: https://artifacts.apis.io/iconic-hearts/ai-preferences/iconic-hearts-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Iconic Hearts's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Social
- Platform
- Gen Alpha
- Mobile
---
