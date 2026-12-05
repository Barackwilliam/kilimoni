# CLAUDE.md — Kilimoni AI

Faili hili ni "kumbukumbu" ya project. Linasomwa kiotomatiki mwanzoni mwa kila session. Ni chanzo kikuu cha ukweli kuhusu project hii: lisome kwanza, liamini, na liweke likiwa sahihi.

## 🔒 SHERIA ZA KUDUMU (Claude: soma na fuata hizi kila session)

### A. Mwanzo wa session
- Soma faili hili lote kabla ya kufanya kitu chochote.
- Kama sehemu zilizo chini bado zina [placeholders]: chunguza code, jaza kila sehemu, commit na push, kisha nieleze kwa ufupi ulichojaza.
- Kama faili tayari limejazwa: nieleze kwa mistari 3-5 hali ilivyo sasa na hatua inayofuata, kisha niulize tuanze na nini. Usianze kazi kabla sijajibu.
- Usisome files nyingi bila sababu. Soma tu zinazohitajika kwa kazi iliyopo, ili kuokoa token.

### B. Wakati wa kazi
- Fuata Maamuzi muhimu na Conventions zilizo hapa chini. Usizijadili upya bila sababu.
- Ukitaka kufanya kitu kinachopingana na faili hili, niulize kwanza.
- Kabla ya mabadiliko makubwa (kufuta files, kubadilisha database schema, kubadilisha stack, ku-install dependencies mpya), nieleze mpango kwa ufupi na usubiri nikubali.
- Kazi ikiwa na hatua nyingi, fanya hatua moja baada ya nyingine na uthibitishe kila moja inafanya kazi.
- Majibu yawe mafupi na ya moja kwa moja. Usirudie code nzima kama umebadilisha mistari michache tu.

### C. Ku-update faili hili (kiotomatiki)
- Kila unapokamilisha kazi kamili (feature, bug fix, refactor, au badiliko la muundo), update faili hili KABLA ya ku-commit, na mabadiliko yake yaingie kwenye commit ile ile.
- Sehemu za ku-update: Hali ilivyo sasa · Hatua zinazofuata · Maamuzi muhimu · Bugs zinazojulikana · Stack / Muundo / Commands / Env vars (zikibadilika).
- Usi-update kwa kila badiliko dogo (typo, mstari mmoja). Ni kwa kila kazi iliyokamilika tu.
- Nikisema "tumemaliza", fanya update ya mwisho, commit, push, kisha nionyeshe kwa ufupi ulichobadilisha.

### D. Ubora wa faili hili
- Andika hali ya sasa tu, sio historia.
- Lisizidi mistari ~200. Likikaribia, fupisha na ondoa maelezo yaliyopitwa na wakati.
- Usiguse sehemu ambazo hazijabadilika.
- KAMWE usiweke password, API keys, tokens, au data binafsi humu.

### E. Git
- Commit messages ziwe wazi, kwa mfano: `feat: ongeza login ya Google`, `fix: rekebisha hesabu ya bei`.
- Usi-push kwenye main moja kwa moja: kazi kwenye branch, kisha PR (angalia Conventions).
- Usi-commit .env au files zenye siri.

## 📌 Project ni nini
Kilimoni AI ni bot ya WhatsApp ya ushauri wa kilimo kwa wakulima wa Tanzania, huduma ya KILIMONI LABS (mfumo umejengwa na JamiiTek Digital Agency). Inaelewa ujumbe wa mkulima kwa Kiswahili, inajibu maswali ya mbegu, wakati wa kupanda, udongo na mzunguko wa mazao kutoka kwenye datasets, na inafanya uchunguzi (diagnosis) wa wadudu/magonjwa kwa maswali ya kufuatilia. Lengo: majibu sahihi yanayotokana na data tu, bila kubuni.

## 🛠️ Tech stack
- Lugha: Python 3, JavaScript (Node, bridge ya WhatsApp)
- Frontend: Django templates (dashboard ya admin, `templates/`)
- Backend: Django 4.2 + DRF, gunicorn
- Database: Supabase Postgres (account ya mteja), kupitia Session pooler; SQLite kwa tests
- Auth: Django auth (dashboard)
- Hosting / Deploy: Render, service MOJA (Django + bridge ya Baileys, `start.sh`); domain kilimoni.co.tz
- Huduma za nje: Groq (AI: gpt-oss-120b, fallback gpt-oss-20b), WhatsApp kupitia Baileys (session iko Supabase); Meta Cloud API / Green API ni njia mbadala

