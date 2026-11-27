---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You must not use any bot, script, scraper or other automated means to access or interact with the Services, except through an interface or API that Zaapi has expressly made available to you.
  agent_onboarding:
    stance: prohibited
    text: using bots, scripts or automated means to register accounts or distribute Referral Codes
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
    llms_txt_url: https://www.zaapi.com/llms.txt
    x-probed: https://www.zaapi.com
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
name: Zaapi
provenance_date: '2026-11-10'
provider_name: Zaapi
provider_slug: zaapi
slug: zaapi-ai-preferences
source_date: '2026-11-10'
source_filename: zaapi-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.zaapi.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Zaapi\naid: zaapi\nurl: https://www.zaapi.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: using bots, scripts or automated means to register accounts or distribute Referral Codes\nagent_actions:\n  stance: prohibited\n  text: You must not use any bot, script, scraper or other automated means to access or interact with the Services,\n    except through an interface or API that Zaapi has expressly made available to you.\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.zaapi.com/llms.txt\n  x-probed: https://www.zaapi.com\n"
source_yaml_url: https://artifacts.apis.io/zaapi/ai-preferences/zaapi-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Zaapi's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Applicative Saas
- Conversational AI
- Chat Commerce
- Customer Communication
- E-Commerce
- Omnichannel Messaging
- Southeast Asia
- Small Business
---
