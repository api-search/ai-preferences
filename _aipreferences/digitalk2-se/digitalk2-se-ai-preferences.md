---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: AI-verktyget kan då, med Kundens behörighet, läsa Kundens utkast och utföra samma steg som Kunden själv kan göra i Tjänsten, fram till betalning.
  agent_onboarding:
    stance: conditional
    text: AI-anslutningar är frivilliga. Inga uppgifter från Tjänsten delas med någon AI-leverantör om inte Kunden själv aktivt ansluter ett AI-verktyg
  agent_purchases:
    stance: prohibited
    text: Betalning, signering och inlämning till Bolagsverket görs alltid av Kunden själv och kan inte utföras via en AI-anslutning.
  ai_use:
    stance: conditional
    text: Kunden kan också välja att ansluta ett AI-verktyg som Kunden själv väljer, till exempel Claude, ChatGPT eller Cursor, till Tjänsten via Tjänstens MCP-gränssnitt
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.digitalk2.se/llms.txt
    x-probed: https://www.digitalk2.se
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
name: DigitalK2
provenance_date: '2026-11-09'
provider_name: DigitalK2
provider_slug: digitalk2-se
slug: digitalk2-se-ai-preferences
source_date: '2026-11-09'
source_filename: digitalk2-se-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.digitalk2.se/villkor
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: DigitalK2\naid: digitalk2-se\nurl: https://www.digitalk2.se/villkor\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Kunden kan också välja att ansluta ett AI-verktyg som Kunden själv väljer, till exempel Claude, ChatGPT\n    eller Cursor, till Tjänsten via Tjänstens MCP-gränssnitt\nagent_onboarding:\n  stance: conditional\n  text: AI-anslutningar är frivilliga. Inga uppgifter från Tjänsten delas med någon AI-leverantör om inte Kunden\n    själv aktivt ansluter ett AI-verktyg\nagent_actions:\n  stance:\
  \ conditional\n  text: AI-verktyget kan då, med Kundens behörighet, läsa Kundens utkast och utföra samma steg som Kunden själv\n    kan göra i Tjänsten, fram till betalning.\nagent_purchases:\n  stance: prohibited\n  text: Betalning, signering och inlämning till Bolagsverket görs alltid av Kunden själv och kan inte utföras via\n    en AI-anslutning.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.digitalk2.se/llms.txt\n  x-probed: https://www.digitalk2.se\n"
source_yaml_url: https://artifacts.apis.io/digitalk2-se/ai-preferences/digitalk2-se-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from DigitalK2's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Accounting
- Annual Reports
- Bolagsverket
- Sweden
- SIE
- Small Business
- Tax
- MCP
---