## 📁 Muundo wa project
```
mkulima_ai/       # settings, urls, healthz
bot/              # pipeline ya ujumbe: engine.py, agent.py (AI + tools), understand.py, writer.py, messages.py, quality*.py
diagnosis/        # injini ya uchunguzi (engine.py), ai_layer.py (Groq), importer ya MHD-007, fixtures/mhd007
advisory/         # mbegu, upandaji, udongo, mzunguko, coverage; importer ya MHD-001…006, fixtures
datasets/         # schema ya datasets, intake ya mazao
crops/            # model za mazao
admin_panel/      # dashboard: upload ya datasets (CSV/Excel), WhatsApp, rx
analytics/        # takwimu za mazungumzo
whatsapp/         # webhook ya WhatsApp (Django)
whatsapp_bridge/  # Node + Baileys (server.js, supabaseAuth.js)
templates/        # HTML za dashboard
```

## ▶️ Jinsi ya ku-run
```
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
bash build.sh                                   # build ya Render (quality gate + migrate + imports)
DB_USER= GROQ_API_KEY= python manage.py test    # tests zote (SQLite, bila AI)
python manage.py kilimoni_quality --no-ai       # benki ya mazungumzo 239 / turns 315
python manage.py kilimoni_ask "ujumbe 1" "ujumbe 2"   # jaribu bot kutoka terminal (inarudishwa nyuma)
python manage.py import_mhd007 diagnosis/fixtures/mhd007 --dry-run
python manage.py import_advisory advisory/fixtures --dry-run
```

## 🔑 Environment variables
Majina tu, bila values. Values zinakaa kwenye .env / Render (si kwenye git).
- `SECRET_KEY`, `DEBUG`, `ALLOWED_HOSTS`, `CSRF_TRUSTED_ORIGINS`, `CORS_ORIGINS`: Django
- `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_CONNECT_TIMEOUT`, `DB_CONN_MAX_AGE`, `DATABASE_URL`, `PGSSL`, `PG_POOL_MAX`: database (DB_USER tupu = SQLite)
- `GROQ_API_KEY`, `GROQ_MODEL`, `GROQ_AGENT_MODEL`, `GROQ_UNDERSTAND_MODEL`, `GROQ_WRITER_MODEL`, `GROQ_FALLBACK_MODELS`, `GROQ_REASONING`: AI
- `AGENT_MODE`, `UNDERSTAND_FIRST`, `UNDERSTAND_MODE`, `AI_WRITER`: swichi za pipeline
- `BUILT_BY`: jina la aliyejenga mfumo (jibu la "umetengenezwa na nani")
- `BRIDGE_URL`, `BRIDGE_API_KEY`, `BRIDGE_INLINE`, `BRIDGE_WORKERS`, `BAILEYS_*`, `DJANGO_URL`, `DJANGO_*`, `PORT`: bridge ya WhatsApp
- `WHATSAPP_API_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID`, `WHATSAPP_VERIFY_TOKEN`, `WHATSAPP_BUSINESS_ACCOUNT_ID`, `WHATSAPP_API_VERSION`, `GREENAPI_*`: njia mbadala za WhatsApp
- `QUALITY_GATE`: `0` kuruka kipimo cha ubora kwenye build (dharura tu)
- `MPESA_NUMBER`, `MIXX_NUMBER`, `BANK_NAME`, `BANK_ACCOUNT`, `USD_TZS_RATE`, `USD_TZS_RATE_DATE`: malipo/fedha kwenye dashboard
- `ANTHROPIC_API_KEY`, `DOWNLOAD_AUDIO`, `SECURE_HSTS_SECONDS`, `GIT_COMMIT` / `RENDER_GIT_COMMIT`: mengineyo

