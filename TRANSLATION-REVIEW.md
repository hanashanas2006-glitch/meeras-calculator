# Translation review

The Tamil, Sinhala and Arabic texts were written by Claude. No native speaker and no scholar has checked
them. This file lists all 698 texts of the app in four languages. The app itself shows no review marks.

`{1}`, `{2}` and names in braces such as `{who}` are places that the app fills in. Keep them.
To change a text, edit it in `src/ui/labels.ta.ts`, `labels.si.ts` or `labels.ar.ts`, or send the group,
the key and the new wording.

## Please check these first

- **Faraid terms**: ஃபராஇழ், அவ்ல், ரத், தஸ்ஹீஹ், முனாஸகாத், பைத்துல் மால், அஸபா, ஹஜ்ப், தவில் அர்ஹாம், வஸிய்யத் follow the spellings in the brief. The Sinhala spellings of the same terms were chosen by Claude.
- **Relations**: the groups `relations`, `kin` and `terms`. Tamil and Sinhala have several words for uncles, aunts and grandparents, and usage among Sri Lankan Muslims differs by region.
- **Case names**: the group `specialCase` and the rule titles in `rules`.
- **Rule sentences**: the group `engine`. These are the sentences in the step-by-step calculation and the warnings.
- **Units**: perch, gram and acre words in the group `assets`.
- **History**: the group `history`, above all the verse and hadith references.

## general (18)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `appTitle` | Meeras calculator | மீராஸ் கணிப்பான் | මීරාස් ගණකය | حاسبة المواريث |
| `brand` | Meeras | மீராஸ் | මීරාස් | المواريث |
| `tagline` | Islamic inheritance, shared with care | இஸ்லாமிய வாரிசுரிமை, அக்கறையுடன் பங்கீடு | ඉස්ලාමීය උරුමය, සැලකිල්ලෙන් බෙදීම | الميراث الإسلامي، قسمة بعناية |
| `language` | Language | மொழி | භාෂාව | اللغة |
| `tabsAria` | Pages | பக்கங்கள் | පිටු | الصفحات |
| `comma` | ,  | ,  | ,  | ،  |
| `privacy` | Everything is calculated in this browser. Nothing is sent or saved. | அனைத்தும் இந்த உலாவியிலேயே கணக்கிடப்படுகிறது. எதுவும் அனுப்பப்படுவதோ சேமிக்கப்படுவதோ இல்லை. | සියල්ල මෙම බ්‍රවුසරය තුළම ගණනය වේ. කිසිවක් යවන්නේ හෝ සුරකින්නේ නැත. | يتم الحساب كله داخل هذا المتصفح. لا يُرسل شيء ولا يُحفظ. |
| `disclaimer` | A study aid for the four Sunni schools: Hanafi, Maliki, Shafi‘i and Hanbali. It is not a fatwa. Confirm a real division with a qualified scholar. | ஹனஃபீ, மாலிகீ, ஷாஃபிஈ, ஹன்பலீ ஆகிய நான்கு ஸுன்னி மத்ஹபுகளுக்கான கற்றல் உதவி. இது ஃபத்வா அல்ல. உண்மையான பங்கீட்டைத் தகுதியான அறிஞரிடம் உறுதிப்படுத்துங்கள். | හනෆී, මාලිකී, ෂාෆිඊ සහ හන්බලී යන සුන්නි මද්හබ් හතර සඳහා අධ්‍යයන ආධාරකයකි. මෙය ෆත්වාවක් නොවේ. සැබෑ බෙදීමක් සුදුසුකම් ලත් විද්වතෙකුගෙන් තහවුරු කරගන්න. | أداة تعليمية للمذاهب السنية الأربعة: الحنفي والمالكي والشافعي والحنبلي. ليست فتوى. تأكد من أي قسمة حقيقية مع عالم مؤهل. |
| `ruleDetails` | Rule details | விதி விவரம் | නීති විස්තර | تفاصيل القاعدة |
| `examples` | Examples | உதாரணங்கள் | උදාහරණ | أمثلة |
| `nextHeirs` | Next: Surviving heirs | அடுத்து: வாரிசுகள் | ඊළඟට: උරුමකරුවන් | التالي: الورثة |
| `nextShares` | See the shares | பங்குகளைப் பார்க்க | කොටස් බලන්න | عرض الأنصبة |
| `parts` | parts | பங்குகள் | කොටස් | سهمًا |
| `oneMore` | One more | ஒன்று கூட்டு | තවත් එකක් | زيادة واحد |
| `oneFewer` | One fewer | ஒன்று குறை | එකක් අඩුවෙන් | إنقاص واحد |
| `clear` | Clear all | எல்லாம் அழி | සියල්ල මකන්න | مسح الكل |
| `confirmClear` | Clear everything entered? | உள்ளிட்ட அனைத்தையும் அழிக்கவா? | ඇතුළත් කළ සියල්ල මකන්නද? | هل تريد مسح كل ما أدخلته؟ |
| `bequestShort` | Reduced: the bequests are more than the estate | குறைக்கப்பட்டது: வஸிய்யத்துகள் சொத்தை விட அதிகம் | අඩු කරන ලදී: වසිය්‍යා දේපළට වඩා වැඩිය | أُنقصت: الوصايا أكثر من التركة |

## confirm (2)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `yes` | Yes, continue | ஆம், தொடரவும் | ඔව්, ඉදිරියට | نعم، متابعة |
| `no` | Cancel | வேண்டாம் | අවලංගු කරන්න | إلغاء |

## tabs (5)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `estate` | Estate | சொத்து | දේපළ | التركة |
| `heirs` | Heirs | வாரிசுகள் | උරුමකරුවන් | الورثة |
| `shares` | Shares | பங்குகள் | කොටස් | الأنصبة |
| `compare` | Compare | ஒப்பீடு | සසඳන්න | المقارنة |
| `more` | More | மேலும் | තවත් | المزيد |

## sections (3)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `estate` | Estate | சொத்து | දේපළ | التركة |
| `heirs` | Surviving heirs | உயிருடன் உள்ள வாரிசுகள் | ජීවත්ව සිටින උරුමකරුවන් | الورثة الأحياء |
| `shares` | Shares | பங்குகள் | කොටස් | الأنصبة |

## more (9)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `title` | More | மேலும் | තවත් | المزيد |
| `pages.scenarios.name` | Scenarios | சிறப்புச் சூழல்கள் | විශේෂ තත්ත්වයන් | حالات خاصة |
| `pages.scenarios.help` | Unborn child, missing person, or unclear sex | பிறக்காத குழந்தை, காணாமற்போனவர், தெளிவற்ற பாலினம் | නූපන් දරුවා, අතුරුදන් වූ අය, පැහැදිලි නැති ලිංගය | الحمل والمفقود والخنثى المشكل |
| `pages.multi.name` | Multi-Estate | பல மரணங்கள் | මරණ කිහිපයක් | أكثر من تركة |
| `pages.multi.help` | An heir died before the division, or relatives died together | பங்கிடும் முன் வாரிசு இறந்தால், அல்லது உறவினர்கள் ஒன்றாக இறந்தால் | බෙදීමට පෙර උරුමකරුවෙක් මිය ගිය විට, හෝ ඥාතීන් එකට මිය ගිය විට | وارث مات قبل القسمة، أو أقارب ماتوا معًا |
| `pages.history.name` | History | வரலாறு | ඉතිහාසය | التاريخ |
| `pages.history.help` | How the law of inheritance began and grew | வாரிசுரிமைச் சட்டம் தோன்றி வளர்ந்த விதம் | උරුම නීතිය ආරම්භ වී වර්ධනය වූ ආකාරය | كيف بدأ علم المواريث ونما |
| `pages.checks.name` | Rule checks | விதிச் சோதனைகள் | නීති පරීක්ෂා | فحص القواعد |
| `pages.checks.help` | Known cases, calculated again on this device | அறியப்பட்ட வழக்குகள் இந்தச் சாதனத்திலேயே மீண்டும் கணக்கிடப்படுகின்றன | දන්නා අවස්ථා මෙම උපාංගයේම නැවත ගණනය කෙරේ | مسائل معروفة يُعاد حسابها على هذا الجهاز |

## presets (8)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `confirm` | Replace what you have entered with this example? | நீங்கள் உள்ளிட்டவற்றை இந்த உதாரணத்தால் மாற்றவா? | ඔබ ඇතුළත් කළ දේ මෙම උදාහරණයෙන් ප්‍රතිස්ථාපනය කරන්නද? | هل تريد استبدال ما أدخلته بهذا المثال؟ |
| `family` | Wife, sons and a daughter | மனைவி, மகன்கள், மகள் | බිරිඳ, පුතුන් සහ දියණියක් | زوجة وأبناء وبنت |
| `assets` | Cash, gold and land | பணம், தங்கம், காணி | මුදල්, රන් සහ ඉඩම් | نقد وذهب وأرض |
| `radd` | Radd or Baitul Mal | ரத் அல்லது பைத்துல் மால் | රද්ද් හෝ බයිතුල් මාල් | الرد أو بيت المال |
| `mushtarakah` | Mushtarakah | முஷ்தரகா | මුෂ්තරකා | المشتركة |
| `akdariyyah` | Akdariyyah | அக்தரிய்யா | අක්දරිය්‍යා | الأكدرية |
| `short` | Debts above the estate | சொத்தை மீறிய கடன்கள் | දේපළ ඉක්මවන ණය | ديون أكثر من التركة |
| `charity` | Charity | தர்மம் | පුණ්‍ය කටයුතු | صدقة |

## main (18)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `totalAssets` | What was left | விட்டுச்சென்றவை | ඉතිරි කර ගිය දේ | ما تركه المتوفى |
| `funeral` | Funeral costs | ஜனாஸா செலவுகள் | අවමංගල්‍ය වියදම් | تكاليف التجهيز |
| `debts` | Debts | கடன்கள் | ණය | الديون |
| `bequest` | Bequest (wasiyyah) | வஸிய்யத் (மரண சாசனம்) | වසිය්‍යා (අවසන් කැමැත්තෙන් දීම) | الوصية |
| `bequestHint` | A gift left by will | சாசனம் மூலம் விட்டுச்செல்லும் அன்பளிப்பு | අවසන් කැමැත්තෙන් දෙන තෑග්ගක් | تبرع مضاف إلى ما بعد الموت |
| `school` | School (madhhab) | மத்ஹபு | නීති ගුරුකුලය (මද්හබ්) | المذهب |
| `moreEstate` | More estate options | சொத்துக்கான கூடுதல் தெரிவுகள் | දේපළ සඳහා තවත් විකල්ප | خيارات أخرى للتركة |
| `moreHeirs` | More heir options | வாரிசுகளுக்கான கூடுதல் தெரிவுகள் | උරුමකරුවන් සඳහා තවත් විකල්ප | خيارات أخرى للورثة |
| `securedDebt` | Secured debts | ஈடு வைக்கப்பட்ட கடன்கள் | ඇප සහිත ණය | الديون المتعلقة بعين التركة |
| `allahDebt` | Zakat and debts to Allah | ஸகாத் மற்றும் அல்லாஹ்வுக்கான கடன்கள் | සකාත් සහ අල්ලාහ්ට ගෙවිය යුතු ණය | الزكاة وديون الله |
| `bequestDefault` | Bequest | வஸிய்யத் | වසිය්‍යා | وصية |
| `bequestDetails` | Bequest details | வஸிய்யத் விவரங்கள் | වසිය්‍යා විස්තර | تفاصيل الوصية |
| `addBequest` | Add another bequest | இன்னொரு வஸிய்யத் சேர் | තවත් වසිය්‍යාවක් එක් කරන්න | إضافة وصية أخرى |
| `details` | Details for each person | ஒவ்வொருவரின் விவரங்கள் | එක් එක් පුද්ගලයාගේ විස්තර | تفاصيل كل شخص |
| `detailsHelp` | Names, religion, killing, void marriage, legal competence and higher grandmothers. | பெயர், மார்க்கம், கொலை, செல்லாத திருமணம், சட்டத் தகுதி, மேல்தலைமுறைப் பாட்டிகள். | නම, ආගම, ඝාතනය, අවලංගු විවාහය, නීතිමය හැකියාව සහ ඉහළ පරම්පරාවල ආච්චිලා. | الاسم والدين والقتل وبطلان النكاح والأهلية والجدات الأعلى. |
| `noDetails` | Enter heirs first. | முதலில் வாரிசுகளை உள்ளிடுங்கள். | පළමුව උරුමකරුවන් ඇතුළත් කරන්න. | أدخل الورثة أولًا. |
| `nonHeirs` | Add someone who does not inherit | வாரிசுரிமை இல்லாத ஒருவரைச் சேர் | උරුමය නොලබන කෙනෙක් එක් කරන්න | إضافة شخص لا يرث |
| `another` | Another grandmother | இன்னொரு பாட்டி | තවත් ආච්චි කෙනෙක් | جدة أخرى |

## groups (5)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `spouse` | Husband or wife | கணவர் அல்லது மனைவி | සැමියා හෝ බිරිඳ | الزوج أو الزوجة |
| `children` | Children and grandchildren | பிள்ளைகளும் பேரப்பிள்ளைகளும் | දරුවන් සහ මුනුපුරන් | الأولاد وأولاد الابن |
| `parents` | Parents and grandparents | பெற்றோரும் பாட்டன் பாட்டியும் | දෙමාපියන් සහ ඔවුන්ගේ දෙමාපියන් | الأبوان والأجداد |
| `siblings` | Brothers and sisters | சகோதர சகோதரிகள் | සහෝදර සහෝදරියන් | الإخوة والأخوات |
| `extended` | Nephews, uncles and cousins | சகோதரர் மகன்கள், பெரியப்பா சித்தப்பா, அவர்களின் மகன்கள் | සහෝදර පුතුන්, බාප්පාවරුන් සහ ඔවුන්ගේ පුතුන් | أبناء الإخوة والأعمام وأبناؤهم |

## counts (23)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `husband` | Husband (0 or 1) | கணவர் (0 அல்லது 1) | සැමියා (0 හෝ 1) | الزوج (0 أو 1) |
| `wife` | Wives (up to 4) | மனைவியர் (4 வரை) | බිරින්දෑවරු (4 දක්වා) | الزوجات (حتى 4) |
| `son` | Sons | மகன்கள் | පුතුන් | الأبناء |
| `daughter` | Daughters | மகள்கள் | දියණියන් | البنات |
| `sons_son` | Grandsons (son’s sons) | பேரன்கள் (மகனின் மகன்கள்) | මුනුපුරන් (පුතාගේ පුතුන්) | أبناء الابن |
| `sons_daughter` | Granddaughters (son’s daughters) | பேத்திகள் (மகனின் மகள்கள்) | මිණිබිරියන් (පුතාගේ දියණියන්) | بنات الابن |
| `father` | Father (0 or 1) | தந்தை (0 அல்லது 1) | පියා (0 හෝ 1) | الأب (0 أو 1) |
| `mother` | Mother (0 or 1) | தாய் (0 அல்லது 1) | මව (0 හෝ 1) | الأم (0 أو 1) |
| `paternal_grandfather` | Paternal grandfather | தந்தையின் தந்தை | පියාගේ පියා | الجد لأب |
| `paternal_grandmother` | Paternal grandmother | தந்தையின் தாய் | පියාගේ මව | الجدة لأب |
| `maternal_grandmother` | Maternal grandmother | தாயின் தாய் | මවගේ මව | الجدة لأم |
| `full_brother` | Full brothers | உடன்பிறந்த சகோதரர்கள் | එකම මව්පිය සහෝදරයන් | الإخوة الأشقاء |
| `full_sister` | Full sisters | உடன்பிறந்த சகோதரிகள் | එකම මව්පිය සහෝදරියන් | الأخوات الشقائق |
| `paternal_brother` | Paternal half-brothers | தந்தை வழிச் சகோதரர்கள் | පියා පමණක් එක සහෝදරයන් | الإخوة لأب |
| `paternal_sister` | Paternal half-sisters | தந்தை வழிச் சகோதரிகள் | පියා පමණක් එක සහෝදරියන් | الأخوات لأب |
| `maternal_brother` | Maternal half-brothers | தாய் வழிச் சகோதரர்கள் | මව පමණක් එක සහෝදරයන් | الإخوة لأم |
| `maternal_sister` | Maternal half-sisters | தாய் வழிச் சகோதரிகள் | මව පමණක් එක සහෝදරියන් | الأخوات لأم |
| `full_brothers_son` | Full brother’s sons | உடன்பிறந்த சகோதரரின் மகன்கள் | එකම මව්පිය සහෝදරයාගේ පුතුන් | أبناء الأخ الشقيق |
| `paternal_brothers_son` | Paternal half-brother’s sons | தந்தை வழிச் சகோதரரின் மகன்கள் | පියා පමණක් එක සහෝදරයාගේ පුතුන් | أبناء الأخ لأب |
| `full_uncle` | Father’s full brothers | தந்தையின் உடன்பிறந்த சகோதரர்கள் | පියාගේ එකම මව්පිය සහෝදරයන් | الأعمام الأشقاء |
| `paternal_uncle` | Father’s paternal half-brothers | தந்தையின் தந்தை வழிச் சகோதரர்கள் | පියාගේ, පියා පමණක් එක සහෝදරයන් | الأعمام لأب |
| `full_uncles_son` | Full paternal uncle’s sons | தந்தையின் உடன்பிறந்த சகோதரரின் மகன்கள் | පියාගේ එකම මව්පිය සහෝදරයාගේ පුතුන් | أبناء العم الشقيق |
| `paternal_uncles_son` | Half paternal uncle’s sons | தந்தையின் தந்தை வழிச் சகோதரரின் மகன்கள் | පියාගේ, පියා පමණක් එක සහෝදරයාගේ පුතුන් | أبناء العم لأب |

## assets (23)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `oneTotal` | One total | ஒரே தொகை | එක් මුළු මුදලක් | مبلغ واحد |
| `list` | List the assets | சொத்துகளைப் பட்டியலிடு | වත්කම් ලැයිස්තුගත කරන්න | تفصيل الأموال |
| `total` | Total | மொத்தம் | එකතුව | المجموع |
| `kinds.cash` | Cash | பணம் | මුදල් | نقد |
| `kinds.gold` | Gold | தங்கம் | රන් | ذهب |
| `kinds.land` | Land | காணி | ඉඩම් | أرض |
| `kinds.vehicle` | Vehicle | வாகனம் | වාහන | مركبة |
| `kinds.other` | Other property | வேறு சொத்து | වෙනත් දේපළ | مال آخر |
| `units.gram` | g | கிராம் | ග්‍රෑම් | غرام |
| `units.perch` | perches | பேர்ச் | පර්චස් | بيرش |
| `units.acre` | acres | ஏக்கர் | අක්කර | فدان إنجليزي |
| `units.sqft` | sq ft | சதுர அடி | වර්ග අඩි | قدم مربعة |
| `units.sqm` | sq m | சதுர மீட்டர் | වර්ග මීටර් | متر مربع |
| `name` | Name (optional) | பெயர் (விரும்பினால்) | නම (අත්‍යවශ්‍ය නොවේ) | الاسم (اختياري) |
| `grams` | Weight in grams | எடை (கிராம்) | බර (ග්‍රෑම්) | الوزن بالغرام |
| `size` | Size | அளவு | ප්‍රමාණය | المساحة |
| `unit` | Unit | அலகு | ඒකකය | الوحدة |
| `value` | Value | மதிப்பு | වටිනාකම | القيمة |
| `quantity` | Quantity | அளவு | ප්‍රමාණය | المقدار |
| `exact` | Exact fraction | சரியான பின்னம் | නිවැරදි භාගය | الكسر الدقيق |
| `divided` | Each asset, divided | ஒவ்வொரு சொத்தின் பங்கீடு | එක් එක් වත්කම බෙදීම | قسمة كل مال |
| `dividedHint` | What each person owns in each asset, and its value in money. | ஒவ்வொரு சொத்திலும் ஒவ்வொருவருக்கும் உள்ள உரிமையும் அதன் பண மதிப்பும். | එක් එක් වත්කමෙන් එක් එක් අයට හිමි කොටස සහ එහි මුදල් වටිනාකම. | ما يملكه كل شخص من كل مال وقيمته نقدًا. |
| `costs` | After {1} for costs, debts and bequests | செலவு, கடன், வஸிய்யத்துக்காக {1} கழித்த பின் | වියදම්, ණය සහ වසිය්‍යා සඳහා {1} අඩු කළ පසු | بعد خصم {1} للتكاليف والديون والوصايا |

## shares (13)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `empty` | Enter the estate and the heirs to see the shares. | பங்குகளைப் பார்க்கச் சொத்தையும் வாரிசுகளையும் உள்ளிடுங்கள். | කොටස් බැලීමට දේපළ සහ උරුමකරුවන් ඇතුළත් කරන්න. | أدخل التركة والورثة لعرض الأنصبة. |
| `toDistribute` | To distribute: | பங்கிட வேண்டியது: | බෙදීමට ඇති මුදල: | المبلغ المقسوم: |
| `base` | Corrected base (tashih): {1} parts | திருத்திய அடிப்படை (தஸ்ஹீஹ்): {1} பங்குகள் | නිවැරදි කළ පදනම (තස්හීහ්): කොටස් {1} | أصل المسألة بعد التصحيح: {1} |
| `ofBase` | {1} ({2} of {3}) | {1} ({3} இல் {2}) | {1} (කොටස් {3} න් {2}) | {1} ({2} من {3}) |
| `bar` | Share of each heir | ஒவ்வொரு வாரிசின் பங்கு | එක් එක් උරුමකරුගේ කොටස | نصيب كل وارث |
| `asabah` | Asabah: the remainder goes to the residuary heirs, 2:1 male to female. | அஸபா: மீதி எஞ்சிய வாரிசுகளுக்குச் செல்கிறது. ஆணுக்குப் பெண்ணைப் போல் இரு மடங்கு. | අසබා: ඉතිරිය ශේෂ උරුමකරුවන්ට ලැබේ. පිරිමියෙකුට ගැහැනියකගේ මෙන් දෙගුණයක්. | العصبة: الباقي للعصبة، للذكر مثل حظ الأنثيين. |
| `asabahPlain` | Asabah: the remainder goes to the residuary heir or heirs. | அஸபா: மீதி எஞ்சிய வாரிசுக்கு அல்லது வாரிசுகளுக்குச் செல்கிறது. | අසබා: ඉතිරිය ශේෂ උරුමකරුට හෝ උරුමකරුවන්ට ලැබේ. | العصبة: الباقي للعاصب أو العصبة. |
| `jadd` | Grandfather with siblings: he took the best share open to him. | சகோதரர்களுடன் பாட்டனார்: தமக்குக் கிடைக்கக்கூடிய மிகச் சிறந்த பங்கை அவர் பெற்றார். | සහෝදරයන් සමඟ සීයා: ඔහුට ලැබිය හැකි හොඳම කොටස ඔහු ගත්තේය. | الجد مع الإخوة: أخذ الجد الأحظ له. |
| `malikiyya` | The grandfather took what was left, and the brothers get nothing (Maliki). | எஞ்சியதைப் பாட்டனார் பெற்றார்; சகோதரர்களுக்கு எதுவும் இல்லை (மாலிகீ). | ඉතිරිය සීයා ගත් අතර සහෝදරයන්ට කිසිවක් නොලැබේ (මාලිකී). | أخذ الجد ما بقي ولا شيء للإخوة (المالكي). |
| `kin` | Distant relatives inherit here, because there is no closer heir. | நெருங்கிய வாரிசு இல்லாததால் தூரத்து உறவினர்கள் (தவில் அர்ஹாம்) வாரிசாகின்றனர். | සමීප උරුමකරුවෙකු නොමැති බැවින් දුර ඥාතීන් (දවිල් අර්හාම්) උරුමය ලබයි. | يرث ذوو الأرحام هنا لعدم وجود وارث أقرب. |
| `awl` | Awl: the fixed shares were more than the whole, so all were reduced in proportion. | அவ்ல்: நிர்ணயப் பங்குகளின் கூட்டல் முழுமையை விட அதிகமானதால் அனைத்தும் விகிதப்படி குறைக்கப்பட்டன. | අව්ල්: නියමිත කොටස්වල එකතුව සම්පූර්ණයට වඩා වැඩි වූ බැවින් සියල්ල සමානුපාතිකව අඩු කරන ලදී. | العول: زادت الفروض على أصل المسألة فنقصت جميع الأنصبة بالتناسب. |
| `radd` | Radd: the surplus was returned to the fixed-share heirs. | ரத்: மிகுதி நிர்ணயப் பங்குடையோருக்குத் திருப்பிக் கொடுக்கப்பட்டது. | රද්ද්: අතිරික්තය නියමිත කොටස් හිමියන්ට නැවත දෙන ලදී. | الرد: رُدّ الفاضل على أصحاب الفروض. |
| `baitulMal` | The surplus goes to the Baitul Mal. | மிகுதி பைத்துல் மாலுக்குச் செல்கிறது. | අතිරික්තය බයිතුල් මාල් වෙත යයි. | الفاضل لبيت المال. |

