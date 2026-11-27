---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use or attempt to use any engine, software, tool, agent, data, or other device or mechanism (including browsers, spiders, robots, avatars, or intelligent agents) to navigate or search the Platform
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: prohibited
    text: Use a buying agent to conduct transactions on the Platform
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://mealplanet.com
  train_ai:
    stance: prohibited
    text: User shall not conduct, facilitate, authorize or permit any text or data mining or web scraping in relation to the Platform or any services provided via, or in relation to, the Platform.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: MEAL PLANET
provenance_date: '2026-11-10'
provider_name: MEAL PLANET
provider_slug: meal-planet-holding-ltd
slug: meal-planet-holding-ltd-ai-preferences
source_date: '2026-11-10'
source_filename: meal-planet-holding-ltd-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.mealplanet.com/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: MEAL PLANET\naid: meal-planet-holding-ltd\nurl: https://www.mealplanet.com/terms-and-conditions/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: User shall not conduct, facilitate, authorize or permit any text or data mining or web scraping in relation\n    to the Platform or any services provided via, or in relation to, the Platform.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use or attempt to use any engine, software, tool, agent, data, or\
  \ other device or mechanism (including browsers,\n    spiders, robots, avatars, or intelligent agents) to navigate or search the Platform\nagent_purchases:\n  stance: prohibited\n  text: Use a buying agent to conduct transactions on the Platform\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://mealplanet.com\n"
source_yaml_url: https://artifacts.apis.io/meal-planet-holding-ltd/ai-preferences/meal-planet-holding-ltd-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from MEAL PLANET's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Food Tech
- Meal Delivery
- Meal Plans
- Marketplace
- Subscription
- Consumer App
- United Arab Emirates
- Food
---
