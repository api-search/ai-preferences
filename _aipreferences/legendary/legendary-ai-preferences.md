---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any bots, scripts, spiders, crawlers, scrapers, artificial-intelligence agents, or other automated means to access the Website, or otherwise engage in any ‘data scraping’ or data gathering practices with respect to the Website, except ordinary search-engine indexing that complies with our robots.txt and similar instructions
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
    x-probed: https://www.legendary.com
  train_ai:
    stance: prohibited
    text: Without Legend’s prior written consent, you may not use the Website or Content to develop, train, fine-tune, or improve any artificial-intelligence or machine-learning model or system.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Legendary Entertainment
provenance_date: '2026-11-09'
provider_name: Legendary Entertainment
provider_slug: legendary
slug: legendary-ai-preferences
source_date: '2026-11-09'
source_filename: legendary-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.legendary.com/about/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Legendary Entertainment\naid: legendary\nurl: https://www.legendary.com/about/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Without Legend’s prior written consent, you may not use the Website or Content to develop, train, fine-tune,\n    or improve any artificial-intelligence or machine-learning model or system.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any bots, scripts, spiders, crawlers, scrapers, artificial-intelligence agents,\
  \ or other automated means\n    to access the Website, or otherwise engage in any ‘data scraping’ or data gathering practices with respect to\n    the Website, except ordinary search-engine indexing that complies with our robots.txt and similar instructions\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.legendary.com\n"
source_yaml_url: https://artifacts.apis.io/legendary/ai-preferences/legendary-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Legendary Entertainment's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Consumer
- Media
- Entertainment
- Film
- Television
- Comics
- Content
- Publishing
- WordPress
---
