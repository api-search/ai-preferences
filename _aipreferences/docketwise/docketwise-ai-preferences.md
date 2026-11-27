---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, or other automated device, process, or means to access, retrieve, scan, scrape, index the Platform;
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
    llms_txt_url: https://www.docketwise.com/llms.txt
    x-probed: https://docketwise.com
  train_ai:
    stance: conditional
    text: we will retain a perpetual, irrevocable license to use aggregated and anonymized versions of the Customer Content—excluding Personal Information—only for our internal business use to improve and develop our Platform.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Docketwise
provenance_date: '2026-11-09'
provider_name: Docketwise
provider_slug: docketwise
slug: docketwise-ai-preferences
source_date: '2026-11-09'
source_filename: docketwise-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.8am.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Docketwise\naid: docketwise\nurl: https://www.8am.com/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: we will retain a perpetual, irrevocable license to use aggregated and anonymized versions of the Customer\n    Content—excluding Personal Information—only for our internal business use to improve and develop our Platform.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, or other automated\
  \ device, process, or means to access, retrieve, scan, scrape, index\n    the Platform;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.docketwise.com/llms.txt\n  x-probed: https://docketwise.com\n"
source_yaml_url: https://artifacts.apis.io/docketwise/ai-preferences/docketwise-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Docketwise's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Immigration
- Law
- Software-as-a-Service
- Software
- Management
---
