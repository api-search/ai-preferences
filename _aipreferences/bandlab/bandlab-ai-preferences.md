---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any deceptive, fraudulent, illegal or other invalid means or methods, including any automated means, bots, botnets, robots, spiders, scrapers, data mining tools, automated scripts, or the like, or repeated manual clicks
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
    x-probed: https://bandlab.com
  train_ai:
    stance: prohibited
    text: using Sounds to train or develop machine learning models or related AI technology
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: BandLab
provenance_date: '2026-11-09'
provider_name: BandLab
provider_slug: bandlab
slug: bandlab-ai-preferences
source_date: '2026-11-09'
source_filename: bandlab-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bandlabtechnologies.com/policies/bandlab-terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BandLab\naid: bandlab\nurl: https://bandlabtechnologies.com/policies/bandlab-terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: using Sounds to train or develop machine learning models or related AI technology\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any deceptive, fraudulent, illegal or other invalid means or methods, including any automated means,\n    bots, botnets, robots, spiders, scrapers, data mining\
  \ tools, automated scripts, or the like, or repeated manual\n    clicks\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://bandlab.com\n"
source_yaml_url: https://artifacts.apis.io/bandlab/ai-preferences/bandlab-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from BandLab's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Consumer
- Music
- Music Production
- Audio
- Social
- Creator Tools
- DAW
- Collaboration
---
