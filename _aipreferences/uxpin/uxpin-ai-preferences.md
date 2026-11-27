---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Subscriber may not use any automated means, including agents, robots, scripts or spiders, to access or manage the Service, except solely to the extent as may be specifically enabled and authorized by UXPin.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Certain Service capabilities are powered by third-party artificial intelligence (AI) providers. Use of AI features is governed by our AI Terms which describe data handling, output ownership, and usage restrictions.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.uxpin.com/llms.txt
    x-probed: https://www.uxpin.com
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
name: UXPin
provenance_date: '2026-11-10'
provider_name: UXPin
provider_slug: uxpin
slug: uxpin-ai-preferences
source_date: '2026-11-10'
source_filename: uxpin-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.uxpin.com/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: UXPin\naid: uxpin\nurl: https://www.uxpin.com/tos\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Certain Service capabilities are powered by third-party artificial intelligence (AI) providers. Use of AI\n    features is governed by our AI Terms which describe data handling, output ownership, and usage restrictions.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Subscriber may not use any automated means, including agents, robots, scripts or spiders,\
  \ to access or manage\n    the Service, except solely to the extent as may be specifically enabled and authorized by UXPin.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.uxpin.com/llms.txt\n  x-probed: https://www.uxpin.com\n"
source_yaml_url: https://artifacts.apis.io/uxpin/ai-preferences/uxpin-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from UXPin's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Design
- Prototyping
- Design Systems
- React
- Components
- Artificial Intelligence
- Developer Tools
---
