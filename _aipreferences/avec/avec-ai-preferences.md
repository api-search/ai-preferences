---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any manual or automated software, devices or other processes (including but not limited to spiders, robots, scrapers, crawlers, avatars, data mining tools, or the like) to “scrape” or download data from any web pages contained in the Service
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: the Service utilizes artificial intelligence (“AI”) technology, including third-party AI services
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.avec.ai
  train_ai:
    stance: conditional
    text: use the Service or any Results to develop, improve, or otherwise inform any product or service that competes with Avec or our third-party AI service providers, including to develop AI models that compete with Avec or our third-party AI service providers, products, and services
  train_genai:
    stance: conditional
    text: including to develop AI models that compete with Avec or our third-party AI service providers, products, and services
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Avec
provenance_date: '2026-11-09'
provider_name: Avec
provider_slug: avec
slug: avec-ai-preferences
source_date: '2026-11-09'
source_filename: avec-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.avec.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Avec\naid: avec\nurl: https://www.avec.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: use the Service or any Results to develop, improve, or otherwise inform any product or service that competes\n    with Avec or our third-party AI service providers, including to develop AI models that compete with Avec or\n    our third-party AI service providers, products, and services\ntrain_genai:\n  stance: conditional\n  text: including to develop AI models that compete with Avec or our third-party AI service providers, products,\n    and services\nai_use:\n  stance:\
  \ allowed\n  text: the Service utilizes artificial intelligence (“AI”) technology, including third-party AI services\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any manual or automated software, devices or other processes (including but not limited to spiders,\n    robots, scrapers, crawlers, avatars, data mining tools, or the like) to “scrape” or download data from any web\n    pages contained in the Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.avec.ai\n"
source_yaml_url: https://artifacts.apis.io/avec/ai-preferences/avec-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Avec's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Email
- Productivity
- Artificial Intelligence
- Gmail
- Email Management
- Consumer Applications
- iOS
---