## 🧭 Maamuzi muhimu
- AI inasoma kila ujumbe kwanza (agent ya `bot/agent.py`), dataset ni rejea tu kupitia tools, kwa sababu mfumo wa keywords haukuelewa wakulima.
- Kila jibu la AI linakaguliwa (`agent.check`): hakuna namba, miezi, aina za mbegu, dawa au majina ya wadudu yasiyo kwenye data, kwa sababu mteja anataka hakuna taarifa za kubuni.
- Uchunguzi unafanywa na injini ya kanuni (`diagnosis/engine.py`), si AI; kisababishi kinatajwa mwisho tu baada ya maswali, kwa sababu ya vigezo vya mteja (rule-based confidence).
- Dawa za kemikali zinatajwa tu kisababishi kikithibitishwa (safety gate), kwa sababu ya usalama.
- Mfumo wa zamani (templates, intents za keywords) umeondolewa kabisa, kwa sababu ulirudisha majibu yasiyo sahihi.
- Quality gate kwenye `build.sh` (tests za `bot.test_quality`), kwa sababu marekebisho ya jibu moja moja yalikuwa yanavunja mengine.
- Groq: cooldown kwa kila model ikipata 429, model zinazorudisha 404 zinarukwa saa moja, kwa sababu ya rate limits za plan ya bure.
- Bot haisalimii ("Shikamoo" hapana); inasema imejengwa na JamiiTek tu ikiulizwa moja kwa moja.
- Majibu yanapangwa kwa WhatsApp (`whatsapp_format`): hakuna `**`, kwa sababu WhatsApp inaonyesha nyota.
- Database iko kwenye account ya Supabase ya mteja, kupitia Session pooler (host ya direct ni IPv6 tu).
- Injini mpya (V2.0): kila kisababishi kinapimwa peke yake + sehemu ya "jingine"; utambuzi = confidence ≥0.80, tofauti ≥0.25, Ishara kuu ≥1; "sijui" haibadilishi alama; visababishi ≤2; thamani zote ni za kuanzia na zinakaa kwenye mipangilio (9_Mipangilio), kwa sababu zitarekebishwa baada ya testing.

## 📐 Conventions
- Naming: snake_case kwa Python; majina ya functions/maoni mengi kwa Kiswahili.
- Mtindo wa code: kila goal lina handler moja kwenye `_route_goal`; data mpya inaingia kwa importers (`import_mhd007`, `import_advisory`, dashboard), si seed scripts.
- Lugha ya UI: Kiswahili (majibu ya bot na dashboard).
- Git workflow: kazi kwenye branch `claude/<jina>`, PR kupitia `gh api`, merge, kisha thibitisha `origin/main`; Render inadeploy kutoka main.
- `mkulima_ai/settings.py` lazima ibaki na mistari `#database victorwema888@gmail.com` na `#hosting jafarikilindo@gmail.com`.
- Epuka: `SECURE_SSL_REDIRECT`; ku-commit `staticfiles/` au `db.sqlite3`; majina ya vendor au bei za bure kwa mteja; data ya mfano/kubuni kwenye majibu; kusalimia kwa "Shikamoo".

## ✅ Hali ilivyo sasa
Imekamilika:
- Pipeline moja: agent ya AI → uelewa (`understand.py`, ai_first) → handler moja kwa kila goal; writer anaandika upya majibu ya modules.
- Tools za agent: mbegu, wakati wa kupanda, udongo, mzunguko, utafutaji wa data, kuanza uchunguzi.
- Uchunguzi wa mahindi kwa data ya sample ya MHD-007A–F; ushauri kutoka MHD-001…006.
- Quality gate: benki ya mazungumzo 239, uelewa 214/225 bila AI; tests 257 zinapita.
- Database imehamishiwa Supabase ya mteja; production kilimoni.co.tz (main = PR #36).
- Hati ya muundo wa data (Kiingereza na Kiswahili), template v1, na majibu ya maswali sita ya mteja pamoja na `Kilimoni_Diagnosis_Template_v2` zimeandaliwa kwa mteja.

Inaendelea:
- Kusubiri KILIMONI LABS wakubali Template V2.0 na kujaza pilot ya mahindi (visababishi 20–30).

## 🐛 Bugs zinazojulikana
- Uchunguzi: data ya sample ni ndogo (wadudu 4, magonjwa 2, dalili 2), dalili ni maandishi huru, na kila swali limefungwa kwa kisababishi kimoja, kwa hiyo maswali yanaweza kuonekana hayahusiani na alichosema mkulima.
- Hakuna visababishi vya upungufu wa virutubisho wala hali ya hewa kwenye data.
- Rate limits za Groq (plan ya bure) zinaweza kufanya AI irudi kwenye kanuni.

## 🎯 Hatua zinazofuata (kwa kipaumbele)
1. V2.0 ikikubaliwa: importer ya V2.0 yenye ripoti ya makosa, injini ya evidence matrix (daftari la ushahidi, kisababishi cha pili kupitia Often_With, Alt_Question_ID kwa "sijui", AEZ kutoka kata), na ukurasa wa dashboard wa safu zenye makosa/zilizorudiwa/zisizokamilika.
2. Scenarios 30–40 za wataalamu ziingie kwenye vipimo vya kiotomatiki.
3. Kupima data ya mahindi kwenye quality gate na mazungumzo halisi kabla ya live.
4. Uamuzi wa plan ya kulipia ya API (rate limits).
5. Data zinazokosekana: MHD-001 kamili, mbolea, masoko.

Ilisasishwa mwisho: 2026-12-05
