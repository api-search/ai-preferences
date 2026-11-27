---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Using any high volume, automated, or electronic means, including, without limitation, robots, spiders, scripts or other automatic device, to access the Website or monitor or copy Website pages or the content contained thereon (other than the normal activities of commercially available search engines);
  agent_onboarding:
    stance: prohibited
    text: Introducing software or automated agents or scripts to the Website so as to produce multiple accounts or to strip, scrape, or mine data from the Website;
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
    llms_txt_url: https://www.thetrainline.com/llms.txt
    x-probed: https://www.thetrainline.com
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
name: Trainline
provenance_date: '2026-11-10'
provider_name: Trainline
provider_slug: trainline
slug: trainline-ai-preferences
source_date: '2026-11-10'
source_filename: trainline-ai-preferences.yml
source_heading: AI Preferences
source_page: https://tps.thetrainline.com/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Trainline\naid: trainline\nurl: https://tps.thetrainline.com/terms-and-conditions/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Introducing software or automated agents or scripts to the Website so as to produce multiple accounts or\n    to strip, scrape, or mine data from the Website;\nagent_actions:\n  stance: prohibited\n  text: Using any high volume, automated, or electronic means, including, without limitation, robots, spiders, scripts\n\
  \    or other automatic device, to access the Website or monitor or copy Website pages or the content contained thereon\n    (other than the normal activities of commercially available search engines);\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.thetrainline.com/llms.txt\n  x-probed: https://www.thetrainline.com\n"
source_yaml_url: https://artifacts.apis.io/trainline/ai-preferences/trainline-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Trainline's own page on 2026-11-10.
synthetic: false
tags:
- Travel
- Rail
- United Kingdom
- Europe
- Booking
- Ticketing
- Distribution
- OTA
- Corporate Travel
---
