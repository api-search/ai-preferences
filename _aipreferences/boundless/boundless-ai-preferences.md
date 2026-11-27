---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: using any engine, software, tool, agent or other device or mechanism (including without limitation browsers, spiders, robots, avatars or intelligent agents) to access, navigate, or search the Site, other than generally available third-party web browsers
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
    content_signals: true
    llms_txt_url: null
    x-probed: https://www.boundless.com
  train_ai:
    stance: prohibited
    text: using or attempting to use any Boundless Content, User Content, or any other data or information found on or accessed through the Site or Services as input into or for the development or training of generative artificial intelligence, machine learning, algorithms, software, or related technologies
  train_genai:
    stance: prohibited
    text: as input into or for the development or training of generative artificial intelligence, machine learning, algorithms, software, or related technologies
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Boundless
provenance_date: '2026-11-09'
provider_name: Boundless
provider_slug: boundless
slug: boundless-ai-preferences
source_date: '2026-11-09'
source_filename: boundless-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.boundless.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Boundless\naid: boundless\nurl: https://www.boundless.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: using or attempting to use any Boundless Content, User Content, or any other data or information found on\n    or accessed through the Site or Services as input into or for the development or training of generative artificial\n    intelligence, machine learning, algorithms, software, or related technologies\ntrain_genai:\n  stance: prohibited\n  text: as input into or for the development or training of generative artificial intelligence, machine learning,\n\
  \    algorithms, software, or related technologies\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: using any engine, software, tool, agent or other device or mechanism (including without limitation browsers,\n    spiders, robots, avatars or intelligent agents) to access, navigate, or search the Site, other than generally\n    available third-party web browsers\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.boundless.com\n"
source_yaml_url: https://artifacts.apis.io/boundless/ai-preferences/boundless-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Boundless's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Immigration Tech
- Immigration
- Legal Tech
- Visa
- Green Cards
- Citizenship
- Global Mobility
- Case Management
---
