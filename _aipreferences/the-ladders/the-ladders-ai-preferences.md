---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, scraper or other automated means to access the Site.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: We may give you the opportunity to use artificial intelligence (“AI”) features and tools through our Services
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.theladders.com
  train_ai:
    stance: prohibited
    text: Develop, create, train, test, or improve any machine learning algorithms, AI systems (including architectures, models, and weights) or any products or services that compete with Ladders’ or its affiliate’s products or services;
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: The Ladders
provenance_date: '2026-11-10'
provider_name: The Ladders
provider_slug: the-ladders
slug: the-ladders-ai-preferences
source_date: '2026-11-10'
source_filename: the-ladders-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.theladders.com/corporate/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: The Ladders\naid: the-ladders\nurl: https://www.theladders.com/corporate/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: Develop, create, train, test, or improve any machine learning algorithms, AI systems (including architectures,\n    models, and weights) or any products or services that compete with Ladders’ or its affiliate’s products or services;\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: We may give you the opportunity to use artificial intelligence (“AI”) features and tools through our Services\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, scraper or other automated means to access the Site.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.theladders.com\n"
source_yaml_url: https://artifacts.apis.io/the-ladders/ai-preferences/the-ladders-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from The Ladders's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Consumer
- Job
- Careers
- Recruiting
- Job Search
- Executive Jobs
- Employment
- Human Resources
---
