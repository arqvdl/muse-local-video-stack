# گزارش نصب — استک ۲۸ ریپوی تولید ویدیوی لوکال (لیست @SenorEmperor)

تاریخ: ۲۰۲۶-۱۲-۰۹ — منبع: پست X از @SenorEmperor (https://x.com/SenorEmperor/status/2130584479031042240)
اجرا: Nik برای Rez — پروتکل‌های DAZ (راستی‌آزمایی) + MAZ §17 (قانون نصب استک)

## خلاصه نتیجه

- **هر ۲۸ ریپو زنده راستی‌آزمایی شدند** (GitHub API، ۲۰۲۶-۱۲-۰۹: ستاره، لایسنس، آخرین پوش).
- **گیت‌هاب Rez:** ریپوی `arqvdl/muse-local-video-stack` ساخته شد؛ هر ۲۸ ریپو به‌صورت **ساب‌ماژول** داخل ۷ پوشه‌ی دسته‌بندی (00-catalog تا 06-finish) نشستند — ریپو سبک می‌ماند و هر پوشه به سورس اصلی لینک است.
- **نصب لوکال:** ۲۷ از ۲۸ در `~/workspace/maz/repos/` کلون‌اند (از استک v3 ماز)؛ **video2x این بار با کلون shallow موفق شد** (دو تلاش قبلی به‌خاطر حجم ۵۷۴ مگابایتی fail شده بود). FFmpeg عمداً کلون نیست — باینری سیستمی نسخه 8.1.2 است.
- **در حال اجرا و تست‌شده روی این VM:** auto-editor 31.11، ‏PySceneDetect 0.7.4، ‏pyCapCut (import موفق)، ‏ffmpeg-skill + اسکیل‌های vibe-motion.
- **کلاس Colab (GPU):** index-tts، ‏MuseTalk، ‏whisperX، ‏DeepFilterNet، ‏ACE-Step، ‏stable-audio-3، ‏FunClip، ‏VideoLingo، ‏sam2، ‏video2x — کلون = مرجع آماده؛ اجرا فقط از مسیر Colab (قانون ماز: کلون، قابلیت نیست).
- **پارک‌شده طبق قانون خود Rez:** ادیتورهای دسکتاپ MCP (Editroom / Resolve / Premiere / Final Cut) و MuseLink — تا وقتی خودش روی کامپیوتر خودش نصبشان نکند، فقط کلون مرجع‌اند.

## جدول راستی‌آزمایی (ستاره و لایسنس از GitHub API، ۲۰۲۶-۱۲-۰۹)

| # | ریپو | ستاره | لایسنس | وضعیت |
|---|---|---|---|---|
| 1 | aicodedecode/awesome-muse-skills | 261 | MIT | ساب‌ماژول + لوکال |
| 2 | index-tts/index-tts | 25,513 | نامشخص (NOASSERTION) | ساب‌ماژول + لوکال، Colab |
| 3 | TMElyralab/MuseTalk | 7,181 | MIT | ساب‌ماژول + لوکال، Colab |
| 4 | m-bain/whisperX | 26,611 | BSD-2 | ساب‌ماژول + لوکال، Colab |
| 5 | Rikorose/DeepFilterNet | 5,204 | نامشخص | ساب‌ماژول + لوکال (pip install روی VM قبلاً fail شد) |
| 6 | ACE-Music/ACE-Step-1.5 | 15,685 | MIT | ساب‌ماژول + لوکال، Colab |
| 7 | Stability-AI/stable-audio-3 | 927 | MIT | ساب‌ماژول + لوکال، Colab |
| 8 | modelscope/FunClip | 6,685 | MIT | ساب‌ماژول + لوکال، Colab |
| 9 | WyattBlue/auto-editor | 6,371 | Unlicense | ساب‌ماژول + لوکال، **در حال اجرا** |
| 10 | kajisho5/ffmpeg-skill | 15,383 | MIT | ساب‌ماژول + لوکال، **نصب‌شده به‌عنوان اسکیل** |
| 11 | Breakthrough/PySceneDetect | 5,796 | BSD-3 | ساب‌ماژول + لوکال، **در حال اجرا** |
| 12 | Huanshere/VideoLingo | 19,551 | Apache-2.0 | ساب‌ماژول + لوکال، Colab |
| 13 | mutonby/openshorts | 10,386 | MIT | ساب‌ماژول + لوکال |
| 14 | GuanYixuan/pyCapCut | 807 | نامشخص | ساب‌ماژول + لوکال، **import تست‌شده** |
| 15 | robbietilton/Editroom | 2,312 | MIT | ساب‌ماژول + لوکال، پارک (دسکتاپ Rez) |
| 16 | samuelgursky/davinci-resolve-mcp | 4,677 | MIT | ساب‌ماژول + لوکال، پارک |
| 17 | hetpatel-11/Adobe_Premiere_Pro_MCP | 1,029 | MIT | ساب‌ماژول + لوکال، پارک |
| 18 | DareDev256/fcp-mcp-server | 181 | MIT | ساب‌ماژول + لوکال، پارک |
| 19 | k4yt3x/video2x | 23,038 | **AGPL-3.0** | ساب‌ماژول + لوکال (تازه کلون شد)، Colab |
| 20 | facebookresearch/sam2 | 20,316 | Apache-2.0 | ساب‌ماژول + لوکال، Colab |
| 21 | oil-oil/oil-cover | 342 | نامشخص | ساب‌ماژول + لوکال |
| 22 | sonlovinbot-team/Muse-animated-short-film | 284 | MIT | ساب‌ماژول + لوکال، **به‌عنوان اسکیل هم نصب است** |
| 23 | remotion-dev/skills | 9,061 | نامشخص | ساب‌ماژول + لوکال |
| 24 | LottieFiles/motion-design-skill | 4,341 | MIT | ساب‌ماژول + لوکال، اسکیل نصب است |
| 25 | vibe-motion/skills | 2,624 | نامشخص | ساب‌ماژول + لوکال، ۱۷ زیراسکیل نصب است |
| 26 | heygen-com/hyperframes | 97,859 | Apache-2.0 | ساب‌ماژول + لوکال (KAZ Route A) |
| 27 | Aenvo/MuseLink | 588 | MIT | ساب‌ماژول + لوکال، **پارک — نصبش با خود Rez روی کامپیوتر خودش** |
| 28 | FFmpeg/FFmpeg | 69,131 | نامشخص در API | ساب‌ماژول؛ لوکال = باینری سیستمی 8.1.2 |

## هشدارهای DAZ

- **video2x ‏AGPL-3.0 است** — استفاده شخصی/مطالعه آزاد؛ در محصول تجاری بدون انتشار سورس استفاده نشود.
- **۶ ریپو لایسنس مشخص ندارند** (index-tts، DeepFilterNet، pyCapCut، oil-cover، remotion skills، vibe-motion) — read-only: واقعیت و لینک استخراج می‌شود، کد/متنشان بازنشر نمی‌شود.
- پست منبع می‌گوید «MuseLink را اول وصل کن» — طبق قانون ثابت Rez، MuseLink روی کامپیوتر شخصی خودش نصب می‌شود و تصمیمش با اوست؛ اینجا فقط کلون مرجع نگه داشته شد.

## ساختار پوشه‌ها در گیت‌هاب

```
00-catalog/          awesome-muse-skills
01-voice-sound/      index-tts, MuseTalk, whisperX, DeepFilterNet, ACE-Step-1.5, stable-audio-3
02-cut-caption/      FunClip, auto-editor, ffmpeg-skill, PySceneDetect, VideoLingo, openshorts, pyCapCut
03-pro-editors-mcp/  Editroom, davinci-resolve-mcp, Adobe_Premiere_Pro_MCP, fcp-mcp-server
04-footage/          video2x, sam2, oil-cover
05-motion/           Muse-animated-short-film, remotion-skills, motion-design-skill, vibe-motion-skills, hyperframes
06-finish/           MuseLink, FFmpeg
```

دریافت کامل: `git clone --recurse-submodules https://github.com/arqvdl/muse-local-video-stack`
