---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: to generate automated searches, requests, or queries to (or to strip, scrape, or mine data from) the Site
  agent_onboarding:
    stance: prohibited
    text: use software or automated agents or scripts to produce multiple accounts on the Site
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
    llms_txt_url: https://getcartwheel.com/llms.txt
    x-probed: https://getcartwheel.com
  train_ai:
    stance: prohibited
    text: Cartwheel does not use any User Content , including (a) content you upload to the platform (such as characters, animations, or videos), and (b) content you generate or create using the platform (such as prompts, motions, or edits), to train, retrain, or otherwise improve our machine learning or generative models.
  train_genai:
    stance: prohibited
    text: Cartwheel does not use any User Content , including (a) content you upload to the platform (such as characters, animations, or videos), and (b) content you generate or create using the platform (such as prompts, motions, or edits), to train, retrain, or otherwise improve our machine learning or generative models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Cartwheel
provenance_date: '2026-11-09'
provider_name: Cartwheel
provider_slug: cartwheel
slug: cartwheel-ai-preferences
source_date: '2026-11-09'
source_filename: cartwheel-ai-preferences.yml
source_heading: AI Preferences
source_page: https://getcartwheel.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cartwheel\naid: cartwheel\nurl: https://getcartwheel.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Cartwheel does not use any User Content , including (a) content you upload to the platform (such as characters,\n    animations, or videos), and (b) content you generate or create using the platform (such as prompts, motions,\n    or edits), to train, retrain, or otherwise improve our machine learning or generative models.\ntrain_genai:\n  stance: prohibited\n  text: Cartwheel does not use any User Content , including (a) content you upload to the platform (such as characters,\n\
  \    animations, or videos), and (b) content you generate or create using the platform (such as prompts, motions,\n    or edits), to train, retrain, or otherwise improve our machine learning or generative models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: use software or automated agents or scripts to produce multiple accounts on the Site\nagent_actions:\n  stance: prohibited\n  text: to generate automated searches, requests, or queries to (or to strip, scrape, or mine data from) the Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://getcartwheel.com/llms.txt\n  x-probed: https://getcartwheel.com\n"
source_yaml_url: https://artifacts.apis.io/cartwheel/ai-preferences/cartwheel-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from Cartwheel's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Animation
- Generative AI
- Motion Capture
- Character Animation
- 3D
- Games
- Film and TV
- Creative Tools
- Robotics
---
