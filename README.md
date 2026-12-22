<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>המורה החכם - עוזר לשיעורי בית ומבחנים</title>
    <!-- טעינת Tailwind CSS לעיצוב מודרני ורספונסיבי -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- טעינת גופן עברי יפה (Heebo) -->
    <link href="https://fonts.googleapis.com/css2?family=Heebo:wght@300;400;500;700;900&display=swap" rel="stylesheet">
    <!-- אייקונים מבית Phosphor Icons -->
    <script src="https://unpkg.com/@phosphor-icons/web"></script>
    <style>
        body {
            font-family: 'Heebo', sans-serif;
            background-color: #f8fafc;
        }
        /* אנימציה עדינה לכרטיסיות */
        .fade-in {
            animation: fadeIn 0.3s ease-in-out;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        /* עיצוב סרגל גלילה */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f5f9;
        }
        ::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #94a3b8;
        }
    </style>
</head>
<body class="text-slate-800 antialiased min-h-screen flex flex-col">

    <!-- שקופית פתיחה: ברוך הבא (מופיעה אוטומטית בכניסה לאפליקציה) -->
    <div id="welcome-overlay" class="fixed inset-0 z-[100] bg-gradient-to-br from-indigo-700 via-purple-700 to-indigo-900 flex items-center justify-center p-4 transition-opacity duration-500">
        <div class="bg-white/10 backdrop-blur-md border border-white/20 rounded-3xl p-8 sm:p-12 max-w-lg w-full text-center text-white shadow-2xl fade-in">
            <div class="w-20 h-20 bg-white text-indigo-600 rounded-2xl flex items-center justify-center mx-auto mb-6 shadow-lg">
                <i class="ph ph-graduation-cap text-5xl"></i>
            </div>
            <span class="inline-block bg-white/20 text-white text-xs font-bold px-4 py-1.5 rounded-full mb-4">
                המורה החכם 2026
            </span>
            <h1 id="welcome-title" class="text-4xl sm:text-5xl font-black mb-4 leading-tight">
                ברוך הבא! 👋
            </h1>
            <p id="welcome-desc" class="text-indigo-100 text-base sm:text-lg mb-8 leading-relaxed">
                שמחים שהגעת לאפליקציית הלימודים שלך. כאן תוכל לקבל עזרה בשיעורי בית, להתכונן למבחנים וללמוד שפות עם מורה פרטי!
            </p>
            <button onclick="enterApp()" class="w-full sm:w-auto bg-white text-indigo-700 hover:bg-indigo-50 font-black text-lg px-10 py-4 rounded-2xl shadow-xl transition-all hover:scale-105 flex items-center justify-center gap-2 mx-auto">
                <span id="welcome-enter-btn">כניסה לאפליקציה</span>
                <i class="ph ph-arrow-left text-2xl"></i>
            </button>

            <!-- בחירת שפת הדיבור עם המורה -->
            <div class="mt-8 pt-6 border-t border-white/20">
                <p id="welcome-lang-label" class="text-indigo-100 text-sm font-bold mb-3">איזו שפה אתה רוצה לדבר עם המורה?</p>
                <div class="flex flex-wrap justify-center gap-2">
                    <button type="button" onclick="setTeacherLanguage('עברית', this)" class="teacher-lang-btn bg-white text-indigo-700 px-4 py-2 rounded-xl text-sm font-bold transition-all shadow-sm">עברית</button>
                    <button type="button" onclick="setTeacherLanguage('רוסית', this)" class="teacher-lang-btn bg-white/15 hover:bg-white/25 text-white border border-white/20 px-4 py-2 rounded-xl text-sm font-bold transition-all">רוסית</button>
                    <button type="button" onclick="setTeacherLanguage('אנגלית', this)" class="teacher-lang-btn bg-white/15 hover:bg-white/25 text-white border border-white/20 px-4 py-2 rounded-xl text-sm font-bold transition-all">אנגלית</button>
                    <button type="button" onclick="setTeacherLanguage('ערבית', this)" class="teacher-lang-btn bg-white/15 hover:bg-white/25 text-white border border-white/20 px-4 py-2 rounded-xl text-sm font-bold transition-all">ערבית</button>
                </div>
            </div>
        </div>
    </div>

    <!-- סרגל ניווט עליון -->
    <nav class="bg-white shadow-sm sticky top-0 z-50 border-b border-slate-200">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between h-16 items-center">
                <!-- לוגו ושם האפליקציה -->
                <div class="flex items-center gap-3 cursor-pointer" onclick="switchTab('home')">
                    <div class="bg-indigo-600 text-white p-2 rounded-xl shadow-md">
                        <i class="ph ph-graduation-cap text-2xl"></i>
                    </div>
                    <div>
                        <h1 class="font-bold text-xl text-slate-900 leading-tight">המורה החכם</h1>
                        <p class="text-xs text-slate-500 font-medium">שיעורי בית ומבחנים בקלות</p>
                    </div>
                </div>

                <!-- תפריט ניווט למסכים גדולים -->
                <div class="hidden md:flex items-center space-x-1 space-x-reverse">
                    <button onclick="switchTab('home')" id="nav-home" class="nav-btn px-4 py-2 rounded-lg text-sm font-medium transition-colors bg-indigo-50 text-indigo-700">
                        <i class="ph ph-house ml-1.5 text-lg align-middle"></i>ראשי
                    </button>
                    <button onclick="switchTab('homework')" id="nav-homework" class="nav-btn px-4 py-2 rounded-lg text-sm font-medium transition-colors text-slate-600 hover:bg-slate-100">
                        <i class="ph ph-book-open-text ml-1.5 text-lg align-middle"></i>עוזר לשיעורי בית
                    </button>
                    <button onclick="switchTab('quiz')" id="nav-quiz" class="nav-btn px-4 py-2 rounded-lg text-sm font-medium transition-colors text-slate-600 hover:bg-slate-100">
                        <i class="ph ph-exam ml-1.5 text-lg align-middle"></i>הכנה למבחנים
                    </button>
                    <button onclick="switchTab('tutor')" id="nav-tutor" class="nav-btn px-4 py-2 rounded-lg text-sm font-medium transition-colors text-slate-600 hover:bg-slate-100">
                        <i class="ph ph-translate ml-1.5 text-lg align-middle text-rose-500"></i>מורה פרטי לשפות
                    </button>
                    <button onclick="switchTab('admin')" id="nav-admin" class="nav-btn px-4 py-2 rounded-lg text-sm font-medium transition-colors text-slate-600 hover:bg-slate-100 border border-slate-200 mr-2">
                        <i class="ph ph-chart-bar ml-1.5 text-lg align-middle text-emerald-600"></i>ניהול וכניסות (Backend)
                    </button>
                </div>

                <!-- כפתור מונה כניסות מהיר -->
                <div class="flex items-center gap-2">
                    <div class="bg-emerald-50 border border-emerald-200 text-emerald-700 px-3 py-1.5 rounded-full text-xs font-bold flex items-center gap-1.5 shadow-sm">
                        <span class="w-2 h-2 bg-emerald-500 rounded-full animate-pulse"></span>
                        כניסות: <span id="header-visit-count">0</span>
                    </div>
                </div>
            </div>
        </div>

        <!-- תפריט ניווט למסכים קטנים (מובייל) -->
        <div class="md:hidden flex justify-around border-t border-slate-100 bg-white px-2 py-2">
            <button onclick="switchTab('home')" class="flex flex-col items-center text-xs text-slate-600 p-1">
                <i class="ph ph-house text-xl"></i><span>ראשי</span>
            </button>
            <button onclick="switchTab('homework')" class="flex flex-col items-center text-xs text-slate-600 p-1">
                <i class="ph ph-book-open-text text-xl"></i><span>שיעורי בית</span>
            </button>
            <button onclick="switchTab('quiz')" class="flex flex-col items-center text-xs text-slate-600 p-1">
                <i class="ph ph-exam text-xl"></i><span>מבחנים</span>
            </button>
            <button onclick="switchTab('tutor')" class="flex flex-col items-center text-xs text-rose-600 p-1 font-medium">
                <i class="ph ph-translate text-xl"></i><span>שפות</span>
            </button>
            <button onclick="switchTab('admin')" class="flex flex-col items-center text-xs text-emerald-600 p-1 font-medium">
                <i class="ph ph-chart-bar text-xl"></i><span>כניסות</span>
            </button>
        </div>
    </nav>

    <!-- תוכן ראשי -->
    <main class="flex-grow max-w-6xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-8">

        <!-- מסך בית (Home) -->
        <section id="tab-home" class="tab-content fade-in">
            <div class="bg-gradient-to-l from-indigo-600 via-indigo-700 to-purple-700 rounded-3xl p-8 sm:p-12 text-white shadow-xl mb-10 relative overflow-hidden">
                <div class="relative z-10 max-w-2xl">
                    <span class="inline-block bg-white/20 backdrop-blur-sm text-white text-xs font-bold px-3 py-1 rounded-full mb-4">
                        ברוכים הבאים לאפליקציית הלימודים המתקדמת
                    </span>
                    <h2 id="home-hero-title" class="text-3xl sm:text-5xl font-black mb-4 leading-tight">
                        להצליח בשיעורי הבית ובמבחנים בקלות!
                    </h2>
                    <p id="home-hero-desc" class="text-indigo-100 text-base sm:text-lg mb-8 leading-relaxed">
                        קבלו עזרה מיידית עם הסברים חכמים מבוססי אינטרנט לשיעורי הבית, ותרגלו מבחנים בכל 9 המקצועות.
                    </p>
                    <div class="flex flex-wrap gap-3">
                        <button id="home-btn-hw" onclick="switchTab('homework')" class="bg-white text-indigo-700 hover:bg-indigo-50 font-bold px-6 py-3 rounded-xl shadow-md transition-all flex items-center gap-2">
                            <i class="ph ph-sparkle text-xl"></i>
                            התחל לפתור שיעורי בית
                        </button>
                        <button id="home-btn-quiz" onclick="switchTab('quiz')" class="bg-indigo-500/40 hover:bg-indigo-500/60 border border-white/30 text-white font-bold px-6 py-3 rounded-xl transition-all flex items-center gap-2">
                            <i class="ph ph-exam text-xl"></i>
                            עבור להכנה למבחנים
                        </button>
                    </div>
                </div>
            </div>

            <!-- כרטיסיות פיצ'רים -->
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
                <div onclick="switchTab('homework')" class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200 hover:shadow-md hover:border-indigo-300 transition-all cursor-pointer group">
                    <div class="w-12 h-12 bg-blue-100 text-blue-600 rounded-xl flex items-center justify-center mb-4 group-hover:scale-110 transition-transform">
                        <i class="ph ph-chats-circle text-2xl"></i>
                    </div>
                    <h3 class="font-bold text-lg text-slate-900 mb-2">עוזר חכם לשיעורי בית</h3>
                    <p class="text-slate-600 text-sm leading-relaxed">שאלו כל שאלה במתמטיקה, אנגלית, היסטוריה או מדעים וקבלו הסבר מפורט שלב אחר שלב.</p>
                </div>

                <div onclick="switchTab('quiz')" class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200 hover:shadow-md hover:border-purple-300 transition-all cursor-pointer group">
                    <div class="w-12 h-12 bg-purple-100 text-purple-600 rounded-xl flex items-center justify-center mb-4 group-hover:scale-110 transition-transform">
                        <i class="ph ph-check-square-offset text-2xl"></i>
                    </div>
                    <h3 class="font-bold text-lg text-slate-900 mb-2">מחולל מבחני תרגול</h3>
                    <p class="text-slate-600 text-sm leading-relaxed">בחרו מקצוע ורמת קושי, ותרגלו שאלות אמריקאיות עם ציון מיידי והסברים לתשובות הנכונות.</p>
                </div>

                <div onclick="switchTab('tutor')" class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200 hover:shadow-md hover:border-rose-300 transition-all cursor-pointer group">
                    <div class="w-12 h-12 bg-rose-100 text-rose-600 rounded-xl flex items-center justify-center mb-4 group-hover:scale-110 transition-transform">
                        <i class="ph ph-translate text-2xl"></i>
                    </div>
                    <h3 class="font-bold text-lg text-slate-900 mb-2">מורה פרטי לשפות</h3>
                    <p class="text-slate-600 text-sm leading-relaxed">בחרו איזו שפה שתרצו ללמוד ותרגלו שיחה, אוצר מילים והגייה עם מורה פרטי אישי.</p>
                </div>

                <div onclick="switchTab('admin')" class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200 hover:shadow-md hover:border-emerald-300 transition-all cursor-pointer group">
                    <div class="w-12 h-12 bg-emerald-100 text-emerald-600 rounded-xl flex items-center justify-center mb-4 group-hover:scale-110 transition-transform">
                        <i class="ph ph-database text-2xl"></i>
                    </div>
                    <h3 class="font-bold text-lg text-slate-900 mb-2">פאנל ניהול (Backend)</h3>
                    <p class="text-slate-600 text-sm leading-relaxed">עקבו בזמן אמת אחרי מספר האנשים שנכנסו לאפליקציה, צפו ביומן כניסות ונתוני שימוש.</p>
                </div>
            </div>
        </section>

        <!-- מסך עוזר לשיעורי בית (Homework Helper) -->
        <section id="tab-homework" class="tab-content hidden fade-in">
            <div class="bg-white rounded-3xl shadow-sm border border-slate-200 overflow-hidden flex flex-col h-[70vh] min-h-[500px]">
                <!-- כותרת הצ'אט -->
                <div class="bg-slate-900 text-white p-4 sm:p-5 flex justify-between items-center">
                    <div class="flex items-center gap-3">
                        <div class="bg-indigo-500 p-2 rounded-xl">
                            <i class="ph ph-robot text-2xl"></i>
                        </div>
                        <div>
                            <h2 id="hw-header-title" class="font-bold text-lg">העוזר החכם לשיעורי בית</h2>
                            <p id="hw-header-sub" class="text-xs text-slate-300">זמין לעזור לך להבין כל נושא בבית הספר</p>
                        </div>
                    </div>
                    <select id="hw-subject" class="bg-slate-800 border border-slate-700 text-white text-sm rounded-lg px-3 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-500">
                        <option value="כללי">כל המקצועות</option>
                        <option value="מתמטיקה">מתמטיקה</option>
                        <option value="אנגלית">אנגלית</option>
                        <option value="מדעים">מדעים</option>
                        <option value="היסטוריה">היסטוריה</option>
                    </select>
                </div>

                <!-- אזור ההודעות -->
                <div id="chat-messages" class="flex-grow p-4 sm:p-6 overflow-y-auto space-y-4 bg-slate-50">
                    <!-- הודעת פתיחה -->
                    <div class="flex items-start gap-3">
                        <div class="w-9 h-9 rounded-full bg-indigo-100 text-indigo-600 flex items-center justify-center flex-shrink-0 font-bold">
                            <i class="ph ph-robot text-xl"></i>
                        </div>
                        <div class="bg-white border border-slate-200 p-4 rounded-2xl rounded-tr-none shadow-sm max-w-[85%]">
                            <p class="text-sm text-slate-800 leading-relaxed">
                                היי! אני העוזר שלך לשיעורי הבית. במה נתקעת היום? אפשר לשאול אותי שאלות בחשבון, לבקש עזרה בכתיבת משפטים באנגלית, או לבקש סיכום קצר בהיסטוריה.
                            </p>
                        </div>
                    </div>
                </div>

                <!-- שדה הזנת שאלה -->
                <div class="p-4 bg-white border-t border-slate-200">
                    <form id="homework-form" onsubmit="handleHomeworkSubmit(event)" class="flex gap-2">
                        <input type="text" id="hw-input" placeholder="כתוב את השאלה שלך כאן... (למשל: איך פותרים משוואה ריבועית?)" 
                            class="flex-grow bg-slate-100 border border-slate-200 rounded-xl px-4 py-3 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:bg-white transition-all" required>
                        <button type="submit" class="bg-indigo-600 hover:bg-indigo-700 text-white px-5 py-3 rounded-xl font-bold text-sm transition-colors flex items-center gap-2 shadow-sm">
                            <span>שלח</span>
                            <i class="ph ph-paper-plane-right text-lg"></i>
                        </button>
                    </form>
                </div>
            </div>
        </section>

        <!-- מסך הכנה למבחנים (Quiz) -->
        <section id="tab-quiz" class="tab-content hidden fade-in">
            <div class="max-w-3xl mx-auto">
                <!-- בחירת נושא למבחן -->
                <div id="quiz-setup" class="bg-white p-8 rounded-3xl shadow-sm border border-slate-200 text-center">
                    <div class="w-16 h-16 bg-purple-100 text-purple-600 rounded-2xl flex items-center justify-center mx-auto mb-4">
                        <i class="ph ph-exam text-3xl"></i>
                    </div>
                    <h2 id="quiz-setup-title" class="text-2xl font-black text-slate-900 mb-2">מוכנים לבדוק את עצמכם?</h2>
                    <p id="quiz-setup-desc" class="text-slate-600 mb-8">בחרו מקצוע והתחילו מבחן תרגול קצר שיכין אתכם למבחן האמיתי.</p>

                    <div class="grid grid-cols-2 sm:grid-cols-3 gap-4 mb-8">
                        <button onclick="openTopicPrompt('היסטוריה')" class="p-4 rounded-2xl border-2 border-slate-200 hover:border-amber-500 hover:bg-amber-50 transition-all group">
                            <i class="ph ph-scroll text-3xl text-amber-600 mb-2 block group-hover:scale-110 transition-transform"></i>
                            <span class="font-bold text-slate-800">היסטוריה</span>
                        </button>
                        <button onclick="openTopicPrompt('גאוגרפיה')" class="p-4 rounded-2xl border-2 border-slate-200 hover:border-teal-500 hover:bg-teal-50 transition-all group">
                            <i class="ph ph-globe-hemisphere-east text-3xl text-teal-600 mb-2 block group-hover:scale-110 transition-transform"></i>
                            <span class="font-bold text-slate-800">גאוגרפיה</span>
                        </button>
                        <button onclick="openTopicPrompt('תנ״ך')" class="p-4 rounded-2xl border-2 border-slate-200 hover:border-yellow-500 hover:bg-yellow-50 transition-all group">
                            <i class="ph ph-book-open text-3xl text-yellow-600 mb-2 block group-hover:scale-110 transition-transform"></i>
                            <span class="font-bold text-slate-800">תנ״ך</span>
                        </button>
                        <button onclick="openTopicPrompt('אלקטרוניקה')" class="p-4 rounded-2xl border-2 border-slate-200 hover:border-cyan-500 hover:bg-cyan-50 transition-all group">
                            <i class="ph ph-cpu text-3xl text-cyan-600 mb-2 block group-hover:scale-110 transition-transform"></i>
                            <span class="font-bold text-slate-800">אלקטרוניקה</span>
                        </button>
                        <button onclick="openTopicPrompt('פיזיקה')" class="p-4 rounded-2xl border-2 border-slate-200 hover:border-violet-500 hover:bg-violet-50 transition-all group">
                            <i class="ph ph-atom text-3xl text-violet-600 mb-2 block group-hover:scale-110 transition-transform"></i>
                            <span class="font-bold text-slate-800">פיזיקה</span>
                        </button>
                        <button onclick="openTopicPrompt('מתמטיקה')" class="p-4 rounded-2xl border-2 border-slate-200 hover:border-indigo-500 hover:bg-indigo-50 transition-all group">
                            <i class="ph ph-calculator text-3xl text-indigo-600 mb-2 block group-hover:scale-110 transition-transform"></i>
                            <span class="font-bold text-slate-800">מתמטיקה</span>
                        </button>
                        <button onclick="openTopicPrompt('אנגלית')" class="p-4 rounded-2xl border-2 border-slate-200 hover:border-blue-500 hover:bg-blue-50 transition-all group">
                            <i class="ph ph-translate text-3xl text-blue-600 mb-2 block group-hover:scale-110 transition-transform"></i>
                            <span class="font-bold text-slate-800">אנגלית</span>
                        </button>
                        <button onclick="openTopicPrompt('אזרחות')" class="p-4 rounded-2xl border-2 border-slate-200 hover:border-emerald-500 hover:bg-emerald-50 transition-all group">
                            <i class="ph ph-scales text-3xl text-emerald-600 mb-2 block group-hover:scale-110 transition-transform"></i>
                            <span class="font-bold text-slate-800">אזרחות</span>
                        </button>
                        <button onclick="openTopicPrompt('ספרות')" class="p-4 rounded-2xl border-2 border-slate-200 hover:border-rose-500 hover:bg-rose-50 transition-all group">
                            <i class="ph ph-feather text-3xl text-rose-600 mb-2 block group-hover:scale-110 transition-transform"></i>
                            <span class="font-bold text-slate-800">ספרות</span>
                        </button>
                    </div>

                    <!-- בחירת נושא חופשי למבחן -->
                    <div class="border-t border-slate-100 pt-6 mt-2">
                        <p id="custom-quiz-label" class="text-sm font-bold text-slate-700 mb-3">כתוב איזה נושא שאתה רוצה למבחן (בכל מקצוע):</p>
                        <form onsubmit="handleCustomQuizSubmit(event)" class="max-w-xl mx-auto space-y-3">
                            <div class="flex flex-col sm:flex-row gap-2">
                                <input type="text" id="custom-quiz-topic" placeholder="למשל: שברים, מערכת השמש, דקדוק באנגלית, ציונות..." 
                                    class="flex-grow bg-slate-100 border border-slate-200 rounded-xl px-4 py-3 text-sm focus:outline-none focus:ring-2 focus:ring-purple-500 focus:bg-white transition-all" required>
                                <button type="submit" id="custom-quiz-btn" class="bg-purple-600 hover:bg-purple-700 text-white font-bold px-6 py-3 rounded-xl text-sm transition-colors flex items-center justify-center gap-2 shadow-sm">
                                    <i class="ph ph-magic-wand text-lg"></i>
                                    <span>צור מבחן</span>
                                </button>
                            </div>
                            <div class="flex flex-wrap justify-center gap-3 text-sm">
                                <label class="flex items-center gap-2 bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-slate-700">
                                    <span class="font-bold text-xs">מספר שאלות:</span>
                                    <select id="quiz-count" class="bg-transparent font-medium focus:outline-none">
                                        <option value="3">3 שאלות</option>
                                        <option value="5">5 שאלות</option>
                                        <option value="10">10 שאלות</option>
                                        <option value="25" selected>25 שאלות</option>
                                    </select>
                                </label>
                                <label class="flex items-center gap-2 bg-slate-50 border border-slate-200 rounded-xl px-3 py-2 text-slate-700">
                                    <span class="font-bold text-xs">רמת קושי:</span>
                                    <select id="quiz-difficulty" class="bg-transparent font-medium focus:outline-none">
                                        <option value="קל">קל</option>
                                        <option value="בינוני" selected>בינוני</option>
                                        <option value="קשה">קשה (אתגר)</option>
                                    </select>
                                </label>
                            </div>
                        </form>
                        <div id="quiz-loading" class="hidden mt-4 text-sm text-purple-600 font-medium flex items-center justify-center gap-2">
                            <i class="ph ph-spinner animate-spin text-lg"></i>
                            <span>בונה עבורך מבחן מותאם אישית...</span>
                        </div>
                    </div>
                </div>

                <!-- מסך מבחן פעיל -->
                <div id="quiz-active" class="hidden bg-white p-6 sm:p-8 rounded-3xl shadow-sm border border-slate-200">
                    <div class="flex justify-between items-center mb-6 pb-4 border-b border-slate-100">
                        <span id="quiz-subject-badge" class="bg-indigo-100 text-indigo-700 text-xs font-bold px-3 py-1.5 rounded-full">מקצוע</span>
                        <span id="quiz-progress" class="text-sm font-bold text-slate-500">שאלה 1 מתוך 3</span>
                    </div>
                    <h3 id="quiz-question" class="text-xl sm:text-2xl font-bold text-slate-900 mb-6 leading-relaxed"></h3>
                    <div id="quiz-options" class="space-y-3 mb-6"></div>
                    <div id="quiz-feedback" class="hidden"></div>
                    <div class="flex justify-between items-center mt-4">
                        <button onclick="resetQuiz()" class="text-slate-500 hover:text-slate-700 text-sm font-medium transition-colors">ביטול וחזרה</button>
                        <button id="quiz-next-btn" onclick="nextQuestion()" class="hidden bg-indigo-600 hover:bg-indigo-700 text-white font-bold px-6 py-3 rounded-xl shadow-md transition-all flex items-center gap-2">
                            <span>לשאלה הבאה</span>
                            <i class="ph ph-arrow-left text-lg"></i>
                        </button>
                    </div>
                </div>

                <!-- מסך סיום מבחן ותוצאה -->
                <div id="quiz-result" class="hidden bg-white p-8 rounded-3xl shadow-sm border border-slate-200 text-center">
                    <div id="result-icon" class="w-20 h-20 rounded-full flex items-center justify-center mx-auto mb-4 text-4xl"></div>
                    <h2 class="text-3xl font-black text-slate-900 mb-2">סיימת את המבחן!</h2>
                    <p class="text-slate-600 mb-6">הציון שלך הוא:</p>
                    <div id="result-score" class="text-5xl font-black text-indigo-600 mb-8">100</div>
                    <button onclick="resetQuiz()" class="bg-indigo-600 hover:bg-indigo-700 text-white font-bold px-8 py-3.5 rounded-xl shadow-md transition-all">
                        חזור לבחירת מבחן
                    </button>
                </div>
            </div>
        </section>

        <!-- מסך מורה פרטי לשפות (Language Tutor) -->
        <section id="tab-tutor" class="tab-content hidden fade-in">
            <!-- שלב בחירת השפה -->
            <div id="tutor-setup" class="max-w-4xl mx-auto bg-white p-8 rounded-3xl shadow-sm border border-slate-200 text-center">
                <div class="w-16 h-16 bg-rose-100 text-rose-600 rounded-2xl flex items-center justify-center mx-auto mb-4">
                    <i class="ph ph-translate text-3xl"></i>
                </div>
                <h2 id="tutor-setup-title" class="text-3xl font-black text-slate-900 mb-2">שלום! אני המורה הפרטי שלך לשפות</h2>
                <p id="tutor-setup-desc" class="text-slate-600 mb-8 text-base">איזו שפה תרצה ללמוד ולתרגל איתי היום? בחר מהרשימה או כתוב כל שפה אחרת!</p>

                <div class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 gap-4 mb-8">
                    <button onclick="startLanguageTutor('אנגלית')" class="p-4 rounded-2xl border-2 border-slate-200 hover:border-rose-500 hover:bg-rose-50 transition-all group">
                        <span class="text-3xl block mb-2 group-hover:scale-110 transition-transform">🇬🇧</span>
                        <span class="font-bold text-slate-800">אנגלית</span>
                    </button>
                    <button onclick="startLanguageTutor('ערבית')" class="p-4 rounded-2xl border-2 border-slate-200 hover:border-rose-500 hover:bg-rose-50 transition-all group">
                        <span class="text-3xl block mb-2 group-hover:scale-110 transition-transform">🌍</span>
                        <span class="font-bold text-slate-800">ערבית</span>
                    </button>
                    <button onclick="startLanguageTutor('ספרדית')" class="p-4 rounded-2xl border-2 border-slate-200 hover:border-rose-500 hover:bg-rose-50 transition-all group">
                        <span class="text-3xl block mb-2 group-hover:scale-110 transition-transform">🇪🇸</span>
                        <span class="font-bold text-slate-800">ספרדית</span>
                    </button>
                    <button onclick="startLanguageTutor('צרפתית')" class="p-4 rounded-2xl border-2 border-slate-200 hover:border-rose-500 hover:bg-rose-50 transition-all group">
                        <span class="text-3xl block mb-2 group-hover:scale-110 transition-transform">🇫🇷</span>
                        <span class="font-bold text-slate-800">צרפתית</span>
                    </button>
                    <button onclick="startLanguageTutor('רוסית')" class="p-4 rounded-2xl border-2 border-slate-200 hover:border-rose-500 hover:bg-rose-50 transition-all group">
                        <span class="text-3xl block mb-2 group-hover:scale-110 transition-transform">🇷🇺</span>
                        <span class="font-bold text-slate-800">רוסית</span>
                    </button>
                    <button onclick="startLanguageTutor('איטלקית')" class="p-4 rounded-2xl border-2 border-slate-200 hover:border-rose-500 hover:bg-rose-50 transition-all group">
                        <span class="text-3xl block mb-2 group-hover:scale-110 transition-transform">🇮🇹</span>
                        <span class="font-bold text-slate-800">איטלקית</span>
                    </button>
                    <button onclick="startLanguageTutor('גרמנית')" class="p-4 rounded-2xl border-2 border-slate-200 hover:border-rose-500 hover:bg-rose-50 transition-all group">
                        <span class="text-3xl block mb-2 group-hover:scale-110 transition-transform">🇩🇪</span>
                        <span class="font-bold text-slate-800">גרמנית</span>
                    </button>
                    <button onclick="startLanguageTutor('יפנית')" class="p-4 rounded-2xl border-2 border-slate-200 hover:border-rose-500 hover:bg-rose-50 transition-all group">
                        <span class="text-3xl block mb-2 group-hover:scale-110 transition-transform">🇯🇵</span>
                        <span class="font-bold text-slate-800">יפנית</span>
                    </button>
                </div>

                <div class="border-t border-slate-100 pt-6">
                    <p class="text-sm font-bold text-slate-700 mb-3">לא מצאת את השפה שלך? כתוב כאן:</p>
                    <form onsubmit="handleCustomLanguageSubmit(event)" class="max-w-md mx-auto flex gap-2">
                        <input type="text" id="custom-lang-input" placeholder="למשל: סינית, פורטוגזית, יוונית..." 
                            class="flex-grow bg-slate-100 border border-slate-200 rounded-xl px-4 py-3 text-sm focus:outline-none focus:ring-2 focus:ring-rose-500 focus:bg-white transition-all" required>
                        <button type="submit" class="bg-rose-600 hover:bg-rose-700 text-white font-bold px-5 py-3 rounded-xl text-sm transition-colors shadow-sm">
                            התחל ללמוד
                        </button>
                    </form>
                </div>
            </div>

            <!-- שלב השיעור והצ'אט עם המורה הפרטי -->
            <div id="tutor-active" class="hidden bg-white rounded-3xl shadow-sm border border-slate-200 overflow-hidden flex flex-col h-[70vh] min-h-[500px]">
                <div class="bg-rose-600 text-white p-4 sm:p-5 flex justify-between items-center">
                    <div class="flex items-center gap-3">
                        <div class="bg-white/20 p-2 rounded-xl">
                            <i class="ph ph-chats-teardrop text-2xl"></i>
                        </div>
                        <div>
                            <h2 class="font-bold text-lg">מורה פרטי - <span id="tutor-lang-title">אנגלית</span></h2>
                            <p class="text-xs text-rose-100">מתרגלים אוצר מילים, הגייה ושיחה ביחד</p>
                        </div>
                    </div>
                    <button onclick="resetTutor()" class="bg-white/20 hover:bg-white/30 text-white text-xs font-bold px-3 py-2 rounded-lg transition-colors">
                        החלף שפה
                    </button>
                </div>

                <!-- אזור הודעות השיעור -->
                <div id="tutor-messages" class="flex-grow p-4 sm:p-6 overflow-y-auto space-y-4 bg-slate-50"></div>

                <!-- כפתורי עזר מהירים לתלמיד -->
                <div class="px-4 py-2 bg-white border-t border-slate-100 flex flex-wrap gap-2">
                    <button type="button" onclick="sendQuickTutorPrompt('תלמד אותי 5 מילים חשובות למתחילים עם תרגום והגייה')" class="bg-rose-50 hover:bg-rose-100 text-rose-700 text-xs font-bold px-3 py-1.5 rounded-full transition-colors">
                        5 מילים למתחילים
                    </button>
                    <button type="button" onclick="sendQuickTutorPrompt('איך אומרים שלום, מה שלומך ותודה?')" class="bg-rose-50 hover:bg-rose-100 text-rose-700 text-xs font-bold px-3 py-1.5 rounded-full transition-colors">
                        ברכות ונימוסים
                    </button>
                    <button type="button" onclick="sendQuickTutorPrompt('תעשה איתי תרגול שיחה קצר ברמה קלה')" class="bg-rose-50 hover:bg-rose-100 text-rose-700 text-xs font-bold px-3 py-1.5 rounded-full transition-colors">
                        תרגול שיחה קצר
                    </button>
                </div>

                <!-- שדה הזנת הודעה למורה -->
                <div class="p-4 bg-white border-t border-slate-200">
                    <form onsubmit="handleTutorSubmit(event)" class="flex gap-2">
                        <input type="text" id="tutor-input" placeholder="שאל את המורה איך אומרים מילה או נסה לכתוב משפט..." 
                            class="flex-grow bg-slate-100 border border-slate-200 rounded-xl px-4 py-3 text-sm focus:outline-none focus:ring-2 focus:ring-rose-500 focus:bg-white transition-all" required>
                        <button type="submit" class="bg-rose-600 hover:bg-rose-700 text-white px-5 py-3 rounded-xl font-bold text-sm transition-colors flex items-center gap-2 shadow-sm">
                            <span>שלח</span>
                            <i class="ph ph-paper-plane-right text-lg"></i>
                        </button>
                    </form>
                </div>
            </div>
        </section>

        <!-- מסך ניהול וכניסות (Backend Dashboard) -->
        <section id="tab-admin" class="tab-content hidden fade-in">
            <!-- מסך נעילה בסיסמה - רק מנהל האפליקציה יכול לראות כניסות -->
            <div id="admin-lock-screen" class="max-w-md mx-auto bg-white p-8 rounded-3xl shadow-sm border border-slate-200 text-center my-8">
                <div class="w-16 h-16 bg-emerald-100 text-emerald-600 rounded-2xl flex items-center justify-center mx-auto mb-4">
                    <i class="ph ph-lock-key text-3xl"></i>
                </div>
                <h2 class="text-2xl font-black text-slate-900 mb-2">כניסה לנתוני ניהול בלבד</h2>
                <p class="text-slate-500 text-sm mb-6">אזור זה מוגן בסיסמה כדי שרק אתה תוכל לצפות במספר הכניסות וביומן.</p>
                <form onsubmit="unlockAdmin(event)" class="space-y-4">
                    <input type="password" id="admin-pass-input" placeholder="הזן סיסמת מנהל..." 
                        class="w-full bg-slate-100 border border-slate-200 rounded-xl px-4 py-3 text-center text-lg tracking-widest focus:outline-none focus:ring-2 focus:ring-emerald-500 focus:bg-white transition-all" required>
                    <p id="admin-pass-error" class="hidden text-red-500 text-xs font-bold">הסיסמה שגויה, נסה שוב.</p>
                    <button type="submit" class="w-full bg-emerald-600 hover:bg-emerald-700 text-white font-bold py-3 rounded-xl shadow-sm transition-all flex items-center justify-center gap-2">
                        <i class="ph ph-lock-open text-lg"></i>
                        <span>פתח נתוני כניסות</span>
                    </button>
                </form>
            </div>

            <!-- תוכן פאנל הניהול (מוסתר עד להזנת הסיסמה) -->
            <div id="admin-dashboard-content" class="hidden">
                <div class="mb-6 flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4">
                    <div>
                        <h2 class="text-2xl font-black text-slate-900 flex items-center gap-2">
                            <i class="ph ph-database text-emerald-600"></i>
                            פאנל ניהול ובקאנד (Backend Analytics)
                        </h2>
                        <p class="text-slate-500 text-sm">כאן תוכל לבדוק כמה אנשים נכנסו לאפליקציה וצפו בתוכן.</p>
                    </div>
                    <div class="flex flex-wrap gap-2">
                        <button onclick="openChangePassModal()" class="bg-slate-100 hover:bg-slate-200 text-slate-700 text-sm font-bold px-4 py-2.5 rounded-xl transition-all flex items-center gap-2">
                            <i class="ph ph-key text-lg"></i>
                            שנה סיסמה
                        </button>
                        <button onclick="lockAdmin()" class="bg-amber-50 hover:bg-amber-100 text-amber-700 text-sm font-bold px-4 py-2.5 rounded-xl transition-all flex items-center gap-2">
                            <i class="ph ph-lock text-lg"></i>
                            נעל
                        </button>
                        <button onclick="resetAnalytics()" class="bg-red-50 hover:bg-red-100 text-red-600 text-sm font-bold px-4 py-2.5 rounded-xl transition-all flex items-center gap-2">
                            <i class="ph ph-trash text-lg"></i>
                            איפוס נתונים
                        </button>
                        <button onclick="simulateNewVisitor()" class="bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-bold px-4 py-2.5 rounded-xl shadow-sm transition-all flex items-center gap-2">
                            <i class="ph ph-user-plus text-lg"></i>
                            דמה כניסת משתמש חדש
                        </button>
                    </div>
                </div>

                <!-- כרטיסי סטטיסטיקה -->
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-6 mb-8">
                    <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200 flex items-center gap-4">
                        <div class="w-14 h-14 bg-emerald-100 text-emerald-600 rounded-2xl flex items-center justify-center text-3xl">
                            <i class="ph ph-users"></i>
                        </div>
                        <div>
                            <p class="text-sm text-slate-500 font-medium">סה״כ כניסות</p>
                            <h3 id="admin-total-visits" class="text-3xl font-black text-slate-900">0</h3>
                        </div>
                    </div>
                    <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200 flex items-center gap-4">
                        <div class="w-14 h-14 bg-indigo-100 text-indigo-600 rounded-2xl flex items-center justify-center text-3xl">
                            <i class="ph ph-chats-circle"></i>
                        </div>
                        <div>
                            <p class="text-sm text-slate-500 font-medium">שאלות שיעורי בית</p>
                            <h3 id="admin-hw-count" class="text-3xl font-black text-slate-900">0</h3>
                        </div>
                    </div>
                    <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200 flex items-center gap-4">
                        <div class="w-14 h-14 bg-purple-100 text-purple-600 rounded-2xl flex items-center justify-center text-3xl">
                            <i class="ph ph-exam"></i>
                        </div>
                        <div>
                            <p class="text-sm text-slate-500 font-medium">מבחנים שהושלמו</p>
                            <h3 id="admin-quiz-count" class="text-3xl font-black text-slate-900">0</h3>
                        </div>
                    </div>
                </div>

                <!-- טבלת יומן כניסות -->
                <div class="bg-white rounded-3xl shadow-sm border border-slate-200 overflow-hidden">
                    <div class="p-5 border-b border-slate-100 flex justify-between items-center">
                        <h3 class="font-bold text-slate-900 flex items-center gap-2">
                            <i class="ph ph-clock-counter-clockwise text-indigo-600 text-xl"></i>
                            יומן כניסות אחרונות
                        </h3>
                    </div>
                    <div class="overflow-x-auto">
                        <table class="w-full text-right text-sm">
                            <thead class="bg-slate-50 text-slate-500 font-bold border-b border-slate-100">
                                <tr>
                                    <th class="py-3 px-5">מספר כניסה</th>
                                    <th class="py-3 px-5">תאריך ושעה</th>
                                    <th class="py-3 px-5">מכשיר</th>
                                    <th class="py-3 px-5">סטטוס</th>
                                </tr>
                            </thead>
                            <tbody id="visit-log-body" class="divide-y divide-slate-100">
                                <!-- רשומות ייטענו כאן דינמית -->
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </section>

        <!-- חלונית שינוי סיסמת מנהל -->
        <div id="change-pass-modal" class="hidden fixed inset-0 bg-slate-900/50 backdrop-blur-sm z-50 flex items-center justify-center p-4">
            <div class="bg-white rounded-3xl p-6 max-w-sm w-full shadow-xl fade-in">
                <h3 class="text-xl font-black text-slate-900 mb-2">שינוי סיסמת מנהל</h3>
                <p class="text-slate-500 text-sm mb-4">בחר סיסמה חדשה לצפייה בכניסות:</p>
                <form onsubmit="saveNewAdminPass(event)" class="space-y-4">
                    <input type="text" id="new-admin-pass" placeholder="סיסמה חדשה..." 
                        class="w-full bg-slate-100 border border-slate-200 rounded-xl px-4 py-3 text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500" required>
                    <p id="pass-saved-msg" class="hidden text-emerald-600 text-xs font-bold">הסיסמה עודכנה בהצלחה!</p>
                    <div class="flex gap-2">
                        <button type="submit" class="flex-grow bg-emerald-600 hover:bg-emerald-700 text-white font-bold py-2.5 rounded-xl text-sm transition-colors">שמור</button>
                        <button type="button" onclick="closeChangePassModal()" class="bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold px-4 py-2.5 rounded-xl text-sm transition-colors">סגור</button>
                    </div>
                </form>
            </div>
        </div>

    </main>

    <!-- תחתית הדף -->
    <footer class="bg-white border-t border-slate-200 py-6 mt-auto">
        <div class="max-w-6xl mx-auto px-4 text-center text-slate-500 text-sm">
            נבנה עבור תלמידים מצטיינים &bull; המורה החכם 2026
        </div>
    </footer>

    <!-- לוגיקת JavaScript -->
    <script>
        // --- 1. מערכת אנליטיקס ובקאנד (ניהול מונה כניסות) ---
        let appStats = {
            totalVisits: 0,
            hwQuestions: 0,
            quizzesDone: 0,
            logs: []
        };

        function initBackend() {
            const savedData = localStorage.getItem('smart_school_backend');
            if (savedData) {
                appStats = JSON.parse(savedData);
            }
            recordVisit();
        }

        function recordVisit() {
            appStats.totalVisits += 1;
            const now = new Date();
            const isMobile = window.innerWidth < 768 ? 'נייד (Mobile)' : 'מחשב (Desktop)';
            
            appStats.logs.unshift({
                id: appStats.totalVisits,
                time: now.toLocaleDateString('he-IL') + ' ' + now.toLocaleTimeString('he-IL'),
                device: isMobile,
                status: 'פעיל'
            });

            if (appStats.logs.length > 15) appStats.logs.pop();
            
            saveAndRenderStats();
        }

        function simulateNewVisitor() {
            recordVisit();
        }

        function resetAnalytics() {
            appStats = { totalVisits: 0, hwQuestions: 0, quizzesDone: 0, logs: [] };
            saveAndRenderStats();
        }

        function saveAndRenderStats() {
            try {
                localStorage.setItem('smart_school_backend', JSON.stringify(appStats));
            } catch (e) {}

            document.getElementById('header-visit-count').innerText = appStats.totalVisits;
            document.getElementById('admin-total-visits').innerText = appStats.totalVisits;
            document.getElementById('admin-hw-count').innerText = appStats.hwQuestions;
            document.getElementById('admin-quiz-count').innerText = appStats.quizzesDone;

            const logBody = document.getElementById('visit-log-body');
            if (appStats.logs.length === 0) {
                logBody.innerHTML = '<tr><td colspan="4" class="py-6 text-center text-slate-400">אין עדיין רשומות כניסה</td></tr>';
                return;
            }

            logBody.innerHTML = appStats.logs.map(log => `
                <tr class="hover:bg-slate-50 transition-colors">
                    <td class="py-3 px-5 font-bold text-slate-700">#${log.id}</td>
                    <td class="py-3 px-5 text-slate-600">${log.time}</td>
                    <td class="py-3 px-5 text-slate-600">${log.device}</td>
                    <td class="py-3 px-5">
                        <span class="bg-emerald-100 text-emerald-700 text-xs font-bold px-2.5 py-1 rounded-full">${log.status}</span>
                    </td>
                </tr>
            `).join('');
        }

        // --- 2. ניווט בין לשוניות (Tabs) ---
        function switchTab(tabId) {
            document.querySelectorAll('.tab-content').forEach(el => el.classList.add('hidden'));
            document.getElementById('tab-' + tabId).classList.remove('hidden');

            document.querySelectorAll('.nav-btn').forEach(btn => {
                btn.classList.remove('bg-indigo-50', 'text-indigo-700');
                btn.classList.add('text-slate-600');
            });
            const activeBtn = document.getElementById('nav-' + tabId);
            if (activeBtn) {
                activeBtn.classList.add('bg-indigo-50', 'text-indigo-700');
                activeBtn.classList.remove('text-slate-600');
            }
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // --- 3. עוזר לשיעורי בית (צ'אט חכם) ---
        async function handleHomeworkSubmit(e) {
            e.preventDefault();
            const input = document.getElementById('hw-input');
            const subject = document.getElementById('hw-subject').value;
            const text = input.value.trim();
            if (!text) return;

            addChatMessage(text, 'user');
            input.value = '';

            appStats.hwQuestions += 1;
            saveAndRenderStats();

            const loadingId = addLoadingMessage();

            try {
                const aiData = await fetchRealAnswerFromAI(text, subject);
                removeLoadingMessage(loadingId);
                addChatMessage(aiData.text, 'bot', text, subject, aiData.sources);
            } catch (error) {
                removeLoadingMessage(loadingId);
                const fallbackReply = generateSmartReply(text, subject);
                addChatMessage(fallbackReply, 'bot', text, subject, []);
            }
        }

        function addLoadingMessage() {
            const container = document.getElementById('chat-messages');
            const id = 'loading-' + Date.now();
            const div = document.createElement('div');
            div.id = id;
            div.className = 'flex items-start gap-3 fade-in';
            div.innerHTML = `
                <div class="w-9 h-9 rounded-full bg-indigo-100 text-indigo-600 flex items-center justify-center flex-shrink-0 font-bold">
                    <i class="ph ph-robot text-xl animate-bounce"></i>
                </div>
                <div class="bg-white border border-slate-200 p-4 rounded-2xl rounded-tr-none shadow-sm">
                    <p class="text-sm text-slate-500 flex items-center gap-2">
                        <i class="ph ph-spinner animate-spin text-lg text-indigo-600"></i>
                        פותר את התרגיל ומחפש הסבר...
                    </p>
                </div>
            `;
            container.appendChild(div);
            container.scrollTop = container.scrollHeight;
            return id;
        }

        function removeLoadingMessage(id) {
            const el = document.getElementById(id);
            if (el) el.remove();
        }

        async function fetchRealAnswerFromAI(question, subject) {
            const apiKey = ""; 
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;

            const systemPrompt = `אתה מורה פרטי חכם, מדויק וסבלני לתלמידים. המקצוע הנוכחי הוא: ${subject}. 
המשימה שלך היא לחפש מידע עדכני ומדויק מכל רחבי האינטרנט, לענות על השאלה או לפתור את התרגיל שהתלמיד שלח בצורה ברורה ומפורטת שלב אחר שלב בשפה: ${teacherSpeakLanguage} בלבד!
ודא שהתשובה נכונה לחלוטין, ובסופה כתוב בצורה ברורה את התשובה הסופית.
חשוב מאוד: אל תשתמש בכלל בסימני דולר ($), אל תשתמש בכוכביות (*) להדגשה או לרשימות, ואל תשתמש בפורמט LaTeX. כתוב את כל התרגילים והנוסחאות בצורה פשוטה ונקייה בדיוק כמו במחשבון (למשל: השתמש ב- × לכפל, ÷ או : לחילוק, x² לחזקה, ו- √ לשורש).`;

            const payload = {
                contents: [{ parts: [{ text: question }] }],
                tools: [{ "google_search": {} }],
                systemInstruction: {
                    parts: [{ text: systemPrompt }]
                }
            };

            const response = await fetch(apiUrl, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify(payload)
            });

            if (!response.ok) throw new Error('API Error');

            const result = await response.json();
            const candidate = result.candidates?.[0];
            let text = candidate?.content?.parts?.[0]?.text;
            if (!text) throw new Error('Empty response');
            text = text
                .replace(/\$\$/g, '')
                .replace(/\$/g, '')
                .replace(/\*/g, '')
                .replace(/\\times/g, '×')
                .replace(/\\cdot/g, '·')
                .replace(/\\div/g, '÷')
                .replace(/\\sqrt\{([^}]+)\}/g, '√($1)')
                .replace(/\\frac\{([^}]+)\}\{([^}]+)\}/g, '($1 / $2)');

            let sources = [];
            const groundingMetadata = candidate?.groundingMetadata;
            if (groundingMetadata && groundingMetadata.groundingAttributions) {
                sources = groundingMetadata.groundingAttributions
                    .map(attr => ({
                        uri: attr.web?.uri,
                        title: attr.web?.title
                    }))
                    .filter(s => s.uri && s.title);
            }

            return { text, sources };
        }

        function addChatMessage(text, sender, originalQuery = '', subject = '', sources = []) {
            const container = document.getElementById('chat-messages');
            const div = document.createElement('div');
            
            if (sender === 'user') {
                div.className = 'flex items-start justify-end gap-3 fade-in';
                div.innerHTML = `
                    <div class="bg-indigo-600 text-white p-4 rounded-2xl rounded-tl-none shadow-sm max-w-[85%]">
                        <p class="text-sm leading-relaxed">${escapeHtml(text)}</p>
                    </div>
                    <div class="w-9 h-9 rounded-full bg-slate-200 text-slate-600 flex items-center justify-center flex-shrink-0 font-bold">
                        <i class="ph ph-user text-xl"></i>
                    </div>
                `;
            } else {
                let sourcesHtml = '';
                if (sources && sources.length > 0) {
                    const links = sources.slice(0, 4).map(s => `
                        <a href="${s.uri}" target="_blank" rel="noopener noreferrer" 
                           class="inline-flex items-center gap-1 bg-slate-100 hover:bg-slate-200 text-slate-700 border border-slate-200 px-2.5 py-1 rounded-lg text-xs font-medium transition-colors">
                            <i class="ph ph-globe text-indigo-500"></i>
                            <span class="truncate max-w-[160px]">${escapeHtml(s.title)}</span>
                        </a>
                    `).join('');
                    sourcesHtml = `
                        <div class="mt-3 pt-3 border-t border-slate-100">
                            <p class="text-xs font-bold text-slate-500 mb-2 flex items-center gap-1">
                                <i class="ph ph-check-circle text-emerald-500"></i> מקורות מהאינטרנט שעליהם התבססה התשובה:
                            </p>
                            <div class="flex flex-wrap gap-1.5">${links}</div>
                        </div>
                    `;
                }

                let searchCardsHtml = '';
                if (originalQuery) {
                    const searchTerm = (subject && subject !== 'כללי') ? `${subject} ${originalQuery}` : originalQuery;
                    const encodedQuery = encodeURIComponent(searchTerm);
                    const googleUrl = `https://www.google.com/search?q=${encodedQuery}`;
                    const youtubeUrl = `https://www.youtube.com/results?search_query=${encodedQuery}+הסבר`;

                    searchCardsHtml = `
                        <div class="mt-3 pt-3 border-t border-slate-100">
                            <p class="text-xs font-bold text-slate-500 mb-2">עוד מקורות לימוד לתרגיל:</p>
                            <div class="flex flex-wrap gap-2">
                                <a href="${youtubeUrl}" target="_blank" rel="noopener noreferrer" 
                                   class="inline-flex items-center gap-1.5 bg-red-50 hover:bg-red-100 text-red-700 border border-red-200 px-3 py-2 rounded-xl text-xs font-bold transition-colors">
                                    <i class="ph-fill ph-youtube-logo text-base"></i>
                                    צפה בסרטוני הסבר ביוטיוב
                                </a>
                                <a href="${googleUrl}" target="_blank" rel="noopener noreferrer" 
                                   class="inline-flex items-center gap-1.5 bg-blue-50 hover:bg-blue-100 text-blue-700 border border-blue-200 px-3 py-2 rounded-xl text-xs font-bold transition-colors">
                                    <i class="ph ph-magnifying-glass text-base"></i>
                                    חפש פתרונות בגוגל
                                </a>
                            </div>
                        </div>
                    `;
                }

                div.className = 'flex items-start gap-3 fade-in';
                div.innerHTML = `
                    <div class="w-9 h-9 rounded-full bg-indigo-100 text-indigo-600 flex items-center justify-center flex-shrink-0 font-bold">
                        <i class="ph ph-robot text-xl"></i>
                    </div>
                    <div class="bg-white border border-slate-200 p-4 rounded-2xl rounded-tr-none shadow-sm max-w-[85%]">
                        <p class="text-sm text-slate-800 leading-relaxed whitespace-pre-line">${text}</p>
                        ${sourcesHtml}
                        ${searchCardsHtml}
                    </div>
                `;
            }

            container.appendChild(div);
            container.scrollTop = container.scrollHeight;
        }

        function generateSmartReply(question, subject) {
            const q = question.toLowerCase();
            if (q.includes('משוואה') || q.includes('שורש') || q.includes('מתמטיקה') || subject === 'מתמטיקה') {
                return `שאלה מצוינת במתמטיקה!\n\nכדי לפתור משוואות בצורה הכי קלה:\n1. העבר את כל הנעלמים (x) לצד אחד ואת המספרים לצד השני.\n2. זכור להחליף סימן (+ הופך ל- -) בכל פעם שמעבירים אגף.\n3. חלק את שני הצדדים במקדם של הנעלם.\n\nרוצה לכתוב את התרגיל המדויק כדי שנפתור אותו ביחד?`;
            }
            if (q.includes('אנגלית') || q.includes('english') || subject === 'אנגלית') {
                return `באנגלית הכלל הכי חשוב הוא מבנה המשפט:\nSubject (נושא) + Verb (פועל) + Object (מושא).\nלדוגמה: "I love learning" (אני אוהב ללמוד).\nאם תכתוב לי מילה או משפט שאתה רוצה לתרגם או לבדוק, אשמח לעזור!`;
            }
            if (q.includes('היסטוריה') || subject === 'היסטוריה') {
                return `טיפ לסיכום בהיסטוריה: תמיד חפש את 3 השאלות:\n• מתי זה קרה?\n• למה זה קרה (הסיבה)?\n• מה השתנה בעקבות זה (התוצאה)?\nזה יעזור לך לזכור כל אירוע בקלות למבחן!`;
            }
            return `קיבלתי את השאלה שלך בנושא "${subject}"!\nכדי לעזור לך להבין בצורה הטובה ביותר, נסה לחלק את הבעיה לשלבים קטנים.\nכתוב לי מה החלק שהכי מבלבל אותך ואסביר לך אותו בצורה פשוטה וברורה.`;
        }

        function escapeHtml(text) {
            return text.replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;");
        }

        // --- 4. מערכת מבחנים (Quiz) ---
        const quizDatabase = {
            'מתמטיקה': [
                { q: 'מה הפתרון של המשוואה: 2x + 6 = 14 ?', options: ['x = 4', 'x = 5', 'x = 3', 'x = 8'], correct: 0, exp: 'מעבירים 6 לצד שני (14-6=8), ואז מחלקים ב-2 ומקבלים 4.' },
                { q: 'כמה הם 20% מתוך 200?', options: ['20', '40', '50', '10'], correct: 1, exp: '10% מתוך 200 הם 20, לכן 20% הם כפול מזה: 40.' },
                { q: 'מהו סכום הזוויות הפנימיות במשולש?', options: ['360 מעלות', '90 מעלות', '180 מעלות', '270 מעלות'], correct: 2, exp: 'בכל משולש, סכום שלוש הזוויות הוא תמיד 180 מעלות.' }
            ],
            'אנגלית': [
                { q: 'מהי המילה המתאימה למשפט: "She ____ to school every day."', options: ['go', 'going', 'goes', 'gone'], correct: 2, exp: 'בזמן הווה פשוט (Present Simple), אחרי He/She/It מוסיפים es/s לפועל.' },
                { q: 'מה הפירוש של המילה "Library"?', options: ['חנות ספרים', 'ספרייה', 'מחברת', 'בית ספר'], correct: 1, exp: 'Library היא ספרייה. חנות ספרים היא Bookstore.' },
                { q: 'איזו מילה היא ההפך מ-"Difficult" (קשה)?', options: ['Hard', 'Easy', 'Fast', 'Big'], correct: 1, exp: 'Easy פירושו קל.' }
            ],
            'היסטוריה ומדעים': [
                { q: 'מהו כוכב הלכת הקרוב ביותר לשמש?', options: ['מאדים', 'נוגה', 'כוכב חמה (מרקורי)', 'כדור הארץ'], correct: 2, exp: 'כוכב חמה (Mercury) הוא הקרוב ביותר לשמש במערכת השמש שלנו.' },
                { q: 'באיזו שנה הוקמה מדינת ישראל?', options: ['1945', '1948', '1950', '1967'], correct: 1, exp: 'מדינת ישראל הוקמה בה\' באייר תש"ח, 14 במאי 1948.' },
                { q: 'מהו המרכיב העיקרי באוויר שאנו נושמים?', options: ['חמצן', 'פחמן דו חמצני', 'חנקן', 'מימן'], correct: 2, exp: 'כ-78% מהאוויר הוא חנקן, ורק כ-21% הוא חמצן.' }
            ]
        };

        let currentQuiz = [];
        let currentQIndex = 0;
        let score = 0;
        let currentSubject = '';

        function openTopicPrompt(subject) {
            const input = document.getElementById('custom-quiz-topic');
            const label = document.getElementById('custom-quiz-label');
            label.innerText = `באיזה נושא ב${subject} תרצה שהמבחן יהיה?`;
            const placeholders = {
                'מתמטיקה': 'למשל: שברים, אחוזים, משוואות, שטחים...',
                'אנגלית': 'למשל: זמנים (Present Simple), אוצר מילים, פעלים...',
                'היסטוריה': 'למשל: מלחמת העולם הראשונה, ציונות, העלייה הראשונה...',
                'גאוגרפיה': 'למשל: אקלים, מפת ישראל, רעידות אדמה, מדינות אירופה...',
                'תנ״ך': 'למשל: ספר בראשית, עשרת הדיברות, שאול ודוד, נביאים...',
                'אלקטרוניקה': 'למשל: חוק אוהם, נגדים וקבלים, מעגלים חשמליים, דיודות...',
                'פיזיקה': 'למשל: מהירות ותאוצה, חוקי ניוטון, אנרגיה, אופטיקה...',
                'אזרחות': 'למשל: דמוקרטיה, הפרדת רשויות, זכויות האדם והאזרח...',
                'ספרות': 'למשל: שירת ימי הביניים, סיפור קצר, אמצעים אומנותיים...'
            };
            input.placeholder = placeholders[subject] || 'כתוב כאן את הנושא הספציפי...';
            input.value = subject + ' - ';
            input.focus();
            input.scrollIntoView({ behavior: 'smooth', block: 'center' });
        }

        async function handleCustomQuizSubmit(e) {
            e.preventDefault();
            const topicInput = document.getElementById('custom-quiz-topic');
            const topic = topicInput.value.trim();
            const count = parseInt(document.getElementById('quiz-count').value, 10) || 25;
            const difficulty = document.getElementById('quiz-difficulty').value || 'בינוני';
            if (!topic) return;

            const btn = document.getElementById('custom-quiz-btn');
            const loading = document.getElementById('quiz-loading');
            btn.disabled = true;
            btn.classList.add('opacity-50');
            loading.classList.remove('hidden');

            try {
                const customQuestions = await generateCustomQuizWithAI(topic, count, difficulty);
                currentSubject = `${topic} (${difficulty})`;
                currentQuiz = customQuestions;
                currentQIndex = 0;
                score = 0;

                document.getElementById('quiz-setup').classList.add('hidden');
                document.getElementById('quiz-result').classList.add('hidden');
                document.getElementById('quiz-active').classList.remove('hidden');
                document.getElementById('quiz-subject-badge').innerText = currentSubject;

                renderQuestion();
            } catch (err) {
                startQuiz('מתמטיקה');
            } finally {
                btn.disabled = false;
                btn.classList.remove('opacity-50');
                loading.classList.add('hidden');
            }
        }

        async function generateCustomQuizWithAI(topic, count = 25, difficulty = 'בינוני') {
            const apiKey = "";
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;

            const isMath = topic.includes('מתמטיקה') || topic.includes('חשבון') || topic.includes('אלגברה') || topic.includes('גיאומטריה') || topic.includes('משווא') || topic.includes('שברי');
            const mathInstruction = isMath 
                ? `\nחשוב מאוד למתמטיקה: אל תכתוב שאלות מילוליות ארוכות או שאלות הגדרה תיאורטיות! כל שאלה חייבת להיות תרגיל מתמטי קצר וברור לפתרון (לדוגמה: "פתרו את המשוואה: 3x - 5 = 10", "חשבו: 2/3 + 1/6 =", "מהו 25% מתוך 80?"). כתוב תרגילים נקיים כמו במחשבון.` 
                : '';

            const prompt = `צור מבחן אמריקאי קצר בשפה: ${teacherSpeakLanguage} בלבד! עם ${count} שאלות ברמת קושי "${difficulty}" לתלמידי בית ספר בנושא: "${topic}".${mathInstruction}
כל שאלה, כל 4 אפשרויות התשובה וההסבר חייבים להיות כתובים בשפה: ${teacherSpeakLanguage}. כאשר השדה "correct" הוא האינדקס (מ-0 עד 3) של התשובה הנכונה בלבד. ודא באופן מוחלט שהתשובה הנכונה וההסבר מדויקים לחלוטין ועובדתיים.
חשוב מאוד: אל תשתמש בכלל בסימני דולר ($), אל תשתמש בכוכביות (*) ואל תשתמש ב-LaTeX. כתוב תרגילים בצורה נקייה כמו במחשבון (למשל × לכפל ו-÷ לחילוק).`;

            const payload = {
                contents: [{ parts: [{ text: prompt }] }],
                tools: [{ "google_search": {} }],
                generationConfig: {
                    responseMimeType: "application/json",
                    responseSchema: {
                        type: "ARRAY",
                        items: {
                            type: "OBJECT",
                            properties: {
                                q: { type: "STRING" },
                                options: {
                                    type: "ARRAY",
                                    items: { type: "STRING" }
                                },
                                correct: { type: "INTEGER" },
                                exp: { type: "STRING" }
                            },
                            required: ["q", "options", "correct", "exp"]
                        }
                    }
                }
            };

            const response = await fetch(apiUrl, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify(payload)
            });

            if (!response.ok) throw new Error('Quiz API Error');

            const result = await response.json();
            const jsonText = result.candidates?.[0]?.content?.parts?.[0]?.text;
            if (!jsonText) throw new Error('Empty quiz response');

            const cleanText = jsonText.replace(/\$/g, '').replace(/\*/g, '');
            const parsed = JSON.parse(cleanText);
            if (!Array.isArray(parsed) || parsed.length === 0) throw new Error('Invalid quiz format');
            return parsed;
        }

        function startQuiz(subject) {
            currentSubject = subject;
            currentQuiz = quizDatabase[subject];
            currentQIndex = 0;
            score = 0;

            document.getElementById('quiz-setup').classList.add('hidden');
            document.getElementById('quiz-result').classList.add('hidden');
            document.getElementById('quiz-active').classList.remove('hidden');
            document.getElementById('quiz-subject-badge').innerText = subject;

            renderQuestion();
        }

        function renderQuestion() {
            const qData = currentQuiz[currentQIndex];
            document.getElementById('quiz-progress').innerText = `שאלה ${currentQIndex + 1} מתוך ${currentQuiz.length}`;
            document.getElementById('quiz-question').innerText = qData.q;
            document.getElementById('quiz-feedback').classList.add('hidden');
            document.getElementById('quiz-next-btn').classList.add('hidden');

            const optionsContainer = document.getElementById('quiz-options');
            optionsContainer.innerHTML = qData.options.map((opt, idx) => `
                <button onclick="selectAnswer(${idx})" class="quiz-opt-btn w-full text-right p-4 rounded-xl border-2 border-slate-200 hover:border-indigo-400 hover:bg-indigo-50 transition-all font-medium text-slate-800">
                    ${opt}
                </button>
            `).join('');
        }

        function selectAnswer(selectedIdx) {
            const qData = currentQuiz[currentQIndex];
            const buttons = document.querySelectorAll('.quiz-opt-btn');
            const feedback = document.getElementById('quiz-feedback');

            buttons.forEach((btn, idx) => {
                btn.disabled = true;
                if (idx === qData.correct) {
                    btn.classList.remove('border-slate-200', 'hover:bg-indigo-50');
                    btn.classList.add('border-emerald-500', 'bg-emerald-50', 'text-emerald-800');
                } else if (idx === selectedIdx) {
                    btn.classList.remove('border-slate-200', 'hover:bg-indigo-50');
                    btn.classList.add('border-red-400', 'bg-red-50', 'text-red-800');
                }
            });

            feedback.classList.remove('hidden');
            if (selectedIdx === qData.correct) {
                score++;
                feedback.className = 'p-4 rounded-xl mb-6 text-sm font-medium bg-emerald-50 text-emerald-800 border border-emerald-200';
                feedback.innerHTML = `<i class="ph ph-check-circle text-lg align-middle ml-1"></i> <b>כל הכבוד! תשובה נכונה.</b> ${qData.exp}`;
            } else {
                feedback.className = 'p-4 rounded-xl mb-6 text-sm font-medium bg-red-50 text-red-800 border border-red-200';
                feedback.innerHTML = `<i class="ph ph-x-circle text-lg align-middle ml-1"></i> <b>לא נורא, הפעם טעית.</b> ${qData.exp}`;
            }

            document.getElementById('quiz-next-btn').classList.remove('hidden');
        }

        function nextQuestion() {
            currentQIndex++;
            if (currentQIndex < currentQuiz.length) {
                renderQuestion();
            } else {
                showQuizResult();
            }
        }

        function showQuizResult() {
            document.getElementById('quiz-active').classList.add('hidden');
            document.getElementById('quiz-result').classList.remove('hidden');

            const finalScore = Math.round((score / currentQuiz.length) * 100);
            document.getElementById('result-score').innerText = finalScore;

            const iconDiv = document.getElementById('result-icon');
            if (finalScore >= 80) {
                iconDiv.className = 'w-20 h-20 rounded-full flex items-center justify-center mx-auto mb-4 text-4xl bg-emerald-100 text-emerald-600';
                iconDiv.innerHTML = '<i class="ph ph-trophy"></i>';
            } else {
                iconDiv.className = 'w-20 h-20 rounded-full flex items-center justify-center mx-auto mb-4 text-4xl bg-amber-100 text-amber-600';
                iconDiv.innerHTML = '<i class="ph ph-star"></i>';
            }

            appStats.quizzesDone += 1;
            saveAndRenderStats();
        }

        function resetQuiz() {
            document.getElementById('quiz-result').classList.add('hidden');
            document.getElementById('quiz-setup').classList.remove('hidden');
        }

        // --- 4.5 מורה פרטי לשפות (Language Tutor) ---
        let currentTutorLanguage = '';
        let teacherSpeakLanguage = 'עברית';

        function setTeacherLanguage(lang, btn) {
            teacherSpeakLanguage = lang;
            document.querySelectorAll('.teacher-lang-btn').forEach(b => {
                b.className = 'teacher-lang-btn bg-white/15 hover:bg-white/25 text-white border border-white/20 px-4 py-2 rounded-xl text-sm font-bold transition-all';
            });
            btn.className = 'teacher-lang-btn bg-white text-indigo-700 px-4 py-2 rounded-xl text-sm font-bold transition-all shadow-sm';
            applyAppLanguage(lang);
        }

        function applyAppLanguage(lang) {
            const uiText = {
                'עברית': {
                    dir: 'rtl',
                    welcomeTitle: 'ברוך הבא! 👋',
                    welcomeDesc: 'שמחים שהגעת לאפליקציית הלימודים שלך. כאן תוכל לקבל עזרה בשיעורי בית, להתכונן למבחנים וללמוד שפות עם מורה פרטי!',
                    enterBtn: 'כניסה לאפליקציה',
                    langLabel: 'איזו שפה אתה רוצה לדבר עם המורה?',
                    navHome: 'ראשי',
                    navHw: 'עוזר לשיעורי בית',
                    navQuiz: 'הכנה למבחנים',
                    navTutor: 'מורה פרטי לשפות',
                    navAdmin: 'ניהול וכניסות',
                    homeTitle: 'להצליח בשיעורי הבית ובמבחנים בקלות!',
                    homeDesc: 'קבלו עזרה מיידית עם הסברים חכמים מבוססי אינטרנט לשיעורי הבית, ותרגלו מבחנים בכל 9 המקצועות.',
                    homeBtnHw: 'התחל לפתור שיעורי בית',
                    homeBtnQuiz: 'עבור להכנה למבחנים',
                    hwTitle: 'העוזר החכם לשיעורי בית',
                    hwSub: 'זמין לעזור לך להבין כל נושא בבית הספר',
                    hwPlaceholder: 'כתוב את השאלה שלך כאן...',
                    quizTitle: 'מוכנים לבדוק את עצמכם?',
                    quizDesc: 'בחרו מקצוע והתחילו מבחן תרגול קצר שיכין אתכם למבחן האמיתי.',
                    quizCustomLabel: 'כתוב איזה נושא שאתה רוצה למבחן (בכל מקצוע):',
                    quizBtn: 'צור מבחן',
                    tutorTitle: 'שלום! אני המורה הפרטי שלך לשפות',
                    tutorDesc: 'איזו שפה תרצה ללמוד ולתרגל איתי היום? בחר מהרשימה או כתוב כל שפה אחרת!'
                },
                'אנגלית': {
                    dir: 'ltr',
                    welcomeTitle: 'Welcome! 👋',
                    welcomeDesc: 'Welcome to your smart learning app. Get homework help, prepare for exams, and learn languages with a private tutor!',
                    enterBtn: 'Enter App',
                    langLabel: 'Which language do you want to speak with the teacher?',
                    navHome: 'Home',
                    navHw: 'Homework Helper',
                    navQuiz: 'Exam Prep',
                    navTutor: 'Language Tutor',
                    navAdmin: 'Admin & Visits',
                    homeTitle: 'Succeed in Homework & Exams Easily!',
                    homeDesc: 'Get instant help with smart web-based explanations for homework, and practice quizzes in all 9 subjects.',
                    homeBtnHw: 'Start Homework Help',
                    homeBtnQuiz: 'Go to Exam Prep',
                    hwTitle: 'Smart Homework Helper',
                    hwSub: 'Available to help you understand any school subject',
                    hwPlaceholder: 'Type your question here...',
                    quizTitle: 'Ready to Test Yourself?',
                    quizDesc: 'Choose a subject and start a practice quiz to prepare for the real test.',
                    quizCustomLabel: 'Write any topic you want for the quiz:',
                    quizBtn: 'Create Quiz',
                    tutorTitle: 'Hello! I am your private language tutor',
                    tutorDesc: 'Which language would you like to learn and practice today? Choose from the list or type any other language!'
                },
                'רוסית': {
                    dir: 'ltr',
                    welcomeTitle: 'Добро пожаловать! 👋',
                    welcomeDesc: 'Рады видеть вас в умном учебном приложении. Получайте помощь с уроками, готовьтесь к тестам и учите языки с репетитором!',
                    enterBtn: 'Войти в приложение',
                    langLabel: 'На каком языке вы хотите говорить с учителем?',
                    navHome: 'Главная',
                    navHw: 'Помощник по урокам',
                    navQuiz: 'Подготовка к тестам',
                    navTutor: 'Репетитор языков',
                    navAdmin: 'Статистика',
                    homeTitle: 'Легко справляйтесь с уроками и тестами!',
                    homeDesc: 'Получайте мгновенную помощь с умными объяснениями для домашних заданий и тренируйте тесты по всем 9 предметам.',
                    homeBtnHw: 'Начать домашнюю работу',
                    homeBtnQuiz: 'Перейти к тестам',
                    hwTitle: 'Умный помощник по урокам',
                    hwSub: 'Готов помочь вам понять любую школьную тему',
                    hwPlaceholder: 'Напишите ваш вопрос здесь...',
                    quizTitle: 'Готовы проверить себя?',
                    quizDesc: 'Выберите предмет и начните тренировочный тест для подготовки к настоящему экзамену.',
                    quizCustomLabel: 'Напишите любую тему для теста:',
                    quizBtn: 'Создать тест',
                    tutorTitle: 'Привет! Я твой личный репетитор по языкам',
                    tutorDesc: 'Какой язык ты хочешь учить и практиковать сегодня? Выбери из списка или напиши любой другой!'
                },
                'ערבית': {
                    dir: 'rtl',
                    welcomeTitle: 'أهلاً بك! 👋',
                    welcomeDesc: 'سعداء بانضمامك إلى تطبيق الدراسة الذكي. احصل على مساعدة في الواجبات، استعد للامتحانات وتعلم اللغات مع معلم خاص!',
                    enterBtn: 'الدخول إلى التطبيق',
                    langLabel: 'بأي لغة تريد التحدث مع المعلم؟',
                    navHome: 'الرئيسية',
                    navHw: 'مساعد الواجبات',
                    navQuiz: 'التحضير للامتحانات',
                    navTutor: 'معلم اللغات الخاص',
                    navAdmin: 'الإدارة والزيارات',
                    homeTitle: 'انجح في واجباتك وامتحاناتك بسهولة!',
                    homeDesc: 'احصل على مساعدة فورية مع شروحات ذكية للواجبات المنزلية، وتدرب على الاختبارات في جميع المواد التسع.',
                    homeBtnHw: 'ابدأ حل الواجبات',
                    homeBtnQuiz: 'انتقل إلى الامتحانات',
                    hwTitle: 'المساعد الذكي للواجبات المنزلية',
                    hwSub: 'متاح لمساعدتك في فهم أي موضوع مدرسي',
                    hwPlaceholder: 'اكتب سؤالك هنا...',
                    quizTitle: 'هل أنت مستعد لاختبار نفسك؟',
                    quizDesc: 'اختر مادة وابدأ اختباراً تدريبياً قصيراً للاستعداد للامتحان الحقيقي.',
                    quizCustomLabel: 'اكتب أي موضوع تريده للاختبار:',
                    quizBtn: 'إنشاء اختبار',
                    tutorTitle: 'مرحباً! أنا معلمك الخاص للغات',
                    tutorDesc: 'أي لغة تريد تعلمها وممارستها اليوم؟ اختر من القائمة أو اكتب أي لغة أخرى!'
                }
            };

            const t = uiText[lang] || uiText['עברית'];
            document.documentElement.dir = t.dir;
            document.documentElement.lang = lang === 'אנגלית' ? 'en' : lang === 'רוסית' ? 'ru' : lang === 'ערבית' ? 'ar' : 'he';

            const setText = (id, text) => {
                const el = document.getElementById(id);
                if (el) el.innerText = text;
            };

            setText('welcome-title', t.welcomeTitle);
            setText('welcome-desc', t.welcomeDesc);
            setText('welcome-enter-btn', t.enterBtn);
            setText('welcome-lang-label', t.langLabel);

            const navHome = document.getElementById('nav-home');
            const navHw = document.getElementById('nav-homework');
            const navQuiz = document.getElementById('nav-quiz');
            const navTutor = document.getElementById('nav-tutor');
            const navAdmin = document.getElementById('nav-admin');
            if (navHome) navHome.innerHTML = `<i class="ph ph-house ml-1.5 text-lg align-middle"></i>${t.navHome}`;
            if (navHw) navHw.innerHTML = `<i class="ph ph-book-open-text ml-1.5 text-lg align-middle"></i>${t.navHw}`;
            if (navQuiz) navQuiz.innerHTML = `<i class="ph ph-exam ml-1.5 text-lg align-middle"></i>${t.navQuiz}`;
            if (navTutor) navTutor.innerHTML = `<i class="ph ph-translate ml-1.5 text-lg align-middle text-rose-500"></i>${t.navTutor}`;
            if (navAdmin) navAdmin.innerHTML = `<i class="ph ph-chart-bar ml-1.5 text-lg align-middle text-emerald-600"></i>${t.navAdmin}`;

            setText('home-hero-title', t.homeTitle);
            setText('home-hero-desc', t.homeDesc);
            const homeBtnHw = document.getElementById('home-btn-hw');
            const homeBtnQuiz = document.getElementById('home-btn-quiz');
            if (homeBtnHw) homeBtnHw.innerHTML = `<i class="ph ph-sparkle text-xl"></i> ${t.homeBtnHw}`;
            if (homeBtnQuiz) homeBtnQuiz.innerHTML = `<i class="ph ph-exam text-xl"></i> ${t.homeBtnQuiz}`;

            setText('hw-header-title', t.hwTitle);
            setText('hw-header-sub', t.hwSub);
            const hwInput = document.getElementById('hw-input');
            if (hwInput) hwInput.placeholder = t.hwPlaceholder;

            setText('quiz-setup-title', t.quizTitle);
            setText('quiz-setup-desc', t.quizDesc);
            setText('custom-quiz-label', t.quizCustomLabel);
            const customQuizBtn = document.getElementById('custom-quiz-btn');
            if (customQuizBtn) customQuizBtn.innerHTML = `<i class="ph ph-magic-wand text-lg"></i> <span>${t.quizBtn}</span>`;

            setText('tutor-setup-title', t.tutorTitle);
            setText('tutor-setup-desc', t.tutorDesc);
        }

        function startLanguageTutor(lang) {
            currentTutorLanguage = lang;
            document.getElementById('tutor-lang-title').innerText = lang;
            document.getElementById('tutor-setup').classList.add('hidden');
            document.getElementById('tutor-active').classList.remove('hidden');

            const messages = document.getElementById('tutor-messages');
            messages.innerHTML = '';

            const welcomeTexts = {
                'עברית': `שלום! אני המורה הפרטי שלך ללימוד ${lang}. אשמח ללמד אותך מילים חדשות, דקדוק ותרגול שיחה. במה תרצה להתחיל היום?`,
                'רוסית': `Привет! Я твой личный репетитор по языку: ${lang}. Я помогу тебе выучить новые слова, произношение и вести диалог. С чего начнём?`,
                'אנגלית': `Hello! I am your personal tutor for learning ${lang}. I'm happy to help you learn new words, pronunciation, and practice conversation. Where would you like to start?`,
                'ערבית': `مرحباً! أنا معلمك الخاص لتعلم لغة ${lang}. سأساعدك على تعلم كلمات جديدة، النطق والمحادثة. بماذا تريد أن نبدأ؟`
            };
            addTutorMessage(welcomeTexts[teacherSpeakLanguage] || welcomeTexts['עברית'], 'bot');
        }

        function handleCustomLanguageSubmit(e) {
            e.preventDefault();
            const input = document.getElementById('custom-lang-input');
            const lang = input.value.trim();
            if (!lang) return;
            input.value = '';
            startLanguageTutor(lang);
        }

        function resetTutor() {
            document.getElementById('tutor-active').classList.add('hidden');
            document.getElementById('tutor-setup').classList.remove('hidden');
        }

        function sendQuickTutorPrompt(promptText) {
            document.getElementById('tutor-input').value = promptText;
            handleTutorSubmit(new Event('submit'));
        }

        async function handleTutorSubmit(e) {
            e.preventDefault();
            const input = document.getElementById('tutor-input');
            const text = input.value.trim();
            if (!text) return;

            addTutorMessage(text, 'user');
            input.value = '';

            const loadingId = addTutorLoadingMessage();
            try {
                const reply = await fetchLanguageTutorReply(text, currentTutorLanguage);
                removeLoadingMessage(loadingId);
                addTutorMessage(reply, 'bot');
            } catch (err) {
                removeLoadingMessage(loadingId);
                addTutorMessage(`מצטער, היתה תקלה קטנה בחיבור. נסה לשאול אותי שוב על ${currentTutorLanguage}!`, 'bot');
            }
        }

        function addTutorLoadingMessage() {
            const container = document.getElementById('tutor-messages');
            const id = 'tutor-loading-' + Date.now();
            const div = document.createElement('div');
            div.id = id;
            div.className = 'flex items-start gap-3 fade-in';
            div.innerHTML = `
                <div class="w-9 h-9 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center flex-shrink-0 font-bold">
                    <i class="ph ph-translate text-xl animate-bounce"></i>
                </div>
                <div class="bg-white border border-slate-200 p-4 rounded-2xl rounded-tr-none shadow-sm">
                    <p class="text-sm text-slate-500 flex items-center gap-2">
                        <i class="ph ph-spinner animate-spin text-lg text-rose-600"></i>
                        המורה מכין לך הסבר...
                    </p>
                </div>
            `;
            container.appendChild(div);
            container.scrollTop = container.scrollHeight;
            return id;
        }

        function addTutorMessage(text, sender) {
            const container = document.getElementById('tutor-messages');
            const div = document.createElement('div');
            if (sender === 'user') {
                div.className = 'flex items-start justify-end gap-3 fade-in';
                div.innerHTML = `
                    <div class="bg-rose-600 text-white p-4 rounded-2xl rounded-tl-none shadow-sm max-w-[85%]">
                        <p class="text-sm leading-relaxed">${escapeHtml(text)}</p>
                    </div>
                    <div class="w-9 h-9 rounded-full bg-slate-200 text-slate-600 flex items-center justify-center flex-shrink-0 font-bold">
                        <i class="ph ph-user text-xl"></i>
                    </div>
                `;
            } else {
                div.className = 'flex items-start gap-3 fade-in';
                div.innerHTML = `
                    <div class="w-9 h-9 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center flex-shrink-0 font-bold">
                        <i class="ph ph-translate text-xl"></i>
                    </div>
                    <div class="bg-white border border-slate-200 p-4 rounded-2xl rounded-tr-none shadow-sm max-w-[85%]">
                        <p class="text-sm text-slate-800 leading-relaxed whitespace-pre-line">${escapeHtml(text)}</p>
                    </div>
                `;
            }
            container.appendChild(div);
            container.scrollTop = container.scrollHeight;
        }

        async function fetchLanguageTutorReply(userMessage, language) {
            const apiKey = "";
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;

            const systemPrompt = `אתה מורה פרטי סבלני, חברותי ומקצועי ללימוד השפה "${language}".
דבר והסבר לתלמיד בשפה: "${teacherSpeakLanguage}".
המשימה שלך היא ללמד את התלמיד בצורה כיפית וברורה. תמיד צרף תרגום לשפת התלמיד (${teacherSpeakLanguage}) ואת דרך ההגייה למילים ולמשפטים שאתה מלמד.
חשוב מאוד: אל תשתמש בכלל בסימני דולר ($) ואל תשתמש בכוכביות (*). כתוב בצורה נקייה, מסודרת וקלה לקריאה.`;

            const payload = {
                contents: [{ parts: [{ text: userMessage }] }],
                systemInstruction: {
                    parts: [{ text: systemPrompt }]
                }
            };

            const response = await fetch(apiUrl, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify(payload)
            });

            if (!response.ok) throw new Error('Tutor API Error');
            const result = await response.json();
            let text = result.candidates?.[0]?.content?.parts?.[0]?.text;
            if (!text) throw new Error('Empty tutor response');
            return text.replace(/\$/g, '').replace(/\*/g, '');
        }

        window.onload = function() {
            initBackend();
        };

        function enterApp() {
            const overlay = document.getElementById('welcome-overlay');
            if (!overlay) return;
            overlay.classList.add('opacity-0', 'pointer-events-none');
            setTimeout(() => {
                overlay.classList.add('hidden');
            }, 500);
        }

        // --- 4.8 מערכת נעילת סיסמה לכניסות (Admin Only) ---
        function getAdminPassword() {
            try {
                return localStorage.getItem('smart_school_admin_pass') || '1234';
            } catch (e) {
                return '1234';
            }
        }

        function unlockAdmin(e) {
            e.preventDefault();
            const input = document.getElementById('admin-pass-input');
            const err = document.getElementById('admin-pass-error');
            if (input.value === getAdminPassword()) {
                err.classList.add('hidden');
                input.value = '';
                document.getElementById('admin-lock-screen').classList.add('hidden');
                document.getElementById('admin-dashboard-content').classList.remove('hidden');
            } else {
                err.classList.remove('hidden');
            }
        }

        function lockAdmin() {
            document.getElementById('admin-dashboard-content').classList.add('hidden');
            document.getElementById('admin-lock-screen').classList.remove('hidden');
        }

        function openChangePassModal() {
            document.getElementById('pass-saved-msg').classList.add('hidden');
            document.getElementById('new-admin-pass').value = '';
            document.getElementById('change-pass-modal').classList.remove('hidden');
        }

        function closeChangePassModal() {
            document.getElementById('change-pass-modal').classList.add('hidden');
        }

        function saveNewAdminPass(e) {
            e.preventDefault();
            const newPass = document.getElementById('new-admin-pass').value.trim();
            if (!newPass) return;
            try {
                localStorage.setItem('smart_school_admin_pass', newPass);
            } catch (err) {}
            document.getElementById('pass-saved-msg').classList.remove('hidden');
            setTimeout(closeChangePassModal, 1000);
        }

        // --- 5. הגנה על קוד המקור (מניעת פתיחת כלי מפתחים ולחיצה ימנית) ---
        document.addEventListener('contextmenu', function(e) {
            e.preventDefault();
        });

        document.addEventListener('keydown', function(e) {
            if (
                e.key === 'F12' ||
                (e.ctrlKey && e.shiftKey && (e.key === 'I' || e.key === 'i' || e.key === 'J' || e.key === 'j' || e.key === 'C' || e.key === 'c')) ||
                (e.ctrlKey && (e.key === 'U' || e.key === 'u' || e.key === 'S' || e.key === 's'))
            ) {
                e.preventDefault();
            }
        });
    </script>
</body>
</html>
