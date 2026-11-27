---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not use any data mining, robots, scraping or similar data gathering or extraction methods to obtain Site content.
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
    x-probed: https://www.crossfit.com
  train_ai:
    stance: prohibited
    text: No Site content may be modified, distributed, framed, copied, reproduced, republished, downloaded, scraped, displayed, posted, transmitted, licensed, bartered, leased or sold in any form or by any means, in whole or in part, other than as expressly permitted in these Terms of Use or as expressly authorized in writing by CrossFit.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Crossfit
provenance_date: '2026-11-09'
provider_name: Crossfit
provider_slug: crossfit
slug: crossfit-ai-preferences
source_date: '2026-11-09'
source_filename: crossfit-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.crossfit.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Crossfit\naid: crossfit\nurl: https://www.crossfit.com/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: No Site content may be modified, distributed, framed, copied, reproduced, republished, downloaded, scraped,\n    displayed, posted, transmitted, licensed, bartered, leased or sold in any form or by any means, in whole or\n    in part, other than as expressly permitted in these Terms of Use or as expressly authorized in writing by CrossFit.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n\
  \  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not use any data mining, robots, scraping or similar data gathering or extraction methods to obtain\n    Site content.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.crossfit.com\n"
source_yaml_url: https://artifacts.apis.io/crossfit/ai-preferences/crossfit-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Crossfit's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Fitness
- Health and Wellness
- Sports
- Education
- Certification
- Consumer
---
