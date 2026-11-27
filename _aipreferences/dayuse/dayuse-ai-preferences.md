---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not use any robot, spider, scraper, web crawler, data mining tool, artificial intelligence (AI) tool, or any other automated means or software to access, copy, or extract data from the Platform.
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
    x-probed: https://www.dayuse.com
  train_ai:
    stance: prohibited
    text: This prohibition expressly includes, but is not limited to, extracting or scraping data for the purpose of training, developing, or fine-tuning machine learning algorithms, Large Language Models (LLMs), or any generative AI technologies.
  train_genai:
    stance: prohibited
    text: This prohibition specifically covers the use of bots, software, or artificial intelligence tools, including for the purpose of training Large Language Models (LLMs) or generative technologies.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Dayuse
provenance_date: '2026-11-09'
provider_name: Dayuse
provider_slug: dayuse
slug: dayuse-ai-preferences
source_date: '2026-11-09'
source_filename: dayuse-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.dayuse.com/pages/dayuse/terms-privacy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Dayuse\naid: dayuse\nurl: https://www.dayuse.com/pages/dayuse/terms-privacy\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: This prohibition expressly includes, but is not limited to, extracting or scraping data for the purpose\n    of training, developing, or fine-tuning machine learning algorithms, Large Language Models (LLMs), or any generative\n    AI technologies.\ntrain_genai:\n  stance: prohibited\n  text: This prohibition specifically covers the use of bots, software, or artificial intelligence tools, including\n    for the purpose of training Large Language Models (LLMs) or generative\
  \ technologies.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not use any robot, spider, scraper, web crawler, data mining tool, artificial intelligence (AI)\n    tool, or any other automated means or software to access, copy, or extract data from the Platform.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.dayuse.com\n"
source_yaml_url: https://artifacts.apis.io/dayuse/ai-preferences/dayuse-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Dayuse's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Marketplace
- Travel
- Hospitality
- Hotels
- Booking
- Reservations
- Day Use
- Microstay
- Consumer
---