## compare (10)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `title` | Four schools side by side | நான்கு மத்ஹபுகளும் ஒருங்கே | මද්හබ් හතර එක පෙළට | المذاهب الأربعة جنبًا إلى جنب |
| `sub` | Amounts in {1} | தொகைகள் {1} இல் | මුදල් {1} වලින් | المبالغ بعملة {1} |
| `differs` | differs | வேறுபாடு | වෙනස් | مختلف |
| `same` | {1} schools agree on every line. | {1} மத்ஹபுகளும் எல்லா வரிகளிலும் ஒத்துப்போகின்றன. | මද්හබ් {1} ම සෑම පේළියකදීම එකඟ වේ. | المذاهب الـ{1} متفقة في كل سطر. |
| `differ` | The schools differ on {1} lines. | மத்ஹபுகள் {1} வரிகளில் வேறுபடுகின்றன. | මද්හබ් පේළි {1} කදී වෙනස් වේ. | عدد الأسطر التي تختلف فيها المذاهب: {1}. |
| `against` | Highlighted cells differ from {1}. | நிறமிட்ட கட்டங்கள் {1} மத்ஹபிலிருந்து வேறுபடுகின்றன. | වර්ණ ගැන්වූ කොටු {1} මද්හබයෙන් වෙනස් වේ. | الخانات الملوّنة تخالف المذهب {1}. |
| `stopped` | {1} schools have no result; the reasons are below. | {1} மத்ஹபுகளுக்கு முடிவு இல்லை; காரணங்கள் கீழே உள்ளன. | මද්හබ් {1} කට ප්‍රතිඵලයක් නැත; හේතු පහත ඇත. | لا نتيجة لـ{1} مذاهب، والأسباب أدناه. |
| `none` | No school has a result for this case. | இந்த வழக்கில் எந்த மத்ஹபுக்கும் முடிவு இல்லை. | මෙම අවස්ථාවට කිසිදු මද්හබයක ප්‍රතිඵලයක් නැත. | لا نتيجة لهذه المسألة في أي مذهب. |
| `noResult` | No result | முடிவு இல்லை | ප්‍රතිඵලයක් නැත | لا نتيجة |
| `details` | Steps and notes for one school | ஒரு மத்ஹபின் படிகளும் குறிப்புகளும் | එක් මද්හබයක පියවර සහ සටහන් | خطوات مذهب واحد وملاحظاته |

## setup (10)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `baitulMal` | Baitul Mal (public treasury) | பைத்துல் மால் (பொதுக் கருவூலம்) | බයිතුල් මාල් (පොදු භාණ්ඩාගාරය) | بيت المال |
| `baitulMalHint` | Decides where a surplus goes. | மிகுதி எங்கே செல்லும் என்பதை இது தீர்மானிக்கிறது. | අතිරික්තය යන්නේ කොහේද යන්න මෙය තීරණය කරයි. | يحدد أين يذهب الفاضل. |
| `noEffect` | In this school a surplus always returns to the heirs. | இந்த மத்ஹபில் மிகுதி எப்போதும் வாரிசுகளுக்கே திரும்பும். | මෙම මද්හබයේ අතිරික්තය සැමවිටම උරුමකරුවන්ටම ආපසු ලැබේ. | في هذا المذهب يُرد الفاضل على الورثة دائمًا. |
| `functioning` | Functioning: the surplus goes to it | இயங்குகிறது: மிகுதி அதற்குச் செல்லும் | ක්‍රියාත්මකයි: අතිරික්තය එයට යයි | منتظم: يذهب الفاضل إليه |
| `absent` | Absent or not properly managed: radd | இல்லை அல்லது முறையாக நிர்வகிக்கப்படவில்லை: ரத் | නැත හෝ නිසි ලෙස පාලනය නොවේ: රද්ද් | غير موجود أو غير منتظم: الرد |
| `baitulMalNote` | When fixed shares leave a surplus and nobody takes the remainder, Maliki and Shafi‘i classically send it to the Baitul Mal. Later scholars of both schools return it to the heirs (radd) when no properly managed Baitul Mal exists. Hanafi and Hanbali always return it. | நிர்ணயப் பங்குகளுக்குப் பின் மிகுதி இருந்து, அதைப் பெற யாரும் இல்லாதபோது, பாரம்பரிய மாலிகீ, ஷாஃபிஈ கருத்தின்படி அது பைத்துல் மாலுக்குச் செல்லும். முறையான பைத்துல் மால் இல்லாதபோது இரு மத்ஹபுகளின் பிற்கால அறிஞர்களும் அதை வாரிசுகளுக்கே திருப்புகின்றனர் (ரத்). ஹனஃபீ, ஹன்பலீ எப்போதும் திருப்புகின்றன. | නියමිත කොටස්වලින් පසු අතිරික්තයක් ඉතිරි වී එය ගැනීමට කිසිවෙකු නොමැති විට, සම්ප්‍රදායික මාලිකී සහ ෂාෆිඊ මතය අනුව එය බයිතුල් මාල් වෙත යයි. නිසි ලෙස පාලනය වන බයිතුල් මාල් එකක් නොමැති විට මද්හබ් දෙකේම පසුකාලීන විද්වත්හු එය උරුමකරුවන්ටම ආපසු දෙති (රද්ද්). හනෆී සහ හන්බලී සැමවිටම ආපසු දෙති. | إذا فضل شيء بعد الفروض ولم يوجد عاصب، فالمشهور عند متقدمي المالكية والشافعية أنه لبيت المال. ويرده متأخرو المذهبين على الورثة إذا لم يكن بيت المال منتظمًا. أما الحنفية والحنابلة فيردونه دائمًا. |
| `soleSpouse` | Return the remainder to a husband or wife who is the only heir | ஒரே வாரிசாக உள்ள கணவருக்கு அல்லது மனைவிக்கு மீதியைத் திருப்பு | එකම උරුමකරු වන සැමියාට හෝ බිරිඳට ඉතිරිය ආපසු දෙන්න | رد الباقي على الزوج أو الزوجة إذا انفرد أحدهما بالإرث |
| `soleSpouseHelp` | A view of some later scholars, off unless you tick it. Otherwise the remainder goes to the Baitul Mal. Ask a scholar either way. | இது சில பிற்கால அறிஞர்களின் கருத்து. நீங்கள் தெரிவு செய்யாவிட்டால் மீதி பைத்துல் மாலுக்குச் செல்லும். எவ்வாறாயினும் அறிஞரிடம் கேளுங்கள். | මෙය පසුකාලීන විද්වතුන් කිහිප දෙනෙකුගේ මතයකි. ඔබ තෝරා නොගත්තොත් ඉතිරිය බයිතුල් මාල් වෙත යයි. කුමක් වුවත් විද්වතෙකුගෙන් විමසන්න. | قول لبعض المتأخرين، ولا يُعمل به إلا إذا اخترته. وإلا ذهب الباقي إلى بيت المال. استشر عالمًا في الحالين. |
| `currency` | Currency code | நாணயக் குறியீடு | මුදල් කේතය | رمز العملة |
| `decimals` | Decimal places | தசம இடங்கள் | දශම ස්ථාන | المنازل العشرية |

## circumstances (19)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `title` | Check first | முதலில் சரிபார்க்க | පළමුව පරීක්ෂා කරන්න | تحقق أولًا |
| `pregnancy` | Is anyone pregnant with a child who could inherit? | வாரிசாகக்கூடிய குழந்தையை யாரேனும் கருவுற்றிருக்கிறாரா? | උරුමය ලැබිය හැකි දරුවෙකු සිටින ගැබිනියක් සිටීද? | هل توجد حامل بجنين قد يرث؟ |
| `missing` | Is a possible heir missing, with no news of them? | வாரிசாகக்கூடிய ஒருவர் எந்தத் தகவலும் இன்றிக் காணாமற்போயுள்ளாரா? | උරුමය ලැබිය හැකි කෙනෙකු කිසිදු තොරතුරක් නොමැතිව අතුරුදන් වී සිටීද? | هل يوجد وارث محتمل مفقود لا يُعرف خبره؟ |
| `haml.name` | An unborn child may inherit | பிறக்காத குழந்தை வாரிசாகலாம் | නූපන් දරුවෙකුට උරුමය ලැබිය හැක | قد يرث جنين لم يولد |
| `haml.help` | The shares depend on whether the child is born alive, on its sex, and on how many are born. Scenarios shows what can be paid now and what to hold. | குழந்தை உயிருடன் பிறக்கிறதா, அதன் பாலினம், எத்தனை குழந்தைகள் என்பவற்றைப் பொறுத்துப் பங்குகள் மாறும். இப்போது எதைக் கொடுக்கலாம், எதை நிறுத்தி வைக்க வேண்டும் என்பதைச் சிறப்புச் சூழல்கள் பக்கம் காட்டும். | කොටස් රඳා පවතින්නේ දරුවා ජීවත්ව උපදීද, එහි ලිංගය සහ උපදින දරුවන් ගණන මතය. දැන් ගෙවිය හැකි දේ සහ රඳවා තැබිය යුතු දේ විශේෂ තත්ත්වයන් පිටුව පෙන්වයි. | تتوقف الأنصبة على ولادة الجنين حيًا وعلى جنسه وعدد المواليد. تعرض صفحة الحالات الخاصة ما يمكن دفعه الآن وما يوقف. |
| `mafqud.name` | A possible heir is missing | வாரிசாகக்கூடிய ஒருவர் காணாமற்போயுள்ளார் | උරුමය ලැබිය හැකි කෙනෙක් අතුරුදන් වී ඇත | يوجد وارث محتمل مفقود |
| `mafqud.help` | The missing person may be alive and have a share. Scenarios shows what can be paid now and what to hold. | அவர் உயிருடன் இருந்து பங்குக்கு உரியவராக இருக்கலாம். இப்போது எதைக் கொடுக்கலாம், எதை நிறுத்தி வைக்க வேண்டும் என்பதைச் சிறப்புச் சூழல்கள் பக்கம் காட்டும். | ඔහු හෝ ඇය ජීවත්ව සිට කොටසකට හිමිකම් තිබිය හැක. දැන් ගෙවිය හැකි දේ සහ රඳවා තැබිය යුතු දේ විශේෂ තත්ත්වයන් පිටුව පෙන්වයි. | قد يكون المفقود حيًا وله نصيب. تعرض صفحة الحالات الخاصة ما يمكن دفعه الآن وما يوقف. |
| `openScenarios` | Open in Scenarios | சிறப்புச் சூழல்களில் திற | විශේෂ තත්ත්වයන්හි විවෘත කරන්න | فتح الحالات الخاصة |
| `unanswered.name` | Pregnancy and missing heirs: not answered yet | கர்ப்பம், காணாமற்போனவர்: இன்னும் பதிலளிக்கப்படவில்லை | ගැබ් ගැනීම සහ අතුරුදන් වූවන්: තවම පිළිතුරු දී නැත | الحمل والمفقود: لم تتم الإجابة بعد |
| `unanswered.help` | Answer both questions on the Heirs page. If either answer is yes, this result is not final. | வாரிசுகள் பக்கத்தில் இரு கேள்விகளுக்கும் பதிலளியுங்கள். ஏதேனும் ஒன்றுக்குப் பதில் ஆம் எனில், இம்முடிவு இறுதியானது அல்ல. | උරුමකරුවන් පිටුවේ ප්‍රශ්න දෙකටම පිළිතුරු දෙන්න. එකකටවත් පිළිතුර ඔව් නම් මෙම ප්‍රතිඵලය අවසාන නොවේ. | أجب عن السؤالين في صفحة الورثة. إذا كانت إحدى الإجابتين نعم فهذه النتيجة ليست نهائية. |
| `distantTitle` | Distant relatives (dhawul arham) | தூரத்து உறவினர்கள் (தவில் அர்ஹாம்) | දුර ඥාතීන් (දවිල් අර්හාම්) | ذوو الأرحام |
| `distantKin` | Did the deceased leave distant relatives? | மரணித்தவருக்குத் தூரத்து உறவினர்கள் உள்ளனரா? | මියගිය අයට දුර ඥාතීන් සිටීද? | هل ترك المتوفى أحدًا من ذوي الأرحام؟ |
| `distantKinHelp` | For example a daughter’s children, or maternal uncles and aunts. They inherit only when nobody but a husband or wife is an heir. In Maliki and Shafi‘i this also needs an absent Baitul Mal. | உதாரணமாக மகளின் பிள்ளைகள், தாய்மாமன், சித்தி. கணவர் அல்லது மனைவியைத் தவிர வேறு வாரிசு இல்லாதபோது மட்டுமே இவர்கள் வாரிசாவர். மாலிகீ, ஷாஃபிஈ மத்ஹபுகளில் பைத்துல் மாலும் இல்லாதிருக்க வேண்டும். | උදාහරණ ලෙස දියණියගේ දරුවන්, මාමාවරු සහ ලොකු අම්මා/පුංචි අම්මාවරු. සැමියා හෝ බිරිඳ හැර වෙනත් උරුමකරුවෙකු නොමැති විට පමණක් ඔවුහු උරුමය ලබති. මාලිකී සහ ෂාෆිඊ මද්හබ්වලදී බයිතුල් මාල් ද නොතිබිය යුතුය. | مثل أولاد البنت والأخوال والخالات. لا يرثون إلا إذا لم يوجد وارث غير الزوج أو الزوجة. وعند المالكية والشافعية يشترط أيضًا عدم انتظام بيت المال. |
| `kinNone` | None, this was checked | இல்லை, சரிபார்க்கப்பட்டது | නැත, පරීක්ෂා කළා | لا يوجد، وقد تم التحقق |
| `kinExist` | Yes, add them | ஆம், சேர்க்கவும் | ඔව්, එක් කරන්න | نعم، أضفهم |
| `kinUnknown` | Not sure | உறுதியில்லை | විශ්වාස නැත | غير متأكد |
| `kinExcluded` | A closer heir is listed, so distant relatives get nothing. | நெருங்கிய வாரிசு இருப்பதால் தூரத்து உறவினர்களுக்கு எதுவும் இல்லை. | සමීප උරුමකරුවෙක් සිටින බැවින් දුර ඥාතීන්ට කිසිවක් නොලැබේ. | يوجد وارث أقرب، فلا شيء لذوي الأرحام. |
| `noHeirs` | I confirm that nobody else inherits | வேறு எவரும் வாரிசு இல்லை என உறுதிப்படுத்துகிறேன் | වෙනත් කිසිවෙකු උරුමය නොලබන බව තහවුරු කරමි | أؤكد أنه لا يرث أحد غير المذكورين |
| `noHeirsHelp` | Hanafi and Hanbali pay a bequest above 1/3 in full only when this is ticked and there are no distant relatives. | இது தெரிவு செய்யப்பட்டு, தூரத்து உறவினர்களும் இல்லாதபோது மட்டுமே ஹனஃபீ, ஹன்பலீ மத்ஹபுகளில் 1/3 க்கு மேற்பட்ட வஸிய்யத் முழுமையாகச் செலுத்தப்படும். | මෙය තෝරා ඇති විට සහ දුර ඥාතීන් නොමැති විට පමණක් හනෆී සහ හන්බලී මද්හබ් 1/3 ට වැඩි වසිය්‍යාවක් සම්පූර්ණයෙන් ගෙවයි. | لا تُنفذ الوصية بأكثر من 1/3 كاملة عند الحنفية والحنابلة إلا إذا اخترت هذا ولم يوجد أحد من ذوي الأرحام. |

## deeper (17)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `title` | Further generations | மேலும் தலைமுறைகள் | තවත් පරම්පරා | درجات أبعد |
| `help` | Great-grandchildren, great-grandfather, sons of nephews, and the uncles of the father. | கொள்ளுப் பேரப்பிள்ளைகள், கொள்ளுத் தாத்தா, சகோதரர் மகன்களின் மகன்கள், தந்தையின் பெரியப்பா சித்தப்பா. | මුනුපුරන්ගේ දරුවන්, පියාගේ සීයා, සහෝදර පුතුන්ගේ පුතුන් සහ පියාගේ බාප්පාවරුන්. | أولاد ابن الابن، وأبو الجد، وأبناء أبناء الإخوة، وأعمام الأب. |
| `steps` | Generation | தலைமுறை | පරම්පරාව | الدرجة |
| `line` | Line of uncles (1 = the father’s brothers) | பெரியப்பா சித்தப்பா வரிசை (1 = தந்தையின் சகோதரர்கள்) | බාප්පාවරුන්ගේ පෙළ (1 = පියාගේ සහෝදරයන්) | جهة العمومة (1 = إخوة الأب) |
| `generation.sons_son` | Son’s son’s son | மகனின் மகனின் மகன் | පුතාගේ පුතාගේ පුතා | ابن ابن الابن |
| `generation.sons_daughter` | Son’s son’s daughter | மகனின் மகனின் மகள் | පුතාගේ පුතාගේ දියණිය | بنت ابن الابن |
| `generation.paternal_grandfather` | Father’s father’s father | தந்தையின் தந்தையின் தந்தை | පියාගේ පියාගේ පියා | أبو الجد لأب |
| `generation.full_brothers_son` | Full brother’s son’s son | உடன்பிறந்த சகோதரரின் மகனின் மகன் | එකම මව්පිය සහෝදරයාගේ පුතාගේ පුතා | ابن ابن الأخ الشقيق |
| `generation.paternal_brothers_son` | Paternal half-brother’s son’s son | தந்தை வழிச் சகோதரரின் மகனின் மகன் | පියා පමණක් එක සහෝදරයාගේ පුතාගේ පුතා | ابن ابن الأخ لأب |
| `generation.full_uncles_son` | Full uncle’s son’s son | தந்தையின் உடன்பிறந்த சகோதரரின் பேரன் | පියාගේ එකම මව්පිය සහෝදරයාගේ පුතාගේ පුතා | ابن ابن العم الشقيق |
| `generation.paternal_uncles_son` | Half-uncle’s son’s son | தந்தையின் தந்தை வழிச் சகோதரரின் பேரன் | පියාගේ අර්ධ සහෝදරයාගේ පුතාගේ පුතා | ابن ابن العم لأب |
| `level.full_uncle` | Father’s full uncle | பாட்டனாரின் உடன்பிறந்த சகோதரர் | සීයාගේ එකම මව්පිය සහෝදරයා | عم الأب الشقيق |
| `level.paternal_uncle` | Father’s paternal half-uncle | பாட்டனாரின் தந்தை வழிச் சகோதரர் | සීයාගේ, පියා පමණක් එක සහෝදරයා | عم الأب لأب |
| `level.full_uncles_son` | Son of the father’s full uncle | பாட்டனாரின் உடன்பிறந்த சகோதரரின் மகன் | සීයාගේ එකම මව්පිය සහෝදරයාගේ පුතා | ابن عم الأب الشقيق |
| `level.paternal_uncles_son` | Son of the father’s half-uncle | பாட்டனாரின் தந்தை வழிச் சகோதரரின் மகன் | සීයාගේ, පියා පමණක් එක සහෝදරයාගේ පුතා | ابن عم الأب لأب |
| `generationN` | generation {1} | தலைமுறை {1} | පරම්පරාව {1} | الدرجة {1} |
| `levelN` | line {1} | வரிசை {1} | පෙළ {1} | الجهة {1} |

## kin (22)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `daughters_son` | Daughter’s son | மகளின் மகன் | දියණියගේ පුතා | ابن البنت |
| `daughters_daughter` | Daughter’s daughter | மகளின் மகள் | දියණියගේ දියණිය | بنت البنت |
| `sons_daughters_son` | Son’s daughter’s son | மகனின் மகளின் மகன் | පුතාගේ දියණියගේ පුතා | ابن بنت الابن |
| `sons_daughters_daughter` | Son’s daughter’s daughter | மகனின் மகளின் மகள் | පුතාගේ දියණියගේ දියණිය | بنت بنت الابن |
| `mothers_father` | Mother’s father | தாயின் தந்தை | මවගේ පියා | أبو الأم |
| `fathers_mothers_father` | Father’s mother’s father | தந்தையின் தாயின் தந்தை | පියාගේ මවගේ පියා | أبو أم الأب |
| `mothers_fathers_mother` | Mother’s father’s mother | தாயின் தந்தையின் தாய் | මවගේ පියාගේ මව | أم أبي الأم |
| `sisters_son` | Sister’s son | சகோதரியின் மகன் | සහෝදරියගේ පුතා | ابن الأخت |
| `sisters_daughter` | Sister’s daughter | சகோதரியின் மகள் | සහෝදරියගේ දියණිය | بنت الأخت |
| `brothers_daughter` | Brother’s daughter | சகோதரரின் மகள் | සහෝදරයාගේ දියණිය | بنت الأخ |
| `maternal_brothers_son` | Maternal half-brother’s son | தாய் வழிச் சகோதரரின் மகன் | මව පමණක් එක සහෝදරයාගේ පුතා | ابن الأخ لأم |
| `paternal_aunt` | Paternal aunt | தந்தையின் சகோதரி (மாமி) | පියාගේ සහෝදරිය (නැන්දා) | العمة |
| `fathers_maternal_brother` | Father’s maternal half-brother | தந்தையின் தாய் வழிச் சகோதரர் | පියාගේ, මව පමණක් එක සහෝදරයා | العم لأم |
| `maternal_uncle` | Maternal uncle | தாயின் சகோதரர் (தாய்மாமன்) | මවගේ සහෝදරයා (මාමා) | الخال |
| `maternal_aunt` | Maternal aunt | தாயின் சகோதரி (பெரியம்மா/சித்தி) | මවගේ සහෝදරිය (ලොකු අම්මා/පුංචි අම්මා) | الخالة |
| `uncles_daughter` | Paternal uncle’s daughter | தந்தையின் சகோதரரின் மகள் | පියාගේ සහෝදරයාගේ දියණිය | بنت العم |
| `paternal_aunts_son` | Paternal aunt’s son | தந்தையின் சகோதரியின் மகன் | පියාගේ සහෝදරියගේ පුතා | ابن العمة |
| `paternal_aunts_daughter` | Paternal aunt’s daughter | தந்தையின் சகோதரியின் மகள் | පියාගේ සහෝදරියගේ දියණිය | بنت العمة |
| `maternal_uncles_son` | Maternal uncle’s son | தாயின் சகோதரரின் மகன் | මවගේ සහෝදරයාගේ පුතා | ابن الخال |
| `maternal_uncles_daughter` | Maternal uncle’s daughter | தாயின் சகோதரரின் மகள் | මවගේ සහෝදරයාගේ දියණිය | بنت الخال |
| `maternal_aunts_son` | Maternal aunt’s son | தாயின் சகோதரியின் மகன் | මවගේ සහෝදරියගේ පුතා | ابن الخالة |
| `maternal_aunts_daughter` | Maternal aunt’s daughter | தாயின் சகோதரியின் மகள் | මවගේ සහෝදරියගේ දියණිය | بنت الخالة |

## ties (3)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `full` | full | உடன்பிறந்தவர் | එකම මව්පිය | من الأبوين |
| `paternal` | same father | ஒரே தந்தை | එකම පියා | من الأب |
| `maternal` | same mother | ஒரே தாய் | එකම මව | من الأم |

## kinGroups (9)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `title` | Which relatives? | எந்த உறவினர்கள்? | කුමන ඥාතීන්ද? | أي الأقارب؟ |
| `class1` | Through a daughter | மகள் வழியாக | දියණියක් හරහා | من جهة البنات |
| `class2` | Grandparents | பாட்டன் பாட்டி | සීයා සහ ආච්චි | الأجداد والجدات |
| `class3` | Children of siblings | சகோதர சகோதரிகளின் பிள்ளைகள் | සහෝදර සහෝදරියන්ගේ දරුවන් | أولاد الإخوة والأخوات |
| `class4` | Uncles, aunts and cousins | மாமா, மாமி, சித்தி, அவர்களின் பிள்ளைகள் | මාමා, නැන්දා, පුංචි අම්මා සහ ඔවුන්ගේ දරුවන් | الأخوال والخالات والعمات وأولادهم |
| `tie` | Sibling tie | சகோதர உறவின் வகை | සහෝදර සබඳතාව | نوع الأخوّة |
| `tieHint` | The tie between the two siblings on this path. | இவ்வழியிலுள்ள இரு உடன்பிறப்புகளுக்கு இடையிலான உறவு. | මෙම මාර්ගයේ සිටින සහෝදරයන් දෙදෙනා අතර සබඳතාව. | صلة الأخوّة بين الشقيقين في هذه السلسلة. |
| `branch` | Family branch | குடும்பக் கிளை | පවුල් ශාඛාව | فرع العائلة |
| `branchHint` | Use the same number for children of the same parent. | ஒரே பெற்றோரின் பிள்ளைகளுக்கு ஒரே எண்ணைப் பயன்படுத்துங்கள். | එකම මව හෝ පියාගේ දරුවන් සඳහා එකම අංකය භාවිත කරන්න. | استخدم الرقم نفسه لأولاد الأصل الواحد. |

