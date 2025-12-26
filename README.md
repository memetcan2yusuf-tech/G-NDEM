# G-NDEM
GÜNDEM360
<!DOCTYPE html>
<html lang="tr" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gündem 360 - Türkiye'nin Nabzı</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Ikonlar için Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f3f4f6;
            transition: background-color 0.3s, color 0.3s;
        }

        /* Karanlık Mod Stilleri */
        .dark body { background-color: #111827; color: #d1d5db; }
        .dark .bg-white { background-color: #1f2937; }
        .dark .bg-gray-100 { background-color: #111827; }
        .dark .bg-gray-50 { background-color: #374151; }
        .dark .text-gray-800 { color: #f9fafb; }
        .dark .text-gray-900 { color: #ffffff; }
        .dark .text-gray-600 { color: #d1d5db; }
        .dark .text-gray-500 { color: #9ca3af; }
        .dark .border-gray-200 { border-color: #4b5563; }
        .dark .shadow-lg { box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.3), 0 4px 6px -2px rgba(0, 0, 0, 0.2); }
        .dark .bg-gray-200 { background-color: #4b5563; }
        .dark .hover\:bg-gray-300:hover { background-color: #6b7280; }
        .dark #search-input { background-color: #374151; color: #f9fafb; }
        .dark .nav-link.active { color: #2dd4bf; border-bottom-color: #2dd4bf; }
        .dark .hover\:text-teal-500:hover { color: #5eead4; }
        .dark .bg-teal-100 { background-color: #042f2e; }
        .dark .text-teal-800 { color: #99f6e4; }
        .dark .main-ticker { background-color: #374151; border-color: #4b5563;}
        .dark footer { background-color: #1f2937; border-color: #4b5563; }
        .dark .modal-content { background-color: #1f2937; }
        .dark .form-input { background-color: #374151; border-color: #4b5563; color: #f9fafb; }
        .dark .skeleton { background-color: #374151; }
        .dark .notification-dropdown { background-color: #374151; border-color: #4b5563; }
        .dark .notification-item:hover { background-color: #4b5563; }

        /* Animasyonlar */
        @keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }
        .loader {
            border: 4px solid #f3f3f3; border-radius: 50%; border-top: 4px solid #14b8a6;
            width: 20px; height: 20px; animation: spin 1s linear infinite;
        }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }
        .fade-in { animation: fadeIn 0.5s ease-out forwards; }

        @keyframes dropdownFadeIn { from { opacity: 0; transform: translateY(-10px) scale(0.95); } to { opacity: 1; transform: translateY(0) scale(1); } }
        .animate-dropdown-in { animation: dropdownFadeIn 0.2s ease-out forwards; }

        @keyframes marquee {
            0% { transform: translateX(0); }
            100% { transform: translateX(-50%); }
        }
        .animate-marquee { animation: marquee 60s linear infinite; }
        .main-ticker:hover .animate-marquee {
            animation-play-state: paused;
        }
        .nav-link.active { color: #0d9488; border-bottom: 2px solid #0d9488; font-weight: 600; }
        .disabled-button { cursor: not-allowed; opacity: 0.6; }
        #back-to-top { transition: opacity 0.3s, transform 0.3s; }

        /* Yatay Kaydırılabilir Navigasyon */
        .scrollable-nav {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
        .scrollable-nav::-webkit-scrollbar {
            display: none;
        }

        /* İskelet Yükleyici Stilleri */
        @keyframes pulse { 50% { opacity: .5; } }
        .skeleton {
            animation: pulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite;
            background-color: #e5e7eb;
            border-radius: 0.5rem;
        }
        .skeleton-image { height: 10rem; border-radius: 0; }
        .skeleton-category { width: 5rem; height: 1.25rem; }
        .skeleton-date { width: 4rem; height: 1rem; }
        .skeleton-title { width: 90%; height: 1.5rem; margin-top: 0.75rem; }
        .skeleton-text { width: 100%; height: 1rem; margin-top: 0.5rem; }
        .skeleton-text-short { width: 75%; }
        .skeleton-detail-image { width: 100%; height: 24rem; }
        .skeleton-detail-title { width: 80%; height: 2.25rem; margin-top: 1rem; }
        .skeleton-detail-line { width: 100%; height: 1.25rem; margin-top: 0.75rem; }
        .skeleton-detail-line-short { width: 60%; }
    </style>
</head>
<body class="bg-gray-100 text-gray-800">

    <div class="container mx-auto px-4 py-8">

        <!-- ANA SAYFA GÖRÜNÜMÜ -->
        <div id="main-view">
            <div id="news-list-view">
                <header class="mb-6 relative">
                    <div class="flex justify-between items-center text-sm text-gray-600 mb-2 px-2 flex-wrap gap-4">
                        <div id="location-widget" class="flex items-center gap-2 text-sm text-gray-700 dark:text-gray-300">
                            <i class="fas fa-map-marker-alt text-teal-500"></i>
                            <span>Konum alınıyor...</span>
                        </div>
                        <div id="datetime-widget" class="flex items-center gap-2 font-semibold"></div>
                        <div class="flex items-center gap-4">
                            <div id="auth-buttons" class="flex items-center gap-2">
                                <button id="login-btn" class="font-semibold text-gray-600 hover:text-teal-600 transition-colors">Giriş Yap</button>
                                <span class="text-gray-300 dark:text-gray-600">|</span>
                                <button id="register-btn" class="font-semibold bg-teal-600 text-white px-3 py-1 rounded-full hover:bg-teal-700 transition-colors">Kayıt Ol</button>
                            </div>
                            <div id="user-profile" class="hidden items-center gap-4">
                                <span id="user-greeting" class="font-semibold text-gray-700 dark:text-gray-200"></span>

                                <div id="notification-area" class="relative hidden">
                                    <button id="notification-bell" class="p-2 rounded-full text-gray-500 hover:bg-gray-200 dark:hover:bg-gray-700 focus:outline-none" aria-label="Bildirimler">
                                        <i class="fas fa-bell text-xl"></i>
                                        <span id="notification-dot" class="absolute top-1 right-1 w-3 h-3 bg-red-500 rounded-full border-2 border-gray-100 dark:border-gray-800 hidden"></span>
                                    </button>
                                    <div id="notification-dropdown" class="notification-dropdown absolute right-0 mt-2 w-80 bg-white rounded-lg shadow-xl overflow-hidden z-20 hidden border dark:border-gray-600">
                                        <div class="p-3 border-b dark:border-gray-600">
                                            <h3 class="font-semibold text-gray-800">Yeni Haberler</h3>
                                        </div>
                                        <div id="notification-list" class="max-h-96 overflow-y-auto">
                                            <!-- Bildirimler buraya JS ile eklenecek -->
                                        </div>
                                    </div>
                                </div>

                                <a href="#" id="admin-panel-btn" class="text-sm font-semibold text-teal-600 hover:underline hidden" title="Yönetim Paneli"><i class="fas fa-edit"></i> Panel</a>
                                <button id="logout-btn" class="p-2 rounded-full text-gray-500 hover:bg-gray-200 dark:hover:bg-gray-700 focus:outline-none" aria-label="Çıkış Yap">
                                    <i class="fas fa-sign-out-alt text-lg"></i>
                                </button>
                            </div>
                            <button id="theme-toggle" class="p-2 rounded-full text-gray-500 hover:bg-gray-200 dark:hover:bg-gray-700 focus:outline-none" aria-label="Temayı Değiştir">
                                <i id="theme-icon" class="fas fa-moon text-xl"></i>
                            </button>
                        </div>
                    </div>

                    <div class="text-center">
                        <h1 id="siteTitle" class="text-4xl sm:text-5xl md:text-6xl font-bold text-gray-900">
                            Gündem 360
                        </h1>
                        <p class="mt-2 text-lg text-gray-600">Türkiye'nin Nabzı Burada Atıyor</p>
                    </div>
                </header>

                <div class="main-ticker w-full overflow-hidden bg-white dark:bg-gray-800 border-y dark:border-gray-700 py-3 mb-8 rounded-lg shadow-sm">
                    <div id="main-ticker-container" class="flex items-center whitespace-nowrap">
                        <!-- Canlı skorlar ve dünya saatleri buraya eklenecek -->
                    </div>
                </div>

                <div class="bg-white p-4 rounded-full shadow-lg mb-8 sticky top-4 z-50 flex flex-col sm:flex-row items-center justify-between gap-4">
                    <nav class="flex-grow overflow-x-auto scrollable-nav">
                        <ul id="category-nav" class="flex whitespace-nowrap justify-start space-x-2 sm:space-x-4">
                            <li><a href="#" data-category="sonDakika" class="nav-link text-gray-600 hover:text-teal-500 py-2 px-3 transition-colors duration-300 rounded-full active">Son Dakika</a></li>
                            <li><a href="#" data-category="ekonomi" class="nav-link text-gray-600 hover:text-teal-500 py-2 px-3 transition-colors duration-300 rounded-full">Ekonomi</a></li>
                            <li><a href="#" data-category="magazin" class="nav-link text-gray-600 hover:text-teal-500 py-2 px-3 transition-colors duration-300 rounded-full">Magazin</a></li>
                            <li><a href="#" data-category="spor" class="nav-link text-gray-600 hover:text-teal-500 py-2 px-3 transition-colors duration-300 rounded-full">Spor</a></li>
                            <li><a href="#" data-category="kriptoPara" class="nav-link text-gray-600 hover:text-teal-500 py-2 px-3 transition-colors duration-300 rounded-full">Kripto Para</a></li>
                            <li><a href="#" data-category="kadin" class="nav-link text-gray-600 hover:text-teal-500 py-2 px-3 transition-colors duration-300 rounded-full">Kadın</a></li>
                            <li><a href="#" data-category="politika" class="nav-link text-gray-600 hover:text-teal-500 py-2 px-3 transition-colors duration-300 rounded-full">Politika</a></li>
                            <li><a href="#" data-category="finans" class="nav-link text-gray-600 hover:text-teal-500 py-2 px-3 transition-colors duration-300 rounded-full">Finans</a></li>
                            <li><a href="#" data-category="ucuncuSayfa" class="nav-link text-gray-600 hover:text-teal-500 py-2 px-3 transition-colors duration-300 rounded-full">3. Sayfa</a></li>
                            <li><a href="#" data-category="teknoloji" class="nav-link text-gray-600 hover:text-teal-500 py-2 px-3 transition-colors duration-300 rounded-full">Teknoloji</a></li>
                            <li><a href="#" data-category="dunya" class="nav-link text-gray-600 hover:text-teal-500 py-2 px-3 transition-colors duration-300 rounded-full">Dünya</a></li>
                            <li><a href="#" data-category="resmiIlanlar" class="nav-link text-gray-600 hover:text-teal-500 py-2 px-3 transition-colors duration-300 rounded-full">Resmi İlanlar</a></li>
                            <li><a href="#" data-category="yerelHaberler" class="nav-link text-gray-600 hover:text-teal-500 py-2 px-3 transition-colors duration-300 rounded-full">Yerel Haberler</a></li>
                            <li><a href="#" data-category="kulturSanat" class="nav-link text-gray-600 hover:text-teal-500 py-2 px-3 transition-colors duration-300 rounded-full">Kültür-Sanat</a></li>
                            <li><a href="#" data-category="saglik" class="nav-link text-gray-600 hover:text-teal-500 py-2 px-3 transition-colors duration-300 rounded-full">Sağlık</a></li>
                            <li><a href="#" data-category="otomobil" class="nav-link text-gray-600 hover:text-teal-500 py-2 px-3 transition-colors duration-300 rounded-full">Otomobil</a></li>
                            <li><a href="#" data-category="enerji" class="nav-link text-gray-600 hover:text-teal-500 py-2 px-3 transition-colors duration-300 rounded-full">Enerji</a></li>
                            <li><a href="#" data-category="belediyeHaberleri" class="nav-link text-gray-600 hover:text-teal-500 py-2 px-3 transition-colors duration-300 rounded-full">Belediye Haberleri</a></li>
                        </ul>
                    </nav>
                    <div class="relative w-full sm:w-auto flex-shrink-0">
                        <input type="search" id="search-input" placeholder="Haberlerde ara..." class="pl-10 pr-4 py-2 border border-gray-300 dark:border-gray-600 rounded-full w-full sm:w-64 focus:ring-2 focus:ring-teal-500 focus:outline-none transition">
                        <i class="fa fa-search absolute left-4 top-1/2 -translate-y-1/2 text-gray-400"></i>
                    </div>
                </div>

                <div id="news-container" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                    <!-- KALICI İSKELET ŞABLONLARI -->
                    <div class="bg-white dark:bg-gray-800 rounded-3xl shadow-lg border-2 border-gray-200 dark:border-gray-700 overflow-hidden cursor-pointer" data-index="0"><div class="skeleton skeleton-image"></div><div class="p-6"><div class="flex justify-between items-center mb-2"><div class="skeleton skeleton-category"></div><div class="skeleton skeleton-date"></div></div><div class="skeleton skeleton-title"></div><div class="skeleton skeleton-text"></div><div class="skeleton skeleton-text skeleton-text-short"></div></div></div>
                    <div class="bg-white dark:bg-gray-800 rounded-3xl shadow-lg border-2 border-gray-200 dark:border-gray-700 overflow-hidden cursor-pointer" data-index="1"><div class="skeleton skeleton-image"></div><div class="p-6"><div class="flex justify-between items-center mb-2"><div class="skeleton skeleton-category"></div><div class="skeleton skeleton-date"></div></div><div class="skeleton skeleton-title"></div><div class="skeleton skeleton-text"></div><div class="skeleton skeleton-text skeleton-text-short"></div></div></div>
                    <div class="bg-white dark:bg-gray-800 rounded-3xl shadow-lg border-2 border-gray-200 dark:border-gray-700 overflow-hidden cursor-pointer" data-index="2"><div class="skeleton skeleton-image"></div><div class="p-6"><div class="flex justify-between items-center mb-2"><div class="skeleton skeleton-category"></div><div class="skeleton skeleton-date"></div></div><div class="skeleton skeleton-title"></div><div class="skeleton skeleton-text"></div><div class="skeleton skeleton-text skeleton-text-short"></div></div></div>
                    <div class="bg-white dark:bg-gray-800 rounded-3xl shadow-lg border-2 border-gray-200 dark:border-gray-700 overflow-hidden cursor-pointer" data-index="3"><div class="skeleton skeleton-image"></div><div class="p-6"><div class="flex justify-between items-center mb-2"><div class="skeleton skeleton-category"></div><div class="skeleton skeleton-date"></div></div><div class="skeleton skeleton-title"></div><div class="skeleton skeleton-text"></div><div class="skeleton skeleton-text skeleton-text-short"></div></div></div>
                    <div class="bg-white dark:bg-gray-800 rounded-3xl shadow-lg border-2 border-gray-200 dark:border-gray-700 overflow-hidden cursor-pointer" data-index="4"><div class="skeleton skeleton-image"></div><div class="p-6"><div class="flex justify-between items-center mb-2"><div class="skeleton skeleton-category"></div><div class="skeleton skeleton-date"></div></div><div class="skeleton skeleton-title"></div><div class="skeleton skeleton-text"></div><div class="skeleton skeleton-text skeleton-text-short"></div></div></div>
                    <div class="bg-white dark:bg-gray-800 rounded-3xl shadow-lg border-2 border-gray-200 dark:border-gray-700 overflow-hidden cursor-pointer" data-index="5"><div class="skeleton skeleton-image"></div><div class="p-6"><div class="flex justify-between items-center mb-2"><div class="skeleton skeleton-category"></div><div class="skeleton skeleton-date"></div></div><div class="skeleton skeleton-title"></div><div class="skeleton skeleton-text"></div><div class="skeleton skeleton-text skeleton-text-short"></div></div></div>
                </div>

                <div id="load-more-container" class="text-center mt-12">
                    <button id="load-more-btn" class="bg-teal-600 text-white font-bold py-3 px-8 rounded-full hover:bg-teal-700 transition-colors shadow-md">
                        Daha Fazla Yükle
                    </button>
                </div>
            </div>

            <div id="news-detail-view" class="hidden max-w-4xl mx-auto bg-white p-6 sm:p-8 rounded-3xl shadow-xl">
                <button id="back-to-list-btn" class="mb-6 bg-gray-200 text-gray-800 font-semibold py-2 px-5 rounded-full shadow-sm hover:bg-gray-300 transition-colors duration-300 flex items-center gap-2">
                    <i class="fa fa-arrow-left"></i> Geri Dön
                </button>

                <div id="detail-real-content">
                    <img id="detail-image" src="" alt="Haber görseli" class="w-full h-auto object-cover rounded-2xl mb-4">
                    <div class="flex justify-between items-center mb-2 flex-wrap gap-y-2">
                        <div class="flex items-center gap-x-3">
                            <span id="detail-category" class="inline-block bg-teal-100 text-teal-800 text-sm font-semibold px-3 py-1 rounded-full"></span>
                            <span id="detail-source" class="text-sm text-gray-600 font-medium"></span>
                        </div>
                        <span id="detail-date" class="text-sm text-gray-500"></span>
                    </div>
                    <h2 id="detail-title" class="font-bold text-3xl sm:text-4xl text-gray-900 my-4"></h2>
                    <p id="detail-content" class="text-gray-700 text-lg leading-relaxed mb-6"></p>
                    <div class="flex flex-col sm:flex-row flex-wrap gap-4 mb-6 p-4 bg-gray-50 rounded-xl border dark:border-gray-600">
                        <button id="summarize-btn" class="bg-teal-600 text-white font-semibold py-2 px-4 rounded-full shadow-md hover:bg-teal-700 transition-colors duration-300 flex items-center justify-center flex-1"><span id="summarize-text">✨ Haberi Özetle</span><div id="summarize-loader" class="loader ml-2 hidden"></div></button>
                        <button id="tts-btn" class="bg-emerald-600 text-white font-semibold py-2 px-4 rounded-full shadow-md hover:bg-emerald-700 transition-colors duration-300 flex items-center justify-center flex-1"><span id="tts-text">✨ Haberi Dinle</span><div id="tts-loader" class="loader ml-2 hidden"></div></button>
                        <a id="go-to-source-btn" href="#" target="_blank" rel="noopener noreferrer" class="bg-sky-600 text-white font-semibold py-2 px-4 rounded-full shadow-md hover:bg-sky-700 transition-colors duration-300 flex items-center justify-center gap-2 flex-1"><span>Kaynağa Git</span> <i class="fa fa-external-link-alt"></i></a>
                    </div>
                </div>

                <div id="detail-skeleton-content" class="hidden">
                    <div class="skeleton skeleton-detail-image mb-4"></div><div class="skeleton skeleton-detail-title"></div><div class="skeleton skeleton-detail-line mt-8"></div><div class="skeleton skeleton-detail-line"></div><div class="skeleton skeleton-detail-line"></div><div class="skeleton skeleton-detail-line skeleton-detail-line-short"></div>
                </div>

                <div id="summary-section" class="mt-4 p-4 bg-gray-100 rounded-xl hidden"><h4 class="font-semibold text-gray-900 mb-2">Haber Özeti:</h4><p id="summary-text" class="text-gray-700 text-sm italic"></p></div>
                <audio id="audio-player" class="hidden mt-4 w-full" controls></audio>
                <div class="mt-8 pt-6 border-t dark:border-gray-600"><h4 class="font-semibold text-center text-gray-900 mb-4">Bu Haberi Paylaş</h4><div id="social-share-buttons" class="flex justify-center items-center gap-4"></div></div>
                <div id="related-news-section" class="mt-10 pt-6 border-t dark:border-gray-600"><h3 class="font-bold text-2xl text-gray-900 mb-4">İlgili Haberler</h3><div id="related-news-container" class="grid grid-cols-1 sm:grid-cols-2 gap-6"></div></div>
            </div>
        </div>

        <!-- YÖNETİM PANELİ GÖRÜNÜMÜ (Gizli) -->
        <div id="admin-view" class="hidden max-w-4xl mx-auto">
            <header class="flex justify-between items-center mb-8">
                <div>
                    <h1 class="text-3xl font-bold text-gray-900">Yönetim Paneli</h1>
                </div>
                <a href="#" id="view-site-btn" class="text-sm font-semibold text-teal-600 hover:text-teal-700">
                    <i class="fas fa-home mr-1"></i> Siteyi Görüntüle
                </a>
            </header>

            <div id="login-prompt" class="text-center bg-white p-8 rounded-xl shadow-md">
                <i class="fas fa-lock text-4xl text-teal-500 mb-4"></i>
                <h2 class="text-2xl font-bold text-gray-800 mb-2">Erişim Reddedildi</h2>
                <p class="text-gray-600">Bu sayfayı görüntülemek için lütfen ana sayfadan giriş yapınız.</p>
            </div>

            <main id="admin-content" class="hidden">
                <div class="bg-white p-8 rounded-xl shadow-md mb-8">
                    <h2 class="text-2xl font-bold text-gray-800 mb-4">Yeni Haber Ekle</h2>
                    <form id="add-news-form">
                        <div class="mb-4"><label for="title" class="block text-sm font-medium text-gray-700 mb-1">Haber Başlığı</label><input type="text" id="title-admin" required class="form-input w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-teal-500 focus:border-teal-500"></div>
                        <div class="mb-4"><label for="category-admin" class="block text-sm font-medium text-gray-700 mb-1">Kategori</label><select id="category-admin" required class="form-input w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-teal-500 focus:border-teal-500 bg-white"></select></div>
                        <div class="mb-4"><label for="content-admin" class="block text-sm font-medium text-gray-700 mb-1">Kısa İçerik</label><textarea id="content-admin" required rows="3" class="form-input w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-teal-500 focus:border-teal-500"></textarea></div>
                        <div class="mb-6"><label for="fullContent-admin" class="block text-sm font-medium text-gray-700 mb-1">Haberin Tamamı</label><textarea id="fullContent-admin" required rows="8" class="form-input w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-teal-500 focus:border-teal-500"></textarea></div>
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-6">
                            <div><label for="image-admin" class="block text-sm font-medium text-gray-700 mb-1">Görsel URL</label><input type="url" id="image-admin" required class="form-input w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-teal-500 focus:border-teal-500" placeholder="https://..."></div>
                            <div><label for="source-admin" class="block text-sm font-medium text-gray-700 mb-1">Kaynak Adı</label><input type="text" id="source-admin" required class="form-input w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-teal-500 focus:border-teal-500" placeholder="Örn: Anadolu Ajansı"></div>
                        </div>
                        <div class="mb-6"><label for="sourceUrl-admin" class="block text-sm font-medium text-gray-700 mb-1">Kaynak URL</label><input type="url" id="sourceUrl-admin" required class="form-input w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-teal-500 focus:border-teal-500" placeholder="https://..."></div>
                        <div class="text-right"><button type="submit" id="submit-btn" class="bg-teal-600 text-white font-bold py-3 px-8 rounded-full hover:bg-teal-700 transition-colors shadow-md flex items-center justify-center ml-auto"><span id="submit-btn-text">Haberi Yayınla</span><i id="submit-loader" class="fas fa-spinner fa-spin ml-2 hidden"></i></button></div>
                    </form>
                </div>

                <div class="bg-white p-8 rounded-xl shadow-md">
                    <h2 class="text-2xl font-bold text-gray-800 mb-4">Haberleri Yönet</h2>
                    <div id="admin-news-list" class="space-y-4">
                        <!-- Haber listesi buraya gelecek -->
                    </div>
                </div>
            </main>
        </div>

        <footer class="bg-white dark:bg-gray-800 border-t dark:border-gray-700 mt-12 py-8">
            <div class="container mx-auto px-4 text-center text-gray-600 dark:text-gray-400">
                <div class="flex justify-center gap-6 mb-4">
                    <a href="https://twitter.com" target="_blank" rel="noopener noreferrer" aria-label="Twitter" class="text-2xl hover:text-teal-500 transition-colors"><i class="fab fa-twitter"></i></a>
                    <a href="https://facebook.com" target="_blank" rel="noopener noreferrer" aria-label="Facebook" class="text-2xl hover:text-teal-500 transition-colors"><i class="fab fa-facebook"></i></a>
                    <a href="https://instagram.com" target="_blank" rel="noopener noreferrer" aria-label="Instagram" class="text-2xl hover:text-teal-500 transition-colors"><i class="fab fa-instagram"></i></a>
                    <a href="https://youtube.com" target="_blank" rel="noopener noreferrer" aria-label="YouTube" class="text-2xl hover:text-teal-500 transition-colors"><i class="fab fa-youtube"></i></a>
                </div>
                <div class="flex justify-center gap-4 mt-4 text-sm mb-4">
                    <a href="#" id="about-btn" class="hover:text-teal-500">Hakkımızda</a>
                    <a href="#" id="contact-btn" class="hover:text-teal-500">İletişim</a>
                    <a href="#" id="privacy-btn" class="hover:text-teal-500">Gizlilik Politikası</a>
                </div>
                <p class="text-xs">&copy; 2025 Gündem 360. Tüm hakları saklıdır.</p>
            </div>
        </footer>

        <button id="back-to-top" class="fixed bottom-5 right-5 bg-teal-600 text-white w-12 h-12 rounded-full shadow-lg flex items-center justify-center opacity-0 transform translate-y-4 hover:bg-teal-700 focus:outline-none"><i class="fas fa-arrow-up"></i></button>

        <div id="auth-modal" class="fixed inset-0 bg-black bg-opacity-50 z-50 flex items-center justify-center p-4 hidden">
            <div class="modal-content bg-white w-full max-w-md p-8 rounded-2xl shadow-xl relative transform transition-all duration-300 scale-95 opacity-0">
                <button id="close-modal-btn" class="absolute top-4 right-4 text-gray-400 hover:text-gray-600 dark:hover:text-gray-200 text-2xl">&times;</button>
                <div id="login-view">
                    <h2 class="text-2xl font-bold text-center text-gray-900 mb-6">Giriş Yap</h2>
                    <form id="login-form"><div class="mb-4"><label for="login-email" class="block text-sm font-medium text-gray-700 mb-1">E-posta</label><input type="email" id="login-email" required class="form-input w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-teal-500 focus:border-teal-500"></div><div class="mb-4"><label for="login-password" class="block text-sm font-medium text-gray-700 mb-1">Şifre</label><input type="password" id="login-password" required class="form-input w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-teal-500 focus:border-teal-500"></div><p id="login-error" class="text-red-500 text-sm text-center mb-4 hidden"></p><button type="submit" class="w-full bg-teal-600 text-white font-bold py-2 px-4 rounded-lg hover:bg-teal-700 transition-colors">Giriş Yap</button></form>
                    <p class="text-center text-sm text-gray-600 mt-6">Hesabın yok mu? <button id="show-register-view" class="font-semibold text-teal-600 hover:underline">Kayıt Ol</button></p>
                </div>
                <div id="register-view" class="hidden">
                    <h2 class="text-2xl font-bold text-center text-gray-900 mb-6">Kayıt Ol</h2>
                    <form id="register-form"><div class="mb-4"><label for="register-name" class="block text-sm font-medium text-gray-700 mb-1">Ad Soyad</label><input type="text" id="register-name" required class="form-input w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-teal-500 focus:border-teal-500"></div><div class="mb-4"><label for="register-email" class="block text-sm font-medium text-gray-700 mb-1">E-posta</label><input type="email" id="register-email" required class="form-input w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-teal-500 focus:border-teal-500"></div><div class="mb-4"><label for="register-password" class="block text-sm font-medium text-gray-700 mb-1">Şifre</label><input type="password" id="register-password" required class="form-input w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-teal-500 focus:border-teal-500"></div><p id="register-error" class="text-red-500 text-sm text-center mb-4 hidden"></p><button type="submit" class="w-full bg-teal-600 text-white font-bold py-2 px-4 rounded-lg hover:bg-teal-700 transition-colors">Kayıt Ol</button></form>
                    <p class="text-center text-sm text-gray-600 mt-6">Zaten hesabın var mı? <button id="show-login-view" class="font-semibold text-teal-600 hover:underline">Giriş Yap</button></p>
                </div>
            </div>
        </div>

        <div id="contact-modal" class="fixed inset-0 bg-black bg-opacity-50 z-50 flex items-center justify-center p-4 hidden">
            <div class="modal-content bg-white w-full max-w-md p-8 rounded-2xl shadow-xl relative transform transition-all duration-300 scale-95 opacity-0">
                <button id="close-contact-modal-btn" class="absolute top-4 right-4 text-gray-400 hover:text-gray-600 dark:hover:text-gray-200 text-2xl">&times;</button>
                <h2 class="text-2xl font-bold text-center text-gray-900 mb-4">Bize Ulaşın</h2>
                <p class="text-center text-gray-600 mb-6">Soru, görüş ve önerileriniz için aşağıdaki e-posta adresinden bize ulaşabilirsiniz.</p>
                <div class="bg-gray-100 dark:bg-gray-700 p-4 rounded-lg flex items-center justify-between">
                    <span id="contact-email-text" class="text-gray-800 font-mono">memetcan2yusuf@gmail.com</span>
                    <button id="copy-email-btn" class="relative bg-teal-600 text-white px-4 py-2 rounded-lg hover:bg-teal-700 transition-colors text-sm font-semibold">Kopyala</button>
                </div>
            </div>
        </div>

        <div id="about-modal" class="fixed inset-0 bg-black bg-opacity-50 z-50 flex items-center justify-center p-4 hidden">
            <div class="modal-content bg-white w-full max-w-lg p-8 rounded-2xl shadow-xl relative transform transition-all duration-300 scale-95 opacity-0">
                <button id="close-about-modal-btn" class="absolute top-4 right-4 text-gray-400 hover:text-gray-600 dark:hover:text-gray-200 text-2xl">&times;</button>
                <h2 class="text-2xl font-bold text-center text-gray-900 mb-6">Hakkımızda</h2>
                <div class="text-gray-700 space-y-4">
                    <p><strong>Gündem 360</strong>, Türkiye ve dünya gündemindeki en son gelişmeleri, en doğru ve tarafsız şekilde okuyucularına ulaştırma misyonuyla 2025 yılında kurulmuştur. Amacımız, bilgi kirliliğinin yoğun olduğu dijital çağda, güvenilir ve teyit edilmiş haberin adresi olmaktır.</p>
                    <p>Deneyimli gazeteci ve editör kadromuzla, siyasetten ekonomiye, spordan magazine, teknolojiden sağlığa kadar geniş bir yelpazede, günün her saati güncel içerikler sunuyoruz. Haberlerimizi sadece aktarmakla kalmıyor, özel dosyalar, analizler ve röportajlarla olayların perde arkasını da aydınlatıyoruz.</p>
                    <p>Okuyucularımızın haber alma özgürlüğüne ve doğru bilgiye erişim hakkına saygı duyuyor, yayıncılık ilkelerimizden ödün vermeden çalışıyoruz. Gündem 360 olarak, Türkiye'nin nabzını tutmaya ve güvenilir haberciliğin öncüsü olmaya devam edeceğiz.</p>
                </div>
            </div>
        </div>

        <div id="privacy-modal" class="fixed inset-0 bg-black bg-opacity-50 z-50 flex items-center justify-center p-4 hidden">
            <div class="modal-content bg-white w-full max-w-2xl p-8 rounded-2xl shadow-xl relative transform transition-all duration-300 scale-95 opacity-0">
                <button id="close-privacy-modal-btn" class="absolute top-4 right-4 text-gray-400 hover:text-gray-600 dark:hover:text-gray-200 text-2xl">&times;</button>
                <h2 class="text-2xl font-bold text-center text-gray-900 mb-6">Gizlilik Politikası</h2>
                <div class="text-gray-700 space-y-4 max-h-[70vh] overflow-y-auto pr-4">
                    <p><strong>Son Güncelleme:</strong> 20 Ağustos 2025</p>
                    <p>Gündem 360 olarak, kullanıcılarımızın gizliliğine büyük önem veriyoruz. Bu gizlilik politikası, sitemizi ziyaret ettiğinizde hangi kişisel bilgileri topladığımızı, bu bilgileri nasıl kullandığımızı ve haklarınızın neler olduğunu açıklamaktadır.</p>

                    <h3 class="font-semibold text-lg mt-4">Topladığımız Bilgiler</h3>
                    <p><strong>Kayıt Bilgileri:</strong> Sitemize üye olduğunuzda, adınız, e-posta adresiniz gibi bilgileri toplarız. Bu bilgiler, size daha kişiselleştirilmiş bir deneyim sunmak ve hesabınızı yönetmek için kullanılır.</p>
                    <p><strong>Çerezler (Cookies):</strong> Sitemizin işlevselliğini artırmak, tercihlerinizi hatırlamak ve kullanıcı deneyimini iyileştirmek için çerezler kullanıyoruz. Tarayıcı ayarlarınızdan çerezleri yönetebilirsiniz, ancak bu durum sitenin bazı özelliklerinin düzgün çalışmamasına neden olabilir.</p>

                    <h3 class="font-semibold text-lg mt-4">Bilgilerin Kullanımı</h3>
                    <p>Topladığımız bilgiler, hizmetlerimizi sunmak, geliştirmek, sizinle iletişim kurmak, yasal yükümlülüklerimizi yerine getirmek ve sitemizin güvenliğini sağlamak amacıyla kullanılır. Bilgileriniz, yasal bir zorunluluk olmadıkça veya izniniz alınmadıkça üçüncü taraflarla paylaşılmaz.</p>

                    <h3 class="font-semibold text-lg mt-4">Haklarınız</h3>
                    <p>Kişisel verileriniz üzerinde erişim, düzeltme, silme ve işlenmesini kısıtlama hakkına sahipsiniz. Bu haklarınızı kullanmak için <a href="#" id="contact-link-in-privacy" class="text-teal-600 hover:underline">iletişim</a> sayfamızdan bize ulaşabilirsiniz.</p>

                    <h3 class="font-semibold text-lg mt-4">Politika Değişiklikleri</h3>
                    <p>Bu gizlilik politikasını zaman zaman güncelleyebiliriz. Yapılan önemli değişiklikler sitemizde duyurulacaktır. Politikayı düzenli olarak gözden geçirmenizi öneririz.</p>
                </div>
            </div>
        </div>

        <div id="delete-confirm-modal" class="fixed inset-0 bg-black bg-opacity-50 z-50 flex items-center justify-center p-4 hidden">
            <div class="modal-content bg-white w-full max-w-sm p-8 rounded-2xl shadow-xl text-center relative transform transition-all duration-300 scale-95 opacity-0">
                <i class="fas fa-exclamation-triangle text-4xl text-red-500 mb-4"></i>
                <h2 class="text-xl font-bold text-gray-900 mb-2">Emin misiniz?</h2>
                <p class="text-gray-600 mb-6">Bu haberi kalıcı olarak silmek istediğinizden emin misiniz? Bu işlem geri alınamaz.</p>
                <div class="flex justify-center gap-4">
                    <button id="cancel-delete-btn" class="bg-gray-300 text-gray-800 font-bold py-2 px-6 rounded-lg hover:bg-gray-400 transition-colors">Vazgeç</button>
                    <button id="confirm-delete-btn" class="bg-red-600 text-white font-bold py-2 px-6 rounded-lg hover:bg-red-700 transition-colors">Sil</button>
                </div>
            </div>
        </div>

        <div id="notification" class="fixed top-5 right-5 bg-green-500 text-white px-6 py-3 rounded-lg shadow-lg transform translate-x-full transition-transform duration-300">
            <p id="notification-text"></p>
        </div>
    </div>

    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
        import { getAuth, createUserWithEmailAndPassword, signInWithEmailAndPassword, signOut, onAuthStateChanged, updateProfile } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-auth.js";
        import { getFirestore, collection, getDocs, query, where, orderBy, limit, doc, addDoc, serverTimestamp, deleteDoc, onSnapshot } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js";

        // --------------------------------------------------------------------
        // --- 1. DOM ELEMENTLERİ (ELEMENT SELECTIONS) ---
        // --------------------------------------------------------------------
        const mainView = document.getElementById('main-view'), adminView = document.getElementById('admin-view');
        const newsListView = document.getElementById('news-list-view'), newsDetailView = document.getElementById('news-detail-view');
        const newsContainer = document.getElementById('news-container'), categoryNav = document.getElementById('category-nav');
        const searchInput = document.getElementById('search-input'), loadMoreBtn = document.getElementById('load-more-btn');
        const backToListBtn = document.getElementById('back-to-list-btn'), backToTopBtn = document.getElementById('back-to-top');
        const mainTickerContainer = document.getElementById('main-ticker-container'), datetimeWidget = document.getElementById('datetime-widget'), locationWidget = document.getElementById('location-widget');
        const detailImage = document.getElementById('detail-image'), detailCategory = document.getElementById('detail-category'), detailSource = document.getElementById('detail-source'), detailDate = document.getElementById('detail-date'), detailTitle = document.getElementById('detail-title'), detailContent = document.getElementById('detail-content');
        const goToSourceBtn = document.getElementById('go-to-source-btn'), relatedNewsContainer = document.getElementById('related-news-container'), socialShareButtons = document.getElementById('social-share-buttons');
        const summarizeBtn = document.getElementById('summarize-btn'), summarizeLoader = document.getElementById('summarize-loader'), summarizeText = document.getElementById('summarize-text'), summarySection = document.getElementById('summary-section'), summaryText = document.getElementById('summary-text');
        const ttsBtn = document.getElementById('tts-btn'), ttsLoader = document.getElementById('tts-loader'), ttsText = document.getElementById('tts-text'), audioPlayer = document.getElementById('audio-player');
        const themeToggle = document.getElementById('theme-toggle'), themeIcon = document.getElementById('theme-icon');
        const authModal = document.getElementById('auth-modal'), loginBtn = document.getElementById('login-btn'), registerBtn = document.getElementById('register-btn'), closeModalBtn = document.getElementById('close-modal-btn');
        const loginView = document.getElementById('login-view'), registerView = document.getElementById('register-view'), showRegisterViewBtn = document.getElementById('show-register-view'), showLoginViewBtn = document.getElementById('show-login-view');
        const loginForm = document.getElementById('login-form'), registerForm = document.getElementById('register-form'), loginError = document.getElementById('login-error'), registerError = document.getElementById('register-error');
        const authButtonsContainer = document.getElementById('auth-buttons'), userProfileContainer = document.getElementById('user-profile'), userGreeting = document.getElementById('user-greeting'), logoutBtn = document.getElementById('logout-btn');
        const detailRealContent = document.getElementById('detail-real-content'), detailSkeletonContent = document.getElementById('detail-skeleton-content');
        const contactBtn = document.getElementById('contact-btn'), contactModal = document.getElementById('contact-modal'), closeContactModalBtn = document.getElementById('close-contact-modal-btn'), copyEmailBtn = document.getElementById('copy-email-btn'), contactEmailText = document.getElementById('contact-email-text');
        const adminPanelBtn = document.getElementById('admin-panel-btn'), viewSiteBtn = document.getElementById('view-site-btn'), loginPromptAdmin = document.getElementById('login-prompt'), adminContent = document.getElementById('admin-content');
        const addNewsForm = document.getElementById('add-news-form'), categorySelectAdmin = document.getElementById('category-admin'), submitBtn = document.getElementById('submit-btn'), submitBtnText = document.getElementById('submit-btn-text'), submitLoader = document.getElementById('submit-loader');
        const notification = document.getElementById('notification'), notificationText = document.getElementById('notification-text');
        const aboutBtn = document.getElementById('about-btn'), aboutModal = document.getElementById('about-modal'), closeAboutModalBtn = document.getElementById('close-about-modal-btn');
        const adminNewsList = document.getElementById('admin-news-list'), deleteConfirmModal = document.getElementById('delete-confirm-modal'), confirmDeleteBtn = document.getElementById('confirm-delete-btn'), cancelDeleteBtn = document.getElementById('cancel-delete-btn');
        const notificationArea = document.getElementById('notification-area'), notificationBell = document.getElementById('notification-bell'), notificationDot = document.getElementById('notification-dot'), notificationDropdown = document.getElementById('notification-dropdown'), notificationList = document.getElementById('notification-list');
        const privacyBtn = document.getElementById('privacy-btn'), privacyModal = document.getElementById('privacy-modal'), closePrivacyModalBtn = document.getElementById('close-privacy-modal-btn'), contactLinkInPrivacy = document.getElementById('contact-link-in-privacy');

        // --------------------------------------------------------------------
        // --- 2. FIREBASE & UYGULAMA AYARLARI (APP CONFIG) ---
        // --------------------------------------------------------------------
        const firebaseConfig = {
            apiKey: "AIzaSyB_T8xGZk-H_sw0WxIiQSy0XBPcsShpc5o",
            authDomain: "gundem360-e679e.firebaseapp.com",
            projectId: "gundem360-e679e",
            storageBucket: "gundem360-e679e.appspot.com",
            messagingSenderId: "1081317245243",
            appId: "1:1081317245243:web:daa14b7b3a220e33b6371e"
        };
        const app = initializeApp(firebaseConfig);
        const db = getFirestore(app);
        const auth = getAuth(app);

        const ADMIN_EMAIL = "memetcan2yusuf@gmail.com";
        const NEWS_PER_PAGE = 6;
        const categories = {
            sonDakika: "Son Dakika", ekonomi: "Ekonomi", magazin: "Magazin", spor: "Spor", kriptoPara: "Kripto Para",
            kadin: "Kadın", politika: "Politika", finans: "Finans", ucuncuSayfa: "3. Sayfa", teknoloji: "Teknoloji",
            dunya: "Dünya", resmiIlanlar: "Resmi İlanlar", yerelHaberler: "Yerel Haberler", kulturSanat: "Kültür-Sanat",
            saglik: "Sağlık", otomobil: "Otomobil", enerji: "Enerji", belediyeHaberleri: "Belediye Haberleri"
        };

        let currentArticle = null;
        let lastSelectedCategory = 'sonDakika';
        let allFetchedNews = {};
        let pendingArticleIndex = null;
        let currentCategoryArticles = [];
        let notificationListener = null;

        // --------------------------------------------------------------------
        // --- 3. GÖRÜNÜM YÖNETİMİ (VIEW MANAGEMENT) ---
        // --------------------------------------------------------------------
        const showAdminView = () => {
            mainView.classList.add('hidden');
            adminView.classList.remove('hidden');
            const user = auth.currentUser;
            if (user && user.email === ADMIN_EMAIL) {
                loadAdminPanelData();
            }
        };

        const showMainView = () => {
            adminView.classList.add('hidden');
            mainView.classList.remove('hidden');
            showListView();
        };

        const showDetailView = (article) => {
            if (!article) {
                detailRealContent.classList.add('hidden');
                detailSkeletonContent.classList.remove('hidden');
            } else {
                detailSkeletonContent.classList.add('hidden');
                detailRealContent.classList.remove('hidden');
                currentArticle = article;
                detailImage.src = article.image;
                detailImage.alt = article.title;
                detailCategory.textContent = article.categoryName;
                detailSource.textContent = `Kaynak: ${article.source}`;
                detailDate.textContent = formatDate(article.date);
                detailTitle.textContent = article.title;
                detailContent.textContent = article.fullContent;
                goToSourceBtn.href = article.sourceUrl;
                summarySection.classList.add('hidden');
                summaryText.textContent = '';
                audioPlayer.classList.add('hidden');
                audioPlayer.src = '';
                ttsText.textContent = '✨ Haberi Dinle';
                if(currentArticle.audioUrl) {
                    URL.revokeObjectURL(currentArticle.audioUrl);
                    delete currentArticle.audioUrl;
                }
                renderRelatedNews(article);
                updateSocialShare(article);
            }
            newsListView.classList.add('hidden');
            newsDetailView.classList.remove('hidden');
            window.scrollTo(0, 0);
            window.speechSynthesis.cancel();
        };

        const showListView = () => {
            newsDetailView.classList.add('hidden');
            newsListView.classList.remove('hidden');
            audioPlayer.pause();
            audioPlayer.src = '';
            currentArticle = null;
            pendingArticleIndex = null;
            window.speechSynthesis.cancel();
        };

        const openModal = (modal) => {
            modal.classList.remove('hidden');
            setTimeout(() => {
                modal.querySelector('.modal-content').classList.remove('scale-95', 'opacity-0');
            }, 10);
        };

        const closeModal = (modal) => {
            modal.querySelector('.modal-content').classList.add('scale-95', 'opacity-0');
            setTimeout(() => {
                modal.classList.add('hidden');
            }, 300);
        };

        // --------------------------------------------------------------------
        // --- 4. FIREBASE & VERİ ÇEKME (DATA FETCHING) ---
        // --------------------------------------------------------------------
        const fetchRealNews = async (category) => {
            try {
                const articlesRef = collection(db, "articles");
                const q = query(articlesRef, where("categoryKey", "==", category));
                const querySnapshot = await getDocs(q);
                const newsList = [];
                querySnapshot.forEach((doc) => {
                    const articleData = { id: doc.id, ...doc.data() };
                    if (articleData.date && articleData.date.toDate) {
                        articleData.date = articleData.date.toDate();
                    }
                    newsList.push(articleData);
                    allFetchedNews[articleData.id] = articleData;
                });
                newsList.sort((a, b) => b.date - a.date);
                return newsList;
            } catch (error) {
                console.error("Firestore'dan haberler alınırken hata oluştu:", error);
                newsContainer.innerHTML = `<p class="text-center text-red-500 col-span-full">Haberler yüklenemedi. Lütfen internet bağlantınızı kontrol edin veya daha sonra tekrar deneyin.</p>`;
                throw error;
            }
        };

        const fetchAllNewsAdmin = async () => {
            try {
                const articlesRef = collection(db, "articles");
                const q = query(articlesRef, orderBy("date", "desc"));
                const querySnapshot = await getDocs(q);
                const newsList = [];
                querySnapshot.forEach((doc) => {
                    const articleData = { id: doc.id, ...doc.data() };
                    if (articleData.date && articleData.date.toDate) {
                        articleData.date = articleData.date.toDate();
                    }
                    newsList.push(articleData);
                });
                return newsList;
            } catch (error) {
                console.error("Tüm haberler alınırken hata:", error);
                return [];
            }
        };

        // --------------------------------------------------------------------
        // --- 5. HABER GÖRÜNTÜLEME (NEWS RENDERING) ---
        // --------------------------------------------------------------------
        const initialSkeletonHTML = newsContainer.innerHTML;

        const showLoading = () => {
            newsContainer.innerHTML = initialSkeletonHTML;
            loadMoreBtn.classList.add('hidden');
        };

        const renderNews = (articles, append = false) => {
            if (!append) newsContainer.innerHTML = '';
            if (!articles || articles.length === 0) {
                if (!append) newsContainer.innerHTML = `<p class="text-center text-gray-500 col-span-full">Bu kategoride veya aramanızla eşleşen haber bulunamadı.</p>`;
                loadMoreBtn.classList.add('hidden');
                return;
            }
            articles.forEach((article, index) => {
                const card = document.createElement('div');
                card.className = "bg-white dark:bg-gray-800 rounded-3xl shadow-lg border-2 border-gray-200 dark:border-gray-700 overflow-hidden transition-transform duration-300 hover:scale-105 cursor-pointer fade-in";
                card.style.animationDelay = `${index * 100}ms`;
                card.dataset.id = article.id;
                card.tabIndex = 0;
                card.setAttribute('role', 'button');
                card.setAttribute('aria-label', `${article.title} haberini oku`);
                card.innerHTML = `
                    <img src="${article.image}" alt="${article.title}" class="w-full h-40 object-cover rounded-t-3xl" onerror="this.onerror=null;this.src='https://placehold.co/800x450/cccccc/ffffff?text=Görsel+Yok';">
                    <div class="p-6">
                        <div class="flex justify-between items-center mb-2">
                            <span class="inline-block bg-gray-200 dark:bg-gray-700 text-gray-800 text-xs font-semibold px-2 py-1 rounded-full">${article.categoryName}</span>
                            <span class="text-xs text-gray-500">${formatDate(article.date)}</span>
                        </div>
                        <h3 class="font-bold text-xl text-gray-900 mb-2">${article.title}</h3>
                        <p class="text-gray-600 text-sm">${article.content}</p>
                    </div>`;
                newsContainer.appendChild(card);
            });
            const totalRendered = newsContainer.children.length;
            loadMoreBtn.classList.toggle('hidden', totalRendered >= currentCategoryArticles.length);
        };

        const displayCategoryNews = async (category, isInitialLoad = false) => {
            if (!isInitialLoad) showLoading();
            allFetchedNews = {};
            try {
                currentCategoryArticles = await fetchRealNews(category);
                if (pendingArticleIndex !== null && currentCategoryArticles[pendingArticleIndex]) {
                    showDetailView(currentCategoryArticles[pendingArticleIndex]);
                    pendingArticleIndex = null;
                }
                const firstPageArticles = currentCategoryArticles.slice(0, NEWS_PER_PAGE);
                renderNews(firstPageArticles);
            } catch (error) {
                console.error("Haberler alınırken hata oluştu:", error);
                newsContainer.innerHTML = `<p class="text-center text-red-500 col-span-full">Haberler yüklenirken bir hata oluştu.</p>`;
            }
        };

        const renderRelatedNews = async (article) => {
            relatedNewsContainer.innerHTML = '';
            try {
                const articlesRef = collection(db, "articles");
                const q = query(articlesRef, where("categoryKey", "==", article.categoryKey), where("__name__", "!=", article.id), limit(2));
                const querySnapshot = await getDocs(q);

                document.getElementById('related-news-section').style.display = querySnapshot.empty ? 'none' : 'block';

                querySnapshot.forEach(doc => {
                    const related = { id: doc.id, ...doc.data() };
                    allFetchedNews[related.id] = related;
                    const card = `
                        <div class="bg-gray-50 dark:bg-gray-700 p-4 rounded-2xl shadow-sm transition-transform duration-300 hover:scale-105 cursor-pointer" data-id="${related.id}" role="button" tabindex="0">
                            <h4 class="font-bold text-md text-gray-900 mb-1 pointer-events-none">${related.title}</h4>
                            <p class="text-gray-600 text-xs pointer-events-none">${related.content.substring(0, 80)}...</p>
                        </div>`;
                    relatedNewsContainer.innerHTML += card;
                });
            } catch (error) {
                console.error("İlgili haberler alınırken hata:", error);
                document.getElementById('related-news-section').style.display = 'none';
            }
        };

        // --------------------------------------------------------------------
        // --- 6. BİLDİRİM SİSTEMİ (NOTIFICATION SYSTEM) ---
        // --------------------------------------------------------------------
        // ====================================================================
// --- BASİTLEŞTİRİLMİŞ BİLDİRİM SİSTEMİ (Tek Haber Gösterir) ---
// ====================================================================

/**
 * En son gelen ve henüz okunmamış haberi bu değişkende tutarız.
 * Bu değişken dolu ise, bildirim var demektir.
 */
let latestUnreadArticle = null;

/**
 * Firestore'u dinleyerek yeni haber olup olmadığını kontrol eder.
 * Sadece kullanıcının son kontrolünden sonra eklenen haberleri verimli bir şekilde sorgular.
 */
const setupNotificationListener = () => {
    if (notificationListener) notificationListener(); // Varsa eski dinleyiciyi temizle

    const lastCheckedTimestamp = parseInt(localStorage.getItem('lastCheckedNewsTime') || '0', 10);
    const lastCheckedDate = new Date(lastCheckedTimestamp);

    const articlesRef = collection(db, "articles");

    // Sadece son kontrolden sonraki yeni haberleri sorgula ve en yenisini (sadece 1 tane) al.
    const q = query(
        articlesRef,
        where("date", ">", lastCheckedDate),
        orderBy("date", "desc"),
        limit(1) // Sadece en yeni 1 habere ihtiyacımız var
    );

    notificationListener = onSnapshot(q, (snapshot) => {
        // Eğer yeni bir haber geldiyse (snapshot.docs[0] varsa)
        if (!snapshot.empty) {
            const latestArticleData = snapshot.docs[0].data();
            latestUnreadArticle = { id: snapshot.docs[0].id, ...latestArticleData };

            // Kırmızı noktayı göster
            notificationDot.classList.remove('hidden');
        }
    }, (error) => {
        console.error("Bildirim dinleyicisinde hata:", error);
    });
};

/**
 * Bildirimleri "okunmuş" olarak işaretler. Zaman damgasını günceller,
 * kırmızı noktayı gizler ve hafızadaki haberi temizler.
 */
const markNotificationsAsRead = () => {
    localStorage.setItem('lastCheckedNewsTime', Date.now().toString());
    notificationDot.classList.add('hidden');
    latestUnreadArticle = null;
};


// --- Olay Dinleyicisi (Event Listener) ---

/**
 * Bildirim ziline tıklandığında çalışacak olan ana mantık.
 */
notificationBell.addEventListener('click', (e) => {
    // Eğer hafızada okunmamış bir haber varsa...
    if (latestUnreadArticle) {
        // ...doğrudan o haberi göster.
        allFetchedNews[latestUnreadArticle.id] = latestUnreadArticle;
        showDetailView(latestUnreadArticle);

        // ...ve bildirimleri okunmuş olarak işaretle.
        markNotificationsAsRead();
    } else {
        // Eğer okunmamış haber yoksa, kullanıcıya bilgi ver.
        // NOT: Sitenizdeki showNotification fonksiyonunu kullandım.
        // Eğer böyle bir fonksiyonunuz yoksa, alert('Okunmamış yeni haber bulunmuyor.'); de kullanabilirsiniz.
        showNotification("Okunmamış yeni haber bulunmuyor.");
    }
});

        // --------------------------------------------------------------------
        // --- 7. KİMLİK DOĞRULAMA (AUTHENTICATION) ---
        // --------------------------------------------------------------------
        const updateAuthUI = (user) => {
            const isLoggedIn = !!user;
            authButtonsContainer.classList.toggle('hidden', isLoggedIn);
            userProfileContainer.classList.toggle('hidden', !isLoggedIn);
            userProfileContainer.classList.toggle('flex', isLoggedIn);
            notificationArea.classList.toggle('hidden', !isLoggedIn);

            const isAdminViewActive = !adminView.classList.contains('hidden');
            loginPromptAdmin.classList.toggle('hidden', isLoggedIn && user.email === ADMIN_EMAIL);
            adminContent.classList.toggle('hidden', !isLoggedIn || user.email !== ADMIN_EMAIL);

            if (isLoggedIn) {
                const displayName = user.displayName || user.email;
                userGreeting.textContent = `Merhaba, ${displayName.split(' ')[0]}`;
                setupNotificationListener();
                adminPanelBtn.classList.toggle('hidden', user.email !== ADMIN_EMAIL);
            } else {
                if (notificationListener) {
                    notificationListener();
                    notificationListener = null;
                }
                adminPanelBtn.classList.add('hidden');
            }
        };

        const handleAuthError = (error) => {
            switch (error.code) {
                case 'auth/invalid-email': return 'Geçersiz e-posta adresi.';
                case 'auth/user-not-found':
                case 'auth/wrong-password':
                case 'auth/invalid-credential': return 'E-posta veya şifre hatalı.';
                case 'auth/email-already-in-use': return 'Bu e-posta adresi zaten kullanılıyor.';
                case 'auth/weak-password': return 'Şifre en az 6 karakter olmalıdır.';
                default: console.error(error); return 'Bir hata oluştu. Lütfen tekrar deneyin.';
            }
        };

        // --------------------------------------------------------------------
        // --- 8. YÖNETİM PANELİ (ADMIN PANEL) ---
        // --------------------------------------------------------------------
        const populateCategoriesAdmin = () => {
            categorySelectAdmin.innerHTML = '';
            for (const [key, value] of Object.entries(categories)) {
                const option = document.createElement('option');
                option.value = key;
                option.textContent = value;
                categorySelectAdmin.appendChild(option);
            }
        };

        const renderAdminNewsList = (articles) => {
            adminNewsList.innerHTML = '';
            if (articles.length === 0) {
                adminNewsList.innerHTML = '<p class="text-gray-500">Henüz yayınlanmış haber yok.</p>';
                return;
            }
            articles.forEach(article => {
                const item = document.createElement('div');
                item.className = 'flex items-center justify-between p-3 bg-gray-50 dark:bg-gray-700 rounded-lg';
                item.innerHTML = `
                    <div>
                        <p class="font-semibold text-gray-800">${article.title}</p>
                        <p class="text-sm text-gray-500">${article.categoryName} - ${formatDate(article.date)}</p>
                    </div>
                    <button data-id="${article.id}" class="delete-news-btn bg-red-500 text-white px-3 py-1 rounded-md hover:bg-red-600 transition-colors text-sm font-semibold">Sil</button>
                `;
                adminNewsList.appendChild(item);
            });
        };

        const loadAdminPanelData = async () => {
            const articles = await fetchAllNewsAdmin();
            renderAdminNewsList(articles);
        };

        const deleteNewsArticle = async (articleId) => {
            try {
                await deleteDoc(doc(db, "articles", articleId));
                showNotification("Haber başarıyla silindi.");
                loadAdminPanelData();
            } catch (error) {
                console.error("Haber silinirken hata oluştu: ", error);
                showNotification("Haber silinirken bir hata oluştu.", true);
            }
        };

        // --------------------------------------------------------------------
        // --- 9. YARDIMCI FONKSİYONLAR & WIDGET'LAR (HELPERS & WIDGETS) ---
        // --------------------------------------------------------------------
        const formatDate = (date) => {
            if (!(date instanceof Date) || isNaN(date)) return 'Tarih bilgisi yok';
            return date.toLocaleDateString('tr-TR', { year: 'numeric', month: 'long', day: 'numeric' });
        };

        const applyTheme = (theme) => {
            if (theme === 'dark') {
                document.documentElement.classList.add('dark');
                themeIcon.classList.replace('fa-moon', 'fa-sun');
            } else {
                document.documentElement.classList.remove('dark');
                themeIcon.classList.replace('fa-sun', 'fa-moon');
            }
        };

        const showNotification = (message, isError = false) => {
            notificationText.textContent = message;
            notification.classList.toggle('bg-green-500', !isError);
            notification.classList.toggle('bg-red-500', isError);
            notification.classList.remove('translate-x-full');
            setTimeout(() => {
                notification.classList.add('translate-x-full');
            }, 3000);
        };

        const updateDateTime = () => {
            const now = new Date();
            const dateOptions = { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' };
            const timeOptions = { hour: '2-digit', minute: '2-digit' };
            const dateString = now.toLocaleDateString('tr-TR', dateOptions);
            const timeString = now.toLocaleTimeString('tr-TR', timeOptions);
            datetimeWidget.innerHTML = `<span>${dateString}</span><span class="w-px h-4 bg-gray-300 dark:bg-gray-600"></span><span>${timeString}</span>`;
        };

        const updateSocialShare = (article) => {
            socialShareButtons.innerHTML = '';
            const pageUrl = window.location.href.split('?')[0];
            const articleUrl = `${pageUrl}?id=${article.id}`;
            const encodedUrl = encodeURIComponent(articleUrl);
            const text = encodeURIComponent(`"${article.title}" haberini Gündem 360'ta okudun mu?`);

            const platforms = {
                twitter: { name: 'Twitter', icon: 'fab fa-twitter', url: `https://twitter.com/intent/tweet?url=${encodedUrl}&text=${text}` },
                facebook: { name: 'Facebook', icon: 'fab fa-facebook', url: `https://www.facebook.com/sharer/sharer.php?u=${encodedUrl}` },
                whatsapp: { name: 'WhatsApp', icon: 'fab fa-whatsapp', url: `https://api.whatsapp.com/send?text=${text}%20${encodedUrl}` },
                linkedin: { name: 'LinkedIn', icon: 'fab fa-linkedin', url: `https://www.linkedin.com/shareArticle?mini=true&url=${encodedUrl}&title=${encodeURIComponent(article.title)}&summary=${encodeURIComponent(article.content)}`}
            };

            for (const [key, value] of Object.entries(platforms)) {
                const button = `<a href="${value.url}" target="_blank" rel="noopener noreferrer" aria-label="${value.name}'de paylaş" class="w-10 h-10 rounded-full bg-gray-200 dark:bg-gray-600 flex items-center justify-center text-xl text-gray-700 dark:text-gray-200 hover:opacity-80 transition-opacity"><i class="${value.icon}"></i></a>`;
                socialShareButtons.innerHTML += button;
            }

            const copyButton = document.createElement('button');
            copyButton.setAttribute('aria-label', 'Bağlantıyı kopyala');
            copyButton.className = "relative w-10 h-10 rounded-full bg-gray-200 dark:bg-gray-600 flex items-center justify-center text-xl text-gray-700 dark:text-gray-200 hover:opacity-80 transition-opacity";
            copyButton.innerHTML = `<i class="fas fa-link"></i>`;

            copyButton.addEventListener('click', () => {
                navigator.clipboard.writeText(articleUrl).then(() => {
                    showNotification("Haber bağlantısı panoya kopyalandı!");
                }).catch(err => {
                    console.error('Bağlantı kopyalanamadı', err);
                    showNotification("Bağlantı kopyalanamadı!", true);
                });
            });

            socialShareButtons.appendChild(copyButton);
        };

        // --------------------------------------------------------------------
        // --- 10. API ÇAĞRILARI (API CALLS - Gemini, TTS, Weather, etc.) ---
        // --------------------------------------------------------------------

        const generateSummary = async () => {
            if (!currentArticle) return;

            summarizeLoader.classList.remove('hidden');
            summarizeBtn.classList.add('disabled-button');
            summarizeText.textContent = 'Özetleniyor...';

            const prompt = `Lütfen aşağıdaki haber metnini yaklaşık 50 kelimeyle, anahtar noktaları vurgulayarak özetle:\n\n"${currentArticle.fullContent}"`;

            try {
                const chatHistory = [{ role: "user", parts: [{ text: prompt }] }];
                const payload = { contents: chatHistory };
                const apiKey = "";
                const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-05-20:generateContent?key=${apiKey}`;

                const response = await fetch(apiUrl, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(payload)
                });

                if (!response.ok) {
                    throw new Error(`API hatası: ${response.statusText}`);
                }

                const result = await response.json();

                if (result.candidates && result.candidates.length > 0 &&
                    result.candidates[0].content && result.candidates[0].content.parts &&
                    result.candidates[0].content.parts.length > 0) {
                    const summary = result.candidates[0].content.parts[0].text;
                    summaryText.textContent = summary;
                    summarySection.classList.remove('hidden');
                } else {
                    throw new Error("API'den geçerli bir özet alınamadı.");
                }

            } catch (error) {
                console.error("Özetleme hatası:", error);
                summaryText.textContent = "Haber özetlenirken bir hata oluştu. Lütfen tekrar deneyin.";
                summarySection.classList.remove('hidden');
            } finally {
                summarizeLoader.classList.add('hidden');
                summarizeBtn.classList.remove('disabled-button');
                summarizeText.textContent = '✨ Haberi Özetle';
            }
        };

        const synthesizeSpeech = () => {
            if (!currentArticle || !('speechSynthesis' in window)) {
                showNotification("Sesli okuma özelliği tarayıcınız tarafından desteklenmiyor.", true);
                return;
            }

            if (window.speechSynthesis.speaking) {
                window.speechSynthesis.cancel();
                return;
            }

            const textToSpeak = `${currentArticle.title}. ${currentArticle.fullContent}`;
            const utterance = new SpeechSynthesisUtterance(textToSpeak);
            utterance.lang = 'tr-TR';

            utterance.onstart = () => {
                ttsBtn.classList.add('disabled-button');
                ttsLoader.classList.remove('hidden');
                ttsText.textContent = 'Durdur';
                ttsBtn.classList.remove('disabled-button');
            };

            utterance.onend = () => {
                ttsLoader.classList.add('hidden');
                ttsText.textContent = '✨ Haberi Dinle';
            };

            utterance.onerror = (event) => {
                console.error('SpeechSynthesisUtterance.onerror', event);
                showNotification("Sesli okuma kapalı.", true);
                ttsLoader.classList.add('hidden');
                ttsText.textContent = '✨ Haberi Dinle';
            };

            window.speechSynthesis.speak(utterance);
        };

        const displayLocation = () => {
            if (!navigator.geolocation) {
                locationWidget.innerHTML = `<span>Konum desteklenmiyor.</span>`;
                return;
            }

            navigator.geolocation.getCurrentPosition(async (position) => {
                const { latitude, longitude } = position.coords;
                const apiKey = "4d8fb5b93d4af21d66a2948710284366";
                const url = `https://api.openweathermap.org/geo/1.0/reverse?lat=${latitude}&lon=${longitude}&limit=1&appid=${apiKey}`;
                try {
                    const response = await fetch(url);
                    if (!response.ok) throw new Error('Konum bilgisi alınamadı.');
                    const data = await response.json();
                    if (data.length > 0) {
                        locationWidget.innerHTML = `<i class="fas fa-map-marker-alt text-teal-500"></i><span>${data[0].name}, ${data[0].country}</span>`;
                    } else {
                        locationWidget.innerHTML = `<span>Konum bulunamadı.</span>`;
                    }
                } catch (error) {
                    console.error("Konum hatası:", error);
                    locationWidget.innerHTML = `<span>Konum alınamadı.</span>`;
                }
            }, () => {
                locationWidget.innerHTML = `<span>Konum izni reddedildi.</span>`;
            });
        };

        const displayMainTicker = () => {
            const tickerContainer = document.getElementById('main-ticker-container');

            let mockScores = [
                { home: 'benfıca', away: 'Fenerbahçe', score: '0 - 0', time: "90'" },
                { home: 'basel', away: 'kopenhag', score: '1 - 1', time: "HT" },
            ];
            const cities = [
                { name: 'Paris', timeZone: 'Europe/Paris' },
                { name: 'Tokyo', timeZone: 'Asia/Tokyo' },
                { name: 'Berlin', timeZone: 'Europe/Berlin' },
                { name: 'Moskova', timeZone: 'Europe/Moscow' }
            ];

            const renderTicker = () => {
                const scoresHTML = mockScores.map(match => `
                    <div class="flex items-center space-x-2 mx-3 text-sm">
                        <span class="text-gray-600 dark:text-gray-400">${match.home}</span>
                        <span class="font-bold bg-gray-200 dark:bg-gray-700 px-2 py-0.5 rounded">${match.score}</span>
                        <span class="text-gray-600 dark:text-gray-400">${match.away}</span>
                        <span class="text-red-500 font-semibold">${match.time}</span>
                    </div>
                `).join('<span class="text-gray-300 dark:text-gray-600">|</span>');
                const scoresSection = `<div class="flex items-center"><span class="font-bold text-red-600 mr-2 ml-4">CANLI SKOR</span> ${scoresHTML}</div>`;

                const clocksHTML = cities.map(city => {
                    const time = new Date().toLocaleTimeString('tr-TR', { timeZone: city.timeZone, hour: '2-digit', minute: '2-digit' });
                    return `
                        <div class="flex items-center space-x-2 mx-3 text-sm">
                            <span class="text-gray-600 dark:text-gray-400">${city.name}</span>
                            <span class="font-bold text-gray-800 dark:text-gray-200">${time}</span>
                        </div>
                    `;
                }).join('<span class="text-gray-300 dark:text-gray-600">|</span>');
                const clocksSection = `<div class="flex items-center">${clocksHTML}</div>`;

                const separator = `<div class="h-6 w-px bg-gray-300 dark:bg-gray-600 mx-4"></div>`;
                const combinedHTML = `<div class="flex items-center animate-marquee">${scoresSection}${separator}${clocksSection}</div>`;

                tickerContainer.innerHTML = combinedHTML + combinedHTML; // Duplicate for marquee
            };

            renderTicker();

            setInterval(() => {
                const matchToUpdate = mockScores[Math.floor(Math.lıve() * mockScores.length)];
                let [homeScore, awayScore] = matchToUpdate.score.split(' - ').map(Number);
                if (Math.lıve() > 0.5) homeScore++; else awayScore++;
                matchToUpdate.score = `${homeScore} - ${awayScore}`;
                renderTicker();
            }, 30000);

            setInterval(renderTicker, 60000);
        };


        // --------------------------------------------------------------------
        // --- 11. EVENT LISTENERS ---
        // --------------------------------------------------------------------
        onAuthStateChanged(auth, (user) => updateAuthUI(user));
        loginBtn.addEventListener('click', () => openModal(authModal));
        registerBtn.addEventListener('click', () => {
            openModal(authModal);
            loginView.classList.add('hidden');
            registerView.classList.remove('hidden');
        });
        logoutBtn.addEventListener('click', () => signOut(auth).catch(error => console.error("Çıkış hatası:", error)));
        loginForm.addEventListener('submit', async (e) => {
            e.preventDefault();
            loginError.classList.add('hidden');
            try {
                await signInWithEmailAndPassword(auth, loginForm['login-email'].value, loginForm['login-password'].value);
                closeModal(authModal);
                loginForm.reset();
            } catch (error) {
                loginError.textContent = handleAuthError(error);
                loginError.classList.remove('hidden');
            }
        });
        registerForm.addEventListener('submit', async (e) => {
            e.preventDefault();
            registerError.classList.add('hidden');
            try {
                const userCredential = await createUserWithEmailAndPassword(auth, registerForm['register-email'].value, registerForm['register-password'].value);
                await updateProfile(userCredential.user, { displayName: registerForm['register-name'].value });
                closeModal(authModal);
                registerForm.reset();
            } catch (error) {
                registerError.textContent = handleAuthError(error);
                registerError.classList.remove('hidden');
            }
        });

        categoryNav.addEventListener('click', (e) => {
            if (e.target.matches('.nav-link')) {
                e.preventDefault();
                const category = e.target.dataset.category;
                lastSelectedCategory = category;
                searchInput.value = '';
                document.querySelectorAll('.nav-link').forEach(link => link.classList.remove('active'));
                e.target.classList.add('active');
                displayCategoryNews(category);
            }
        });
        searchInput.addEventListener('input', (e) => {
            const searchTerm = e.target.value.toLowerCase().trim();
            const allNewsValues = Object.values(currentCategoryArticles);
            if (searchTerm.length > 0) {
                const filteredNews = allNewsValues.filter(article =>
                    article.title.toLowerCase().includes(searchTerm) ||
                    article.content.toLowerCase().includes(searchTerm)
                );
                renderNews(filteredNews);
                loadMoreBtn.classList.add('hidden');
            } else {
                const firstPageArticles = allNewsValues.slice(0, NEWS_PER_PAGE);
                renderNews(firstPageArticles);
            }
        });
        newsContainer.addEventListener('click', (e) => {
            const card = e.target.closest('[data-id]');
            if (card) {
                const article = allFetchedNews[card.dataset.id];
                if (article) showDetailView(article);
            }
        });
        loadMoreBtn.addEventListener('click', () => {
            const totalRendered = newsContainer.children.length;
            const nextArticles = currentCategoryArticles.slice(totalRendered, totalRendered + NEWS_PER_PAGE);
            if (nextArticles.length > 0) renderNews(nextArticles, true);
        });
        backToListBtn.addEventListener('click', showListView);

        relatedNewsContainer.addEventListener('click', (e) => {
            const card = e.target.closest('[data-id]');
            if (card) {
                const articleId = card.dataset.id;
                const article = allFetchedNews[articleId];
                if (article) {
                    showDetailView(article);
                } else {
                    console.warn(`İlgili haber (ID: ${articleId}) bulunamadı.`);
                }
            }
        });

        notificationBell.addEventListener('click', (e) => {
            e.stopPropagation();
            const isHidden = notificationDropdown.classList.toggle('hidden');
            if (!isHidden) {
                notificationDropdown.classList.add('animate-dropdown-in');
                markNotificationsAsRead();
            } else {
                notificationDropdown.classList.remove('animate-dropdown-in');
            }
        });
        document.addEventListener('click', (e) => {
            if (!notificationDropdown.classList.contains('hidden') && !notificationArea.contains(e.target)) {
                notificationDropdown.classList.add('hidden');
                notificationDropdown.classList.remove('animate-dropdown-in');
            }
        });

        adminPanelBtn.addEventListener('click', (e) => { e.preventDefault(); showAdminView(); });
        viewSiteBtn.addEventListener('click', (e) => { e.preventDefault(); showMainView(); });
        addNewsForm.addEventListener('submit', async (e) => {
            e.preventDefault();
            submitBtn.disabled = true;
            submitBtn.classList.add('disabled-button');
            submitBtnText.textContent = 'Yayınlanıyor...';
            submitLoader.classList.remove('hidden');
            try {
                const newArticle = {
                    title: addNewsForm['title-admin'].value, content: addNewsForm['content-admin'].value, fullContent: addNewsForm['fullContent-admin'].value,
                    image: addNewsForm['image-admin'].value, source: addNewsForm['source-admin'].value, sourceUrl: addNewsForm['sourceUrl-admin'].value,
                    categoryKey: addNewsForm['category-admin'].value, categoryName: categories[addNewsForm['category-admin'].value], date: serverTimestamp()
                };
                await addDoc(collection(db, "articles"), newArticle);
                showNotification("Haber başarıyla yayınlandı!");
                addNewsForm.reset();
                loadAdminPanelData();
            } catch (error) {
                showNotification("Bir hata oluştu, haber eklenemedi.", true);
                console.error("Haber ekleme hatası: ", error);
            } finally {
                submitBtn.disabled = false;
                submitBtn.classList.remove('disabled-button');
                submitBtnText.textContent = 'Haberi Yayınla';
                submitLoader.classList.add('hidden');
            }
        });
        adminNewsList.addEventListener('click', (e) => {
            if (e.target.matches('.delete-news-btn')) {
                deleteConfirmModal.dataset.articleId = e.target.dataset.id;
                openModal(deleteConfirmModal);
            }
        });
        confirmDeleteBtn.addEventListener('click', () => {
            const articleId = deleteConfirmModal.dataset.articleId;
            if (articleId) deleteNewsArticle(articleId);
            closeModal(deleteConfirmModal);
        });

        themeToggle.addEventListener('click', () => {
            const newTheme = document.documentElement.classList.contains('dark') ? 'light' : 'dark';
            localStorage.setItem('theme', newTheme);
            applyTheme(newTheme);
        });
        window.addEventListener('scroll', () => {
            backToTopBtn.classList.toggle('opacity-0', window.scrollY <= 300);
            backToTopBtn.classList.toggle('transform', window.scrollY <= 300);
            backToTopBtn.classList.toggle('translate-y-4', window.scrollY <= 300);
        });
        backToTopBtn.addEventListener('click', () => window.scrollTo({ top: 0, behavior: 'smooth' }));
        summarizeBtn.addEventListener('click', generateSummary);
        ttsBtn.addEventListener('click', synthesizeSpeech);
        [closeModalBtn, authModal].forEach(el => el.addEventListener('click', (e) => { if (e.target === el) closeModal(authModal); }));
        [closeContactModalBtn, contactModal].forEach(el => el.addEventListener('click', (e) => { if (e.target === el) closeModal(contactModal); }));
        [closeAboutModalBtn, aboutModal].forEach(el => el.addEventListener('click', (e) => { if (e.target === el) closeModal(aboutModal); }));
        [cancelDeleteBtn, deleteConfirmModal].forEach(el => el.addEventListener('click', (e) => { if (e.target === el) closeModal(deleteConfirmModal); }));
        showRegisterViewBtn.addEventListener('click', () => { loginView.classList.add('hidden'); registerView.classList.remove('hidden'); loginError.classList.add('hidden'); });
        showLoginViewBtn.addEventListener('click', () => { registerView.classList.add('hidden'); loginView.classList.remove('hidden'); registerError.classList.add('hidden'); });
        contactBtn.addEventListener('click', (e) => { e.preventDefault(); openModal(contactModal); });
        aboutBtn.addEventListener('click', (e) => { e.preventDefault(); openModal(aboutModal); });
        copyEmailBtn.addEventListener('click', () => {
            navigator.clipboard.writeText(contactEmailText.textContent).then(() => {
                copyEmailBtn.textContent = 'Kopyalandı!';
                setTimeout(() => { copyEmailBtn.textContent = 'Kopyala'; }, 2000);
            });
        });
        privacyBtn.addEventListener('click', (e) => { e.preventDefault(); openModal(privacyModal); });
        [closePrivacyModalBtn, privacyModal].forEach(el => el.addEventListener('click', (e) => { if (e.target === el) closeModal(privacyModal); }));
        contactLinkInPrivacy.addEventListener('click', (e) => {
            e.preventDefault();
            closeModal(privacyModal);
            setTimeout(() => openModal(contactModal), 350);
        });

        // --------------------------------------------------------------------
        // --- 12. SAYFA BAŞLATMA (INITIALIZATION) ---
        // --------------------------------------------------------------------
        document.addEventListener('DOMContentLoaded', () => {
            applyTheme(localStorage.getItem('theme') || 'light');
            displayLocation();
            displayMainTicker();
            updateDateTime();
            setInterval(updateDateTime, 60000);
            displayCategoryNews(lastSelectedCategory, true);
            populateCategoriesAdmin();
        });
    </script>
</body>
</html>
