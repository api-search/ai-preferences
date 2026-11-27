---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you shall not use any manual or automated software, devices or other processes (including but not limited to spiders, robots, scrapers, crawlers, avatars, data mining tools or the like) to "scrape" or download data from any web pages contained in the Site
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Our Service may utilize certain publicly available artificial intelligence platforms, algorithms and models ("Third Party AI") to generate certain responses, templates, suggestions, drafts, materials and results
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://gamma.app/llms.txt
    x-probed: https://gamma.app
  train_ai:
    stance: conditional
    text: If your plan does not include privacy controls for AI training or if you do not have such privacy controls for AI training turned on, you agree that we may, and you hereby grant us, a fully paid, royalty-free, perpetual, irrevocable, worldwide, non-exclusive and fully sublicensable right
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Gamma.app
provenance_date: '2026-11-09'
provider_name: Gamma.app
provider_slug: gammaapp
slug: gammaapp-ai-preferences
source_date: '2026-11-09'
source_filename: gammaapp-ai-preferences.yml
source_heading: AI Preferences
source_page: https://gamma.app/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Gamma.app\naid: gammaapp\nurl: https://gamma.app/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: If your plan does not include privacy controls for AI training or if you do not have such privacy controls\n    for AI training turned on, you agree that we may, and you hereby grant us, a fully paid, royalty-free, perpetual,\n    irrevocable, worldwide, non-exclusive and fully sublicensable right\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Our Service may utilize certain publicly available artificial intelligence platforms,\
  \ algorithms and models\n    (\"Third Party AI\") to generate certain responses, templates, suggestions, drafts, materials and results\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: you shall not use any manual or automated software, devices or other processes (including but not limited\n    to spiders, robots, scrapers, crawlers, avatars, data mining tools or the like) to \"scrape\" or download data\n    from any web pages contained in the Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://gamma.app/llms.txt\n  x-probed: https://gamma.app\n"
source_yaml_url: https://artifacts.apis.io/gammaapp/ai-preferences/gammaapp-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Gamma.app's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Presentations
- Documents
- Content Generation
- Generative AI
- Productivity
- MCP
- Websites
- Social Media
---