## relatives (21)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `remove` | Remove | நீக்கு | ඉවත් කරන්න | حذف |
| `more` | Religion, marriage, killing, competence | மார்க்கம், திருமணம், கொலை, சட்டத் தகுதி | ආගම, විවාහය, ඝාතනය, නීතිමය හැකියාව | الدين والنكاح والقتل والأهلية |
| `nickname` | Name (optional) | பெயர் (விரும்பினால்) | නම (අත්‍යවශ්‍ය නොවේ) | الاسم (اختياري) |
| `religion` | Religion | மார்க்கம் | ආගම | الدين |
| `muslim` | Muslim | முஸ்லிம் | මුස්ලිම් | مسلم |
| `nonMuslim` | Non-Muslim | முஸ்லிம் அல்லாதவர் | මුස්ලිම් නොවන | غير مسلم |
| `survived` | Alive when the deceased died? | மரணித்தவர் இறக்கும்போது உயிருடன் இருந்தாரா? | මියගිය අය මරණයට පත්වන විට ජීවත්ව සිටියාද? | هل كان حيًا عند موت المورِّث؟ |
| `yes` | Yes | ஆம் | ඔව් | نعم |
| `no` | No | இல்லை | නැත | لا |
| `nikah` | Marriage (nikah) | திருமணம் (நிக்காஹ்) | විවාහය (නිකාහ්) | عقد النكاح |
| `valid` | Valid | செல்லும் | වලංගුයි | صحيح |
| `void` | Void | செல்லாது | අවලංගුයි | باطل |
| `killing` | Did this person kill the deceased? | இவர் மரணித்தவரைக் கொன்றாரா? | මෙම පුද්ගලයා මියගිය අයව ඝාතනය කළාද? | هل قتل هذا الشخص المورِّث؟ |
| `killingNone` | No | இல்லை | නැත | لا |
| `killingHint.hanafi` | Hanafi: intentional, quasi-intentional and accidental killing bar inheritance. | ஹனஃபீ: வேண்டுமென்றே, அரை-வேண்டுமென்றே, தவறுதலாகச் செய்த கொலைகள் வாரிசுரிமையைத் தடுக்கும். | හනෆී: හිතාමතා, අර්ධ-හිතාමතා සහ අත්වැරැද්දකින් කළ ඝාතනය උරුමය වළක්වයි. | الحنفي: يمنع من الإرث القتل العمد وشبه العمد والخطأ. |
| `killingHint.maliki` | Maliki: only intentional killing bars inheritance. | மாலிகீ: வேண்டுமென்றே செய்த கொலை மட்டுமே வாரிசுரிமையைத் தடுக்கும். | මාලිකී: හිතාමතා කළ ඝාතනය පමණක් උරුමය වළක්වයි. | المالكي: لا يمنع من الإرث إلا القتل العمد. |
| `killingHint.shafii` | Shafi‘i: every killer is barred. | ஷாஃபிஈ: கொலை செய்த எவரும் வாரிசாக முடியாது. | ෂාෆිඊ: ඝාතනය කළ කිසිවෙකුට උරුමය නොලැබේ. | الشافعي: كل قاتل ممنوع من الإرث. |
| `killingHint.hanbali` | Hanbali: every killer is barred, except in a justified killing. | ஹன்பலீ: நியாயமான கொலையைத் தவிர, கொலை செய்த எவரும் வாரிசாக முடியாது. | හන්බලී: සාධාරණ ඝාතනයක් හැර, ඝාතනය කළ කිසිවෙකුට උරුමය නොලැබේ. | الحنبلي: كل قاتل ممنوع من الإرث إلا القتل بحق. |
| `competent` | Adult and of sound mind? | வயதுக்கு வந்தவரும் புத்தி சுவாதீனமுள்ளவருமா? | වැඩිහිටි සහ සිහිබුද්ධියෙන් යුතු අයෙක්ද? | هل هو بالغ عاقل؟ |
| `competentHelp` | This does not change the share. A minor or legally incompetent heir cannot consent to a bequest. | இது பங்கை மாற்றாது. சிறுவரோ சட்டத் தகுதியற்ற வாரிசோ வஸிய்யத்துக்குச் சம்மதிக்க முடியாது. | මෙය කොටස වෙනස් නොකරයි. බාලවයස්කරුවෙකුට හෝ නීතිමය හැකියාව නැති උරුමකරුවෙකුට වසිය්‍යාවකට කැමැත්ත දිය නොහැක. | لا يغيّر هذا النصيب. لا تصح إجازة الوصية من الصغير أو فاقد الأهلية. |
| `halfUncle` | He has the same father as the deceased’s father. The father’s maternal half-brother is a distant relative. | இவருக்கும் மரணித்தவரின் தந்தைக்கும் ஒரே தந்தை. தந்தையின் தாய் வழிச் சகோதரர் தூரத்து உறவினர் ஆவார். | ඔහුට සහ මියගිය අයගේ පියාට සිටින්නේ එකම පියාය. පියාගේ, මව පමණක් එක සහෝදරයා දුර ඥාතියෙකි. | هو أخو والد المتوفى من الأب. أما أخو الأب من الأم فمن ذوي الأرحام. |

## lineage (7)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `title` | Family path to this grandmother | இந்தப் பாட்டி வரையான குடும்ப வழி | මෙම ආච්චිට ඇති පවුල් මාර්ගය | سلسلة النسب إلى هذه الجدة |
| `deceased` | Deceased | மரணித்தவர் | මියගිය අය | المتوفى |
| `father` | Father | தந்தை | පියා | الأب |
| `mother` | Mother | தாய் | මව | الأم |
| `fatherLinks` | Fathers in the path | வழியிலுள்ள தந்தையர் | මාර්ගයේ පියවරුන් | الآباء في السلسلة |
| `motherLinks` | Mothers in the path | வழியிலுள்ள தாய்மார் | මාර්ගයේ මව්වරුන් | الأمهات في السلسلة |
| `mixed` | The mother’s father’s mother is a distant relative. Add her there. | தாயின் தந்தையின் தாய் தூரத்து உறவினர். அவரை அங்கே சேர்க்கவும். | මවගේ පියාගේ මව දුර ඥාතියෙකි. ඇයව එහි එක් කරන්න. | أم أبي الأم من ذوي الأرحام. أضفها هناك. |

## killingTypes (6)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `intentional_unjustified` | Yes: intentional, unjustified | ஆம்: வேண்டுமென்றே, நியாயமின்றி | ඔව්: හිතාමතා, අසාධාරණ | نعم: عمدًا بغير حق |
| `quasi_intentional` | Yes: quasi-intentional | ஆம்: அரை-வேண்டுமென்றே | ඔව්: අර්ධ-හිතාමතා | نعم: شبه عمد |
| `accidental` | Yes: accidental | ஆம்: தவறுதலாக | ඔව්: අත්වැරැද්දකින් | نعم: خطأ |
| `indirect` | Yes: indirect cause | ஆம்: மறைமுகக் காரணம் | ඔව්: වක්‍ර හේතුවක් | نعم: بالتسبب |
| `justified` | Yes: justified (for example lawful) | ஆம்: நியாயமானது (உ-ம்: சட்டப்படி) | ඔව්: සාධාරණ (උදා. නීත්‍යනුකූල) | نعم: بحق (كالقصاص) |
| `minor_or_insane` | Yes: by a minor or insane person | ஆம்: சிறுவர் அல்லது புத்தி சுவாதீனமற்றவர் | ඔව්: බාලවයස්කරුවෙකු හෝ සිහිබුද්ධිය නැති අයෙකු විසින් | نعم: من صغير أو مجنون |

## estate (21)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `priorityTitle` | Payment order | செலுத்தும் வரிசை | ගෙවීමේ අනුපිළිවෙළ | ترتيب السداد |
| `priority.hanafi` | Hanafi: secured debt, funeral, debts to people, then bequests. Debts to Allah lapse unless they were left as a bequest. | ஹனஃபீ: ஈட்டுக் கடன், ஜனாஸா, மனிதர்களுக்கான கடன், பின்னர் வஸிய்யத். வஸிய்யத் செய்யப்படாவிட்டால் அல்லாஹ்வுக்கான கடன்கள் நீங்கிவிடும். | හනෆී: ඇප සහිත ණය, අවමංගල්‍යය, මිනිසුන්ට ඇති ණය, පසුව වසිය්‍යා. අල්ලාහ්ට ඇති ණය වසිය්‍යාවකින් පවසා නැත්නම් අහෝසි වේ. | الحنفي: الدين المتعلق بالعين، ثم التجهيز، ثم ديون العباد، ثم الوصايا. وتسقط ديون الله إلا إذا أوصى بها. |
| `priority.maliki` | Maliki: secured debt, funeral, debts to people, debts to Allah, then bequests. | மாலிகீ: ஈட்டுக் கடன், ஜனாஸா, மனிதர்களுக்கான கடன், அல்லாஹ்வுக்கான கடன், பின்னர் வஸிய்யத். | මාලිකී: ඇප සහිත ණය, අවමංගල්‍යය, මිනිසුන්ට ඇති ණය, අල්ලාහ්ට ඇති ණය, පසුව වසිය්‍යා. | المالكي: الدين المتعلق بالعين، ثم التجهيز، ثم ديون العباد، ثم ديون الله، ثم الوصايا. |
| `priority.shafii` | Shafi‘i: secured debt, funeral, debts to Allah, debts to people, then bequests. | ஷாஃபிஈ: ஈட்டுக் கடன், ஜனாஸா, அல்லாஹ்வுக்கான கடன், மனிதர்களுக்கான கடன், பின்னர் வஸிய்யத். | ෂාෆිඊ: ඇප සහිත ණය, අවමංගල්‍යය, අල්ලාහ්ට ඇති ණය, මිනිසුන්ට ඇති ණය, පසුව වසිය්‍යා. | الشافعي: الدين المتعلق بالعين، ثم التجهيز، ثم ديون الله، ثم ديون العباد، ثم الوصايا. |
| `priority.hanbali` | Hanbali: funeral, secured debt, debts to Allah and to people (in proportion if money is short), then bequests. | ஹன்பலீ: ஜனாஸா, ஈட்டுக் கடன், அல்லாஹ்வுக்கும் மனிதர்களுக்கும் உள்ள கடன்கள் (பணம் போதாவிட்டால் விகிதப்படி), பின்னர் வஸிய்யத். | හන්බලී: අවමංගල්‍යය, ඇප සහිත ණය, අල්ලාහ්ට සහ මිනිසුන්ට ඇති ණය (මුදල් මදි නම් සමානුපාතිකව), පසුව වසිය්‍යා. | الحنبلي: التجهيز، ثم الدين المتعلق بالعين، ثم ديون الله والعباد (بالتناسب إن ضاق المال)، ثم الوصايا. |
| `bequeathed` | The deceased asked in a will for the debts to Allah to be paid | அல்லாஹ்வுக்கான கடன்களைச் செலுத்துமாறு மரணித்தவர் வஸிய்யத் செய்திருந்தார் | අල්ලාහ්ට ඇති ණය ගෙවන ලෙස මියගිය අය වසිය්‍යාවකින් ඉල්ලා සිටියේය | أوصى المتوفى بأداء ديون الله |
| `bequeathedHelp` | In Hanafi these debts are then paid from the 1/3 for bequests. Without a will they lapse. | ஹனஃபீ மத்ஹபில் அப்போது இக்கடன்கள் வஸிய்யத்துக்கான 1/3 இலிருந்து செலுத்தப்படும். வஸிய்யத் இல்லாவிட்டால் அவை நீங்கிவிடும். | එවිට හනෆී මද්හබයේ මෙම ණය ගෙවන්නේ වසිය්‍යා සඳහා වූ 1/3 නි. වසිය්‍යාවක් නැත්නම් ඒවා අහෝසි වේ. | فتؤدى عند الحنفية من ثلث الوصايا. وإن لم يوصِ بها سقطت. |
| `bequestsHint` | Up to 1/3 of what remains after debts, to people who do not inherit. | கடன்களுக்குப் பின் எஞ்சியதில் 1/3 வரை, வாரிசு அல்லாதவர்களுக்கு. | ණයවලින් පසු ඉතිරියෙන් 1/3 දක්වා, උරුමය නොලබන අයට. | حتى 1/3 مما يبقى بعد الديون، لمن لا يرث. |
| `bequestsHelp` | More than 1/3, or a gift to an heir, needs the heirs’ consent after the death. | 1/3 க்கு மேல் கொடுக்கவோ வாரிசுக்குக் கொடுக்கவோ மரணத்தின் பின் வாரிசுகளின் சம்மதம் தேவை. | 1/3 ට වැඩියෙන් දීමට හෝ උරුමකරුවෙකුට දීමට මරණයෙන් පසු උරුමකරුවන්ගේ කැමැත්ත අවශ්‍යයි. | ما زاد على 1/3 أو كان لوارث يحتاج إلى إجازة الورثة بعد الموت. |
| `consentHelp` | Consent counts only from legally competent heirs. If only some consent, or if the Baitul Mal has a share, each consenting heir gives up only their own part; the others and the Baitul Mal keep their full share. | சட்டத் தகுதியுள்ள வாரிசுகளின் சம்மதம் மட்டுமே கணக்கில் கொள்ளப்படும். சிலர் மட்டும் சம்மதித்தால், அல்லது பைத்துல் மாலுக்குப் பங்கு இருந்தால், சம்மதித்த ஒவ்வொருவரும் தமது பகுதியை மட்டுமே விட்டுக்கொடுப்பர்; மற்றவர்களும் பைத்துல் மாலும் தமது முழுப் பங்கைப் பெறுவர். | නීතිමය හැකියාව ඇති උරුමකරුවන්ගේ කැමැත්ත පමණක් සලකා බැලේ. සමහරු පමණක් කැමති වුවහොත්, හෝ බයිතුල් මාල් සතුව කොටසක් ඇත්නම්, කැමති වූ එක් එක් අය අත්හරින්නේ තම කොටස පමණි; අනෙක් අයට සහ බයිතුල් මාල් වෙත ඔවුන්ගේ සම්පූර්ණ කොටස ලැබේ. | لا تُعتبر الإجازة إلا من وارث كامل الأهلية. وإذا أجاز بعضهم فقط أو كان لبيت المال نصيب، فكل مجيز يتنازل عن حصته وحده، ويأخذ الباقون وبيت المال نصيبهم كاملًا. |
| `addBequest` | Add bequest | வஸிய்யத் சேர் | වසිය්‍යාවක් එක් කරන්න | إضافة وصية |
| `amount` | Amount | தொகை | මුදල | المبلغ |
| `beneficiary` | Who receives it | பெறுபவர் | ලබන්නේ කවුද | الموصى له |
| `toNonHeir` | Person or cause not listed | பட்டியலில் இல்லாத நபர் அல்லது நோக்கம் | ලැයිස්තුවේ නැති පුද්ගලයෙක් හෝ කාර්යයක් | شخص أو جهة غير مذكورة |
| `toRelative` | A listed relative | பட்டியலில் உள்ள உறவினர் | ලැයිස්තුවේ ඇති ඥාතියෙක් | قريب مذكور |
| `label` | Name or description | பெயர் அல்லது விளக்கம் | නම හෝ විස්තරය | الاسم أو الوصف |
| `pickRelative` | Choose a relative | உறவினரைத் தெரிவு செய்க | ඥාතියෙක් තෝරන්න | اختر قريبًا |
| `consent` | Heirs who consented after the death | மரணத்தின் பின் சம்மதித்த வாரிசுகள் | මරණයෙන් පසු කැමැත්ත දුන් උරුමකරුවන් | الورثة الذين أجازوا بعد الموت |
| `cannotConsent` | cannot consent | சம்மதிக்க முடியாது | කැමැත්ත දිය නොහැක | لا تصح إجازته |
| `inheritsTag` | inherits | வாரிசு பெறுகிறார் | උරුමය ලබයි | يرث |
| `bequestNumber` | Bequest {1}: {2} | வஸிய்யத் {1}: {2} | වසිය්‍යා {1}: {2} | الوصية {1}: {2} |

## deductionKinds (4)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `secured_debt` | Secured debt | ஈட்டுக் கடன் | ඇප සහිත ණය | دين متعلق بالعين |
| `funeral` | Funeral | ஜனாஸா | අවමංගල්‍යය | التجهيز |
| `human_debt` | Debt to people | மனிதர்களுக்கான கடன் | මිනිසුන්ට ඇති ණය | دين للعباد |
| `allah_debt` | Debt to Allah (such as zakat) | அல்லாஹ்வுக்கான கடன் (உ-ம்: ஸகாத்) | අල්ලාහ්ට ඇති ණය (උදා. සකාත්) | دين لله (كالزكاة) |

## moneyErrors (5)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `required` | Enter an amount. | தொகையை உள்ளிடுங்கள். | මුදලක් ඇතුළත් කරන්න. | أدخل المبلغ. |
| `invalid` | Use digits only, such as 1500 or 1,500.50. | இலக்கங்களை மட்டும் பயன்படுத்துங்கள், உ-ம்: 1500 அல்லது 1,500.50. | ඉලක්කම් පමණක් භාවිත කරන්න, උදා. 1500 හෝ 1,500.50. | استخدم الأرقام فقط، مثل 1500 أو 1,500.50. |
| `noDecimals` | This currency is set to no decimal places. | இந்த நாணயத்துக்குத் தசம இடங்கள் இல்லை. | මෙම මුදල් වර්ගයට දශම ස්ථාන නැත. | هذه العملة مضبوطة بلا منازل عشرية. |
| `tooManyDecimals` | Too many decimal places for this currency. | இந்த நாணயத்துக்குத் தசம இடங்கள் அதிகம். | මෙම මුදල් වර්ගයට දශම ස්ථාන වැඩියි. | المنازل العشرية أكثر من المسموح لهذه العملة. |
| `tooLong` | The amount is too long. | தொகை மிக நீளமானது. | මුදල ඉතා දිගයි. | المبلغ طويل جدًا. |

## problems (7)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `title` | Fix these before calculating | கணக்கிடும் முன் இவற்றைச் சரிசெய்யுங்கள் | ගණනය කිරීමට පෙර මේවා නිවැරදි කරන්න | صحّح ما يلي قبل الحساب |
| `gross` | Total assets: {1} | மொத்தச் சொத்து: {1} | මුළු වත්කම්: {1} | مجموع المال: {1} |
| `asset` | Asset {1}: {2} | சொத்து {1}: {2} | වත්කම {1}: {2} | المال {1}: {2} |
| `deduction` | Deduction {1}: {2} | கழிவு {1}: {2} | අඩු කිරීම {1}: {2} | الخصم {1}: {2} |
| `bequest` | Bequest {1}: {2} | வஸிய்யத் {1}: {2} | වසිය්‍යා {1}: {2} | الوصية {1}: {2} |
| `needLabel` | Enter a name or description. | பெயர் அல்லது விளக்கத்தை உள்ளிடுங்கள். | නමක් හෝ විස්තරයක් ඇතුළත් කරන්න. | أدخل اسمًا أو وصفًا. |
| `needRelative` | Choose a relative. | உறவினரைத் தெரிவு செய்யுங்கள். | ඥාතියෙක් තෝරන්න. | اختر قريبًا. |

## results (11)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `net` | Net to distribute among heirs | வாரிசுகளுக்குப் பங்கிடும் நிகரத் தொகை | උරුමකරුවන් අතර බෙදීමට ඇති ශුද්ධ මුදල | صافي ما يقسم على الورثة |
| `finalBase` | Final base | இறுதி அடிப்படை | අවසාන පදනම | أصل المسألة النهائي |
| `baitulMal` | Baitul Mal | பைத்துல் மால் | බයිතුල් මාල් | بيت المال |
| `blockedBy` | Blocked by {1} | ஹஜ்ப்: {1} காரணமாகத் தடுக்கப்பட்டார் | හජ්බ්: {1} නිසා අවහිර විය | الحاجب: {1} |
| `paid` | Paid | செலுத்தியது | ගෙවූ | المدفوع |
| `lapsed` | Lapsed | நீங்கியது | අහෝසි විය | سقط |
| `item` | Item | விடயம் | අයිතමය | البند |
| `consentLine` | Share before consent {1}, given up {2} | சம்மதத்துக்கு முன் பங்கு {1}, விட்டுக்கொடுத்தது {2} | කැමැත්තට පෙර කොටස {1}, අත්හළ මුදල {2} | النصيب قبل الإجازة {1}، والمتنازل عنه {2} |
| `receivedLine` | Received by bequest {1}, total {2} | வஸிய்யத் மூலம் பெற்றது {1}, மொத்தம் {2} | වසිය්‍යාවෙන් ලැබුණු {1}, එකතුව {2} | المأخوذ بالوصية {1}، والمجموع {2} |
| `trace` | Step-by-step calculation | படிப்படியான கணக்கீடு | පියවරෙන් පියවර ගණනය | خطوات الحساب |
| `engineFault` | The calculator stopped on an internal check, so no result is shown. | உள்ளகச் சோதனையில் கணிப்பான் நின்றதால் முடிவு காட்டப்படவில்லை. | අභ්‍යන්තර පරීක්ෂාවකදී ගණකය නතර වූ බැවින් ප්‍රතිඵලයක් නොපෙන්වයි. | توقفت الحاسبة عند فحص داخلي، فلا تُعرض نتيجة. |

## unsupported (2)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `title` | No result for this case | இந்த வழக்குக்கு முடிவு இல்லை | මෙම අවස්ථාවට ප්‍රතිඵලයක් නැත | لا نتيجة لهذه المسألة |
| `body` | The calculator does not guess. Please take this case to a qualified scholar. | கணிப்பான் ஊகிக்காது. இந்த வழக்கைத் தகுதியான அறிஞரிடம் கொண்டு செல்லுங்கள். | ගණකය අනුමාන නොකරයි. කරුණාකර මෙම අවස්ථාව සුදුසුකම් ලත් විද්වතෙකු වෙත ගෙන යන්න. | الحاسبة لا تخمّن. اعرض هذه المسألة على عالم مؤهل. |

## invalid (1)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `title` | Some of the input is not valid | உள்ளிட்டவற்றில் சில செல்லாதவை | ඇතුළත් කළ සමහර දේ වලංගු නොවේ | بعض المدخلات غير صحيحة |

## madhhab (4)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `hanafi` | Hanafi | ஹனஃபீ | හනෆී | الحنفي |
| `maliki` | Maliki | மாலிகீ | මාලිකී | المالكي |
| `shafii` | Shafi‘i | ஷாஃபிஈ | ෂාෆිඊ | الشافعي |
| `hanbali` | Hanbali | ஹன்பலீ | හන්බලී | الحنبلي |

## status (5)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `inherits` | Inherits | பெறுகிறார் | උරුමය ලබයි | وارث |
| `no_residue` | Nothing left | மீதி இல்லை | ඉතිරියක් නැත | لم يبق له شيء |
| `blocked` | Blocked | தடுக்கப்பட்டார் | අවහිර විය | محجوب |
| `disqualified` | Disqualified | தகுதியிழந்தார் | නුසුදුසු විය | ممنوع من الإرث |
| `non_heir` | Not an heir | வாரிசு அல்ல | උරුමකරු නොවේ | غير وارث |

## basis (1)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `special_case` | Special case | சிறப்பு வழக்கு | විශේෂ අවස්ථාව | مسألة خاصة |

## specialCase (7)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `umariyyah` | Umariyyah | உமரிய்யா | උමරිය්‍යා | العمرية |
| `mushtarakah` | Mushtarakah | முஷ்தரகா | මුෂ්තරකා | المشتركة |
| `akdariyyah` | Akdariyyah | அக்தரிய்யா | අක්දරිය්‍යා | الأكدرية |
| `jadd_ikhwah` | Grandfather with siblings | சகோதரர்களுடன் பாட்டனார் | සහෝදරයන් සමඟ සීයා | الجد مع الإخوة |
| `malikiyya` | Malikiyyah | மாலிகிய்யா | මාලිකිය්‍යා | المالكية |
| `shibh_malikiyya` | Shibh al-Malikiyyah | ஷிப்ஹுல் மாலிகிய்யா | ෂිබ්හුල් මාලිකිය්‍යා | شبه المالكية |
| `dhawul_arham` | Dhawul arham | தவில் அர்ஹாம் | දවිල් අර්හාම් | ذوو الأرحام |

