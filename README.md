# کوردیی پەتی (Kurdî Petî)

**دروستکەر:** ئاوارە ق. محەمەد (Awara Q. Muhammad)

پلگینێک بۆ Claude و ChatGPT کە وا لە ژیریی دەستکرد دەکات هەموو دەق، بەرنامە، ماڵپەڕ و پڕۆژەیەکی بەرنامەسازی بە **کوردیی سۆرانیی سەد لە سەد پەتی** بنووسێت.

## ئەم پلگینە چی دەکات؟
<!-- kurdi-peti-ignore-start -->

- وشەی عەرەبی، فارسی، تورکی و ئینگلیزی دەگۆڕێت بە کوردیی پەتی: «مەسەلە» ← «پرس»، «فایل» ← «پەڕگە».
- ڕێنووسی یونیکۆدی دروست بەکاردەهێنێت: ک نەک ك، ی نەک ي، ە نەک ه، ڕ لە سەرەتای وشەدا.
<!-- kurdi-peti-ignore-end -->
- لە پڕۆژەی بەرنامەسازیدا، ڕووکار و نامەکان، README و لێدوانەکانی کۆد بە کوردی دەنووسێت، بەڵام ناوی گۆڕاو و پەڕگەکان بە ئینگلیزی دەهێڵێتەوە تا کۆدەکە کار بکات.
- ئامرازێکی پشکنینی هەیە (`check.py`) کە هەڵەکان دەدۆزێتەوە.

## دامەزراندن

**ئاسانترین ڕێگا، بێ دامەزراندن:** ئەم بەستەرە بکەرەوە یان بینێرە بۆ هەر کەسێک: **https://kurdi-peti.vercel.app/check**
دەقەکە دابنێ، و پشکەرەکە وشە بیانییەکان و هەڵەی ڕێنووس ڕاست دەکاتەوە. هەژمار پێویست نییە.

بۆ ئەوەی Claude یان ChatGPT خۆیان بە کوردیی پەتی بنووسن، هیچ بەرنامەسازییەک پێویست نییە. یەکێک لەم ڕێگایانە هەڵبژێرە:

| بەرنامە | ئاسانترین ڕێگا | کات |
|---|---|---|
| Claude.ai (وێب، دێسکتۆپ، مۆبایل) | connector یان skill | ١ خولەک |
| ChatGPT | connector یان Custom GPT | ٢ تا ٥ خولەک |
| Claude Code | پلگین | ١ خولەک |

### ١. Connector: بێ داگرتن (Claude.ai و ChatGPT)

تەنها ئەم بەستەرە دابنێ، و فەرهەنگەکە هەمیشە نوێ دەبێت:

```
https://kurdi-peti.vercel.app/mcp
```

**Claude.ai:**
1. بڕۆ بۆ **Settings ← Connectors**.
2. **Add custom connector** هەڵبژێرە.
3. ناو: `کوردیی پەتی`، بەستەر: سەرەوە. هیچ وشەی نهێنییەک پێویست نییە.
4. لە وێبدا زیادی بکە؛ دواتر لە بەرنامەی مۆبایل و دێسکتۆپیشدا کار دەکات.

**ChatGPT:**
1. بڕۆ بۆ **Settings ← Apps & Connectors ← Advanced** و **Developer mode** چالاک بکە.
2. **Create** هەڵبژێرە، بەستەرەکە دابنێ، و **Authentication: No authentication** هەڵبژێرە.
3. لە گفتوگۆدا، بە دوگمەی **+** «کوردیی پەتی» چالاک بکە.

دوای ئەوە بنووسە: «ئەم دەقە بپشکنە: …» یان «وشەی … بە کوردیی پەتی چییە؟».

### ٢. Skill بۆ Claude.ai

Skill وا دەکات Claude هەمیشە، بێ ئەوەی داوای بکەیت، بە کوردیی پەتی بنووسێت.

