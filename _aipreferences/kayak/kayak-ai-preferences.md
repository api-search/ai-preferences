---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape, harvest, deep-link to, train AI on, or otherwise use automated tools on our Site without our written permission.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Some features on our Site use artificial intelligence (" AI "), including third parties' large language models (" LLMs "), which process information you submit (" Inputs ") and generate content in return (" Outputs ").
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.kayak.com/llms.txt
    x-probed: https://www.kayak.com
  train_ai:
    stance: prohibited
    text: Scrape, harvest, deep-link to, train AI on, or otherwise use automated tools on our Site without our written permission.
  train_genai:
    stance: conditional
    text: Use AI Outputs to train, develop, or improve any AI model, dataset, or service that competes with KAYAK or our licensors.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Kayak
provenance_date: '2026-11-09'
provider_name: Kayak
provider_slug: kayak
slug: kayak-ai-preferences
source_date: '2026-11-09'
source_filename: kayak-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.kayak.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Kayak\naid: kayak\nurl: https://www.kayak.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Scrape, harvest, deep-link to, train AI on, or otherwise use automated tools on our Site without our written\n    permission.\ntrain_genai:\n  stance: conditional\n  text: Use AI Outputs to train, develop, or improve any AI model, dataset, or service that competes with KAYAK\n    or our licensors.\nai_use:\n  stance: allowed\n  text: Some features on our Site use artificial intelligence (\" AI \"), including third parties' large language\n    models (\" LLMs \"), which process information\
  \ you submit (\" Inputs \") and generate content in return (\" Outputs\n    \").\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scrape, harvest, deep-link to, train AI on, or otherwise use automated tools on our Site without our written\n    permission.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.kayak.com/llms.txt\n  x-probed: https://www.kayak.com\n"
source_yaml_url: https://artifacts.apis.io/kayak/ai-preferences/kayak-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Kayak's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Travel
- Metasearch
- Flights
- Hotels
- Car Rental
- Travel Search
- Price Comparison
- Booking Holdings
- Artificial Intelligence
---
