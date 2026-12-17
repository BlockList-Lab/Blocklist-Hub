# Blocklist Hub

दुनिया की कई बड़ी blocklists → category में बँटी → dedupe → AdGuard Home के लिए तैयार। GitHub Actions पर हर तीसरे दिन स्वतः पुनर्निर्माण और अपडेट।

## Setup (एक बार)
1. सक्रिय रिपोजिटरी: **`BlockList-Lab/Blocklist-hub`**। सभी बदलाव इसी रिपोजिटरी में push करें; पुराने `kkant78` Remote/URL का उपयोग न करें।
2. Repo → **Settings → Actions → General → Workflow permissions → Read and write permissions** चुनें।
3. **Actions → Update blocklists → Run workflow** दबाकर पहला rebuild चलाएँ।
4. Run के log में failed/empty sources देखें। स्थायी रूप से बंद स्रोत को पुष्टि के बाद `sources.toml` से हटाएँ या विश्वसनीय स्रोत से बदलें।

## AdGuard Home में जोड़ना
Filters → DNS blocklists → Add blocklist → Add a custom list। सारे URL और entry-count `lists/INDEX.md` में अपने-आप बनते हैं।

बड़ी lists के तीन tier हैं:

| Tier | कब चुनें |
|---|---|
| small | हल्का load, कम RAM (जैसे फ़ोन/Termux) |
| medium | संतुलित |
| large | सबसे ज़्यादा blocking, ज़्यादा RAM |

- हर category में **सिर्फ़ एक tier** चुनें (जैसे `ads.small.txt`), और सब categories में **एक जैसा tier** रखें; तब repetition नहीं होगा।
- Tier cumulative हैं: large ⊃ medium ⊃ small।
- जिस category में किसी tier की file नहीं है (जैसे `phishing.small`), वहाँ चुने हुए tier से छोटी file ही लें या उसे छोड़ दें।
- छोटी categories (cryptojacking, telemetry, social, piracy, bypass) की एक ही file है: `<naam>.txt`।
- `universal.<tier>.txt` = सारी ON-suggested categories एक file में। category lists के साथ ON न करें।
- Allowlist (Filters → DNS allowlists → Add a custom list): `lists/allowlist.txt`
- सुझाव ON: malware, phishing, scam, cryptojacking, ads, trackers, telemetry। सुझाव OFF: gambling, adult, social, piracy, bypass।

## कैसे चलता है
- `sources.toml` : category → source URLs। Category का क्रम = priority; एक domain सिर्फ़ पहली category में जाता है।
- `build.py` : हर बार स्रोतों से नई सूची बनाता है (पुरानी सूची में केवल append नहीं करता)। इसलिए upstream स्रोत से हटे domain अगली सफल build में हट जाते हैं और नए domain जुड़ जाते हैं।
- पुनरावृत्ति नियंत्रण: समान domain को एक tier की श्रेणियों में दोबारा नहीं रखा जाता; parent domain मौजूद हो तो उसके subdomain हटते हैं; allowlist वाले domain और उनके subdomain बाहर रहते हैं।
- `small < medium < large` tiers cumulative हैं। अलग-अलग tier files में समान entries होना अपेक्षित है; एक ही डिवाइस पर एक category का केवल एक tier चुनें।
- `universal.<tier>.txt` में ON श्रेणियाँ पहले से सम्मिलित हैं। इसे उन्हीं category lists के साथ एक साथ चालू न करें।
- कोई स्रोत अस्थायी रूप से विफल हो तो Actions log में दिखता है। यदि सूची अचानक 50% से अधिक घटती है, safety check build रोक देता है ताकि अस्थायी नेटवर्क/स्रोत समस्या से अच्छी सूची मिट न जाए।
- निष्क्रिय/404 स्रोतों की पुष्टि Actions log में करें; स्थायी रूप से बंद स्रोत को `sources.toml` से हटाएँ और उसके स्थान पर विश्वसनीय सक्रिय स्रोत जोड़ें। केवल एक असफल fetch के आधार पर स्रोत स्वतः हटाना सुरक्षित नहीं है।
- Safety: किसी category का size अचानक 50% से ज़्यादा घटे तो build रुक जाता है (list खराब नहीं होती)।
- कुछ नहीं बदला तो commit नहीं होता।

## हर 72 घंटे में होने वाला अपडेट और सूची की सफाई
- हर scheduled run पर स्रोतों से सूची फिर बनाई जाती है; पुरानी entries को अंधाधुंध जमा नहीं किया जाता।
- upstream से हटे domains अगली सफल build में हटते हैं; नए domains अपने-आप जुड़ते हैं।
- गलत block हुई site → `allowlist/allow.txt` में domain जोड़ें।
- अपना extra block → `custom/block.txt`।
- नई list → `sources.toml` में सही category के `urls` में जोड़ें।