## bequestStatus (7)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `paid` | Paid | செலுத்தப்பட்டது | ගෙවන ලදී | نُفّذت |
| `reduced_to_third` | Reduced to fit 1/3 | 1/3 க்குள் குறைக்கப்பட்டது | 1/3 ට ගැළපෙන සේ අඩු කරන ලදී | رُدّت إلى الثلث |
| `invalid_heir_bequest` | Invalid (to an heir, no consent) | செல்லாது (வாரிசுக்கு, சம்மதம் இல்லை) | අවලංගුයි (උරුමකරුවෙකුට, කැමැත්තක් නැත) | غير نافذة (لوارث بلا إجازة) |
| `consented_heir_bequest` | Paid with the heirs’ consent | வாரிசுகளின் சம்மதத்துடன் செலுத்தப்பட்டது | උරුමකරුවන්ගේ කැමැත්තෙන් ගෙවන ලදී | نُفّذت بإجازة الورثة |
| `partial_consent` | Paid in part: only some heirs consented | பகுதியளவு செலுத்தப்பட்டது: சில வாரிசுகள் மட்டுமே சம்மதித்தனர் | කොටසක් ගෙවන ලදී: සමහර උරුමකරුවන් පමණක් කැමති විය | نُفّذ بعضها: أجازها بعض الورثة فقط |
| `consented_share_only` | Paid only from the shares of the heirs who consented | சம்மதித்த வாரிசுகளின் பங்குகளிலிருந்து மட்டும் செலுத்தப்பட்டது | කැමති වූ උරුමකරුවන්ගේ කොටස්වලින් පමණක් ගෙවන ලදී | نُفّذت من أنصبة المجيزين فقط |
| `void_predeceased` | Void: the receiver died first | செல்லாது: பெறுபவர் முன்பே இறந்துவிட்டார் | අවලංගුයි: ලබන්නා කලින් මිය ගොස් ඇත | باطلة: مات الموصى له قبل الموصي |

## flags (14)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `SCHOLAR_REVIEW.name` | Ask a scholar | அறிஞரிடம் கேளுங்கள் | විද්වතෙකුගෙන් විමසන්න | استشر عالمًا |
| `SCHOLAR_REVIEW.help` | Scholars differ on this point, or it needs a scholar’s confirmation, before you act on the result. | இவ்விடயத்தில் அறிஞர்களிடையே கருத்து வேறுபாடு உண்டு, அல்லது செயற்படும் முன் அறிஞரின் உறுதிப்படுத்தல் தேவை. | මෙම කරුණ ගැන විද්වතුන් අතර මතභේද ඇත, නැතහොත් ක්‍රියා කිරීමට පෙර විද්වතෙකුගේ තහවුරු කිරීම අවශ්‍යයි. | في هذه المسألة خلاف بين العلماء أو تحتاج إلى تأكيد عالم قبل العمل بالنتيجة. |
| `INDIVISIBLE_DUST.name` | The smallest unit could not be split evenly | மிகச் சிறிய அலகைச் சமமாகப் பிரிக்க முடியவில்லை | කුඩාම ඒකකය සමානව බෙදිය නොහැකි විය | تعذر قسمة أصغر وحدة بالتساوي |
| `INDIVISIBLE_DUST.help` | One or more of the smallest currency units went to a particular person by a fixed order. | ஒன்று அல்லது சில மிகச் சிறிய நாணய அலகுகள் ஒரு நிலையான வரிசைப்படி குறிப்பிட்ட ஒருவருக்குச் சென்றன. | කුඩාම මුදල් ඒකක එකක් හෝ කිහිපයක් නියමිත අනුපිළිවෙළකට එක් පුද්ගලයෙකුට ලැබිණි. | ذهبت وحدة أو أكثر من أصغر وحدات العملة إلى شخص معين وفق ترتيب ثابت. |
| `INSOLVENT_ESTATE.name` | The estate cannot cover all debts and costs | அனைத்துக் கடன்களுக்கும் செலவுகளுக்கும் சொத்து போதாது | සියලු ණය සහ වියදම් ගෙවීමට දේපළ ප්‍රමාණවත් නොවේ | التركة لا تكفي لجميع الديون والتكاليف |
| `INSOLVENT_ESTATE.help` | Payments follow the order of the school until the money runs out. The heirs receive nothing. | பணம் தீரும் வரை மத்ஹபின் வரிசைப்படி செலுத்தப்படும். வாரிசுகளுக்கு எதுவும் கிடைக்காது. | මුදල් අවසන් වන තුරු මද්හබයේ අනුපිළිවෙළට ගෙවනු ලැබේ. උරුමකරුවන්ට කිසිවක් නොලැබේ. | يُسدد حسب ترتيب المذهب حتى ينفد المال، ولا يأخذ الورثة شيئًا. |
| `BEQUEST_REDUCED.name` | A bequest was reduced | ஒரு வஸிய்யத் குறைக்கப்பட்டது | වසිය්‍යාවක් අඩු කරන ලදී | أُنقصت وصية |
| `BEQUEST_REDUCED.help` | Without the heirs’ consent, bequests are limited to 1/3 of what is left after debts. | வாரிசுகளின் சம்மதம் இல்லாவிட்டால், கடன்களுக்குப் பின் எஞ்சியதில் 1/3 வரை மட்டுமே வஸிய்யத் செல்லும். | උරුමකරුවන්ගේ කැමැත්ත නොමැතිව වසිය්‍යා සීමා වන්නේ ණයවලින් පසු ඉතිරියෙන් 1/3 කටය. | لا تنفذ الوصايا بغير إجازة الورثة إلا في حدود 1/3 مما يبقى بعد الديون. |
| `BEQUEST_INVALID.name` | A bequest is not valid | ஒரு வஸிய்யத் செல்லாது | වසිය්‍යාවක් අවලංගුයි | وصية غير نافذة |
| `BEQUEST_INVALID.help` | A bequest to an heir needs the other heirs’ consent. A bequest to someone who died first is void. | வாரிசுக்கான வஸிய்யத்துக்கு மற்ற வாரிசுகளின் சம்மதம் தேவை. முன்பே இறந்தவருக்கான வஸிய்யத் செல்லாது. | උරුමකරුවෙකුට කරන වසිය්‍යාවකට අනෙක් උරුමකරුවන්ගේ කැමැත්ත අවශ්‍යයි. කලින් මියගිය අයෙකුට කළ වසිය්‍යාව අවලංගුයි. | الوصية لوارث تحتاج إلى إجازة بقية الورثة. والوصية لمن مات قبل الموصي باطلة. |
| `DISTANT_KIN.name` | Distant relatives may inherit before the Baitul Mal | பைத்துல் மாலுக்கு முன் தூரத்து உறவினர்கள் வாரிசாகலாம் | බයිතුල් මාල් වෙත පෙර දුර ඥාතීන්ට උරුමය ලැබිය හැක | قد يرث ذوو الأرحام قبل بيت المال |
| `DISTANT_KIN.help` | On the Heirs page, say whether there are any. If there are, add them; this result does not apply until then. | அவர்கள் உள்ளனரா என்பதை வாரிசுகள் பக்கத்தில் குறிப்பிடுங்கள். இருந்தால் சேர்க்கவும்; அதுவரை இம்முடிவு பொருந்தாது. | ඔවුන් සිටීදැයි උරුමකරුවන් පිටුවේ සඳහන් කරන්න. සිටී නම් එක් කරන්න; එතෙක් මෙම ප්‍රතිඵලය අදාළ නොවේ. | بيّن في صفحة الورثة هل يوجد أحد منهم. فإن وُجد فأضفه، ولا تنطبق هذه النتيجة قبل ذلك. |
| `DIYAH.name` | Blood money is separate | இரத்தப் பணம் (தியத்) தனியானது | ලේ වන්දිය (දියාහ්) වෙනම දෙයකි | الدية مستقلة |
| `DIYAH.help` | In Maliki such a person inherits from the estate but never from the blood money (diyah). | மாலிகீ மத்ஹபில் இத்தகையவர் சொத்தில் வாரிசாவார், ஆனால் இரத்தப் பணத்தில் ஒருபோதும் இல்லை. | මාලිකී මද්හබයේ එවැනි අයෙකුට දේපළෙන් උරුමය ලැබේ, නමුත් ලේ වන්දියෙන් කිසිදා නොලැබේ. | عند المالكية يرث هذا الشخص من المال ولا يرث من الدية أبدًا. |

## rules (36)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `WASF.QATL` | Disqualified: killing | தகுதியிழப்பு: கொலை | නුසුදුසු විය: ඝාතනය | مانع: القتل |
| `WASF.QATL_ALLOWED` | Killing that does not bar | வாரிசுரிமையைத் தடுக்காத கொலை | උරුමය නොවළක්වන ඝාතනය | قتل لا يمنع من الإرث |
| `WASF.DIN` | Disqualified: different religion | தகுதியிழப்பு: வேறு மார்க்கம் | නුසුදුසු විය: වෙනස් ආගමක් | مانع: اختلاف الدين |
| `SIBLINGS.COUNT` | Siblings counted before blocking | தடுப்புக்கு முன் சகோதரர்கள் எண்ணப்பட்டனர் | අවහිර කිරීමට පෙර සහෝදරයන් ගණන් කිරීම | عدّ الإخوة قبل الحجب |
| `GRANDMOTHER.LINE` | A line of grandmothers that does not inherit | வாரிசாகாத பாட்டி வரிசை | උරුමය නොලබන ආච්චි පෙළක් | جهة جدات لا ترث |
| `ASL.NISBAH` | Base of the case (asl al-mas’alah) | வழக்கின் அடிப்படை எண் (அஸ்லுல் மஸ்அலா) | ගැටලුවේ මූලික සංඛ්‍යාව (අස්ලුල් මස්අලා) | أصل المسألة |
| `AWL` | Awl: the shares exceed the whole | அவ்ல்: பங்குகள் முழுமையை மீறுகின்றன | අව්ල්: කොටස් සම්පූර්ණය ඉක්මවයි | العول: الفروض تزيد على الأصل |
| `RADD` | Radd: the surplus is returned | ரத்: மிகுதி திருப்பப்பட்டது | රද්ද්: අතිරික්තය ආපසු දීම | الرد: رد الفاضل |
| `BAITUL_MAL` | Surplus to the Baitul Mal | மிகுதி பைத்துல் மாலுக்கு | අතිරික්තය බයිතුල් මාල් වෙත | الفاضل لبيت المال |
| `ASABAH` | Remainder (asabah) | மீதி (அஸபா) | ශේෂය (අසබා) | التعصيب |
| `AKH_MUBARAK` | Al-Akh al-Mubarak (the blessed brother) | அல்-அக் அல்-முபாரக் (பாக்கியமான சகோதரர்) | අල් අඛ් අල් මුබාරක් (භාග්‍යවත් සහෝදරයා) | الأخ المبارك |
| `AKH_MASHUM` | Al-Akh al-Mash’um (the unlucky brother) | அல்-அக் அல்-மஷ்ஊம் (துர்ப்பாக்கிய சகோதரர்) | අල් අඛ් අල් මශ්ඌම් (අවාසනාවන්ත සහෝදරයා) | الأخ المشؤوم |
| `AKDARIYYAH` | Akdariyyah | அக்தரிய்யா | අක්දරිය්‍යා | المسألة الأكدرية |
| `TASHIH` | Tashih: whole parts for each person | தஸ்ஹீஹ்: ஒவ்வொருவருக்கும் முழு அலகுகள் | තස්හීහ්: සෑම කෙනෙකුටම පූර්ණ කොටස් | التصحيح: سهام صحيحة لكل شخص |
| `WASIYYAH.CONSENT` | Bequest: the heirs consented | வஸிய்யத்: வாரிசுகள் சம்மதித்தனர் | වසිය්‍යා: උරුමකරුවන් කැමති විය | الوصية: أجازها الورثة |
| `WASIYYAH.TO_HEIR` | Bequest to an heir | வாரிசுக்கான வஸிய்யத் | උරුමකරුවෙකුට වසිය්‍යා | وصية لوارث |
| `WASIYYAH.VOID` | Bequest that is void | செல்லாத வஸிய்யத் | අවලංගු වසිය්‍යාවක් | وصية باطلة |
| `WASIYYAH.CAP` | Bequest limited to 1/3 | வஸிய்யத் 1/3 ஆக வரையறுக்கப்பட்டது | වසිය්‍යා 1/3 ට සීමා කරන ලදී | رد الوصية إلى الثلث |
| `WASIYYAH.EXCESS_CONSENT` | Bequest above 1/3: every heir consented | 1/3 க்கு மேற்பட்ட வஸிய்யத்: அனைத்து வாரிசுகளும் சம்மதித்தனர் | 1/3 ට වැඩි වසිය්‍යා: සියලු උරුමකරුවන් කැමති විය | وصية بأكثر من 1/3: أجازها كل الورثة |
| `WASIYYAH.PARTIAL_CONSENT` | Bequest: only some heirs consented | வஸிய்யத்: சில வாரிசுகள் மட்டுமே சம்மதித்தனர் | වසිය්‍යා: සමහර උරුමකරුවන් පමණක් කැමති විය | الوصية: أجازها بعض الورثة فقط |
| `WASIYYAH.OWN_SHARES` | Bequest: paid from the consenting heirs’ own shares | வஸிய்யத்: சம்மதித்த வாரிசுகளின் சொந்தப் பங்குகளிலிருந்து | වසිය්‍යා: කැමති වූ උරුමකරුවන්ගේම කොටස්වලින් ගෙවන ලදී | الوصية: من أنصبة المجيزين أنفسهم |
| `WASIYYAH.CONSENT_IGNORED` | Consent not counted | கணக்கில் கொள்ளப்படாத சம்மதம் | සලකා නොබැලූ කැමැත්ත | إجازة غير معتبرة |
| `WASIYYAH.CAP_LIFTED` | No heirs: the 1/3 limit does not apply | வாரிசுகள் இல்லை: 1/3 வரம்பு பொருந்தாது | උරුමකරුවන් නැත: 1/3 සීමාව අදාළ නොවේ | لا ورثة: لا ينطبق حد 1/3 |
| `DEDUCT.LAPSED` | Debt to Allah that lapses | நீங்கிவிடும் அல்லாஹ்வுக்கான கடன் | අහෝසි වන, අල්ලාහ්ට ඇති ණය | دين لله يسقط بالموت |
| `DEDUCT.BEQUEATHED` | Debt to Allah left as a bequest | வஸிய்யத் செய்யப்பட்ட அல்லாஹ்வுக்கான கடன் | වසිය්‍යාවකින් පැවසූ, අල්ලාහ්ට ඇති ණය | دين لله موصى به |
| `JADD.MUADDAH` | Al-Mu‘addah: paternal siblings are counted too | அல்-முஆத்தா: தந்தை வழிச் சகோதரர்களும் எண்ணப்படுகின்றனர் | අල් මුආද්දා: පියා පමණක් එක සහෝදරයන් ද ගණන් ගනී | المعادّة: يُعد الإخوة لأب على الجد |
| `JADD.MUQASAMA` | Grandfather: sharing with the siblings (muqasamah) is best | பாட்டனார்: சகோதரர்களுடன் பகிர்வதே (முகாஸமா) சிறந்தது | සීයා: සහෝදරයන් සමඟ බෙදා ගැනීම (මුකාසමා) හොඳම වේ | الجد: المقاسمة أحظ له |
| `JADD.THIRD` | Grandfather: 1/3 of the estate is best | பாட்டனார்: சொத்தின் 1/3 சிறந்தது | සීයා: දේපළෙන් 1/3 හොඳම වේ | الجد: ثلث المال أحظ له |
| `JADD.THIRD_RESIDUE` | Grandfather: 1/3 of the remainder is best | பாட்டனார்: மீதியின் 1/3 சிறந்தது | සීයා: ඉතිරියෙන් 1/3 හොඳම වේ | الجد: ثلث الباقي أحظ له |
| `JADD.SIXTH` | Grandfather: 1/6 of the estate is best | பாட்டனார்: சொத்தின் 1/6 சிறந்தது | සීයා: දේපළෙන් 1/6 හොඳම වේ | الجد: سدس المال أحظ له |
| `JADD.TIE` | Grandfather: two or more options are equal | பாட்டனார்: இரண்டு அல்லது அதற்கு மேற்பட்ட தெரிவுகள் சமம் | සීයා: විකල්ප දෙකක් හෝ වැඩි ගණනක් සමාන වේ | الجد: استوى خياران أو أكثر |
| `JADD.FLOOR` | Grandfather: at least 1/6 of the estate | பாட்டனார்: குறைந்தபட்சம் சொத்தின் 1/6 | සීයා: අවම වශයෙන් දේපළෙන් 1/6 | الجد: لا ينقص عن سدس المال |
| `JADD.FULL_SISTERS` | Full sisters come before the paternal siblings | தந்தை வழிச் சகோதரர்களுக்கு முன் உடன்பிறந்த சகோதரிகள் | පියා පමණක් එක සහෝදරයන්ට පෙර එකම මව්පිය සහෝදරියන් | الشقائق قبل الإخوة لأب |
| `JADD.MALIKIYYA` | Malikiyyah: the grandfather takes the rest | மாலிகிய்யா: எஞ்சியதைப் பாட்டனார் பெறுகிறார் | මාලිකිය්‍යා: ඉතිරිය සීයා ගනී | المالكية: يأخذ الجد الباقي |
| `DISTANT_KIN.EXCLUDED` | Distant relative excluded by a closer heir | நெருங்கிய வாரிசால் விலக்கப்பட்ட தூரத்து உறவினர் | සමීප උරුමකරුවෙකු නිසා බැහැර වූ දුර ඥාතියා | من ذوي الأرحام وقد حجبه وارث أقرب |
| `DISTANT_KIN.TREASURY` | Distant relatives and the Baitul Mal | தூரத்து உறவினர்களும் பைத்துல் மாலும் | දුර ඥාතීන් සහ බයිතුල් මාල් | ذوو الأرحام وبيت المال |

## rulePrefixes (5)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `DEDUCT.` | Payment before the heirs | வாரிசுகளுக்கு முன் செலுத்துவது | උරුමකරුවන්ට පෙර ගෙවීම | ما يُدفع قبل الإرث |
| `HIRMAN.` | Blocking (hajb) | தடுப்பு (ஹஜ்ப்) | අවහිර කිරීම (හජ්බ්) | الحجب |
| `FARD.` | Fixed share (fard) | நிர்ணயப் பங்கு (ஃபர்ள்) | නියමිත කොටස (ෆර්ද්) | الفرض |
| `TASHIH.` | Tashih: comparing the numbers | தஸ்ஹீஹ்: எண்களை ஒப்பிடுதல் | තස්හීහ්: සංඛ්‍යා සැසඳීම | التصحيح: النظر بين الأعداد |
| `KIN.` | Distant relatives (dhawul arham) | தூரத்து உறவினர்கள் (தவில் அர்ஹாம்) | දුර ඥාතීන් (දවිල් අර්හාම්) | توريث ذوي الأرحام |

## relations (31)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `husband` | Husband | கணவர் | සැමියා | الزوج |
| `wife` | Wife | மனைவி | බිරිඳ | الزوجة |
| `father` | Father | தந்தை | පියා | الأب |
| `mother` | Mother | தாய் | මව | الأم |
| `son` | Son | மகன் | පුතා | الابن |
| `daughter` | Daughter | மகள் | දියණිය | البنت |
| `sons_son` | Son’s son | மகனின் மகன் | පුතාගේ පුතා | ابن الابن |
| `sons_daughter` | Son’s daughter | மகனின் மகள் | පුතාගේ දියණිය | بنت الابن |
| `paternal_grandfather` | Father’s father | தந்தையின் தந்தை | පියාගේ පියා | الجد لأب |
| `maternal_grandmother` | Grandmother (mother’s side) | பாட்டி (தாய் வழி) | ආච්චි (මව පාර්ශවය) | الجدة لأم |
| `paternal_grandmother` | Grandmother (father’s side) | பாட்டி (தந்தை வழி) | ආච්චි (පියා පාර්ශවය) | الجدة لأب |
| `full_brother` | Full brother | உடன்பிறந்த சகோதரர் | එකම මව්පිය සහෝදරයා | الأخ الشقيق |
| `full_sister` | Full sister | உடன்பிறந்த சகோதரி | එකම මව්පිය සහෝදරිය | الأخت الشقيقة |
| `paternal_brother` | Paternal half-brother | தந்தை வழிச் சகோதரர் | පියා පමණක් එක සහෝදරයා | الأخ لأب |
| `paternal_sister` | Paternal half-sister | தந்தை வழிச் சகோதரி | පියා පමණක් එක සහෝදරිය | الأخت لأب |
| `maternal_brother` | Maternal half-brother | தாய் வழிச் சகோதரர் | මව පමණක් එක සහෝදරයා | الأخ لأم |
| `maternal_sister` | Maternal half-sister | தாய் வழிச் சகோதரி | මව පමණක් එක සහෝදරිය | الأخت لأم |
| `full_brothers_son` | Full brother’s son | உடன்பிறந்த சகோதரரின் மகன் | එකම මව්පිය සහෝදරයාගේ පුතා | ابن الأخ الشقيق |
| `paternal_brothers_son` | Paternal half-brother’s son | தந்தை வழிச் சகோதரரின் மகன் | පියා පමණක් එක සහෝදරයාගේ පුතා | ابن الأخ لأب |
| `full_uncle` | Full paternal uncle | தந்தையின் உடன்பிறந்த சகோதரர் | පියාගේ එකම මව්පිය සහෝදරයා | العم الشقيق |
| `paternal_uncle` | Paternal half-uncle | தந்தையின் தந்தை வழிச் சகோதரர் | පියාගේ, පියා පමණක් එක සහෝදරයා | العم لأب |
| `full_uncles_son` | Full uncle’s son | தந்தையின் உடன்பிறந்த சகோதரரின் மகன் | පියාගේ එකම මව්පිය සහෝදරයාගේ පුතා | ابن العم الشقيق |
| `paternal_uncles_son` | Half-uncle’s son | தந்தையின் தந்தை வழிச் சகோதரரின் மகன் | පියාගේ අර්ධ සහෝදරයාගේ පුතා | ابن العم لأب |
| `adopted_child` | Adopted child | தத்துப் பிள்ளை | හදාගත් දරුවා | الولد المتبنى |
| `step_relative` | Step relative | மாற்றாந்தாய்/தந்தை வழி உறவு | සුළු ඥාතියා | الربيب ونحوه |
| `in_law` | In-law | திருமண வழி உறவினர் | විවාහයෙන් ඥාතියා | قريب بالمصاهرة |
| `former_spouse` | Former spouse | முன்னாள் கணவர்/மனைவி | හිටපු සැමියා/බිරිඳ | مطلقة أو مطلِّق سابق |
| `mu_tiq` | Emancipator (mu‘tiq) | அடிமையை விடுதலை செய்த ஆண் (முஃதிக்) | වහලෙකු නිදහස් කළ පිරිමියා (මුඃතික්) | المعتِق |
| `mu_tiqah` | Emancipator (mu‘tiqah) | அடிமையை விடுதலை செய்த பெண் (முஃதிகா) | වහලෙකු නිදහස් කළ කාන්තාව (මුඃතිකා) | المعتِقة |
| `other_relative` | Other relative | வேறு உறவினர் | වෙනත් ඥාතියා | قريب آخر |
| `distant_kin` | Distant relative | தூரத்து உறவினர் | දුර ඥාතියා | من ذوي الأرحام |