1. **[kurdi-peti-skill.zip دابگرە](https://github.com/Araawara/kurdi-peti/releases/latest/download/kurdi-peti-skill.zip)** (مەیکەرەوە).
2. لە Claude.ai بڕۆ بۆ **Settings ← Capabilities** و **Code execution** چالاک بکە.
3. لە هەمان پەڕەدا، لە بەشی **Skills**، **Upload skill** هەڵبژێرە و پەڕگەکە باربکە.

باشترین ئەنجام: skill و connector پێکەوە.

### ٣. Custom GPT بۆ ChatGPT

1. **[kurdi-peti-chatgpt.zip دابگرە](https://github.com/Araawara/kurdi-peti/releases/latest/download/kurdi-peti-chatgpt.zip)** و بیکەرەوە.
2. لە ChatGPT بڕۆ بۆ **GPTs ← Create ← Configure**.
3. ناوەڕۆکی `instructions.md` لەبەر بگرەوە و بیخەرە ناو **Instructions**.
4. لە **Knowledge**دا ئەم چوار پەڕگەیە باربکە: `glossary.json`، `rules.md`، `software.md`، `check.py`.
5. **Code Interpreter & Data Analysis** چالاک بکە و **Create** هەڵبژێرە.

### ٤. Claude Code

```
/plugin marketplace add Araawara/kurdi-peti
/plugin install kurdi-peti@kurdi-peti
```

پلگینەکە skill و connectorەکە پێکەوە دادەمەزرێنێت.

ڕێنماییی تەواو: https://kurdi-peti.vercel.app/docs.html

### بۆ گەشەپێدەران (بێ ژیریی دەستکرد)

```
python skills/kurdi-peti/scripts/check.py src/ locales/ README.md
python skills/kurdi-peti/scripts/check.py --fix locales/ckb.json
```

ئەگەر هەڵە هەبێت، کۆدی دەرچوون `1`ە، بۆیە دەتوانیت لە CIدا بەکاری بهێنیت.

## پێکهاتە

```
skills/kurdi-peti/          سەرچاوەی هاوبەش
  SKILL.md                  ڕێنمایی بۆ Claude
  references/glossary.json  فەرهەنگ (تەنها ئەمە دەستکاری بکە)
  references/glossary.md    خۆکارانە دروست دەکرێت
  references/rules.md       یاساکانی ڕێنووس و ڕێزمان
  references/software.md    بەرنامە، ماڵپەڕ، RTL، فەرهەنگی ڕووکار
  scripts/check.py          پشکنەر
chatgpt/instructions.md     ڕێنمایی بۆ Custom GPT
.claude-plugin/             پلگینی Claude Code
build.py                    دروستکردنی dist/
```

## گەشەکردنی ڕۆژانە

فەرهەنگەکە هەموو ڕۆژێک خۆکارانە گەورە دەبێت. کاتژمێر ٢١:٠٠، Windows Task Scheduler ئەرکی `KurdiPeti-Daily` جێبەجێ دەکات (`kurdi-peti-daily.cmd`):

1. پێشنیارەکانی بەکارهێنەران (`suggest_word`) و دەنگەکانی پەڕەی [پێداچوونەوە](https://kurdi-peti.vercel.app/review) وەردەگرێت.
2. ١٥٠ وشەی گوماناوی لە پەڕتووکە کوردییەکان هەڵدەبژێرێت، و ٦٠ تا ٨٠ وشە لە بوارێکی نوێی هەر ڕۆژێک زیاد دەکات.
3. هەڵەی ناسینەوە دەپشکنێت، بڵاوی دەکاتەوە، و گۆڕانکارییەکان دەنێرێت بۆ GitHub، بۆ ئەوەی فەرهەنگە کراوەکەش گەورە ببێت.

هەموو وشە نوێیەکان `review: true`یان هەیە تا کوردزمانێک پێیاندا دەچێتەوە. ئاسانترین ڕێگا بۆ پێداچوونەوە پەڕەی **https://kurdi-peti.vercel.app/review** ە، کە هەژماری پێویست نییە. ڕاپۆرتەکان لە `data/growth.log` و `data/daily.log`دان.

```
python grow.py stats     ژمارەکان
python grow.py pull      وەرگرتنی پێشنیارەکان
python grow.py publish   بڵاوکردنەوە
```

زاراوەکانی ڕووکار (`references/ui_terms.tsv`): ١٬٤٠٠+ زاراوە. زاراوە پێداچوونەوەکراوەکانی ئەم پڕۆژەیە لە پێشترن، و ئەوانی تر لە وەرگێڕانی کوردیی Mozilla Firefox وەرگیراون (مۆڵەتی MPL-2.0).

## بەشداریکردن

مامۆستایان، نووسەران و هەر کەسێک کە کوردی دەزانێت دەتوانێت یارمەتی بدات، بێ ئەوەی بەرنامەسازی بزانێت:

1. بڕۆ بۆ [Issues ← New issue](https://github.com/Araawara/kurdi-peti/issues/new/choose).
2. فۆڕمی **پێشنیاری وشەی نوێ** یان **ڕاستکردنەوەی وشەیەک** پڕ بکەرەوە.
3. دوای پەسەندکردن، وشەکە بە شێوەیەکی خۆکار دەخرێتە ناو فەرهەنگەکە و connectorەکە.

ڕێنماییی تەواو: [CONTRIBUTING.md](CONTRIBUTING.md)

## ڕێگەپێدان

© ٢٠٢٦ ئاوارە ق. محەمەد (Awara Q. Muhammad) و بەشداربووان.

- **فەرهەنگ و ڕێنماییەکان** (`skills/kurdi-peti/references/`، `SKILL.md`، `chatgpt/instructions.md`): [CC BY 4.0](LICENSE-DATA.md). هەر کەسێک دەتوانێت بەکاری بهێنێت، تەنانەت بۆ فێرکردنی ژیری دەستکرد، بەو مەرجەی ناوی سەرچاوەکە بهێنێت.
- **کۆد:** [MIT](LICENSE).
- ناوی «کوردیی پەتی» و ئاڵاکەی تایبەتن بەم پڕۆژەیە. ئەگەر وەشانێکی گۆڕاو بڵاو دەکەیتەوە، ناوێکی تری لێ بنێ.

---

**English:** Kurdî Petî makes Claude, ChatGPT and other AI tools write pure Central Kurdish (Sorani). Connector URL: `https://kurdi-peti.vercel.app/mcp` (no login). Glossary and guides are licensed CC BY 4.0, code is MIT. Suggest words via [Issues](https://github.com/Araawara/kurdi-peti/issues/new/choose); see [CONTRIBUTING.md](CONTRIBUTING.md).
