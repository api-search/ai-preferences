---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: copy/collect 8fig content via robots, spiders, scripts, scrapers, crawlers, or any automated or manual equivalent (e.g., by hand) from the Websites
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: For merchants and applicants located in California or Colorado, we do not use AI to make, or to be a substantial factor in making, any decision about terms of financing.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.8fig.co
  train_ai:
    stance: conditional
    text: We do not use personal data relating to merchants located in California or Colorado, or to their owners, guarantors, or principals, to train any AI model operated by us.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: 8fig
provenance_date: '2026-11-09'
provider_name: 8fig
provider_slug: 8fig
slug: 8fig-ai-preferences
source_date: '2026-11-09'
source_filename: 8fig-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.8fig.co/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: 8fig\naid: 8fig\nurl: https://www.8fig.co/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We do not use personal data relating to merchants located in California or Colorado, or to their owners,\n    guarantors, or principals, to train any AI model operated by us.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: For merchants and applicants located in California or Colorado, we do not use AI to make, or to be a substantial\n    factor in making, any decision about terms of financing.\nagent_onboarding:\n  stance: unstated\n  text:\
  \ null\nagent_actions:\n  stance: prohibited\n  text: copy/collect 8fig content via robots, spiders, scripts, scrapers, crawlers, or any automated or manual equivalent\n    (e.g., by hand) from the Websites\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.8fig.co\n"
source_yaml_url: https://artifacts.apis.io/8fig/ai-preferences/8fig-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from 8fig's own page on 2026-11-09.
synthetic: false
tags:
- Company
- E-Commerce
- Fintech
- Financing
- Lending
- Growth Capital
- Working Capital
- Embedded Finance
---