## scenarios (55)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `title` | Scenarios | சிறப்புச் சூழல்கள் | විශේෂ තත්ත්වයන් | حالات خاصة |
| `haml` | A child is expected (haml) | ஒரு குழந்தை பிறக்கவுள்ளது (ஹம்ல்) | දරුවෙකු ලැබීමට සිටී (හම්ල්) | يوجد حمل |
| `whose` | Who is pregnant? | கருவுற்றிருப்பவர் யார்? | ගැබිනිය කවුද? | من الحامل؟ |
| `mothers.son` | The wife of the deceased | மரணித்தவரின் மனைவி | මියගිය අයගේ බිරිඳ | زوجة المتوفى |
| `mothers.sons_son` | A son’s wife | மகனின் மனைவி | පුතෙකුගේ බිරිඳ | زوجة الابن |
| `mothers.full_brother` | The deceased’s mother, by the father | மரணித்தவரின் தாய் (தந்தையால்) | මියගිය අයගේ මව (පියාගෙන්) | أم المتوفى من أبيه |
| `mothers.paternal_brother` | The father’s other wife | தந்தையின் மற்ற மனைவி | පියාගේ අනෙක් බිරිඳ | زوجة الأب الأخرى |
| `mothers.maternal_brother` | The deceased’s mother, by another husband | மரணித்தவரின் தாய் (வேறு கணவரால்) | මියගිය අයගේ මව (වෙනත් සැමියෙකුගෙන්) | أم المتوفى من زوج آخر |
| `mothers.full_brothers_son` | A full brother’s wife | உடன்பிறந்த சகோதரரின் மனைவி | එකම මව්පිය සහෝදරයෙකුගේ බිරිඳ | زوجة الأخ الشقيق |
| `mothers.paternal_brothers_son` | A paternal half-brother’s wife | தந்தை வழிச் சகோதரரின் மனைவி | පියා පමණක් එක සහෝදරයෙකුගේ බිරිඳ | زوجة الأخ لأب |
| `mothers.full_uncles_son` | A full paternal uncle’s wife | தந்தையின் உடன்பிறந்த சகோதரரின் மனைவி | පියාගේ එකම මව්පිය සහෝදරයෙකුගේ බිරිඳ | زوجة العم الشقيق |
| `mothers.paternal_uncles_son` | A paternal half-uncle’s wife | தந்தையின் தந்தை வழிச் சகோதரரின் மனைவி | පියාගේ අර්ධ සහෝදරයෙකුගේ බිරිඳ | زوجة العم لأب |
| `howMany` | Allow for up to this many children | அதிகபட்சம் எத்தனை குழந்தைகளுக்கு இடம் வைப்பது | උපරිම වශයෙන් දරුවන් කී දෙනෙකුට ඉඩ තබන්නද | أكثر عدد من الأجنة يُحسب له |
| `schoolDefault` | The usual number for each school. | ஒவ்வொரு மத்ஹபின் வழக்கமான எண்ணிக்கை. | එක් එක් මද්හබයේ සාමාන්‍ය ගණන. | العدد المعتاد في كل مذهب. |
| `sameForAll` | Your number is used for all four schools. | நீங்கள் தந்த எண்ணிக்கை நான்கு மத்ஹபுகளுக்கும் பயன்படுத்தப்படுகிறது. | ඔබ දුන් ගණන මද්හබ් හතරටම යොදා ගැනේ. | يُستعمل العدد الذي اخترته في المذاهب الأربعة. |
| `useDefault` | Use the usual numbers | வழக்கமான எண்ணிக்கையைப் பயன்படுத்து | සාමාන්‍ය ගණන් භාවිත කරන්න | استعمال الأعداد المعتادة |
| `mafqud` | An heir is missing (mafqud) | ஒரு வாரிசு காணாமற்போயுள்ளார் (மஃப்கூத்) | උරුමකරුවෙක් අතුරුදන් වී ඇත (මෆ්කූද්) | وارث مفقود |
| `whoMissing` | Who is missing? (up to 2) | காணாமற்போனவர் யார்? (இருவர் வரை) | අතුරුදන් වූයේ කවුද? (දෙදෙනෙකු දක්වා) | من المفقود؟ (حتى اثنين) |
| `khuntha` | Someone’s sex is not clear (khuntha) | ஒருவரின் பாலினம் தெளிவாக இல்லை (குன்ஸா) | කෙනෙකුගේ ලිංගය පැහැදිලි නැත (ඛුන්සා) | شخص لم يتبين جنسه (خنثى مشكل) |
| `settled` | Can it still become clear? | இனித் தெளிவாக வாய்ப்பு உண்டா? | එය තවමත් පැහැදිලි විය හැකිද? | هل يُرجى أن يتبين؟ |
| `mayClear` | It may | வாய்ப்பு உண்டு | විය හැක | يُرجى |
| `cannotClear` | It cannot | வாய்ப்பு இல்லை | විය නොහැක | لا يُرجى |
| `listFirst` | Add the relatives on the Heirs page first. | முதலில் வாரிசுகள் பக்கத்தில் உறவினர்களைச் சேர்க்கவும். | පළමුව උරුමකරුවන් පිටුවේ ඥාතීන් එක් කරන්න. | أضف الأقارب في صفحة الورثة أولًا. |
| `needCase` | Enter the estate and the living relatives first | முதலில் சொத்தையும் உயிருடன் உள்ள உறவினர்களையும் உள்ளிடுங்கள் | පළමුව දේපළ සහ ජීවත්ව සිටින ඥාතීන් ඇතුළත් කරන්න | أدخل التركة والأقارب الأحياء أولًا |
| `goEnter` | Go to Estate | சொத்துப் பக்கத்துக்குச் செல் | දේපළ පිටුවට යන්න | إلى صفحة التركة |
| `choose` | Tick at least one situation above. | மேலே குறைந்தது ஒரு சூழலையாவது தெரிவு செய்யுங்கள். | ඉහතින් අවම වශයෙන් එක් තත්ත්වයක් තෝරන්න. | اختر حالة واحدة على الأقل مما سبق. |
| `unborn` | Unborn child {1} | பிறக்காத குழந்தை {1} | නූපන් දරුවා {1} | الجنين {1} |
| `payNow` | What can be paid now | இப்போது கொடுக்கக்கூடியது | දැන් ගෙවිය හැකි දේ | ما يمكن دفعه الآن |
| `payNowHint` | The certain amount (al-yaqin). A range shows the least and the most a person could receive. | உறுதியான தொகை (அல்-யகீன்). ஒருவர் பெறக்கூடிய மிகக் குறைந்த, மிக அதிக தொகைகளும் காட்டப்படுகின்றன. | සහතික මුදල (අල් යකීන්). කෙනෙකුට ලැබිය හැකි අවම සහ උපරිම මුදල් ද පෙන්වයි. | القدر المتيقن (اليقين). ويظهر أقل ما قد يأخذه الشخص وأكثره. |
| `later` | Later {1} | பின்னர் {1} | පසුව {1} | لاحقًا {1} |
| `range` | {1} to {2} | {1} முதல் {2} வரை | {1} සිට {2} දක්වා | من {1} إلى {2} |
| `held` | Held until it is clear (al-mawquf) | தெளிவாகும் வரை நிறுத்தி வைப்பது (அல்-மவ்கூஃப்) | පැහැදිලි වන තුරු රඳවා තබන මුදල (අල් මව්කූෆ්) | الموقوف حتى يتبين الحال |
| `toDivide` | To divide | பங்கிட வேண்டியது | බෙදීමට ඇති මුදල | المقسوم |
| `waits` | The school waits | மத்ஹபு காத்திருக்கச் சொல்கிறது | මද්හබය බලා සිටීමට කියයි | يُنتظر في هذا المذهب |
| `outcomes` | Every outcome | சாத்தியமான எல்லா முடிவுகளும் | සියලු විය හැකි ප්‍රතිඵල | كل الاحتمالات |
| `stillborn` | No child born alive | உயிருடன் குழந்தை பிறக்கவில்லை | ජීවත්ව දරුවෙකු නූපදී | لم يولد حيًا |
| `boys` | {1} boys | {1} ஆண்கள் | පිරිමි {1} | ذكور: {1} |
| `girls` | {1} girls | {1} பெண்கள் | ගැහැනු {1} | إناث: {1} |
| `alive` | alive | உயிருடன் | ජීවතුන් අතර | حي |
| `dead` | dead | இறந்துவிட்டார் | මිය ගොස් | ميت |
| `male` | male | ஆண் | පිරිමි | ذكر |
| `female` | female | பெண் | ගැහැනු | أنثى |
| `hamlNote.hanafi` | Hanafi: room is left for one child, and the heirs give a guarantee in case more are born. | ஹனஃபீ: ஒரு குழந்தைக்கு இடம் வைக்கப்படுகிறது; அதிகமானோர் பிறந்தால் ஈடுசெய்ய வாரிசுகள் உத்தரவாதம் அளிப்பர். | හනෆී: එක් දරුවෙකුට ඉඩ තබයි; වැඩි ගණනක් උපන්නොත් පියවීමට උරුමකරුවෝ ඇපයක් දෙති. | الحنفي: يوقف نصيب مولود واحد، ويؤخذ كفيل من الورثة خشية أن يولد أكثر. |
| `hamlNote.maliki` | Maliki: nothing is divided before the birth. | மாலிகீ: பிறப்புக்கு முன் எதுவும் பங்கிடப்படாது. | මාලිකී: උපතට පෙර කිසිවක් නොබෙදේ. | المالكي: لا يُقسم شيء قبل الولادة. |
| `hamlNote.shafii` | Shafi‘i: each heir gets only what is certain. The school sets no upper number of children; this page allows for up to 4. | ஷாஃபிஈ: ஒவ்வொரு வாரிசுக்கும் உறுதியானது மட்டுமே. மத்ஹபில் குழந்தைகளின் எண்ணிக்கைக்கு வரம்பு இல்லை; இப்பக்கம் 4 வரை கணக்கில் கொள்கிறது. | ෂාෆිඊ: එක් එක් උරුමකරුට සහතික දේ පමණක් ලැබේ. මද්හබය දරුවන් ගණනට සීමාවක් නොදෙයි; මෙම පිටුව 4 දක්වා සලකයි. | الشافعي: يُعطى كل وارث المتيقن فقط. ولا حد لعدد الأجنة في المذهب، وتحسب هذه الصفحة حتى 4. |
| `hamlNote.hanbali` | Hanbali: room is left for two children, and the rest may be divided. | ஹன்பலீ: இரு குழந்தைகளுக்கு இடம் வைக்கப்படுகிறது; மீதியைப் பங்கிடலாம். | හන්බලී: දරුවන් දෙදෙනෙකුට ඉඩ තබයි; ඉතිරිය බෙදිය හැක. | الحنبلي: يوقف نصيب مولودين، ويُقسم الباقي. |
| `mafqudNote.hanafi` | Hanafi: wait until people of the same age have died; 90 years of age is a common limit. | ஹனஃபீ: அவரது வயதையொத்தவர்கள் இறக்கும் வரை காத்திருக்க வேண்டும்; 90 வயது பொதுவான வரம்பு. | හනෆී: ඔහුගේ වයසේ අය මිය යන තුරු බලා සිටින්න; වයස 90 පොදු සීමාවකි. | الحنفي: يُنتظر حتى يموت أقرانه، والحد المشهور 90 سنة من عمره. |
| `mafqudNote.maliki` | Maliki: for property, wait to an age people rarely pass, often given as 70 to 80. | மாலிகீ: சொத்து விடயத்தில், மக்கள் அரிதாகவே கடக்கும் வயது வரை காத்திருக்க வேண்டும்; அது பெரும்பாலும் 70 முதல் 80. | මාලිකී: දේපළ සඳහා, මිනිසුන් කලාතුරකින් ඉක්මවන වයසක් දක්වා බලා සිටින්න; එය බොහෝ විට 70 සිට 80 දක්වා ලෙස දැක්වේ. | المالكي: يُنتظر في المال إلى مدة التعمير، والمشهور أنها 70 إلى 80 سنة. |
| `mafqudNote.shafii` | Shafi‘i: wait until a judge rules that the person would no longer be alive. | ஷாஃபிஈ: அவர் இனி உயிருடன் இருக்க முடியாது என நீதிபதி தீர்ப்பளிக்கும் வரை காத்திருக்க வேண்டும். | ෂාෆිඊ: ඔහු තවදුරටත් ජීවත්ව සිටිය නොහැකි බව විනිසුරුවරයෙකු තීන්දු කරන තුරු බලා සිටින්න. | الشافعي: يُنتظر حتى يحكم القاضي بأنه لا يعيش إلى مثل تلك المدة. |
| `mafqudNote.hanbali` | Hanbali: 4 years if death was likely, such as in war or at sea; otherwise up to 90 years of age, or as a judge decides. | ஹன்பலீ: போர், கடல் போன்று மரணம் நேர வாய்ப்புள்ள சூழலில் 4 ஆண்டுகள்; இல்லாவிட்டால் 90 வயது வரை, அல்லது நீதிபதியின் தீர்ப்புப்படி. | හන්බලී: යුද්ධය හෝ මුහුද වැනි මරණය විය හැකි අවස්ථාවකදී වසර 4 කි; නැතහොත් වයස 90 දක්වා, හෝ විනිසුරුවරයාගේ තීරණය අනුව. | الحنبلي: 4 سنين إن كان الغالب هلاكه كالحرب والبحر، وإلا فإلى تمام 90 سنة من عمره أو باجتهاد القاضي. |
| `khunthaNote.hanafi` | Hanafi: the person takes the lesser of the two shares, and nothing is held. | ஹனஃபீ: இரு பங்குகளில் குறைவானதை அவர் பெறுவார்; எதுவும் நிறுத்தி வைக்கப்படாது. | හනෆී: ඔහුට කොටස් දෙකෙන් අඩු එක ලැබේ; කිසිවක් රඳවා නොතබයි. | الحنفي: له أقل النصيبين ولا يوقف شيء. |
| `khunthaNote.maliki` | Maliki: the person takes the average of the two shares. | மாலிகீ: இரு பங்குகளின் சராசரியை அவர் பெறுவார். | මාලිකී: ඔහුට කොටස් දෙකේ සාමාන්‍යය ලැබේ. | المالكي: له نصف مجموع النصيبين. |
| `khunthaNote.shafii` | Shafi‘i: everyone takes the certain part, and the rest is held. | ஷாஃபிஈ: ஒவ்வொருவரும் உறுதியான பகுதியைப் பெறுவர்; மீதி நிறுத்தி வைக்கப்படும். | ෂාෆිඊ: සෑම කෙනෙකුටම සහතික කොටස ලැබේ; ඉතිරිය රඳවා තබයි. | الشافعي: يُعطى كل واحد المتيقن ويوقف الباقي. |
| `khunthaNote.hanbali` | Hanbali: held while the sex may still become clear, and the average after that. | ஹன்பலீ: பாலினம் தெளிவாகக்கூடிய வரை நிறுத்தி வைக்கப்படும்; அதன் பின் சராசரி. | හන්බලී: ලිංගය පැහැදිලි විය හැකි තාක් රඳවා තබයි; ඉන් පසු සාමාන්‍යය. | الحنبلي: يوقف ما دام يُرجى تبيّن الحال، ثم له نصف مجموع النصيبين. |
| `method` | Every outcome is calculated in full. Each person is paid only what they receive in all of them, and the rest is held. A judge or scholar decides when to stop waiting. | சாத்தியமான ஒவ்வொரு முடிவும் முழுமையாகக் கணக்கிடப்படுகிறது. எல்லா முடிவுகளிலும் கிடைக்கும் அளவே ஒவ்வொருவருக்கும் கொடுக்கப்படுகிறது; மீதி நிறுத்தி வைக்கப்படுகிறது. எப்போது காத்திருப்பதை நிறுத்துவது என்பதை நீதிபதி அல்லது அறிஞர் தீர்மானிப்பார். | සෑම විය හැකි ප්‍රතිඵලයක්ම සම්පූර්ණයෙන් ගණනය කෙරේ. එක් එක් අයට ගෙවන්නේ ඒ සියල්ලේදීම ලැබෙන මුදල පමණි; ඉතිරිය රඳවා තබයි. බලා සිටීම නවත්වන්නේ කවදාද යන්න විනිසුරුවරයෙක් හෝ විද්වතෙක් තීරණය කරයි. | يُحسب كل احتمال كاملًا. ولا يُدفع لأحد إلا ما يأخذه في جميع الاحتمالات، ويوقف الباقي. والقاضي أو العالم هو من يقرر متى ينتهي الانتظار. |

## multi (39)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `which` | What happened? | என்ன நடந்தது? | සිදු වූයේ කුමක්ද? | ماذا حدث؟ |
| `chain` | An heir died before the division (munasakhat) | பங்கிடும் முன் ஒரு வாரிசு இறந்தார் (முனாஸகாத்) | බෙදීමට පෙර උරුමකරුවෙක් මිය ගියේය (මුනාසකාත්) | مات وارث قبل القسمة (المناسخات) |
| `joint` | Relatives died together (gharqa, hadma) | உறவினர்கள் ஒன்றாக இறந்தனர் (கர்கா, ஹத்மா) | ඥාතීන් එකට මිය ගියහ (ගර්කා, හද්මා) | مات أقارب معًا (الغرقى والهدمى) |
| `person` | Person {1} | நபர் {1} | පුද්ගලයා {1} | الشخص {1} |
| `listed` | What was each person to this deceased? | இந்த மரணித்தவருக்கு ஒவ்வொருவரும் என்ன உறவு? | මෙම මියගිය අයට එක් එක් අය කවුද? | ما صلة كل شخص بهذا المتوفى؟ |
| `relation` | Relation | உறவு | ඥාතිත්වය | القرابة |
| `notHeir` | Not an heir | வாரிசு அல்ல | උරුමකරු නොවේ | ليس وارثًا |
| `heirOf` | {1} (heir of: {2}) | {1} ({2} என்பவரின் வாரிசு) | {1} ({2} ගේ උරුමකරු) | {1} (من ورثة: {2}) |
| `addPerson` | Add another heir | இன்னொரு வாரிசைச் சேர் | තවත් උරුමකරුවෙක් එක් කරන්න | إضافة وارث آخر |
| `needFirst` | First enter the first estate and its heirs | முதலில் முதல் சொத்தையும் அதன் வாரிசுகளையும் உள்ளிடுங்கள் | පළමුව පළමු දේපළ සහ එහි උරුමකරුවන් ඇතුළත් කරන්න | أدخل التركة الأولى وورثتها أولًا |
| `chainHint` | The first estate is {1}. Now add each heir who died before it was divided. | முதல் சொத்து {1}. அதைப் பங்கிடும் முன் இறந்த ஒவ்வொரு வாரிசையும் இப்போது சேர்க்கவும். | පළමු දේපළ {1}. එය බෙදීමට පෙර මියගිය එක් එක් උරුමකරු දැන් එක් කරන්න. | التركة الأولى ⁦{1}⁩. أضف الآن كل وارث مات قبل قسمتها. |
| `deathNumber` | Death {1} | மரணம் {1} | මරණය {1} | الوفاة {1} |
| `whoDied` | Who died next? | அடுத்து இறந்தவர் யார்? | ඊළඟට මිය ගියේ කවුද? | من مات بعد ذلك؟ |
| `choosePerson` | Choose a person | ஒருவரைத் தெரிவு செய்க | කෙනෙකු තෝරන්න | اختر شخصًا |
| `suggested` | The relations below are a first guess. Check each one. | கீழுள்ள உறவுகள் முதல் ஊகம் மட்டுமே. ஒவ்வொன்றையும் சரிபாருங்கள். | පහත ඥාතිත්වයන් පළමු අනුමානයක් පමණි. එක් එක් එක පරීක්ෂා කරන්න. | القرابات أدناه تخمين أولي. تحقق من كل واحدة. |
| `addDeath` | Add a later death | பின்னர் நிகழ்ந்த மரணத்தைச் சேர் | පසුව සිදු වූ මරණයක් එක් කරන්න | إضافة وفاة لاحقة |
| `final` | What each living person receives | உயிருடன் உள்ள ஒவ்வொருவரும் பெறுவது | ජීවත්ව සිටින එක් එක් අයට ලැබෙන දේ | ما يأخذه كل حي |
| `steps` | Steps | படிகள் | පියවර | الخطوات |
| `died` | {1} died | {1} இறந்தார் | {1} මිය ගියේය | وفاة {1} |
| `heldLine` | Held {1} of {2} parts of the first estate. | முதல் சொத்தின் {2} பங்குகளில் {1} இவரிடம் இருந்தது. | පළමු දේපළේ කොටස් {2} න් {1} ක් මොහු සතු විය. | كان له {1} من {2} سهمًا في التركة الأولى. |
| `ownLine` | Base of this person’s own case: {1}. Compared with {2}: {3}. | இவரது சொந்த வழக்கின் அடிப்படை: {1}. {2} உடன் ஒப்பிட்டால்: {3}. | මෙම අයගේම ගැටලුවේ පදනම: {1}. {2} සමඟ සැසඳූ විට: {3}. | أصل مسألته: {1}. وبالنظر بينه وبين سهامه {2}: {3}. |
| `baseLine` | New common base (al-jami‘ah): {1} × {2} = {3}. | புதிய பொது அடிப்படை (அல்-ஜாமிஆ): {1} × {2} = {3}. | නව පොදු පදනම (අල් ජාමිආ): {1} × {2} = {3}. | الجامعة: ⁦{1} × {2} = {3}⁩. |
| `timesLine` | Earlier parts are multiplied by {1}, and the parts of the new heirs by {2}. | முந்தைய பங்குகள் {1} ஆலும், புதிய வாரிசுகளின் பங்குகள் {2} ஆலும் பெருக்கப்படுகின்றன. | කලින් කොටස් {1} න් ද, නව උරුමකරුවන්ගේ කොටස් {2} න් ද ගුණ කෙරේ. | تُضرب السهام السابقة في {1}، وسهام الورثة الجدد في {2}. |
| `partsNow` | Parts now | இப்போதைய பங்குகள் | දැන් කොටස් | السهام الآن |
| `skipped` | {1} held no share, so this death changes nothing here. | {1} என்பவரிடம் பங்கு எதுவும் இல்லாததால், இம்மரணம் இங்கு எதையும் மாற்றாது. | {1} සතුව කොටසක් නොතිබූ බැවින් මෙම මරණය මෙහි කිසිවක් වෙනස් නොකරයි. | لم يكن لـ{1} سهم، فلا تغيّر هذه الوفاة شيئًا هنا. |
| `inEstate` | In the estate of {1}: | {1} என்பவரின் சொத்தில்: | {1} ගේ දේපළේ: | في تركة {1}: |
| `chainNote` | Only the undivided part of the first estate is passed on. The property and debts of the people who died later are not included. | முதல் சொத்தின் பங்கிடப்படாத பகுதி மட்டுமே கடத்தப்படுகிறது. பின்னர் இறந்தவர்களின் சொந்தச் சொத்தும் கடன்களும் இதில் சேரவில்லை. | මාරු වන්නේ පළමු දේපළේ නොබෙදූ කොටස පමණි. පසුව මියගිය අයගේම දේපළ සහ ණය මෙයට ඇතුළත් නොවේ. | لا ينتقل إلا ما لم يُقسم من التركة الأولى. ولا تدخل أموال من مات بعد ذلك وديونه. |
| `jointHint` | For a drowning, a collapse or an accident where nobody knows who died first. | நீரில் மூழ்குதல், கட்டடச் சரிவு, விபத்து போன்றவற்றில் யார் முதலில் இறந்தார் என்பது தெரியாதபோது. | දියේ ගිලීම, ගොඩනැගිලි කඩා වැටීම හෝ අනතුරකදී පළමුව මිය ගියේ කවුදැයි කිසිවෙකු නොදන්නා විට. | في الغرق أو الهدم أو الحوادث إذا لم يُعرف من مات أولًا. |
| `sex` | Sex | பாலினம் | ලිංගය | الجنس |
| `property` | Own property | சொந்தச் சொத்து | තමන්ගේම දේපළ | ماله الخاص |
| `debts` | Debts and funeral | கடன்களும் ஜனாஸாவும் | ණය සහ අවමංගල්‍යය | الديون والتجهيز |
| `addJoint` | Add another person who died | இறந்த இன்னொருவரைச் சேர் | මියගිය තවත් අයෙක් එක් කරන්න | إضافة شخص آخر مات |
| `jointNeeds` | Enter each person’s property and at least one living heir. | ஒவ்வொருவரின் சொத்தையும், உயிருடன் உள்ள ஒரு வாரிசையாவது உள்ளிடுங்கள். | එක් එක් අයගේ දේපළ සහ ජීවත්ව සිටින එක් උරුමකරුවෙකුවත් ඇතුළත් කරන්න. | أدخل مال كل شخص ووارثًا حيًا واحدًا على الأقل. |
| `mutual` | Hanbali: each one inherits from the original property of the others. | ஹன்பலீ: ஒவ்வொருவரும் மற்றவர்களின் அசல் சொத்தில் வாரிசாவர். | හන්බලී: එක් එක් අය අනෙක් අයගේ මුල් දේපළෙන් උරුමය ලබයි. | الحنبلي: يرث كل واحد من تلاد مال الآخرين (ماله الأصلي). |
| `noMutual` | In this school people who died together do not inherit from each other. | இந்த மத்ஹபில் ஒன்றாக இறந்தவர்கள் ஒருவருக்கொருவர் வாரிசாவதில்லை. | මෙම මද්හබයේ එකට මියගිය අය එකිනෙකාගෙන් උරුමය නොලබති. | في هذا المذهب لا يرث من ماتوا معًا بعضهم من بعض. |
| `jointNote` | Hanafi, Maliki and Shafi‘i give each estate to the living heirs only. In Hanbali the part one inherits from another goes to their own living heirs. If the families dispute who died first, ask a judge or scholar. | ஹனஃபீ, மாலிகீ, ஷாஃபிஈ மத்ஹபுகள் ஒவ்வொரு சொத்தையும் உயிருடன் உள்ள வாரிசுகளுக்கு மட்டுமே கொடுக்கின்றன. ஹன்பலீயில் ஒருவர் மற்றவரிடமிருந்து பெற்ற பகுதி அவரது உயிருடன் உள்ள வாரிசுகளுக்குச் செல்லும். யார் முதலில் இறந்தார் என்பதில் குடும்பங்களிடையே தகராறு இருந்தால் நீதிபதியிடம் அல்லது அறிஞரிடம் கேளுங்கள். | හනෆී, මාලිකී සහ ෂාෆිඊ එක් එක් දේපළ ජීවත්ව සිටින උරුමකරුවන්ට පමණක් දෙයි. හන්බලී මද්හබයේ, එක් අයෙකු අනෙකාගෙන් ලබන කොටස ඔහුගේම ජීවත්ව සිටින උරුමකරුවන්ට යයි. පළමුව මිය ගියේ කවුදැයි පවුල් අතර ආරවුලක් ඇත්නම් විනිසුරුවරයෙකුගෙන් හෝ විද්වතෙකුගෙන් විමසන්න. | عند الحنفية والمالكية والشافعية تكون كل تركة للورثة الأحياء فقط. وعند الحنابلة ينتقل ما ورثه أحدهم من الآخر إلى ورثته الأحياء. فإن تنازعت العائلات فيمن مات أولًا فارجع إلى قاضٍ أو عالم. |
| `byEstate` | Each estate | ஒவ்வொரு சொத்தும் | එක් එක් දේපළ | كل تركة |
| `estateOf` | Estate of {1} | {1} என்பவரின் சொத்து | {1} ගේ දේපළ | تركة {1} |
| `passedOn` | {1} inherited from {2} goes on to: {3} | {2} என்பவரிடமிருந்து பெற்ற {1} இவர்களுக்குச் செல்கிறது: {3} | {2} ගෙන් ලැබුණු {1} මොවුන්ට යයි: {3} | {1} موروثة من {2} تنتقل إلى: {3} |

