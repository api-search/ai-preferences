---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use or attempt to use any manual process, engine, software, tool, agent, or other device or mechanism (including, without limitation, browsers, spiders, robots, avatars, or intelligent agents) to harvest, monitor, or otherwise collect information from the Platform for any use, including, without limitation, use on third-party websites, without our consent.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: When you use certain aspects of the Platform and/or contact us, you may interact with artificial intelligence (“AI”) products, features, agents, services and/or tools (“AI Services”).
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.abbycare.org
  train_ai:
    stance: conditional
    text: you authorize Abby Care and such third-party service providers to collect, store and use your input for the purposes of providing you with the AI Services and other services and to develop and improve the services and products of Abby Care and such service providers’ Third-Party AI Technology.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Abbycare
provenance_date: '2026-11-09'
provider_name: Abbycare
provider_slug: abbycare
slug: abbycare-ai-preferences
source_date: '2026-11-09'
source_filename: abbycare-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.abbycare.org/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Abbycare\naid: abbycare\nurl: https://www.abbycare.org/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: you authorize Abby Care and such third-party service providers to collect, store and use your input for\n    the purposes of providing you with the AI Services and other services and to develop and improve the services\n    and products of Abby Care and such service providers’ Third-Party AI Technology.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: When you use certain aspects of the Platform and/or contact us, you may interact\
  \ with artificial intelligence\n    (“AI”) products, features, agents, services and/or tools (“AI Services”).\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use or attempt to use any manual process, engine, software, tool, agent, or other device or mechanism (including,\n    without limitation, browsers, spiders, robots, avatars, or intelligent agents) to harvest, monitor, or otherwise\n    collect information from the Platform for any use, including, without limitation, use on third-party websites,\n    without our consent.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.abbycare.org\n"
source_yaml_url: https://artifacts.apis.io/abbycare/ai-preferences/abbycare-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Abbycare's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- Caregiving
- Home Care
- Medicaid
- Health Tech
- Artificial Intelligence
---
