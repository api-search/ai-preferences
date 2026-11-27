---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (iv) use robots or scripts with the Site;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: By accepting these Terms, you provide informed consent to Oshi Health’s use of artificial intelligence (AI) technologies by a third party via our Site.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://oshihealth.com
  train_ai:
    stance: prohibited
    text: Oshi Health shall not use, or permit any person to use, any of your information, including without limitation, your personal information, to train, retrain, tune, validate, modify, update, or otherwise improve any AI except in connection with (i) the provision of the Services
  train_genai:
    stance: prohibited
    text: Oshi Health shall not use, or permit any person to use, any of your information, including without limitation, your personal information, to train, retrain, tune, validate, modify, update, or otherwise improve any AI except in connection with (i) the provision of the Services
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Oshi Health
provenance_date: '2026-11-10'
provider_name: Oshi Health
provider_slug: oshi-health
slug: oshi-health-ai-preferences
source_date: '2026-11-10'
source_filename: oshi-health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://oshihealth.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Oshi Health\naid: oshi-health\nurl: https://oshihealth.com/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Oshi Health shall not use, or permit any person to use, any of your information, including without limitation,\n    your personal information, to train, retrain, tune, validate, modify, update, or otherwise improve any AI except\n    in connection with (i) the provision of the Services\ntrain_genai:\n  stance: prohibited\n  text: Oshi Health shall not use, or permit any person to use, any of your information, including without limitation,\n    your personal information,\
  \ to train, retrain, tune, validate, modify, update, or otherwise improve any AI except\n    in connection with (i) the provision of the Services\nai_use:\n  stance: conditional\n  text: By accepting these Terms, you provide informed consent to Oshi Health’s use of artificial intelligence (AI)\n    technologies by a third party via our Site.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (iv) use robots or scripts with the Site;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://oshihealth.com\n"
source_yaml_url: https://artifacts.apis.io/oshi-health/ai-preferences/oshi-health-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Oshi Health's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Healthcare
- Telehealth
- Gastroenterology
- Digital Health
- Virtual Care
---