## checks (25)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `passed` | Passed | சரி | සමත් | ناجح |
| `failed` | Failed | தவறு | අසමත් | فاشل |
| `names.awl` | Awl: husband, sister, mother | அவ்ல்: கணவர், சகோதரி, தாய் | අව්ල්: සැමියා, සහෝදරිය, මව | العول: زوج، أخت، أم |
| `names.asabah` | Asabah: wife, 2 sons, daughter | அஸபா: மனைவி, 2 மகன்கள், மகள் | අසබා: බිරිඳ, පුතුන් 2, දියණිය | العصبة: زوجة، ابنان، بنت |
| `names.radd` | Surplus, Baitul Mal functioning: wife, daughter, mother | மிகுதி, பைத்துல் மால் இயங்கும்போது: மனைவி, மகள், தாய் | අතිරික්තය, බයිතුල් මාල් ක්‍රියාත්මක විට: බිරිඳ, දියණිය, මව | الفاضل مع انتظام بيت المال: زوجة، بنت، أم |
| `names.tashih` | Tashih: wife, 3 sons | தஸ்ஹீஹ்: மனைவி, 3 மகன்கள் | තස්හීහ්: බිරිඳ, පුතුන් 3 | التصحيح: زوجة، 3 أبناء |
| `names.umarHusband` | Umariyyah with a husband | கணவருடன் உமரிய்யா | සැමියා සමඟ උමරිය්‍යා | العمرية مع الزوج |
| `names.umarWife` | Umariyyah with a wife | மனைவியுடன் உமரிய்யா | බිරිඳ සමඟ උමරිය්‍යා | العمرية مع الزوجة |
| `names.daughterSd` | Daughter, son’s daughter, uncle | மகள், மகனின் மகள், பெரியப்பா/சித்தப்பா | දියණිය, පුතාගේ දියණිය, පියාගේ සහෝදරයා | بنت، بنت ابن، عم |
| `names.daughterGrandson` | Daughter, son’s son, son’s daughter | மகள், மகனின் மகன், மகனின் மகள் | දියණිය, පුතාගේ පුතා, පුතාගේ දියණිය | بنت، ابن ابن، بنت ابن |
| `names.sisters` | Full sister, paternal sister, uncle | உடன்பிறந்த சகோதரி, தந்தை வழிச் சகோதரி, பெரியப்பா/சித்தப்பா | එකම මව්පිය සහෝදරිය, පියා පමණක් එක සහෝදරිය, පියාගේ සහෝදරයා | أخت شقيقة، أخت لأب، عم |
| `names.maternal` | Mother, maternal siblings, full brother | தாய், தாய் வழிச் சகோதரர்கள், உடன்பிறந்த சகோதரர் | මව, මව පමණක් එක සහෝදරයන්, එකම මව්පිය සහෝදරයා | أم، إخوة لأم، أخ شقيق |
| `names.mushtarakah` | Mushtarakah | முஷ்தரகா | මුෂ්තරකා | المشتركة |
| `names.jadd` | Grandfather with a full brother | உடன்பிறந்த சகோதரருடன் பாட்டனார் | එකම මව්පිය සහෝදරයෙකු සමඟ සීයා | جد مع أخ شقيق |
| `names.muaddah` | Al-Mu‘addah: grandfather, full and paternal brother | அல்-முஆத்தா: பாட்டனார், உடன்பிறந்த சகோதரர், தந்தை வழிச் சகோதரர் | අල් මුආද්දා: සීයා, එකම මව්පිය සහෝදරයා, පියා පමණක් එක සහෝදරයා | المعادّة: جد، أخ شقيق، أخ لأب |
| `names.akdariyyah` | Akdariyyah | அக்தரிய்யா | අක්දරිය්‍යා | الأكدرية |
| `names.malikiyya` | Malikiyyah | மாலிகிய்யா | මාලිකිය්‍යා | المالكية |
| `names.grandmothers` | Father with two grandmothers | இரு பாட்டிகளுடன் தந்தை | ආච්චිලා දෙදෙනෙකු සමඟ පියා | أب مع جدتين |
| `names.killIntentional` | A son who killed on purpose | வேண்டுமென்றே கொலை செய்த மகன் | හිතාමතා ඝාතනය කළ පුතෙක් | ابن قتل عمدًا |
| `names.killAccidental` | A son who killed by accident | தவறுதலாகக் கொலை செய்த மகன் | අත්වැරැද්දකින් ඝාතනය කළ පුතෙක් | ابن قتل خطأ |
| `names.debts` | Debts to people and to Allah above the estate | சொத்தை மீறிய கடன்கள்: மனிதர்களுக்கும் அல்லாஹ்வுக்கும் | දේපළ ඉක්මවන ණය: මිනිසුන්ට සහ අල්ලාහ්ට | ديون للعباد ولله أكثر من التركة |
| `names.third` | Bequest above 1/3 without consent | சம்மதமின்றி 1/3 க்கு மேற்பட்ட வஸிய்யத் | කැමැත්ත නොමැතිව 1/3 ට වැඩි වසිය්‍යා | وصية بأكثر من 1/3 بلا إجازة |
| `names.consentTreasury` | Consent beside a Baitul Mal share | பைத்துல் மால் பங்குடன் சம்மதம் | බයිතුල් මාල් කොටසක් සමඟ කැමැත්ත | إجازة مع نصيب لبيت المال |
| `names.lineage` | Four generations: a lower son’s son lifts the girls above him | நான்கு தலைமுறைகள்: கீழுள்ள பேரன் மேலுள்ள பேத்திகளை உயர்த்துகிறார் | පරම්පරා හතරක්: පහළ මුනුපුරෙක් ඔහුට ඉහළ මිණිබිරියන් ඔසවයි | أربع درجات: ابن ابن أنزل يعصّب من فوقه من البنات |
| `names.kin` | Wife, paternal aunt, maternal aunt | மனைவி, தந்தையின் சகோதரி, தாயின் சகோதரி | බිරිඳ, පියාගේ සහෝදරිය, මවගේ සහෝදරිය | زوجة، عمة، خالة |

## history (28)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `events.0.when` | Before Islam | இஸ்லாத்திற்கு முன் | ඉස්ලාමයට පෙර | قبل الإسلام |
| `events.0.title` | Inheritance by strength | வலிமையின்படி வாரிசுரிமை | ශක්තිය අනුව උරුමය | الميراث بالقوة |
| `events.0.body` | Customs differed, but in much of Arabia wealth passed to grown men who could fight. Women and young children were often left with nothing. | வழக்கங்கள் வேறுபட்டன. ஆனால் அரேபியாவின் பெரும்பகுதியில் போரிடக்கூடிய வளர்ந்த ஆண்களுக்கே செல்வம் சென்றது. பெண்களுக்கும் சிறுவர்களுக்கும் பெரும்பாலும் எதுவும் கிடைக்கவில்லை. | චාරිත්‍ර වෙනස් වුවද, අරාබියේ බොහෝ ප්‍රදේශවල ධනය ලැබුණේ සටන් කළ හැකි වැඩිහිටි පිරිමින්ටය. කාන්තාවන්ට සහ කුඩා දරුවන්ට බොහෝ විට කිසිවක් නොලැබිණි. | اختلفت الأعراف، لكن المال في كثير من بلاد العرب كان يذهب إلى الرجال القادرين على القتال، وكثيرًا ما حُرم النساء والصغار. |
| `events.1.when` | Early Madinah | மதீனாவின் ஆரம்பம் | මදීනාවේ මුල් කාලය | أول العهد المدني |
| `events.1.title` | Bequests to family | குடும்பத்திற்கு வஸிய்யத் | පවුලට වසිය්‍යා | الوصية للأقارب |
| `events.1.body` | Believers were first told to leave a bequest for parents and close relatives (Quran 2:180). Fixed shares came later. | பெற்றோருக்கும் நெருங்கிய உறவினருக்கும் வஸிய்யத் செய்யுமாறு முதலில் நம்பிக்கையாளர்களுக்குக் கூறப்பட்டது (அல்குர்ஆன் 2:180). நிர்ணயப் பங்குகள் பின்னர் வந்தன. | දෙමාපියන්ට සහ සමීප ඥාතීන්ට වසිය්‍යාවක් තැබීමට ඇදහිලිවන්තයන්ට මුලින් පවසන ලදී (අල් කුර්ආන් 2:180). නියමිත කොටස් පසුව පැමිණියේය. | أُمر المؤمنون أولًا بالوصية للوالدين والأقربين (البقرة: 180)، ثم نزلت الأنصبة المقدرة بعد ذلك. |
| `events.2.when` | After Uhud | உஹுதுக்குப் பின் | උහුද් පසු | بعد أحد |
| `events.2.title` | The verses of inheritance | வாரிசுரிமை வசனங்கள் | උරුමය පිළිබඳ ආයාවන් | آيات المواريث |
| `events.2.body` | Jabir reports that the widow of Sa‘d ibn al-Rabi‘ came to the Prophet (peace be upon him) because Sa‘d’s brother had taken everything from his two daughters. After the verse was revealed, the daughters received two thirds, the widow one eighth and the brother the rest (Tirmidhi 2092, Abu Dawud, Ibn Majah; scholars differ on the strength of its chain). | ஸஅத் இப்னு ரபீஃயின் சகோதரர் அவருடைய இரு மகள்களிடமிருந்தும் அனைத்தையும் எடுத்துக்கொண்டதால், ஸஅதின் விதவை நபி (ஸல்) அவர்களிடம் வந்ததாக ஜாபிர் அறிவிக்கிறார். வசனம் இறங்கிய பின் மகள்களுக்கு மூன்றில் இரண்டும், விதவைக்கு எட்டில் ஒன்றும், சகோதரருக்கு மீதியும் கிடைத்தன (திர்மிதி 2092, அபூ தாவூத், இப்னு மாஜா; அதன் அறிவிப்பாளர் தொடரின் வலிமை குறித்து அறிஞர்களிடையே கருத்து வேறுபாடு உண்டு). | සඅද් ඉබ්නු රබීඃගේ සහෝදරයා ඔහුගේ දියණියන් දෙදෙනාගෙන් සියල්ල ගත් බැවින් සඅද්ගේ වැන්දඹු බිරිඳ නබි (සල්) තුමා වෙත පැමිණි බව ජාබිර් වාර්තා කරයි. ආයාව පහළ වූ පසු දියණියන්ට තුනෙන් දෙකක්, වැන්දඹුවට අටෙන් එකක් සහ සහෝදරයාට ඉතිරිය ලැබිණි (තිර්මිදි 2092, අබූ දාවූද්, ඉබ්නු මාජා; එහි සනදයේ ශක්තිය ගැන විද්වතුන් අතර මතභේද ඇත). | روى جابر أن امرأة سعد بن الربيع جاءت إلى النبي صلى الله عليه وسلم لأن أخا سعد أخذ المال كله من ابنتيه. فلما نزلت الآية أُعطيت البنتان الثلثين، والزوجة الثمن، والأخ الباقي (الترمذي 2092، وأبو داود، وابن ماجه؛ وفي قوة إسناده خلاف). |
| `events.3.when` | The Quran | அல்குர்ஆன் | අල් කුර්ආන් | القرآن |
| `events.3.title` | Shares set by revelation | வஹீ மூலம் நிர்ணயிக்கப்பட்ட பங்குகள் | වහී මගින් නියම කළ කොටස් | أنصبة قدّرها الوحي |
| `events.3.body` | Surah al-Nisa gives the main rules in verses 7, 11, 12 and 176. Daughters, mothers, wives and sisters received shares of their own. | ஸூரா அந்நிஸாவின் 7, 11, 12, 176 ஆம் வசனங்கள் முக்கிய சட்டங்களைத் தருகின்றன. மகள்கள், தாய்மார், மனைவியர், சகோதரிகள் ஆகியோருக்கு அவர்களுக்கென்றே பங்குகள் கிடைத்தன. | සූරා අන් නිසාහි 7, 11, 12 සහ 176 වැනි ආයාවන් ප්‍රධාන නීති දෙයි. දියණියන්, මව්වරුන්, බිරින්දෑවරුන් සහ සහෝදරියන්ට තමන්ගේම කොටස් ලැබිණි. | جاءت أصول الأحكام في سورة النساء في الآيات 7 و11 و12 و176، فصار للبنات والأمهات والزوجات والأخوات أنصبة خاصة بهن. |
| `events.4.when` | The Sunnah | ஸுன்னா | සුන්නා | السنة |
| `events.4.title` | A limit on bequests | வஸிய்யத்துக்கு ஒரு வரம்பு | වසිය්‍යාවට සීමාවක් | حد الوصية |
| `events.4.body` | The Prophet (peace be upon him) told Sa‘d ibn Abi Waqqas that one third is the most to give by bequest, and that one third is already much (Bukhari, Muslim). | வஸிய்யத் மூலம் அதிகபட்சம் மூன்றில் ஒன்றையே கொடுக்கலாம் என்றும், அதுவும் அதிகம் என்றும் நபி (ஸல்) அவர்கள் ஸஅத் இப்னு அபீ வக்காஸிடம் கூறினார்கள் (புகாரி, முஸ்லிம்). | වසිය්‍යාවෙන් දිය හැකි උපරිමය තුනෙන් එකක් බවත්, තුනෙන් එක ද විශාල බවත් නබි (සල්) තුමා සඅද් ඉබ්නු අබී වක්කාස්ට පැවසීය (බුහාරි, මුස්ලිම්). | قال النبي صلى الله عليه وسلم لسعد بن أبي وقاص إن الثلث هو أقصى ما يوصى به، وإن الثلث كثير (البخاري ومسلم). |
| `events.5.when` | The Companions | ஸஹாபாக்கள் | සහාබාවරු | الصحابة |
| `events.5.title` | Experts in shares | பங்கீட்டு வல்லுநர்கள் | කොටස් පිළිබඳ විශේෂඥයන් | أعلم الناس بالفرائض |
| `events.5.body` | Zayd ibn Thabit was known as a leading authority on inheritance, along with ‘Ali, Ibn Mas‘ud and Ibn ‘Abbas. | ஸைத் இப்னு ஸாபித் வாரிசுரிமையில் முன்னணி அறிஞராக அறியப்பட்டார். அலீ, இப்னு மஸ்ஊத், இப்னு அப்பாஸ் ஆகியோரும் அவ்வாறே. | සෛද් ඉබ්නු සාබිත් උරුමය පිළිබඳ ප්‍රමුඛ විශේෂඥයෙකු ලෙස ප්‍රසිද්ධ විය. අලි, ඉබ්නු මස්ඌද් සහ ඉබ්නු අබ්බාස් ද එසේය. | عُرف زيد بن ثابت بالتقدم في علم الفرائض، ومعه علي وابن مسعود وابن عباس. |
| `events.6.when` | Time of ‘Umar | உமரின் காலம் | උමර්ගේ කාලය | زمن عمر |
| `events.6.title` | The first case of ‘awl | முதல் அவ்ல் வழக்கு | පළමු අව්ල් අවස්ථාව | أول مسألة عول |
| `events.6.body` | A woman left a husband and two sisters, so the fixed shares added up to more than the whole. ‘Umar consulted the Companions and reduced every share in proportion. | ஒரு பெண் கணவரையும் இரு சகோதரிகளையும் விட்டு மரணித்தார். நிர்ணயப் பங்குகளின் கூட்டல் முழுமையை விட அதிகமானது. உமர் ஸஹாபாக்களிடம் ஆலோசித்து ஒவ்வொரு பங்கையும் விகிதப்படி குறைத்தார். | කාන්තාවක් සැමියෙකු සහ සහෝදරියන් දෙදෙනෙකු හැර ගියාය. නියමිත කොටස්වල එකතුව සම්පූර්ණයට වඩා වැඩි විය. උමර් සහාබාවරුන්ගෙන් විමසා සෑම කොටසක්ම සමානුපාතිකව අඩු කළේය. | ماتت امرأة عن زوج وأختين فزادت الفروض على المال، فاستشار عمر الصحابة ونقص كل نصيب بالتناسب. |
| `events.7.when` | The schools | மத்ஹபுகள் | නීති ගුරුකුල | المذاهب |
| `events.7.title` | Four Sunni schools | நான்கு ஸுன்னி மத்ஹபுகள் | සුන්නි මද්හබ් හතර | المذاهب السنية الأربعة |
| `events.7.body` | The Hanafi, Maliki, Shafi‘i and Hanbali schools agree on most shares. They differ on points such as the grandfather with siblings, radd, distant relatives and the order of debts. The poem al-Rahbiyyah, by the Shafi‘i scholar al-Rahbi, is still a well-known way of learning the subject. | ஹனஃபீ, மாலிகீ, ஷாஃபிஈ, ஹன்பலீ மத்ஹபுகள் பெரும்பாலான பங்குகளில் ஒத்துப்போகின்றன. சகோதரர்களுடன் பாட்டனார், ரத், தூரத்து உறவினர்கள், கடன்களின் வரிசை போன்ற விடயங்களில் அவை வேறுபடுகின்றன. ஷாஃபிஈ அறிஞர் அர்-ரஹ்பீ இயற்றிய அர்-ரஹ்பிய்யா எனும் கவிதை இன்றும் இக்கலையைக் கற்கும் பிரபலமான வழியாகும். | හනෆී, මාලිකී, ෂාෆිඊ සහ හන්බලී මද්හබ් බොහෝ කොටස් ගැන එකඟ වේ. සහෝදරයන් සමඟ සීයා, රද්ද්, දුර ඥාතීන් සහ ණය ගෙවීමේ අනුපිළිවෙළ වැනි කරුණුවලදී ඒවා වෙනස් වේ. ෂාෆිඊ විද්වතෙකු වූ අර් රහ්බිගේ අර් රහ්බිය්‍යා කාව්‍යය තවමත් මෙම විෂය ඉගෙන ගන්නා ප්‍රසිද්ධ මාර්ගයකි. | تتفق المذاهب الحنفي والمالكي والشافعي والحنبلي على أكثر الأنصبة، وتختلف في مسائل كالجد مع الإخوة والرد وذوي الأرحام وترتيب الديون. ولا تزال منظومة الرحبية للرحبي الشافعي طريقًا مشهورًا لتعلم هذا العلم. |
| `events.8.when` | Sri Lanka, 1931 | இலங்கை, 1931 | ශ්‍රී ලංකාව, 1931 | سريلانكا، 1931 |
| `events.8.title` | In the law of the country | நாட்டின் சட்டத்தில் | රටේ නීතිය තුළ | في قانون البلاد |
| `events.8.body` | The Muslim Intestate Succession Ordinance (No. 10 of 1931) applies, to a Muslim who dies without a will, the Muslim law of the sect the person belonged to. | உயில் எழுதாமல் மரணிக்கும் முஸ்லிமுக்கு, அவர் சார்ந்த பிரிவின் முஸ்லிம் சட்டமே பொருந்தும் என 1931 ஆம் ஆண்டின் 10 ஆம் இலக்க முஸ்லிம் மரணசாசனமற்ற வாரிசுரிமைக் கட்டளைச் சட்டம் கூறுகிறது. | අවසන් කැමැත්තක් නොමැතිව මිය යන මුස්ලිම්වරයෙකුට, ඔහු අයත් වූ නිකායේ මුස්ලිම් නීතිය අදාළ වන බව 1931 අංක 10 දරන මුස්ලිම් අන්තිම කැමතිපත්‍ර රහිත උරුම ආඥාපනත පවසයි. | ينص قانون ميراث المسلمين بلا وصية (رقم 10 لسنة 1931) على أن من مات من المسلمين بلا وصية يُطبق عليه الفقه الإسلامي للطائفة التي كان ينتمي إليها. |
| `note` | A short summary for learning. Please check details with a qualified scholar. | கற்றலுக்கான சுருக்கம். விவரங்களைத் தகுதியான அறிஞரிடம் சரிபார்க்கவும். | ඉගෙනීම සඳහා කෙටි සාරාංශයකි. කරුණාකර විස්තර සුදුසුකම් ලත් විද්වතෙකුගෙන් තහවුරු කරගන්න. | ملخص قصير للتعلم. يُرجى التحقق من التفاصيل مع عالم مؤهل. |

## report (16)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `export` | Export as PDF | PDF ஆகப் பெறு | PDF ලෙස ලබාගන්න | تصدير PDF |
| `preparing` | Preparing the PDF… | PDF தயாராகிறது… | PDF සකසමින්… | جارٍ إعداد الملف… |
| `saved` | PDF saved. | PDF சேமிக்கப்பட்டது. | PDF සුරැකිණි. | تم حفظ الملف. |
| `declined` | Saving was cancelled. | சேமிப்பது கைவிடப்பட்டது. | සුරැකීම අවලංගු කරන ලදී. | أُلغي الحفظ. |
| `failed` | The PDF could not be saved. | PDF ஐச் சேமிக்க முடியவில்லை. | PDF සුරැකිය නොහැකි විය. | تعذر حفظ الملف. |
| `useBrowser` | This app cannot save files. Open this page in a web browser on a phone or computer. | இந்தச் செயலியால் கோப்புகளைச் சேமிக்க முடியாது. கைப்பேசி அல்லது கணினியின் இணைய உலாவியில் இப்பக்கத்தைத் திறக்கவும். | මෙම යෙදුමට ගොනු සුරැකිය නොහැක. දුරකථනයක හෝ පරිගණකයක වෙබ් බ්‍රවුසරයකින් මෙම පිටුව විවෘත කරන්න. | لا يستطيع هذا التطبيق حفظ الملفات. افتح الصفحة في متصفح على الهاتف أو الحاسوب. |
| `title` | Inheritance report | வாரிசுரிமை அறிக்கை | උරුම වාර්තාව | تقرير قسمة الميراث |
| `date` | Date | திகதி | දිනය | التاريخ |
| `estate` | Estate | சொத்து | දේපළ | التركة |
| `heirs` | Heirs and shares | வாரிசுகளும் பங்குகளும் | උරුමකරුවන් සහ කොටස් | الورثة وأنصبتهم |
| `name` | Person | நபர் | පුද්ගලයා | الشخص |
| `status` | Status | நிலை | තත්ත්වය | الحال |
| `share` | Share | பங்கு | කොටස | النصيب |
| `amount` | Amount | தொகை | මුදල | المبلغ |
| `notes` | Notes | குறிப்புகள் | සටහන් | ملاحظات |
| `page` | Page {1} of {2} | பக்கம் {1} / {2} | පිටුව {1} / {2} | صفحة {1} من {2} |

## terms (24)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `hanafi` | Hanafi | ஹனஃபீ | හනෆී | الحنفي |
| `maliki` | Maliki | மாலிகீ | මාලිකී | المالكي |
| `shafii` | Shafi‘i | ஷாஃபிஈ | ෂාෆිඊ | الشافعي |
| `hanbali` | Hanbali | ஹன்பலீ | හන්බලී | الحنبلي |
| `intentional_unjustified` | intentional, unjustified | வேண்டுமென்றே, நியாயமின்றி | හිතාමතා, අසාධාරණ | عمد بغير حق |
| `quasi_intentional` | quasi-intentional | அரை-வேண்டுமென்றே | අර්ධ-හිතාමතා | شبه عمد |
| `accidental` | accidental | தவறுதலாக | අත්වැරැද්දකින් | خطأ |
| `indirect` | indirect | மறைமுகக் காரணம் | වක්‍ර හේතුවක් | بالتسبب |
| `justified` | justified | நியாயமானது | සාධාරණ | بحق |
| `minor_or_insane` | by a minor or insane person | சிறுவர் அல்லது புத்தி சுவாதீனமற்றவர் | බාලවයස්කරුවෙකු හෝ සිහිබුද්ධිය නැති අයෙකු විසින් | من صغير أو مجنون |
| `tamathul` | equal numbers (tamathul) | சம எண்கள் (தமாஸுல்) | සමාන සංඛ්‍යා (තමාසුල්) | تماثل |
| `tadakhul` | one divides the other (tadakhul) | ஒன்று மற்றொன்றை மீதியின்றி வகுக்கிறது (ததாகுல்) | එකක් අනෙකෙන් ඉතිරියක් නැතිව බෙදේ (තදාඛුල්) | تداخل |
| `tawafuq` | they share a common factor (tawafuq) | பொதுக் காரணி உள்ளது (தவாஃபுக்) | පොදු සාධකයක් ඇත (තවාෆුක්) | توافق |
| `tabayun` | no common factor (tabayun) | பொதுக் காரணி இல்லை (தபாயுன்) | පොදු සාධකයක් නැත (තබායුන්) | تباين |
| `MUQASAMA` | sharing as a brother (muqasamah) | சகோதரரைப் போல் பகிர்தல் (முகாஸமா) | සහෝදරයෙකු ලෙස බෙදා ගැනීම (මුකාසමා) | المقاسمة |
| `THIRD` | 1/3 of the estate | சொத்தின் 1/3 | දේපළෙන් 1/3 | ثلث المال |
| `THIRD_RESIDUE` | 1/3 of the remainder | மீதியின் 1/3 | ඉතිරියෙන් 1/3 | ثلث الباقي |
| `SIXTH` | 1/6 of the estate | சொத்தின் 1/6 | දේපළෙන් 1/6 | سدس المال |
| `class1` | Descendants through daughters | மகள்கள் வழி வந்த சந்ததியினர் | දියණියන් හරහා පැවත එන්නන් | أولاد البنات ومن نزل |
| `class2` | Grandparents linked through a mother | தாய் வழி இணைந்த பாட்டன் பாட்டி | මවක් හරහා සම්බන්ධ සීයා සහ ආච්චි | الأجداد والجدات غير الوارثين |
| `class3` | Children of siblings | சகோதர சகோதரிகளின் பிள்ளைகள் | සහෝදර සහෝදරියන්ගේ දරුවන් | أولاد الإخوة والأخوات |
| `class4` | Aunts, uncles and their children | மாமா, மாமி, சித்தி, அவர்களின் பிள்ளைகள் | මාමා, නැන්දා, පුංචි අම්මා සහ ඔවුන්ගේ දරුවන් | العمات والأخوال والخالات وأولادهم |
| `father_side` | The father’s side | தந்தை வழி | පියාගේ පාර්ශවය | جهة الأب |
| `mother_side` | the mother’s side | தாய் வழி | මවගේ පාර්ශවය | جهة الأم |

