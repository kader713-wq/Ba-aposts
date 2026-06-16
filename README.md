
```html
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>صانع قوالب إنستغرام لصفحات أخبار برشلونة</title>
    <!-- استيراد خطوط جوجل (خط القاهرة المميز للتصاميم الرياضية) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;600;700;800;900&display=swap" rel="stylesheet">
    <!-- مكتبة Tailwind CSS للتنسيق السريع والعصري -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- مكتبة الأيقونات Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        body {
            font-family: 'Cairo', sans-serif;
            background-color: #0b0f19;
            color: #f3f4f6;
        }
        /* تحسين مظهر شريط التمرير */
        ::-webkit-scrollbar {
            width: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #0f172a;
        }
        ::-webkit-scrollbar-thumb {
            background: #1e293b;
            border-radius: 3px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #334155;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col justify-between">

    <!-- الرأس (Header) -->
    <header class="border-b border-slate-800 bg-slate-950/80 backdrop-blur sticky top-0 z-50 px-4 py-3">
        <div class="max-w-7xl mx-auto flex items-center justify-between">
            <div class="flex items-center gap-3">
                <!-- شعار مبسط مستوحى من ألوان البارسا -->
                <div class="flex h-10 w-10 items-center justify-center rounded-lg bg-gradient-to-br from-[#004D98] to-[#A50044] p-0.5 shadow-lg shadow-blue-500/10">
                    <div class="flex h-full w-full items-center justify-center rounded-[6px] bg-slate-950 text-[#EDBB00] font-black text-xs">FCB</div>
                </div>
                <div>
                    <h1 class="font-black text-lg tracking-wide bg-gradient-to-r from-white via-slate-200 to-[#EDBB00] bg-clip-text text-transparent">صانع قوالب البارسا</h1>
                    <p class="text-[10px] text-slate-400">صمم منشورات إنستغرام احترافية لصفحتك بثوانٍ</p>
                </div>
            </div>
            <div class="flex items-center gap-2">
                <span class="inline-flex items-center gap-1 rounded-full bg-[#A50044]/20 px-2 py-1 text-xs font-medium text-red-400 border border-[#A50044]/30 animate-pulse">
                    <span class="h-1.5 w-1.5 rounded-full bg-red-500"></span>
                    نسخة 2026 الاحترافية
                </span>
            </div>
        </div>
    </header>

    <!-- المحتوى الرئيسي -->
    <main class="max-w-7xl mx-auto p-4 md:p-6 lg:p-8 w-full grid grid-cols-1 lg:grid-cols-12 gap-8 items-start flex-grow">
        
        <!-- لوحة التحكم وتعديل البيانات (يسار الشاشة أو أسفلها في الموبايل) -->
        <section class="lg:col-span-5 bg-slate-900/90 border border-slate-800 p-5 rounded-2xl shadow-xl space-y-6">
            <h2 class="text-lg font-bold text-slate-100 flex items-center gap-2 border-b border-slate-800 pb-3">
                <i data-lucide="sliders" class="w-5 h-5 text-[#EDBB00]"></i>
                أدوات التحكم بالتصميم
            </h2>

            <!-- خيار نمط القالب -->
            <div>
                <label class="block text-sm font-semibold text-slate-300 mb-2">نوع التصميم / القالب</label>
                <div class="grid grid-cols-2 gap-2">
                    <button onclick="setTemplate('breaking')" id="btn-breaking" class="template-btn p-2.5 rounded-xl border text-xs font-bold transition-all flex flex-col items-center gap-1 bg-[#A50044]/10 border-[#A50044] text-white">
                        <i data-lucide="zap" class="w-4 h-4 text-[#EDBB00]"></i>
                        خبر عاجل
                    </button>
                    <button onclick="setTemplate('matchday')" id="btn-matchday" class="template-btn p-2.5 rounded-xl border text-xs font-bold transition-all flex flex-col items-center gap-1 bg-slate-950/40 border-slate-800 text-slate-400 hover:border-slate-700">
                        <i data-lucide="swords" class="w-4 h-4"></i>
                        يوم المباراة
                    </button>
                    <button onclick="setTemplate('quote')" id="btn-quote" class="template-btn p-2.5 rounded-xl border text-xs font-bold transition-all flex flex-col items-center gap-1 bg-slate-950/40 border-slate-800 text-slate-400 hover:border-slate-700">
                        <i data-lucide="quote" class="w-4 h-4"></i>
                        تصريح لاعب/مدرب
                    </button>
                    <button onclick="setTemplate('official')" id="btn-official" class="template-btn p-2.5 rounded-xl border text-xs font-bold transition-all flex flex-col items-center gap-1 bg-slate-950/40 border-slate-800 text-slate-400 hover:border-slate-700">
                        <i data-lucide="shield-alert" class="w-4 h-4"></i>
                        بيان رسمي
                    </button>
                </div>
            </div>

            <!-- الحقول النصية للتعديل -->
            <div class="space-y-4">
                <!-- شارة أو تصنيف علوي -->
                <div>
                    <label class="block text-xs font-bold text-slate-400 mb-1.5">التصنيف العلوي (مثال: عاجل، بيان، انتقال)</label>
                    <input type="text" id="input-tag" oninput="updatePreview()" value="أخبار الانتقالات" 
                        class="w-full bg-slate-950 border border-slate-800 rounded-lg px-3 py-2 text-sm text-slate-200 focus:outline-none focus:border-blue-500">
                </div>

                <!-- العنوان الرئيسي -->
                <div>
                    <label class="block text-xs font-bold text-slate-400 mb-1.5">العنوان الرئيسي</label>
                    <textarea id="input-title" oninput="updatePreview()" rows="2" 
                        class="w-full bg-slate-950 border border-slate-800 rounded-lg px-3 py-2 text-sm text-slate-200 focus:outline-none focus:border-blue-500 resize-none">رسمياً: نادي برشلونة يحسم صفقة الموهبة القادمة!</textarea>
                </div>

                <!-- تفاصيل الخبر / النص المساعد -->
                <div>
                    <label class="block text-xs font-bold text-slate-400 mb-1.5">التفاصيل أو النص المساعد</label>
                    <textarea id="input-body" oninput="updatePreview()" rows="3" 
                        class="w-full bg-slate-950 border border-slate-800 rounded-lg px-3 py-2 text-sm text-slate-200 focus:outline-none focus:border-blue-500 resize-none">اللاعب وقع على عقد يمتد لخمس سنوات قادمة بشرط جزائي يبلغ مليار يورو، ومن المتوقع الإعلان الرسمي خلال الساعات القادمة.</textarea>
                </div>

                <!-- اسم صاحب التصريح (يظهر فقط في قالب التصريح) -->
                <div id="author-container" class="hidden">
                    <label class="block text-xs font-bold text-slate-400 mb-1.5">صاحب التصريح / الكاتب</label>
                    <input type="text" id="input-author" oninput="updatePreview()" value="هانز فليك - مؤتمر صحفي" 
                        class="w-full bg-slate-950 border border-slate-800 rounded-lg px-3 py-2 text-sm text-slate-200 focus:outline-none focus:border-blue-500">
                </div>

                <!-- تفاصيل المباراة (تظهر فقط في قالب يوم المباراة) -->
                <div id="matchday-container" class="hidden grid grid-cols-2 gap-2">
                    <div>
                        <label class="block text-xs font-bold text-slate-400 mb-1.5">الخصم (اسم الفريق)</label>
                        <input type="text" id="match-opponent" oninput="updatePreview()" value="ريال مدريد" 
                            class="w-full bg-slate-950 border border-slate-800 rounded-lg px-3 py-2 text-sm text-slate-200 focus:outline-none focus:border-blue-500">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-400 mb-1.5">الملعب والتوقيت</label>
                        <input type="text" id="match-info" oninput="updatePreview()" value="الدوري الإسباني - 10:00 م" 
                            class="w-full bg-slate-950 border border-slate-800 rounded-lg px-3 py-2 text-sm text-slate-200 focus:outline-none focus:border-blue-500">
                    </div>
                </div>
            </div>

            <!-- التحكم بالخلفية والصورة -->
            <div class="space-y-4 pt-2 border-t border-slate-800">
                <h3 class="text-xs font-black text-slate-400 uppercase tracking-wider">صورة الخلفية / العنصر الأساسي</h3>
                
                <!-- مصدر الصورة -->
                <div class="grid grid-cols-2 gap-2">
                    <button onclick="setImageSource('preset')" id="btn-src-preset" class="p-2 rounded-lg text-xs font-bold bg-blue-500/10 border border-blue-500/30 text-blue-400">
                        مكتبة صور البارسا
                    </button>
                    <button onclick="setImageSource('url')" id="btn-src-url" class="p-2 rounded-lg text-xs font-bold bg-slate-950 border border-slate-800 text-slate-400 hover:border-slate-700">
                        رابط صورة مخصص
                    </button>
                </div>

                <!-- اختيار الصور الجاهزة -->
                <div id="preset-images-wrapper" class="grid grid-cols-4 gap-2">
                    <button onclick="setPresetImage('logo')" class="preset-img-btn border-2 border-blue-500 p-0.5 rounded-lg overflow-hidden h-14 bg-slate-950 relative">
                        <div class="absolute inset-0 bg-contain bg-center bg-no-repeat" style="background-image: url('https://upload.wikimedia.org/wikipedia/en/thumb/4/47/FC_Barcelona_(crest).svg/1200px-FC_Barcelona_(crest).svg.png')"></div>
                    </button>
                    <button onclick="setPresetImage('campnou')" class="preset-img-btn border-2 border-transparent p-0.5 rounded-lg overflow-hidden h-14 bg-slate-950 relative">
                        <div class="absolute inset-0 bg-cover bg-center" style="background-image: url('https://images.unsplash.com/photo-1522778119026-d647f0596c20?auto=format&fit=crop&w=400&q=80')"></div>
                    </button>
                    <button onclick="setPresetImage('stadium_dark')" class="preset-img-btn border-2 border-transparent p-0.5 rounded-lg overflow-hidden h-14 bg-slate-950 relative">
                        <div class="absolute inset-0 bg-cover bg-center" style="background-image: url('https://images.unsplash.com/photo-1508098682722-e99c43a406b2?auto=format&fit=crop&w=400&q=80')"></div>
                    </button>
                    <button onclick="setPresetImage('gavi')" class="preset-img-btn border-2 border-transparent p-0.5 rounded-lg overflow-hidden h-14 bg-slate-950 relative">
                        <div class="absolute inset-0 bg-cover bg-center" style="background-image: url('https://images.unsplash.com/photo-1579952362874-3a564168864c?auto=format&fit=crop&w=400&q=80')"></div>
                    </button>
                </div>

                <!-- إدخال رابط مخصص -->
                <div id="url-image-wrapper" class="hidden">
                    <input type="text" id="input-image-url" oninput="onCustomUrlChange()" placeholder="ضع رابط الصورة هنا (JPG أو PNG)" 
                        class="w-full bg-slate-950 border border-slate-800 rounded-lg px-3 py-2 text-xs text-slate-200 focus:outline-none focus:border-blue-500">
                    <p class="text-[10px] text-slate-500 mt-1">تأكد من استخدام روابط صور مباشرة وصالحة لتجنب المشاكل أثناء التحميل.</p>
                </div>
            </div>

            <!-- معلومات إضافية للتخصيص -->
            <div class="pt-2 border-t border-slate-800 flex items-center justify-between text-xs text-slate-400">
                <span class="flex items-center gap-1">
                    <input type="checkbox" id="toggle-watermark" checked onchange="updatePreview()" class="rounded bg-slate-950 border-slate-800 text-blue-500 focus:ring-0">
                    إضافة معرف الصفحة تلقائياً
                </span>
                <input type="text" id="input-handle" oninput="updatePreview()" value="@FCB_News_Ar" 
                    class="w-24 bg-slate-950 border border-slate-800 rounded px-1.5 py-0.5 text-[11px] text-[#EDBB00] text-center focus:outline-none">
            </div>

            <!-- زر التنزيل السريع -->
            <button onclick="downloadPost()" class="w-full bg-gradient-to-r from-[#A50044] to-[#004D98] hover:opacity-95 text-white font-bold py-3 px-4 rounded-xl flex items-center justify-center gap-2 shadow-lg transition-transform active:scale-[0.98]">
                <i data-lucide="download" class="w-5 h-5"></i>
                تحميل القالب بجودة عالية (1080x1080)
            </button>
        </section>

        <!-- لوحة العرض والمعاينة (يمين الشاشة) -->
        <section class="lg:col-span-7 flex flex-col items-center justify-center space-y-4">
            <div class="w-full max-w-[500px]">
                <div class="flex items-center justify-between mb-2">
                    <span class="text-xs font-bold text-slate-400 flex items-center gap-1">
                        <span class="h-2 w-2 rounded-full bg-emerald-500 inline-block"></span>
                        معاينة حية للمنشور (Instagram 1:1)
                    </span>
                    <span class="text-[10px] bg-slate-800 px-2 py-0.5 rounded text-slate-300">الدقة الحقيقية: 1080 × 1080</span>
                </div>

                <!-- إطار المنشور التفاعلي لمحاكاة إنستغرام -->
                <div class="border border-slate-800 rounded-2xl p-3 bg-slate-950 shadow-2xl">
                    <div class="flex items-center justify-between pb-2 mb-2 border-b border-slate-900 text-xs">
                        <div class="flex items-center gap-2">
                            <div class="h-6 w-6 rounded-full bg-gradient-to-tr from-yellow-500 to-red-600 p-[1.5px]">
                                <div class="h-full w-full rounded-full bg-slate-950 flex items-center justify-center text-[8px] font-bold text-yellow-500">FCB</div>
                            </div>
                            <span class="font-bold text-slate-200" id="preview-header-handle">@FCB_News_Ar</span>
                        </div>
                        <i data-lucide="more-horizontal" class="w-4 h-4 text-slate-400"></i>
                    </div>

                    <!-- الحاوية المرئية للقالب (التي سيتم رسمها على الكانفاس) -->
                    <div id="instagram-post-card" class="relative w-full aspect-square bg-slate-900 rounded-lg overflow-hidden shadow-inner flex flex-col justify-between p-8 select-none">
                        
                        <!-- الطبقة الأساسية لصورة الخلفية والمؤثرات الجمالية لبرشلونة -->
                        <div id="bg-image-layer" class="absolute inset-0 bg-cover bg-center transition-all duration-300 z-0"></div>
                        
                        <!-- طبقة التدرج اللوني لحماية تباين النصوص وتأثير البلاوغرانا الفني -->
                        <div id="overlay-layer" class="absolute inset-0 bg-gradient-to-t from-slate-950 via-slate-950/80 to-transparent z-10"></div>
                        
                        <!-- خطوط وعناصر زينة مستوحاة من ألوان برشلونة (تتغير حسب النمط) -->
                        <div id="barca-stripes" class="absolute top-0 right-0 left-0 h-2 bg-gradient-to-r from-[#004D98] via-[#A50044] to-[#EDBB00] z-20"></div>

                        <!-- المحتوى العلوي: التصنيف والشعار الرسمي -->
                        <div class="relative z-20 flex justify-between items-start">
                            <!-- شارة التصنيف الملونة -->
                            <span id="card-badge" class="px-3 py-1 text-xs font-extrabold uppercase tracking-wide rounded-md bg-[#A50044] text-white shadow-md border-r-4 border-[#EDBB00] transition-all">
                                عاجل
                            </span>
                            
                            <!-- شعار البارسا المرسوم هندسياً أو المستورد بشكل أنيق جداً -->
                            <div class="h-10 w-10 flex items-center justify-center bg-slate-950/90 rounded-xl p-1.5 border border-slate-800 shadow-md">
                                <img src="https://upload.wikimedia.org/wikipedia/en/thumb/4/47/FC_Barcelona_(crest).svg/1200px-FC_Barcelona_(crest).svg.png" 
                                     alt="شعار برشلونة" 
                                     class="h-full w-full object-contain"
                                     onerror="this.src='https://placehold.co/100x100/A50044/EDBB00?text=FCB'">
                            </div>
                        </div>

                        <!-- محتوى مباراة خاص (يظهر كعنصر عائم ومتحرك بمرونة) -->
                        <div id="card-match-widget" class="relative z-20 hidden my-auto flex flex-col items-center justify-center bg-slate-950/80 border border-slate-800 rounded-xl p-4 max-w-sm mx-auto backdrop-blur-sm shadow-xl">
                            <div class="flex items-center gap-6 justify-center">
                                <div class="flex flex-col items-center">
                                    <img src="https://upload.wikimedia.org/wikipedia/en/thumb/4/47/FC_Barcelona_(crest).svg/1200px-FC_Barcelona_(crest).svg.png" class="h-12 w-12 object-contain" alt="Barca">
                                    <span class="text-xs font-bold text-slate-300 mt-1">برشلونة</span>
                                </div>
                                <span class="text-xl font-black text-[#EDBB00] animate-pulse">VS</span>
                                <div class="flex flex-col items-center">
                                    <!-- صورة بديلة للمنافس مع توليد ديناميكي لرمز أنيق -->
                                    <div class="h-12 w-12 rounded-full bg-slate-800 flex items-center justify-center border border-slate-700 text-lg font-bold text-slate-100" id="opponent-logo-placeholder">
                                        R
                                    </div>
                                    <span class="text-xs font-bold text-slate-300 mt-1" id="card-opponent-name">ريال مدريد</span>
                                </div>
                            </div>
                            <div id="card-match-meta" class="text-[10px] text-slate-400 mt-3 font-semibold px-2 py-0.5 bg-slate-900 rounded-full border border-slate-800">
                                الدوري الإسباني - 10:00 م
                            </div>
                        </div>

                        <!-- المحتوى السفلي: الأخبار والنصوص والتصريحات -->
                        <div class="relative z-20 space-y-3">
                            <!-- اقتباسات مخصصة (تظهر كخلفية فنية عند اختيار نمط تصريح) -->
                            <div id="quote-mark" class="hidden text-6xl text-[#EDBB00]/20 font-serif leading-none h-4 -mb-2">“</div>

                            <!-- العنوان والوصف -->
                            <div class="space-y-2">
                                <h3 id="card-title" class="text-xl md:text-2xl font-black text-white leading-snug tracking-normal text-shadow drop-shadow-md">
                                    رسمياً: نادي برشلونة يحسم صفقة الموهبة القادمة!
                                </h3>
                                <p id="card-body" class="text-xs md:text-sm text-slate-300 font-semibold leading-relaxed">
                                    اللاعب وقع على عقد يمتد لخمس سنوات قادمة بشرط جزائي يبلغ مليار يورو، ومن المتوقع الإعلان الرسمي خلال الساعات القادمة.
                                </p>
                            </div>

                            <!-- صاحب التصريح في حال وجوده -->
                            <div id="card-author" class="hidden text-xs text-[#EDBB00] font-bold border-r-2 border-[#EDBB00] pr-2">
                                هانز فليك - مؤتمر صحفي
                            </div>

                            <!-- تذييل المنشور: المعرف وشريط مزخرف مخصص لمنع السرقة الفكرية -->
                            <div class="pt-3 border-t border-slate-800 flex items-center justify-between text-[10px] text-slate-400">
                                <span id="card-handle" class="font-extrabold text-[#EDBB00]/90">@FCB_News_Ar</span>
                                <span class="flex items-center gap-1 font-semibold opacity-75">
                                    <span class="w-1.5 h-1.5 bg-red-600 rounded-full"></span>
                                    برشلونة أولاً دائماً
                                </span>
                            </div>
                        </div>
                    </div>

                    <!-- تفاعل وهمي للتناسق مع إنستغرام -->
                    <div class="flex items-center justify-between pt-3 text-slate-400 text-xs">
                        <div class="flex items-center gap-3">
                            <button class="hover:text-red-500"><i data-lucide="heart" class="w-5 h-5"></i></button>
                            <button class="hover:text-blue-400"><i data-lucide="message-circle" class="w-5 h-5"></i></button>
                            <button class="hover:text-green-400"><i data-lucide="send" class="w-5 h-5"></i></button>
                        </div>
                        <button class="hover:text-yellow-500"><i data-lucide="bookmark" class="w-5 h-5"></i></button>
                    </div>
                </div>
                
                <!-- إشعار نجاح أو تنبيه -->
                <div id="status-toast" class="mt-4 bg-emerald-500/10 border border-emerald-500/20 text-emerald-400 text-xs py-2 px-3 rounded-xl hidden flex items-center gap-2">
                    <i data-lucide="check-circle" class="w-4 h-4"></i>
                    <span>تم تحديث القالب بنجاح ومستعد للتصدير.</span>
                </div>
            </div>
        </section>

    </main>

    <!-- عنصر غير مرئي لمعالجة الرسوم وتجهيز الصورة وتصديرها -->
    <canvas id="export-canvas" width="1080" height="1080" class="hidden"></canvas>

    <!-- الفوتر (Footer) -->
    <footer class="border-t border-slate-900 bg-slate-950 py-4 px-6 text-center text-xs text-slate-500 mt-8">
        <p>© 2026 مجتمع صناع محتوى برشلونة العربي. تم التطوير لتسهيل العمل الإعلامي الرياضي.</p>
    </footer>

    <!-- منطق وتفعيل الأداة البرمجية بالكامل -->
    <script>
        // تعريف المتغيرات وحفظ حالة القالب محلياً
        let currentTemplate = 'breaking';
        let currentImageSrc = 'preset';
        let currentPresetKey = 'logo';
        let customImageUrl = '';

        // روابط صور بديلة آمنة وعالية الجودة للاستخدام في الخلفيات
        const imagesDatabase = {
            logo: 'https://upload.wikimedia.org/wikipedia/en/thumb/4/47/FC_Barcelona_(crest).svg/1200px-FC_Barcelona_(crest).svg.png',
            campnou: 'https://images.unsplash.com/photo-1522778119026-d647f0596c20?auto=format&fit=crop&w=800&q=80',
            stadium_dark: 'https://images.unsplash.com/photo-1508098682722-e99c43a406b2?auto=format&fit=crop&w=800&q=80',
            gavi: 'https://images.unsplash.com/photo-1579952362874-3a564168864c?auto=format&fit=crop&w=800&q=80'
        };

        // عند تحميل الصفحة لأول مرة
        window.addEventListener('DOMContentLoaded', () => {
            lucide.createIcons();
            setTemplate('breaking');
            setImageSource('preset');
            setPresetImage('logo');
            updatePreview();
        });

        // تغيير نوع القالب وإعادة تنسيق واجهة المستخدم
        function setTemplate(templateType) {
            currentTemplate = templateType;
            
            // إزالة التحديد عن جميع أزرار القوالب
            document.querySelectorAll('.template-btn').forEach(btn => {
                btn.className = "template-btn p-2.5 rounded-xl border text-xs font-bold transition-all flex flex-col items-center gap-1 bg-slate-950/40 border-slate-800 text-slate-400 hover:border-slate-700";
            });

            // تفعيل الزر النشط بألوان جذابة
            const activeBtn = document.getElementById(`btn-${templateType}`);
            if (activeBtn) {
                activeBtn.className = "template-btn p-2.5 rounded-xl border text-xs font-bold transition-all flex flex-col items-center gap-1 bg-gradient-to-br from-[#004D98]/20 to-[#A50044]/20 border-[#A50044] text-white shadow-lg";
            }

            // التحكم في حقول المدخلات المخصصة لكل قالب
            const authorContainer = document.getElementById('author-container');
            const matchdayContainer = document.getElementById('matchday-container');
            const cardMatchWidget = document.getElementById('card-match-widget');
            const cardAuthor = document.getElementById('card-author');
            const quoteMark = document.getElementById('quote-mark');

            // إخفاء الكل تمهيداً للإظهار حسب النوع
            authorContainer.classList.add('hidden');
            matchdayContainer.classList.add('hidden');
            cardMatchWidget.classList.add('hidden');
            cardAuthor.classList.add('hidden');
            quoteMark.classList.add('hidden');

            // تفاصيل الألوان والشكل الافتراضي للقالب
            const badge = document.getElementById('card-badge');
            const overlay = document.getElementById('overlay-layer');

            if (templateType === 'breaking') {
                document.getElementById('input-tag').value = "عاجل جداً";
                badge.className = "px-3 py-1 text-xs font-extrabold uppercase tracking-wide rounded-md bg-[#A50044] text-white shadow-md border-r-4 border-[#EDBB00] transition-all";
                overlay.className = "absolute inset-0 bg-gradient-to-t from-slate-950 via-slate-950/85 to-transparent z-10";
            } 
            else if (templateType === 'matchday') {
                document.getElementById('input-tag').value = "يوم المباراة";
                matchdayContainer.classList.remove('hidden');
                cardMatchWidget.classList.remove('hidden');
                badge.className = "px-3 py-1 text-xs font-extrabold uppercase tracking-wide rounded-md bg-[#004D98] text-white shadow-md border-r-4 border-[#EDBB00] transition-all";
                overlay.className = "absolute inset-0 bg-gradient-to-t from-slate-950 via-slate-950/90 to-slate-950/40 z-10";
            } 
            else if (templateType === 'quote') {
                document.getElementById('input-tag').value = "تصريح";
                authorContainer.classList.remove('hidden');
                cardAuthor.classList.remove('hidden');
                quoteMark.classList.remove('hidden');
                badge.className = "px-3 py-1 text-xs font-extrabold uppercase tracking-wide rounded-md bg-gradient-to-r from-[#A50044] to-[#004D98] text-white shadow-md border-r-4 border-[#EDBB00] transition-all";
                overlay.className = "absolute inset-0 bg-gradient-to-t from-slate-950 via-slate-950/95 to-slate-950/30 z-10";
            } 
            else if (templateType === 'official') {
                document.getElementById('input-tag').value = "بيان رسمي";
                badge.className = "px-3 py-1 text-xs font-extrabold uppercase tracking-wide rounded-md bg-black text-[#EDBB00] border border-[#EDBB00] shadow-md transition-all";
                overlay.className = "absolute inset-0 bg-gradient-to-b from-slate-950/70 via-slate-950/95 to-slate-950 z-10";
            }

            updatePreview();
        }

        // تغيير مصدر الخلفية
        function setImageSource(srcType) {
            currentImageSrc = srcType;
            const btnPreset = document.getElementById('btn-src-preset');
            const btnUrl = document.getElementById('btn-src-url');
            const presetWrapper = document.getElementById('preset-images-wrapper');
            const urlWrapper = document.getElementById('url-image-wrapper');

            if (srcType === 'preset') {
                btnPreset.className = "p-2 rounded-lg text-xs font-bold bg-[#004D98]/20 border border-[#004D98] text-blue-400";
                btnUrl.className = "p-2 rounded-lg text-xs font-bold bg-slate-950 border border-slate-800 text-slate-400 hover:border-slate-700";
                presetWrapper.classList.remove('hidden');
                urlWrapper.classList.add('hidden');
            } else {
                btnPreset.className = "p-2 rounded-lg text-xs font-bold bg-slate-950 border border-slate-800 text-slate-400 hover:border-slate-700";
                btnUrl.className = "p-2 rounded-lg text-xs font-bold bg-[#004D98]/20 border border-[#004D98] text-blue-400";
                presetWrapper.classList.add('hidden');
                urlWrapper.classList.remove('hidden');
            }
            updatePreview();
        }

        // اختيار صورة جاهزة من القائمة
        function setPresetImage(key) {
            currentPresetKey = key;
            document.querySelectorAll('.preset-img-btn').forEach(btn => {
                btn.classList.remove('border-blue-500');
                btn.classList.add('border-transparent');
            });
            event.currentTarget.classList.add('border-blue-500');
            event.currentTarget.classList.remove('border-transparent');
            updatePreview();
        }

        // تعديل رابط الصورة المخصص
        function onCustomUrlChange() {
            customImageUrl = document.getElementById('input-image-url').value;
            updatePreview();
        }

        // وظيفة لتحديث بطاقة المعاينة والخطوط والنصوص تلقائياً
        function updatePreview() {
            // جلب البيانات من المدخلات
            const tagText = document.getElementById('input-tag').value;
            const titleText = document.getElementById('input-title').value;
            const bodyText = document.getElementById('input-body').value;
            const authorText = document.getElementById('input-author').value;
            const handleText = document.getElementById('input-handle').value;
            const toggleWatermark = document.getElementById('toggle-watermark').checked;

            // تحديث النصوص في لوحة المعاينة
            document.getElementById('card-badge').innerText = tagText || "أخبار";
            document.getElementById('card-title').innerText = titleText || "اكتب عنوان الخبر الرئيسي هنا";
            document.getElementById('card-body').innerText = bodyText || "تفاصيل الخبر تُكتب هنا لتوضيح المعلومة للجماهير المتابعة بشكل كامل وواضح.";
            document.getElementById('card-author').innerText = authorText || "";
            document.getElementById('preview-header-handle').innerText = handleText || "@FCB_News";

            // إظهار أو إخفاء المعرف المائي السفلي
            const cardHandle = document.getElementById('card-handle');
            if (toggleWatermark && handleText) {
                cardHandle.innerText = handleText;
                cardHandle.style.visibility = "visible";
            } else {
                cardHandle.style.visibility = "hidden";
            }

            // تحديث خلفية الصورة
            const bgLayer = document.getElementById('bg-image-layer');
            let imgUrl = "";
            if (currentImageSrc === 'preset') {
                imgUrl = imagesDatabase[currentPresetKey];
            } else {
                imgUrl = customImageUrl || 'https://images.unsplash.com/photo-1522778119026-d647f0596c20?auto=format&fit=crop&w=400&q=80';
            }

            // ضبط حجم واحتواء صورة الشعار أو صورة الملاعب لتتناسق جمالياً
            if (currentPresetKey === 'logo' && currentImageSrc === 'preset') {
                bgLayer.style.backgroundImage = `url('${imgUrl}')`;
                bgLayer.style.backgroundSize = '30%';
                bgLayer.style.backgroundRepeat = 'no-repeat';
                bgLayer.style.backgroundPosition = 'center 35%';
            } else {
                bgLayer.style.backgroundImage = `url('${imgUrl}')`;
                bgLayer.style.backgroundSize = 'cover';
                bgLayer.style.backgroundRepeat = 'no-repeat';
                bgLayer.style.backgroundPosition = 'center center';
            }

            // تحديث ويجيت مباراة إنستغرام
            if (currentTemplate === 'matchday') {
                const oppName = document.getElementById('match-opponent').value || "خصم مجهول";
                const matchMeta = document.getElementById('match-info').value || "الدوري الإسباني";
                
                document.getElementById('card-opponent-name').innerText = oppName;
                document.getElementById('card-match-meta').innerText = matchMeta;

                // تحديث الشعار الوهمي للمنافس بالاعتماد على الحرف الأول
                const placeholder = document.getElementById('opponent-logo-placeholder');
                placeholder.innerText = oppName.charAt(0).toUpperCase();
            }

            // تنبيه نجاح التحديث بشكل غير مزعج
            const toast = document.getElementById('status-toast');
            toast.classList.remove('hidden');
            setTimeout(() => {
                toast.classList.add('hidden');
            }, 3000);
        }

        // رسم المنشور بالكامل على لوحة Canvas لضمان التصدير بجودة خيالية (1080x1080) وبدقة احترافية
        function downloadPost() {
            const canvas = document.getElementById('export-canvas');
            const ctx = canvas.getContext('2d');
            
            // تنظيف الكانفاس أولاً
            ctx.clearRect(0, 0, 1080, 1080);
            
            // تعبئة خلفية داكنة أساسية في البداية لعدم إظهار فراغات
            ctx.fillStyle = "#020617";
            ctx.fillRect(0, 0, 1080, 1080);

            // جلب روابط الصور لحسابها ورسمها
            let bgImgUrl = currentImageSrc === 'preset' ? imagesDatabase[currentPresetKey] : customImageUrl;
            if (!bgImgUrl) bgImgUrl = 'https://images.unsplash.com/photo-1522778119026-d647f0596c20?auto=format&fit=crop&w=800&q=80';

            const bgImg = new Image();
            bgImg.crossOrigin = "anonymous";
            bgImg.src = bgImgUrl;

            bgImg.onload = function() {
                // رسم صورة الخلفية
                if (currentPresetKey === 'logo' && currentImageSrc === 'preset') {
                    // إذا كان الشعار هو الخلفية فيوضع بحجم أنيق بالمنتصف
                    const logoSize = 350;
                    ctx.drawImage(bgImg, (1080 - logoSize) / 2, 280, logoSize, logoSize);
                } else {
                    // تغطية كامل المساحة
                    const aspect = bgImg.width / bgImg.height;
                    let drawWidth, drawHeight, offsetX = 0, offsetY = 0;
                    if (aspect > 1) {
                        drawWidth = 1080 * aspect;
                        drawHeight = 1080;
                        offsetX = -(drawWidth - 1080) / 2;
                    } else {
                        drawWidth = 1080;
                        drawHeight = 1080 / aspect;
                        offsetY = -(drawHeight - 1080) / 2;
                    }
                    ctx.drawImage(bgImg, offsetX, offsetY, drawWidth, drawHeight);
                }

                // رسم طبقات التدرج اللوني (Gradient Layer) لضمان تباين النصوص
                let gradient;
                if (currentTemplate === 'official') {
                    gradient = ctx.createLinearGradient(0, 0, 0, 1080);
                    gradient.addColorStop(0, 'rgba(2, 6, 23, 0.75)');
                    gradient.addColorStop(0.5, 'rgba(2, 6, 23, 0.96)');
                    gradient.addColorStop(1, 'rgba(2, 6, 23, 1)');
                } else {
                    gradient = ctx.createLinearGradient(0, 1080, 0, 0);
                    gradient.addColorStop(0, 'rgba(2, 6, 23, 0.98)');
                    gradient.addColorStop(0.5, 'rgba(2, 6, 23, 0.85)');
                    gradient.addColorStop(1, 'rgba(2, 6, 23, 0.1)');
                }
                ctx.fillStyle = gradient;
                ctx.fillRect(0, 0, 1080, 1080);

                // رسم خطوط الزينة العلوية المستوحاة من البلوغرانا
                // أزرق - أحمر - ذهبي
                const stripeHeight = 18;
                ctx.fillStyle = '#004D98'; // الأزرق
                ctx.fillRect(0, 0, 360, stripeHeight);
                ctx.fillStyle = '#A50044'; // الأحمر
                ctx.fillRect(360, 0, 360, stripeHeight);
                ctx.fillStyle = '#EDBB00'; // الذهبي
                ctx.fillRect(720, 0, 360, stripeHeight);

                // جلب النصوص الحالية
                const tagText = document.getElementById('input-tag').value || "أخبار";
                const titleText = document.getElementById('input-title').value || "";
                const bodyText = document.getElementById('input-body').value || "";
                const authorText = document.getElementById('input-author').value || "";
                const handleText = document.getElementById('input-handle').value || "";
                const toggleWatermark = document.getElementById('toggle-watermark').checked;

                // إعدادات النصوص العربية والخط
                ctx.textBaseline = 'top';
                ctx.textAlign = 'right';

                // 1. رسم شارة التصنيف العلوية (Badge)
                ctx.font = 'bold 32px Cairo';
                const tagWidth = ctx.measureText(tagText).width + 40;
                const tagHeight = 65;
                const tagX = 1080 - 80 - tagWidth;
                const tagY = 80;

                // لون شارة التصنيف حسب القالب الحالي
                if (currentTemplate === 'breaking') {
                    ctx.fillStyle = '#A50044';
                } else if (currentTemplate === 'matchday') {
                    ctx.fillStyle = '#004D98';
                } else if (currentTemplate === 'official') {
                    ctx.fillStyle = '#000000';
                } else {
                    ctx.fillStyle = '#EDBB00';
                }

                // رسم الشارة مع انحناء خفيف وحزام ذهبي جانبي
                roundRect(ctx, tagX, tagY, tagWidth, tagHeight, 8, true, false);
                ctx.fillStyle = '#EDBB00';
                ctx.fillRect(tagX + tagWidth - 8, tagY, 8, tagHeight);

                // كتابة نص الشارة
                ctx.fillStyle = currentTemplate === 'official' ? '#EDBB00' : '#FFFFFF';
                ctx.textAlign = 'center';
                ctx.fillText(tagText, tagX + (tagWidth / 2) - 4, tagY + 12);

                // 2. تحميل ورسم الشعار الرسمي الصغير بالجهة اليسرى
                const crestSize = 90;
                const crestImg = new Image();
                crestImg.crossOrigin = "anonymous";
                crestImg.src = imagesDatabase.logo;
                crestImg.onload = function() {
                    ctx.drawImage(crestImg, 80, 80, crestSize, crestSize);

                    // 3. رسم ويجيت المباراة (Match Widget) إن وُجد
                    if (currentTemplate === 'matchday') {
                        drawMatchWidget(ctx, crestImg);
                    } else {
                        // إكمال بقية النصوص للتصاميم الأخرى
                        renderMainTexts(ctx, titleText, bodyText, authorText, handleText, toggleWatermark);
                    }
                };

                // في حال فشل تحميل الشعار يرسم بديلاً مباشراً ويكمل العمل
                crestImg.onerror = function() {
                    renderMainTexts(ctx, titleText, bodyText, authorText, handleText, toggleWatermark);
                }
            };

            // في حال حدوث خطأ أثناء جلب الصورة نعتمد على خلفية الألوان الرائعة
            bgImg.onerror = function() {
                ctx.fillStyle = "#0c1020";
                ctx.fillRect(0, 0, 1080, 1080);
                // تكرار خط البارسا
                ctx.fillStyle = '#004D98';
                ctx.fillRect(0, 0, 1080, 20);
                renderMainTexts(ctx, "يرجى التحقق من اتصال الإنترنت أو رابط الصورة", "رسم القالب تم بنجاح بدون صورة خلفية", "", "@FCB", true);
            }
        }

        // دالة مساعدة لرسم ويجيت يوم المباراة داخل الكانفاس بأسلوب هندسي رائع
        function drawMatchWidget(ctx, crestImg) {
            const oppName = document.getElementById('match-opponent').value || "خصم";
            const matchMeta = document.getElementById('match-info').value || "مباراة";

            const widgetY = 320;
            const widgetWidth = 800;
            const widgetHeight = 240;
            const widgetX = (1080 - widgetWidth) / 2;

            // خلفية الويجيت الفاخرة المظلمة شبه الشفافة
            ctx.fillStyle = 'rgba(2, 6, 23, 0.9)';
            ctx.strokeStyle = 'rgba(30, 41, 59, 0.8)';
            ctx.lineWidth = 3;
            roundRect(ctx, widgetX, widgetY, widgetWidth, widgetHeight, 20, true, true);

            // رسم شعار برشلونة على اليمين
            ctx.drawImage(crestImg, widgetX + 80, widgetY + 40, 110, 110);
            ctx.fillStyle = '#FFFFFF';
            ctx.font = 'bold 24px Cairo';
            ctx.textAlign = 'center';
            ctx.fillText("برشلونة", widgetX + 135, widgetY + 165);

            // كتابة VS بالوسط باللون الذهبي البراق
            ctx.fillStyle = '#EDBB00';
            ctx.font = 'black 50px Cairo';
            ctx.fillText("VS", widgetX + (widgetWidth / 2), widgetY + 60);

            // رسم دائرة الخصم الرمزية على اليسار وتلوينها
            ctx.fillStyle = '#1e293b';
            ctx.beginPath();
            ctx.arc(widgetX + widgetWidth - 135, widgetY + 95, 55, 0, Math.PI * 2);
            ctx.fill();
            ctx.strokeStyle = '#334155';
            ctx.lineWidth = 2;
            ctx.stroke();

            // رسم الحرف الأول للمنافس بالمنتصف
            ctx.fillStyle = '#FFFFFF';
            ctx.font = 'black 48px Cairo';
            ctx.fillText(oppName.charAt(0).toUpperCase(), widgetX + widgetWidth - 135, widgetY + 60);

            // كتابة اسم الخصم
            ctx.fillStyle = '#FFFFFF';
            ctx.font = 'bold 24px Cairo';
            ctx.fillText(oppName, widgetX + widgetWidth - 135, widgetY + 165);

            // تفاصيل وتوقيت المباراة بالأسفل كعلامة دائرية مبهجة
            const metaWidth = ctx.measureText(matchMeta).width + 50;
            ctx.fillStyle = '#0f172a';
            roundRect(ctx, widgetX + (widgetWidth / 2) - (metaWidth / 2), widgetY + widgetHeight - 45, metaWidth, 35, 10, true, false);

            ctx.fillStyle = '#94a3b8';
            ctx.font = 'bold 16px Cairo';
            ctx.fillText(matchMeta, widgetX + (widgetWidth / 2), widgetY + widgetHeight - 40);

            // الانتقال لرسم بقية تفاصيل التيكست والتحميل
            const titleText = document.getElementById('input-title').value;
            const bodyText = document.getElementById('input-body').value;
            const handleText = document.getElementById('input-handle').value;
            const toggleWatermark = document.getElementById('toggle-watermark').checked;

            renderMainTexts(ctx, titleText, bodyText, "", handleText, toggleWatermark);
        }

        // معالجة ورسم النصوص على الكانفاس بدقة لتفادي مشكلة التفاف السطور (Word Wrap)
        function renderMainTexts(ctx, title, body, author, handle, drawHandle) {
            let startY = 660; // مكان بدء رسم الأخبار
            
            // في قالب التصريح تظهر علامات الاقتباس كخلفية
            if (currentTemplate === 'quote') {
                ctx.fillStyle = 'rgba(237, 187, 0, 0.15)';
                ctx.font = 'black 180px Cairo';
                ctx.textAlign = 'right';
                ctx.fillText("“", 1080 - 60, startY - 100);
            }

            // 1. رسم العنوان الرئيسي بدعم الالتفاف التلقائي للسطور
            ctx.fillStyle = '#FFFFFF';
            ctx.font = '900 48px Cairo';
            ctx.textAlign = 'right';
            
            // دالة مساعدة لتفريق النصوص لأسطر متلائمة
            const titleLines = getLines(ctx, title, 920);
            titleLines.forEach((line, index) => {
                ctx.fillText(line, 1080 - 80, startY);
                startY += 65;
            });

            startY += 10; // فراغ بين العنوان والتفاصيل

            // 2. رسم التفاصيل أو الوصف
            ctx.fillStyle = '#d1d5db';
            ctx.font = '600 28px Cairo';
            const bodyLines = getLines(ctx, body, 920);
            bodyLines.forEach((line, index) => {
                ctx.fillText(line, 1080 - 80, startY);
                startY += 44;
            });

            startY += 20;

            // 3. رسم كاتب أو قائل التصريح
            if (currentTemplate === 'quote' && author) {
                ctx.fillStyle = '#EDBB00';
                ctx.font = 'bold 26px Cairo';
                ctx.fillText(author, 1080 - 100, startY);
                
                // خط تزيين تصريح البارسا الفني
                ctx.fillStyle = '#EDBB00';
                ctx.fillRect(1080 - 85, startY + 5, 5, 30);
            }

            // 4. رسم المعرف والتذييل السفلي
            const footerY = 980;
            ctx.fillStyle = '#334155'; // خط فاصل سفلي
            ctx.fillRect(80, footerY, 920, 2);

            ctx.fillStyle = '#94a3b8';
            ctx.font = '600 20px Cairo';
            ctx.textAlign = 'left';
            ctx.fillText("برشلونة أولاً دائماً", 80, footerY + 25);

            if (drawHandle && handle) {
                ctx.fillStyle = '#EDBB00';
                ctx.font = '900 22px Cairo';
                ctx.textAlign = 'right';
                ctx.fillText(handle, 1080 - 80, footerY + 25);
            }

            // تصدير الصورة وتحميلها كملف
            triggerDownload();
        }

        // تشغيل التحميل بشكل فوري وآمن
        function triggerDownload() {
            const canvas = document.getElementById('export-canvas');
            const dataUrl = canvas.toDataURL('image/png');
            const handleText = document.getElementById('input-handle').value || "FCB";
            
            // إنشاء رابط تنزيل وهمي لتفادي حظر النوافذ المنبثقة
            const link = document.createElement('a');
            link.download = `Barca_Post_${handleText.replace('@', '')}.png`;
            link.href = dataUrl;
            document.body.appendChild(link);
            link.click();
            document.body.removeChild(link);
        }

        // دالة رياضية لتقسيم النصوص الطويلة على أسطر متعددة داخل الكانفاس لتجنب الخروج عن الإطار
        function getLines(ctx, text, maxWidth) {
            const words = text.split(" ");
            const lines = [];
            let currentLine = words[0];

            for (let i = 1; i < words.length; i++) {
                const word = words[i];
                const width = ctx.measureText(currentLine + " " + word).width;
                if (width < maxWidth) {
                    currentLine += " " + word;
                } else {
                    lines.push(currentLine);
                    currentLine = word;
                }
            }
            lines.push(currentLine);
            return lines;
        }

        // دالة هندسية مساعدة لرسم مستطيل بحواف دائرية على الكانفاس (Round Rectangle)
        function roundRect(ctx, x, y, width, height, radius, fill, stroke) {
            if (typeof radius === 'number') {
                radius = {tl: radius, tr: radius, br: radius, bl: radius};
            } else {
                const defaultRadius = {tl: 0, tr: 0, br: 0, bl: 0};
                for (let side in defaultRadius) {
                    radius[side] = radius[side] || defaultRadius[side];
                }
            }
            ctx.beginPath();
            ctx.moveTo(x + radius.tl, y);
            ctx.lineTo(x + width - radius.tr, y);
            ctx.quadraticCurveTo(x + width, y, x + width, y + radius.tr);
            ctx.lineTo(x + width, y + height - radius.br);
            ctx.quadraticCurveTo(x + width, y + height, x + width - radius.br, y + height);
            ctx.lineTo(x + radius.bl, y + height);
            ctx.quadraticCurveTo(x, y + height, x, y + height - radius.bl);
            ctx.lineTo(x, y + radius.tl);
            ctx.quadraticCurveTo(x, y, x + radius.tl, y);
            ctx.closePath();
            if (fill) {
                ctx.fill();
            }
            if (stroke) {
                ctx.stroke();
            }
        }
    </script>
</body>
</html>

```