## engine (99)

| Key | English | Tamil | Sinhala | Arabic |
| --- | --- | --- | --- | --- |
| `debt.shafii` | The estate is short: debts to Allah are paid before debts to people (Shafi‘i) | சொத்து போதாது: மனிதர்களுக்கான கடன்களுக்கு முன் அல்லாஹ்வுக்கான கடன்கள் செலுத்தப்படும் (ஷாஃபிஈ) | දේපළ ප්‍රමාණවත් නැත: මිනිසුන්ට ඇති ණයට පෙර අල්ලාහ්ට ඇති ණය ගෙවයි (ෂාෆිඊ) | المال لا يكفي: تُقدم ديون الله على ديون العباد (الشافعي) |
| `debt.hanbali` | The estate is short: debts to Allah and to people are paid in proportion (Hanbali) | சொத்து போதாது: அல்லாஹ்வுக்கும் மனிதர்களுக்கும் உள்ள கடன்கள் விகிதப்படி செலுத்தப்படும் (ஹன்பலீ) | දේපළ ප්‍රමාණවත් නැත: අල්ලාහ්ට සහ මිනිසුන්ට ඇති ණය සමානුපාතිකව ගෙවයි (හන්බලී) | المال لا يكفي: تُسدد ديون الله والعباد بالتناسب (الحنبلي) |
| `debt.maliki` | The estate is short: debts to people are paid before debts to Allah (Maliki) | சொத்து போதாது: அல்லாஹ்வுக்கான கடன்களுக்கு முன் மனிதர்களுக்கான கடன்கள் செலுத்தப்படும் (மாலிகீ) | දේපළ ප්‍රමාණවත් නැත: අල්ලාහ්ට ඇති ණයට පෙර මිනිසුන්ට ඇති ණය ගෙවයි (මාලිකී) | المال لا يكفي: تُقدم ديون العباد على ديون الله (المالكي) |
| `debt.tier` | Claimed {money:claimed}, left after this {money:left} | கோரியது {money:claimed}, இதன் பின் எஞ்சியது {money:left} | ඉල්ලූ මුදල {money:claimed}, මෙයින් පසු ඉතිරිය {money:left} | المطلوب {money:claimed}، والباقي بعده {money:left} |
| `debt.lapsed` | In Hanafi a debt to Allah lapses at death unless the deceased left it as a bequest | ஹனஃபீ மத்ஹபில், வஸிய்யத் செய்யப்படாவிட்டால் அல்லாஹ்வுக்கான கடன் மரணத்துடன் நீங்கிவிடும் | හනෆී මද්හබයේ, වසිය්‍යාවකින් පවසා නැත්නම් අල්ලාහ්ට ඇති ණය මරණයත් සමඟ අහෝසි වේ | عند الحنفية يسقط دين الله بالموت إلا إذا أوصى به |
| `debt.bequeathed` | Left as a bequest, so {money:paid} of {money:claimed} is paid from the 1/3 (Hanafi) | வஸிய்யத் செய்யப்பட்டதால் {money:claimed} இல் {money:paid} தொகை 1/3 இலிருந்து செலுத்தப்படுகிறது (ஹனஃபீ) | වසිය්‍යාවකින් පවසා ඇති බැවින් {money:claimed} න් {money:paid} ක් 1/3 න් ගෙවයි (හනෆී) | أوصى به، فيُدفع {money:paid} من {money:claimed} من الثلث (الحنفي) |
| `wasf.killing` | This killing bars inheritance: {term:type} | இக்கொலை வாரிசுரிமையைத் தடுக்கிறது: {term:type} | මෙම ඝාතනය උරුමය වළක්වයි: {term:type} | هذا القتل يمنع من الإرث: {term:type} |
| `wasf.killingAllowed` | This killing does not bar inheritance in the {term:school} school: {term:type} | {term:school} மத்ஹபில் இக்கொலை வாரிசுரிமையைத் தடுக்காது: {term:type} | {term:school} මද්හබයේ මෙම ඝාතනය උරුමය නොවළක්වයි: {term:type} | هذا القتل لا يمنع من الإرث في المذهب {term:school}: {term:type} |
| `wasf.religion` | A difference of religion bars inheritance | மார்க்க வேறுபாடு வாரிசுரிமையைத் தடுக்கிறது | ආගමේ වෙනස උරුමය වළක්වයි | اختلاف الدين يمنع من الإرث |
| `flag.killing` | {ids:who}: barred for killing ({term:type}) in the {term:school} school. Confirm with a scholar | {ids:who}: {term:school} மத்ஹபில் கொலை காரணமாகத் தடுக்கப்பட்டார் ({term:type}). அறிஞரிடம் உறுதிப்படுத்துங்கள் | {ids:who}: {term:school} මද්හබයේ ඝාතනය නිසා උරුමය අහිමි විය ({term:type}). විද්වතෙකුගෙන් තහවුරු කරගන්න | {ids:who}: مُنع بسبب القتل ({term:type}) في المذهب {term:school}. تأكد مع عالم |
| `flag.killingAllowed` | {ids:who}: not barred for killing ({term:type}) in the {term:school} school. Confirm with a scholar | {ids:who}: {term:school} மத்ஹபில் கொலை காரணமாகத் தடுக்கப்படவில்லை ({term:type}). அறிஞரிடம் உறுதிப்படுத்துங்கள் | {ids:who}: {term:school} මද්හබයේ ඝාතනය නිසා උරුමය අහිමි නොවේ ({term:type}). විද්වතෙකුගෙන් තහවුරු කරගන්න | {ids:who}: لم يُمنع بسبب القتل ({term:type}) في المذهب {term:school}. تأكد مع عالم |
| `flag.diyah` | {ids:who}: inherits from the estate but not from blood money (diyah). Do not include blood money in this estate | {ids:who}: சொத்தில் வாரிசாவார், இரத்தப் பணத்தில் (தியத்) அல்ல. இரத்தப் பணத்தை இச்சொத்தில் சேர்க்க வேண்டாம் | {ids:who}: දේපළෙන් උරුමය ලබයි, නමුත් ලේ වන්දියෙන් (දියාහ්) නොවේ. ලේ වන්දිය මෙම දේපළට එකතු නොකරන්න | {ids:who}: يرث من المال لا من الدية. لا تُدخل الدية في هذه التركة |
| `siblings.count` | Number of siblings: {n} | சகோதர சகோதரிகளின் எண்ணிக்கை: {n} | සහෝදර සහෝදරියන් ගණන: {n} | عدد الإخوة والأخوات: {n} |
| `blocked` | Blocked by {ids:by} | {ids:by} காரணமாகத் தடுக்கப்பட்டார் (ஹஜ்ப்) | {ids:by} නිසා අවහිර විය (හජ්බ්) | الحاجب: {ids:by} |
| `grandmother.line` | This line of grandmothers does not inherit in the {term:school} school | {term:school} மத்ஹபில் இப்பாட்டி வரிசை வாரிசாகாது | {term:school} මද්හබයේ මෙම ආච්චි පෙළ උරුමය නොලබයි | هذه الجهة من الجدات لا ترث في المذهب {term:school} |
| `flag.grandmotherLine` | {ids:who}: this high grandmother does not inherit in the {term:school} school. Confirm with a scholar | {ids:who}: {term:school} மத்ஹபில் இம்மேல்தலைமுறைப் பாட்டி வாரிசாகார். அறிஞரிடம் உறுதிப்படுத்துங்கள் | {ids:who}: {term:school} මද්හබයේ මෙම ඉහළ පරම්පරාවේ ආච්චි උරුමය නොලබයි. විද්වතෙකුගෙන් තහවුරු කරගන්න | {ids:who}: هذه الجدة العليا لا ترث في المذهب {term:school}. تأكد مع عالم |
| `flag.fatherGrandmother` | {ids:who}: in Hanbali the father or grandfather does not block this grandmother. Confirm with a scholar | {ids:who}: ஹன்பலீ மத்ஹபில் தந்தையோ பாட்டனாரோ இப்பாட்டியைத் தடுப்பதில்லை. அறிஞரிடம் உறுதிப்படுத்துங்கள் | {ids:who}: හන්බලී මද්හබයේ පියා හෝ සීයා මෙම ආච්චි අවහිර නොකරයි. විද්වතෙකුගෙන් තහවුරු කරගන්න | {ids:who}: لا يحجب الأب ولا الجد هذه الجدة عند الحنابلة. تأكد مع عالم |
| `fard.group` | Share of the group: {share} | குழுவின் பங்கு: {share} | කණ්ඩායමේ කොටස: {share} | نصيب الفريق: {share} |
| `asabah` | {share} | {share} | {share} | {share} |
| `awl` | The base {asl} is raised to {to} | அடிப்படை {asl} என்பது {to} ஆக உயர்த்தப்படுகிறது | පදනම {asl} සිට {to} දක්වා වැඩි කෙරේ | عالت المسألة من {asl} إلى {to} |
| `radd` | The surplus {surplus} returns to the fixed-share heirs, but not to a husband or wife. Base: {base} | மிகுதி {surplus} நிர்ணயப் பங்குடையோருக்குத் திரும்புகிறது, கணவருக்கோ மனைவிக்கோ அல்ல. அடிப்படை: {base} | අතිරික්තය {surplus} නියමිත කොටස් හිමියන්ට ආපසු ලැබේ, නමුත් සැමියාට හෝ බිරිඳට නොවේ. පදනම: {base} | الفاضل {surplus} يُرد على أصحاب الفروض غير الزوجين. الأصل: {base} |
| `baitulMal` | Surplus: {surplus} | மிகுதி: {surplus} | අතිරික්තය: {surplus} | الفاضل: {surplus} |
| `flag.soleSpouse` | A husband or wife is the only heir, and there is no functioning Baitul Mal | கணவர் அல்லது மனைவி மட்டுமே வாரிசு; இயங்கும் பைத்துல் மால் இல்லை | එකම උරුමකරු සැමියා හෝ බිරිඳයි; ක්‍රියාත්මක බයිතුල් මාල් එකක් නැත | انفرد أحد الزوجين بالإرث وبيت المال غير منتظم |
| `flag.noHeirs` | There are no heirs and no functioning Baitul Mal. The estate is shown under Baitul Mal | வாரிசுகளும் இல்லை, இயங்கும் பைத்துல் மாலும் இல்லை. சொத்து பைத்துல் மாலின் கீழ் காட்டப்படுகிறது | උරුමකරුවන් ද ක්‍රියාත්මක බයිතුල් මාල් එකක් ද නැත. දේපළ බයිතුල් මාල් යටතේ පෙන්වයි | لا ورثة وبيت المال غير منتظم. تظهر التركة تحت بيت المال |
| `mubarak` | Shares the remainder {share} | மீதி {share} ஐப் பகிர்கின்றனர் | ඉතිරිය {share} බෙදා ගනී | يشترك في الباقي {share} |
| `mashum` | Nothing is left, so both get nothing | எதுவும் எஞ்சவில்லை, எனவே இருவருக்கும் எதுவும் இல்லை | කිසිවක් ඉතිරි නැත, එබැවින් දෙදෙනාටම කිසිවක් නොලැබේ | لم يبق شيء فلا شيء لهما |
| `flag.mashum` | The rule of the unlucky brother was applied to paternal siblings | துர்ப்பாக்கிய சகோதரரின் விதி தந்தை வழிச் சகோதரர்களுக்குப் பயன்படுத்தப்பட்டது | අවාසනාවන්ත සහෝදරයාගේ නීතිය පියා පමණක් එක සහෝදරයන්ට යොදන ලදී | طُبقت قاعدة الأخ المشؤوم على الإخوة لأب |
| `residue.waste` | {share} | {share} | {share} | {share} |
| `asl.relation` | {a} and {b}: {term:rel}. Result: {c} | {a}, {b}: {term:rel}. விளைவு: {c} | {a} සහ {b}: {term:rel}. ප්‍රතිඵලය: {c} | {a} و{b}: {term:rel}. الناتج: {c} |
| `tashih.group` | {ids:who}: {heads} heads share {siham} parts. {heads} and {siham}: {term:rel}. Kept: {kept} | {ids:who}: {heads} பேர் {siham} பங்குகளைப் பகிர்கின்றனர். {heads}, {siham}: {term:rel}. எடுத்துக்கொள்வது: {kept} | {ids:who}: {heads} දෙනෙක් කොටස් {siham} ක් බෙදා ගනිති. {heads} සහ {siham}: {term:rel}. ගන්නා සංඛ්‍යාව: {kept} | {ids:who}: عدد الرؤوس {heads} وسهامهم {siham}. النظر بين {heads} و{siham}: {term:rel}. المثبت: {kept} |
| `tashih.heads` | {a} and {b}: {term:rel}. Result: {c} | {a}, {b}: {term:rel}. விளைவு: {c} | {a} සහ {b}: {term:rel}. ප්‍රතිඵලය: {c} | {a} و{b}: {term:rel}. الناتج: {c} |
| `tashih.whole` | The smallest number that gives everyone whole parts is {times} | ஒவ்வொருவருக்கும் முழுப் பங்குகளைத் தரும் மிகச் சிறிய எண் {times} | සෑම කෙනෙකුටම පූර්ණ කොටස් දෙන කුඩාම සංඛ්‍යාව {times} | جزء السهم، وهو أصغر عدد تصح به سهام الجميع: {times} |
| `tashih` | {base} × {times} = {total} | {base} × {times} = {total} | {base} × {times} = {total} | ⁦{base} × {times} = {total}⁩ |
| `jadd.akdariyyah` | Base 6, raised to 9, corrected to 27: husband 9, mother 6, grandfather 8, sister 4 | அடிப்படை 6, 9 ஆக உயர்ந்து, 27 ஆகத் திருத்தப்பட்டது: கணவர் 9, தாய் 6, பாட்டனார் 8, சகோதரி 4 | පදනම 6, 9 දක්වා වැඩි වී, 27 ලෙස නිවැරදි කෙරේ: සැමියා 9, මව 6, සීයා 8, සහෝදරිය 4 | أصلها 6 وتعول إلى 9 وتصح من 27: للزوج 9، وللأم 6، وللجد 8، وللأخت 4 |
| `jadd.malikiyya` | Without the grandfather the maternal siblings would take the last 1/3 and the brothers nothing. So the grandfather takes the remaining {share}, and the brothers get nothing | பாட்டனார் இல்லாவிட்டால் கடைசி 1/3 ஐத் தாய் வழிச் சகோதரர்கள் பெறுவர், சகோதரர்களுக்கு எதுவும் கிடைக்காது. எனவே எஞ்சிய {share} ஐப் பாட்டனார் பெறுகிறார், சகோதரர்களுக்கு எதுவும் இல்லை | සීයා නොමැතිව නම් අවසාන 1/3 මව පමණක් එක සහෝදරයන් ගන්නා අතර සහෝදරයන්ට කිසිවක් නොලැබේ. එබැවින් ඉතිරි {share} සීයා ගනී, සහෝදරයන්ට කිසිවක් නොලැබේ | لولا الجد لأخذ الإخوة لأم الثلث الأخير ولم يبق للإخوة شيء. فيأخذ الجد الباقي {share} ولا شيء للإخوة |
| `jadd.muaddah` | Full and paternal siblings are all counted against the grandfather: {heads} parts, 2 of them his | உடன்பிறந்த, தந்தை வழிச் சகோதரர்கள் அனைவரும் பாட்டனாருக்கு எதிராக எண்ணப்படுகின்றனர்: {heads} பங்குகள், அவற்றில் 2 அவருடையவை | එකම මව්පිය සහ පියා පමණක් එක සහෝදරයන් සියල්ලන්ම සීයාට එරෙහිව ගණන් ගනී: කොටස් {heads}, ඉන් 2 ක් ඔහුගේය | يُعد الأشقاء والإخوة لأب جميعًا على الجد: {heads} أسهم، له منها 2 |
| `jadd.floor` | After the fixed shares {left} is left. The grandfather takes 1/6 of the estate, and nothing remains for the siblings | நிர்ணயப் பங்குகளுக்குப் பின் {left} எஞ்சுகிறது. பாட்டனார் சொத்தின் 1/6 ஐப் பெறுகிறார்; சகோதரர்களுக்கு எதுவும் எஞ்சவில்லை | නියමිත කොටස්වලින් පසු ඉතිරිය {left}. සීයා දේපළෙන් 1/6 ගනී; සහෝදරයන්ට කිසිවක් ඉතිරි නොවේ | الباقي بعد الفروض {left}. يأخذ الجد سدس المال ولا يبقى للإخوة شيء |
| `jadd.floorNone` | Nothing is left after the fixed shares. The grandfather takes 1/6 of the estate, and nothing remains for the siblings | நிர்ணயப் பங்குகளுக்குப் பின் எதுவும் எஞ்சவில்லை. பாட்டனார் சொத்தின் 1/6 ஐப் பெறுகிறார்; சகோதரர்களுக்கு எதுவும் எஞ்சவில்லை | නියමිත කොටස්වලින් පසු කිසිවක් ඉතිරි නොවේ. සීයා දේපළෙන් 1/6 ගනී; සහෝදරයන්ට කිසිවක් ඉතිරි නොවේ | لم يبق شيء بعد الفروض. يأخذ الجد سدس المال ولا يبقى للإخوة شيء |
| `jadd.whole` | {term:A} = {a}; {term:B} = {b}. Best for the grandfather: {term:best}, {value} | {term:A} = {a}; {term:B} = {b}. பாட்டனாருக்குச் சிறந்தது: {term:best}, {value} | {term:A} = {a}; {term:B} = {b}. සීයාට හොඳම: {term:best}, {value} | {term:A} = {a}؛ {term:B} = {b}. الأحظ للجد: {term:best}، {value} |
| `jadd.wholeTie` | {term:A} = {a}; {term:B} = {b}. Equal: {term:t1} and {term:t2}. He takes {value} | {term:A} = {a}; {term:B} = {b}. சமம்: {term:t1}, {term:t2}. அவர் பெறுவது {value} | {term:A} = {a}; {term:B} = {b}. සමානයි: {term:t1} සහ {term:t2}. ඔහුට ලැබෙන්නේ {value} | {term:A} = {a}؛ {term:B} = {b}. استوى: {term:t1} و{term:t2}. فيأخذ {value} |
| `jadd.rest` | Left after the fixed shares: {left}. {term:A} = {a}; {term:B} = {b}; {term:C} = {c}. Best for the grandfather: {term:best}, {value} | நிர்ணயப் பங்குகளுக்குப் பின் எஞ்சியது: {left}. {term:A} = {a}; {term:B} = {b}; {term:C} = {c}. பாட்டனாருக்குச் சிறந்தது: {term:best}, {value} | නියමිත කොටස්වලින් පසු ඉතිරිය: {left}. {term:A} = {a}; {term:B} = {b}; {term:C} = {c}. සීයාට හොඳම: {term:best}, {value} | الباقي بعد الفروض: {left}. {term:A} = {a}؛ {term:B} = {b}؛ {term:C} = {c}. الأحظ للجد: {term:best}، {value} |
| `jadd.restTie` | Left after the fixed shares: {left}. {term:A} = {a}; {term:B} = {b}; {term:C} = {c}. Equal: {term:t1} and {term:t2}. He takes {value} | நிர்ணயப் பங்குகளுக்குப் பின் எஞ்சியது: {left}. {term:A} = {a}; {term:B} = {b}; {term:C} = {c}. சமம்: {term:t1}, {term:t2}. அவர் பெறுவது {value} | නියමිත කොටස්වලින් පසු ඉතිරිය: {left}. {term:A} = {a}; {term:B} = {b}; {term:C} = {c}. සමානයි: {term:t1} සහ {term:t2}. ඔහුට ලැබෙන්නේ {value} | الباقي بعد الفروض: {left}. {term:A} = {a}؛ {term:B} = {b}؛ {term:C} = {c}. استوى: {term:t1} و{term:t2}. فيأخذ {value} |
| `jadd.restTie3` | Left after the fixed shares: {left}. {term:A} = {a}; {term:B} = {b}; {term:C} = {c}. All three are equal. He takes {value} | நிர்ணயப் பங்குகளுக்குப் பின் எஞ்சியது: {left}. {term:A} = {a}; {term:B} = {b}; {term:C} = {c}. மூன்றும் சமம். அவர் பெறுவது {value} | නියමිත කොටස්වලින් පසු ඉතිරිය: {left}. {term:A} = {a}; {term:B} = {b}; {term:C} = {c}. තුනම සමානයි. ඔහුට ලැබෙන්නේ {value} | الباقي بعد الفروض: {left}. {term:A} = {a}؛ {term:B} = {b}؛ {term:C} = {c}. استوت الثلاثة. فيأخذ {value} |
| `jadd.fullSisters` | Left: {left}. The full sisters take {taken} (at most {limit}), and the paternal siblings {rest} | எஞ்சியது: {left}. உடன்பிறந்த சகோதரிகள் பெறுவது {taken} (அதிகபட்சம் {limit}), தந்தை வழிச் சகோதரர்கள் பெறுவது {rest} | ඉතිරිය: {left}. එකම මව්පිය සහෝදරියන්ට {taken} (උපරිමය {limit}), පියා පමණක් එක සහෝදරයන්ට {rest} | الباقي: {left}. للشقائق {taken} (بحد أقصى {limit})، وللإخوة لأب {rest} |
| `flag.consentIgnored` | Bequest {ids:w}: the consent of {ids:who} was not counted. A minor or legally incompetent heir cannot consent | வஸிய்யத் {ids:w}: {ids:who} என்பவரின் சம்மதம் கணக்கில் கொள்ளப்படவில்லை. சிறுவரோ சட்டத் தகுதியற்ற வாரிசோ சம்மதிக்க முடியாது | වසිය්‍යා {ids:w}: {ids:who} ගේ කැමැත්ත සලකා නොබැලිණි. බාලවයස්කරුවෙකුට හෝ නීතිමය හැකියාව නැති උරුමකරුවෙකුට කැමැත්ත දිය නොහැක | الوصية {ids:w}: لم تُعتبر إجازة {ids:who}. لا تصح الإجازة من الصغير أو فاقد الأهلية |
| `will.consentIgnored` | Bequest {ids:w}: consent counts only from legally competent heirs, after the death | வஸிய்யத் {ids:w}: மரணத்தின் பின் சட்டத் தகுதியுள்ள வாரிசுகள் தரும் சம்மதம் மட்டுமே செல்லும் | වසිය්‍යා {ids:w}: වලංගු වන්නේ මරණයෙන් පසු නීතිමය හැකියාව ඇති උරුමකරුවන් දෙන කැමැත්ත පමණි | الوصية {ids:w}: لا تُعتبر إلا إجازة كامل الأهلية بعد الموت |
| `will.consented` | Bequest {ids:w}: the heirs consented | வஸிய்யத் {ids:w}: வாரிசுகள் சம்மதித்தனர் | වසිය්‍යා {ids:w}: උරුමකරුවන් කැමති විය | الوصية {ids:w}: أجازها الورثة |
| `will.invalid` | Bequest {ids:w}: not valid | வஸிய்யத் {ids:w}: செல்லாது | වසිය්‍යා {ids:w}: අවලංගුයි | الوصية {ids:w}: غير نافذة |
| `will.predeceased` | Bequest {ids:w}: the receiver died before the deceased, so it is void and nothing is paid | வஸிய்யத் {ids:w}: பெறுபவர் மரணித்தவருக்கு முன்பே இறந்ததால் அது செல்லாது, எதுவும் செலுத்தப்படாது | වසිය්‍යා {ids:w}: ලබන්නා මියගිය අයට පෙර මිය ගොස් ඇති බැවින් එය අවලංගු වන අතර කිසිවක් නොගෙවයි | الوصية {ids:w}: مات الموصى له قبل الموصي فبطلت ولا يُدفع شيء |
| `will.soleHeir` | Bequest {ids:w}: the receiver is the only heir and nobody else can consent, so nothing is paid by bequest | வஸிய்யத் {ids:w}: பெறுபவரே ஒரே வாரிசு, சம்மதிக்க வேறு எவரும் இல்லை; எனவே வஸிய்யத் மூலம் எதுவும் செலுத்தப்படாது | වසිය්‍යා {ids:w}: ලබන්නා එකම උරුමකරු වන අතර කැමැත්ත දීමට වෙනත් කිසිවෙකු නැත; එබැවින් වසිය්‍යාවෙන් කිසිවක් නොගෙවයි | الوصية {ids:w}: الموصى له هو الوارث الوحيد ولا يوجد من يجيز، فلا يُدفع شيء بالوصية |
| `will.noResidue` | Bequest {ids:w}: the receiver is an heir for whom nothing was left, and no heir consented, so nothing is paid | வஸிய்யத் {ids:w}: பெறுபவர் எதுவும் எஞ்சாத வாரிசு, எந்த வாரிசும் சம்மதிக்கவில்லை; எனவே எதுவும் செலுத்தப்படாது | වසිය්‍යා {ids:w}: ලබන්නා කිසිවක් ඉතිරි නොවූ උරුමකරුවෙකි, කිසිදු උරුමකරුවෙක් කැමති නොවීය; එබැවින් කිසිවක් නොගෙවයි | الوصية {ids:w}: الموصى له وارث لم يبق له شيء ولم يجزها أحد من الورثة، فلا يُدفع شيء |
| `will.capLifted` | {term:school}: no heirs and no distant relatives were confirmed, so the 1/3 limit does not apply | {term:school}: வாரிசுகளும் தூரத்து உறவினர்களும் இல்லை என உறுதிப்படுத்தப்பட்டதால் 1/3 வரம்பு பொருந்தாது | {term:school}: උරුමකරුවන් හෝ දුර ඥාතීන් නැති බව තහවුරු කළ බැවින් 1/3 සීමාව අදාළ නොවේ | المذهب {term:school}: تأكد عدم وجود ورثة وذوي أرحام، فلا ينطبق حد 1/3 |
| `flag.capNeedsCheck` | {term:school}: a bequest above 1/3 is paid in full only after you confirm that there are no heirs and no distant relatives | {term:school}: வாரிசுகளும் தூரத்து உறவினர்களும் இல்லை என நீங்கள் உறுதிப்படுத்திய பின்னரே 1/3 க்கு மேற்பட்ட வஸிய்யத் முழுமையாகச் செலுத்தப்படும் | {term:school}: උරුමකරුවන් හෝ දුර ඥාතීන් නැති බව ඔබ තහවුරු කළ පසු පමණක් 1/3 ට වැඩි වසිය්‍යාවක් සම්පූර්ණයෙන් ගෙවයි | المذهب {term:school}: لا تنفذ الوصية بأكثر من 1/3 كاملة إلا بعد تأكيدك عدم وجود ورثة وذوي أرحام |
| `flag.spouseBequest` | A sole husband or wife beside a bequest above 1/3. Confirm before you act | ஒரே வாரிசான கணவர் அல்லது மனைவியுடன் 1/3 க்கு மேற்பட்ட வஸிய்யத். செயற்படும் முன் உறுதிப்படுத்துங்கள் | එකම උරුමකරු වන සැමියා හෝ බිරිඳ සමඟ 1/3 ට වැඩි වසිය්‍යාවක්. ක්‍රියා කිරීමට පෙර තහවුරු කරගන්න | انفراد أحد الزوجين مع وصية بأكثر من 1/3. تأكد قبل العمل بها |
| `will.excess` | Bequest {ids:w}: {money:amount} is above the 1/3 allowed. Every heir consented after the death | வஸிய்யத் {ids:w}: அனுமதிக்கப்பட்ட 1/3 ஐ விட {money:amount} அதிகம். மரணத்தின் பின் அனைத்து வாரிசுகளும் சம்மதித்தனர் | වසිය්‍යා {ids:w}: අවසර ඇති 1/3 ට වඩා {money:amount} ක් වැඩිය. මරණයෙන් පසු සියලු උරුමකරුවන් කැමති විය | الوصية {ids:w}: زادت على الثلث المسموح بمقدار {money:amount}. وقد أجازها كل الورثة بعد الموت |
| `flag.hiba` | Each consenting heir gives up only their own part, and the Baitul Mal keeps its share unless a scholar approves otherwise. An heir may add a separate gift (hiba); it is not calculated here | சம்மதித்த ஒவ்வொரு வாரிசும் தமது பகுதியை மட்டுமே விட்டுக்கொடுக்கிறார்; அறிஞர் வேறுவிதமாக அனுமதித்தாலன்றிப் பைத்துல் மால் தனது பங்கை வைத்துக்கொள்ளும். ஒரு வாரிசு தனியாக அன்பளிப்பு (ஹிபா) சேர்க்கலாம்; அது இங்கு கணக்கிடப்படவில்லை | කැමති වූ එක් එක් උරුමකරු අත්හරින්නේ තම කොටස පමණි; විද්වතෙකු වෙනත් ආකාරයකට අනුමත නොකළහොත් බයිතුල් මාල් තම කොටස තබා ගනී. උරුමකරුවෙකුට වෙනම තෑග්ගක් (හිබා) එක් කළ හැක; එය මෙහි ගණනය නොකෙරේ | كل مجيز يتنازل عن حصته وحده، ويبقى لبيت المال نصيبه ما لم يفتِ عالم بغير ذلك. وللوارث أن يهب هبة مستقلة، وهي غير محسوبة هنا |
| `will.share` | Bequest {ids:w}: {money:claim} needs consent. Consenting shares: {portion} × {money:claim} = {money:given}. Each one gives up only their own part | வஸிய்யத் {ids:w}: {money:claim} தொகைக்குச் சம்மதம் தேவை. சம்மதித்த பங்குகள்: {portion} × {money:claim} = {money:given}. ஒவ்வொருவரும் தமது பகுதியை மட்டுமே விட்டுக்கொடுக்கிறார் | වසිය්‍යා {ids:w}: {money:claim} සඳහා කැමැත්ත අවශ්‍යයි. කැමති වූ කොටස්: {portion} × {money:claim} = {money:given}. එක් එක් අය අත්හරින්නේ තම කොටස පමණි | الوصية {ids:w}: يحتاج {money:claim} إلى إجازة. أنصبة المجيزين: {portion} × {money:claim} = {money:given}. وكل واحد يتنازل عن حصته وحده |
| `will.gives` | {ids:who} {share}: {money:amount} | {ids:who} {share}: {money:amount} | {ids:who} {share}: {money:amount} | {ids:who} {share}: {money:amount} |
| `will.recipient` | {ids:who} receives it and gives up nothing | {ids:who} இதைப் பெறுகிறார், எதையும் விட்டுக்கொடுக்கவில்லை | {ids:who} මෙය ලබයි, කිසිවක් අත් නොහරියි | {ids:who}: يأخذ الوصية ولا يتنازل عن شيء |
| `will.unchanged` | Unchanged: {ids:who} | மாற்றமில்லை: {ids:who} | වෙනසක් නැත: {ids:who} | دون تغيير: {ids:who} |
| `will.unchangedBm` | Unchanged: Baitul Mal | மாற்றமில்லை: பைத்துல் மால் | වෙනසක් නැත: බයිතුල් මාල් | دون تغيير: بيت المال |
| `flag.partial` | Bequest {ids:w}: only some heirs consented, so it is paid from their own parts | வஸிய்யத் {ids:w}: சில வாரிசுகள் மட்டுமே சம்மதித்ததால் அவர்களின் பகுதிகளிலிருந்து செலுத்தப்படுகிறது | වසිය්‍යා {ids:w}: සමහර උරුමකරුවන් පමණක් කැමති වූ බැවින් ඔවුන්ගේම කොටස්වලින් ගෙවයි | الوصية {ids:w}: أجازها بعض الورثة فقط فتُدفع من حصصهم |
| `flag.noConsent` | Bequest {ids:w}: it is to an heir, and the consent is missing | வஸிய்யத் {ids:w}: இது வாரிசுக்கானது, சம்மதம் இல்லை | වසිය්‍යා {ids:w}: මෙය උරුමකරුවෙකුටය, කැමැත්ත නැත | الوصية {ids:w}: لوارث ولم تُجز |
| `flag.void` | Bequest {ids:w}: void, because the receiver died first | வஸிய்யத் {ids:w}: செல்லாது, ஏனெனில் பெறுபவர் முன்பே இறந்துவிட்டார் | වසිය්‍යා {ids:w}: ලබන්නා කලින් මිය ගොස් ඇති බැවින් අවලංගුයි | الوصية {ids:w}: باطلة لموت الموصى له قبل الموصي |
| `flag.reducedPartial` | Bequest {ids:w}: reduced, because some heirs did not consent | வஸிய்யத் {ids:w}: சில வாரிசுகள் சம்மதிக்காததால் குறைக்கப்பட்டது | වසිය්‍යා {ids:w}: සමහර උරුමකරුවන් කැමති නොවූ බැවින් අඩු කරන ලදී | الوصية {ids:w}: أُنقصت لأن بعض الورثة لم يجيزوا |
| `flag.reducedBm` | Bequest {ids:w}: reduced, because the Baitul Mal keeps its share | வஸிய்யத் {ids:w}: பைத்துல் மால் தனது பங்கை வைத்துக்கொள்வதால் குறைக்கப்பட்டது | වසිය්‍යා {ids:w}: බයිතුල් මාල් තම කොටස තබා ගන්නා බැවින් අඩු කරන ලදී | الوصية {ids:w}: أُنقصت لأن بيت المال يحتفظ بنصيبه |
| `flag.reducedShort` | Bequest {ids:w}: reduced, because the bequests are more than the estate | வஸிய்யத் {ids:w}: வஸிய்யத்துகள் சொத்தை விட அதிகம் என்பதால் குறைக்கப்பட்டது | වසිය්‍යා {ids:w}: වසිය්‍යා දේපළට වඩා වැඩි බැවින් අඩු කරන ලදී | الوصية {ids:w}: أُنقصت لأن الوصايا أكثر من التركة |
| `flag.reducedCap` | Bequest {ids:w}: reduced to fit the 1/3 limit | வஸிய்யத் {ids:w}: 1/3 வரம்புக்குள் குறைக்கப்பட்டது | වසිය්‍යා {ids:w}: 1/3 සීමාවට ගැළපෙන සේ අඩු කරන ලදී | الوصية {ids:w}: أُنقصت إلى حد 1/3 |
| `will.cap` | Bequest {ids:w}: claimed {money:claimed}, paid {money:paid}, limit {money:cap} | வஸிய்யத் {ids:w}: கோரியது {money:claimed}, செலுத்தியது {money:paid}, வரம்பு {money:cap} | වසිය්‍යා {ids:w}: ඉල්ලූ {money:claimed}, ගෙවූ {money:paid}, සීමාව {money:cap} | الوصية {ids:w}: المطلوب {money:claimed}، والمدفوع {money:paid}، والحد {money:cap} |
| `flag.insolvent` | The estate does not cover all payments | அனைத்தையும் செலுத்தச் சொத்து போதாது | සියල්ල ගෙවීමට දේපළ ප්‍රමාණවත් නැත | التركة لا تغطي كل المدفوعات |
| `flag.dust` | An indivisible unit was given by a fixed order | பிரிக்க முடியாத அலகு நிலையான வரிசைப்படி கொடுக்கப்பட்டது | බෙදිය නොහැකි ඒකකයක් නියමිත අනුපිළිවෙළකට දෙන ලදී | أُعطيت وحدة لا تنقسم وفق ترتيب ثابت |
| `kin.excluded` | Excluded by {ids:by} | {ids:by} காரணமாக விலக்கப்பட்டார் | {ids:by} නිසා බැහැර විය | حجبه: {ids:by} |
| `kin.treasury` | Classical {term:school} view: distant relatives do not inherit, and the surplus goes to the Baitul Mal | பாரம்பரிய {term:school} கருத்து: தூரத்து உறவினர்கள் வாரிசாகார்; மிகுதி பைத்துல் மாலுக்குச் செல்லும் | සම්ප්‍රදායික {term:school} මතය: දුර ඥාතීන්ට උරුමය නොලැබේ; අතිරික්තය බයිතුල් මාල් වෙත යයි | المشهور عند متقدمي المذهب {term:school}: لا يرث ذوو الأرحام، والفاضل لبيت المال |
| `flag.kinUnsure` | {ids:who}: counted as a distant relative who gets nothing. Do not use this result for a great-grandfather | {ids:who}: எதுவும் பெறாத தூரத்து உறவினராகக் கணக்கிடப்பட்டார். கொள்ளுத் தாத்தாவுக்கு இம்முடிவைப் பயன்படுத்த வேண்டாம் | {ids:who}: කිසිවක් නොලබන දුර ඥාතියෙකු ලෙස සලකන ලදී. පියාගේ සීයා සඳහා මෙම ප්‍රතිඵලය භාවිත නොකරන්න | {ids:who}: حُسب من ذوي الأرحام ولا شيء له. لا تستعمل هذه النتيجة إن كان أبا الجد |
| `flag.kinUnknown` | Distant relatives inherit before the Baitul Mal. Confirm that there are none | பைத்துல் மாலுக்கு முன் தூரத்து உறவினர்கள் வாரிசாவர். எவரும் இல்லை என உறுதிப்படுத்துங்கள் | බයිතුල් මාල් වෙත පෙර දුර ඥාතීන් උරුමය ලබයි. කිසිවෙකු නැති බව තහවුරු කරගන්න | يرث ذوو الأرحام قبل بيت المال. تأكد من عدم وجود أحد منهم |
| `flag.kinMethod` | Distant relatives share by the method of later {term:school} scholars (tanzil). Confirm with a scholar | பிற்கால {term:school} அறிஞர்களின் முறைப்படி (தன்ஸீல்) தூரத்து உறவினர்கள் பகிர்கின்றனர். அறிஞரிடம் உறுதிப்படுத்துங்கள் | දුර ඥාතීන් බෙදා ගන්නේ පසුකාලීන {term:school} විද්වතුන්ගේ ක්‍රමයටය (තන්සීල්). විද්වතෙකුගෙන් තහවුරු කරගන්න | يرث ذوو الأرحام بطريقة التنزيل عند متأخري المذهب {term:school}. تأكد مع عالم |
| `flag.kinHanafi` | Distant relatives share by the view of Abu Yusuf. Muhammad ibn al-Hasan counts in another way, which can change the shares. Confirm with a scholar | அபூ யூஸுஃப் அவர்களின் கருத்துப்படி தூரத்து உறவினர்கள் பகிர்கின்றனர். முஹம்மத் இப்னுல் ஹஸன் வேறு முறையில் கணக்கிடுகிறார், அது பங்குகளை மாற்றலாம். அறிஞரிடம் உறுதிப்படுத்துங்கள் | දුර ඥාතීන් බෙදා ගන්නේ අබූ යූසුෆ්ගේ මතය අනුවය. මුහම්මද් ඉබ්නුල් හසන් වෙනත් ආකාරයකට ගණන් කරන අතර එයින් කොටස් වෙනස් විය හැක. විද්වතෙකුගෙන් තහවුරු කරගන්න | قُسم على ذوي الأرحام بقول أبي يوسف. ولمحمد بن الحسن طريقة أخرى قد تغيّر الأنصبة. تأكد مع عالم |
| `kin.spouse` | The husband or wife takes the full fixed share. Distant relatives take the remaining {left} | கணவர் அல்லது மனைவி முழு நிர்ணயப் பங்கைப் பெறுகிறார். எஞ்சிய {left} ஐத் தூரத்து உறவினர்கள் பெறுகின்றனர் | සැමියා හෝ බිරිඳ සම්පූර්ණ නියමිත කොටස ගනී. ඉතිරි {left} දුර ඥාතීන් ගනිති | يأخذ الزوج أو الزوجة الفرض كاملًا، ولذوي الأرحام الباقي {left} |
| `kin.class` | Class that comes first: {term:class} | முதலில் வரும் வகுப்பு: {term:class} | පළමුව එන පන්තිය: {term:class} | الصنف المقدم: {term:class} |
| `kin.nearest` | The nearest come first (steps: {links}) | மிக நெருங்கியவர்களுக்கு முன்னுரிமை (படிகள்: {links}) | සමීපතම අයට මුල් තැන (පියවර: {links}) | يُقدم الأقرب درجة (الدرجات: {links}) |
| `kin.throughHeir` | At the same distance, those linked through an heir come first | சம தூரத்தில், வாரிசு ஒருவர் வழியாக இணைந்தவர்களுக்கு முன்னுரிமை | සමාන දුරකදී, උරුමකරුවෙකු හරහා සම්බන්ධ වූවන්ට මුල් තැන | عند تساوي الدرجة يُقدم من يدلي بوارث |
| `kin.strength` | At the same distance, the stronger tie comes first: full, then paternal, then maternal | சம தூரத்தில், வலுவான உறவுக்கு முன்னுரிமை: உடன்பிறந்தவர், பின்னர் தந்தை வழி, பின்னர் தாய் வழி | සමාන දුරකදී, ශක්තිමත් සබඳතාවට මුල් තැන: එකම මව්පිය, පසුව පියා, පසුව මව | عند تساوي الدرجة يُقدم الأقوى قرابة: من الأبوين ثم من الأب ثم من الأم |
| `kin.sides` | {term:A} takes 2/3, {term:B} takes 1/3 | {term:A} 2/3, {term:B} 1/3 பெறுகின்றன | {term:A} 2/3 ද, {term:B} 1/3 ද ගනී | {term:A}: 2/3، {term:B}: 1/3 |
| `kin.oneSide` | All of it goes to: {term:A} | அனைத்தும் செல்வது: {term:A} | සියල්ල යන්නේ: {term:A} | الكل: {term:A} |
| `kin.heads` | Shared 2:1, male to female: {ids:who} | ஆணுக்கு இரண்டு, பெண்ணுக்கு ஒன்று எனப் பகிரப்படுகிறது: {ids:who} | පිරිමියෙකුට දෙකක්, ගැහැනියකට එකක් ලෙස බෙදේ: {ids:who} | للذكر مثل حظ الأنثيين بين: {ids:who} |
| `kin.place` | {ids:who}: in the place of {term:heir}, whose share is {share} | {ids:who}: {term:heir} இடத்தில், அப்பங்கு {share} | {ids:who}: {term:heir} වෙනුවට, එම කොටස {share} | {ids:who}: بمنزلة {term:heir}، ونصيبه {share} |
| `kin.placeBlocked` | {ids:who}: in the place of {term:heir}, who is blocked here | {ids:who}: {term:heir} இடத்தில், அவர் இங்கு தடுக்கப்பட்டுள்ளார் | {ids:who}: {term:heir} වෙනුවට, එම අය මෙහි අවහිර වී ඇත | {ids:who}: بمنزلة {term:heir}، وهو محجوب هنا |
| `kin.reach` | Those who reach an heir in the fewest steps come first (steps: {steps}) | மிகக் குறைந்த படிகளில் வாரிசை அடைபவர்களுக்கு முன்னுரிமை (படிகள்: {steps}) | අඩුම පියවරවලින් උරුමකරුවෙකු වෙත ළඟා වන අයට මුල් තැන (පියවර: {steps}) | يُقدم الأسبق إلى الوارث (الدرجات: {steps}) |
| `kin.reachLine` | On the same line, those who reach an heir in the fewest steps come first (steps: {steps}) | ஒரே வழியில், மிகக் குறைந்த படிகளில் வாரிசை அடைபவர்களுக்கு முன்னுரிமை (படிகள்: {steps}) | එකම පෙළේ, අඩුම පියවරවලින් උරුමකරුවෙකු වෙත ළඟා වන අයට මුල් තැන (පියවර: {steps}) | في الجهة الواحدة يُقدم الأسبق إلى الوارث (الدرجات: {steps}) |
| `kin.rest` | Shared only among: {ids:who} | இவர்களிடையே மட்டும் பகிரப்படுகிறது: {ids:who} | බෙදා ගන්නේ මොවුන් අතර පමණි: {ids:who} | يُقسم بين هؤلاء فقط: {ids:who} |
| `no.wajibah` | An obligatory bequest (wasiyyah wajibah) is not calculated | கட்டாய வஸிய்யத் (வஸிய்யத் வாஜிபா) கணக்கிடப்படுவதில்லை | අනිවාර්ය වසිය්‍යාවක් (වසිය්‍යා වාජිබා) ගණනය නොකෙරේ | الوصية الواجبة غير محسوبة |
| `no.haml` | An unborn child may inherit. Open Scenarios to see what to hold | பிறக்காத குழந்தை வாரிசாகலாம். எதை நிறுத்தி வைப்பது எனப் பார்க்கச் சிறப்புச் சூழல்களைத் திறக்கவும் | නූපන් දරුවෙකුට උරුමය ලැබිය හැක. රඳවා තැබිය යුතු දේ බැලීමට විශේෂ තත්ත්වයන් විවෘත කරන්න | قد يرث جنين لم يولد. افتح الحالات الخاصة لمعرفة ما يوقف |
| `no.mafqud` | A possible heir is missing. Open Scenarios to see what to hold | வாரிசாகக்கூடிய ஒருவர் காணாமற்போயுள்ளார். எதை நிறுத்தி வைப்பது எனப் பார்க்கச் சிறப்புச் சூழல்களைத் திறக்கவும் | උරුමය ලැබිය හැකි කෙනෙක් අතුරුදන් වී ඇත. රඳවා තැබිය යුතු දේ බැලීමට විශේෂ තත්ත්වයන් විවෘත කරන්න | يوجد وارث محتمل مفقود. افتح الحالات الخاصة لمعرفة ما يوقف |
| `no.deeper` | {ids:who}: choose the exact relation under Further generations | {ids:who}: மேலும் தலைமுறைகள் பகுதியில் சரியான உறவைத் தெரிவு செய்யுங்கள் | {ids:who}: තවත් පරම්පරා යටතේ නිවැරදි ඥාතිත්වය තෝරන්න | {ids:who}: اختر القرابة بدقة من قسم درجات أبعد |
| `no.kinHere` | {ids:who}: may be a distant relative who inherits here. Choose the exact relation | {ids:who}: இங்கு வாரிசாகும் தூரத்து உறவினராக இருக்கலாம். சரியான உறவைத் தெரிவு செய்யுங்கள் | {ids:who}: මෙහි උරුමය ලබන දුර ඥාතියෙකු විය හැක. නිවැරදි ඥාතිත්වය තෝරන්න | {ids:who}: قد يكون من ذوي الأرحام الوارثين هنا. اختر القرابة بدقة |
| `no.kinKind` | {ids:who}: choose the exact relation | {ids:who}: சரியான உறவைத் தெரிவு செய்யுங்கள் | {ids:who}: නිවැරදි ඥාතිත්වය තෝරන්න | {ids:who}: اختر القرابة بدقة |
| `no.kinExist` | Distant relatives inherit here. Add them on the Heirs page to see their shares | இங்கு தூரத்து உறவினர்கள் வாரிசாகின்றனர். அவர்களின் பங்குகளைப் பார்க்க வாரிசுகள் பக்கத்தில் சேர்க்கவும் | මෙහි දුර ඥාතීන් උරුමය ලබයි. ඔවුන්ගේ කොටස් බැලීමට උරුමකරුවන් පිටුවේ එක් කරන්න | يرث ذوو الأرحام هنا. أضفهم في صفحة الورثة لمعرفة أنصبتهم |
| `bad.input` | An entry cannot be calculated. Check the relatives and the amounts | உள்ளிட்ட ஒன்றைக் கணக்கிட முடியவில்லை. உறவினர்களையும் தொகைகளையும் சரிபாருங்கள் | ඇතුළත් කළ දෙයක් ගණනය කළ නොහැක. ඥාතීන් සහ මුදල් පරීක්ෂා කරන්න | تعذر حساب أحد المدخلات. راجع الأقارب والمبالغ |
| `bad.grandmother` | The same grandmother is listed twice. Each family path is one person | ஒரே பாட்டி இருமுறை பட்டியலிடப்பட்டுள்ளார். ஒவ்வொரு குடும்ப வழியும் ஒருவரைக் குறிக்கும் | එකම ආච්චි දෙවරක් ලැයිස්තුගත කර ඇත. එක් එක් පවුල් මාර්ගය එක් පුද්ගලයෙකි | ذُكرت الجدة نفسها مرتين. كل سلسلة نسب شخص واحد |
