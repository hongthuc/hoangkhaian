<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>Hoàng Khải An Auto | Gara Sửa Chữa & Bảo Dưỡng Ô Tô Uy Tín Đà Nẵng</title>
  <meta name="description" content="Hoàng Khải An Auto - 181 Lê Kim Lăng, Cẩm Lệ, Đà Nẵng. Chuyên bảo dưỡng định kỳ, sửa chữa động cơ - hộp số, gầm - lái - phanh, điện - điện lạnh và cứu hộ ô tô 24/7. Hotline: 0935.315.316." />

  <!-- Meta Thumbnail chia sẻ link trang web (sử dụng Logo Hoàng Khải An Auto) -->
  <meta property="og:type" content="website" />
  <meta property="og:url" content="https://hoangkhaian.com/" />
  <meta property="og:title" content="Hoàng Khải An Auto - Gara Sửa Chữa & Bảo Dưỡng Ô Tô Đà Nẵng" />
  <meta property="og:description" content="181 Lê Kim Lăng, Cẩm Lệ, Đà Nẵng | Hotline: 0935.315.316 | Bảo dưỡng định kỳ, Động cơ - Hộp số, Gầm - Lái - Phanh, Điện lạnh & Cứu hộ 24/7." />
  <meta property="og:image" content="https://lh3.googleusercontent.com/d/1lKLO24B5Ae4m-RnGsoGJBL75MhYNcwyf=w1000" />
  <meta property="og:image:width" content="1000" />
  <meta property="og:image:height" content="630" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="Hoàng Khải An Auto - hoangkhaian.com" />
  <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1lKLO24B5Ae4m-RnGsoGJBL75MhYNcwyf=w1000" />
  <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1lKLO24B5Ae4m-RnGsoGJBL75MhYNcwyf=w200" />

  <!-- Font Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            brand: {
              primary: '#0D2B52',   /* Xanh Navy đậm chuẩn gara ô tô theo tông logo */
              dark: '#081C38',
              accent: '#C81E1E',    /* Đỏ kỹ thuật nổi bật */
              accentHover: '#A61717',
              light: '#F4F6F9',
              border: '#E5E7EB'
            }
          }
        }
      }
    }
  </script>

  <style>
    /* Đảm bảo chống tràn viền ngang, không lệch sang phải trên mọi màn hình */
    *, *::before, *::after {
      box-sizing: border-box;
    }
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      font-family: 'Inter', sans-serif;
      color: #1F2937;
      background-color: #FFFFFF;
      scroll-behavior: smooth;
    }

    /* Chiều ngang giao diện trên máy tính bằng 95% kích thước màn hình, căn giữa chuẩn xác */
    .container-95 {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 12px;
      padding-right: 12px;
    }
    @media (min-width: 1024px) {
      .container-95 {
        width: 95%;
        max-width: 95%;
        padding-left: 0;
        padding-right: 0;
      }
    }

    /* Kích thước chuẩn 2 Banner: Mobile 300x250 (tỷ lệ 6:5), Desktop 1920x1000 */
    .banner-viewport {
      position: relative;
      width: 100%;
      aspect-ratio: 300 / 250;
      min-height: 250px;
      overflow: hidden;
      border-radius: 12px;
      background-color: #081C38;
    }
    @media (min-width: 768px) {
      .banner-viewport {
        aspect-ratio: 1920 / 1000;
        min-height: auto;
      }
    }

    /* Đảm bảo dropdown menu mượt mà chuẩn Flatsome */
    .nav-dropdown-parent:hover .nav-dropdown-menu {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }
    .nav-dropdown-menu {
      opacity: 0;
      visibility: hidden;
      transform: translateY(6px);
      transition: all 0.2s ease;
    }

    /* Tiêu đề Section chuẩn Flatsome UX Builder */
    .flatsome-title {
      position: relative;
      display: inline-block;
      padding-bottom: 10px;
    }
    .flatsome-title::after {
      content: '';
      position: absolute;
      left: 50%;
      bottom: 0;
      transform: translateX(-50%);
      width: 56px;
      height: 3px;
      background-color: #C81E1E;
      border-radius: 999px;
    }

    /* Hiệu ứng sóng nhẹ cho nút Hotline nổi */
    @keyframes pulseRing {
      0% { transform: scale(1); opacity: 0.7; }
      100% { transform: scale(1.45); opacity: 0; }
    }
    .hotline-pulse::before {
      content: '';
      position: absolute;
      inset: 0;
      border-radius: 9999px;
      background-color: #C81E1E;
      z-index: -1;
      animation: pulseRing 1.8s infinite;
    }

    /* Thanh cuộn ngang mượt khi cần trên màn hình siêu nhỏ */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>
<body class="bg-white text-gray-800 antialiased">

  <!-- [UX BUILDER: TOP BAR THÔNG TIN GARA] -->
  <div class="bg-brand-primary text-white text-xs py-2 border-b border-white/10">
    <div class="container-95 flex flex-wrap items-center justify-between gap-2">
      <div class="flex items-center gap-3 min-w-0">
        <span class="truncate">Địa chỉ: 181 Lê Kim Lăng, Cẩm Lệ, Đà Nẵng</span>
      </div>
      <div class="hidden sm:flex items-center gap-4 whitespace-nowrap">
        <span>Giờ mở cửa: Thứ 2 - Thứ 7 (07:30 - 17:30)</span>
        <span class="opacity-40">|</span>
        <span>Cứu hộ ô tô 24/7: 0935.315.316</span>
      </div>
    </div>
  </div>

  <!-- [UX BUILDER: HEADER CHÍNH - HÀNG 1: LOGO, TÌM KIẾM, GIỎ HÀNG (KHÔNG CÓ NÚT GỌI NGAY)] -->
  <header class="sticky top-0 z-40 bg-white shadow-sm border-b border-gray-200 w-full">
    <div class="container-95 py-2.5">
      <div class="flex items-center justify-between gap-2 sm:gap-4">

        <!-- Nút mở Menu trên điện thoại -->
        <button id="mobile-menu-btn" type="button" aria-label="Mở danh mục" class="lg:hidden p-2 rounded-lg text-brand-primary hover:bg-gray-100 focus:outline-none shrink-0">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
        </button>

        <!-- Logo chỉnh gọn nhỏ lại -->
        <a href="#trang-chu" class="flex items-center gap-2 shrink-0 min-w-0">
          <img
            src="https://lh3.googleusercontent.com/d/1lKLO24B5Ae4m-RnGsoGJBL75MhYNcwyf=w400"
            data-gdrive-id="1lKLO24B5Ae4m-RnGsoGJBL75MhYNcwyf"
            alt="Logo Hoàng Khải An Auto"
            class="h-9 sm:h-11 w-auto max-w-[140px] sm:max-w-[170px] object-contain rounded"
            onerror="handleDriveImgError(this, '1lKLO24B5Ae4m-RnGsoGJBL75MhYNcwyf', 'Hoang Khai An')"
          />
          <div class="hidden sm:flex flex-col leading-tight">
            <span class="font-extrabold text-brand-primary text-sm md:text-base tracking-tight whitespace-nowrap">HOÀNG KHẢI AN AUTO</span>
            <span class="text-[11px] text-gray-500 font-medium whitespace-nowrap">hoangkhaian.com</span>
          </div>
        </a>

        <!-- Thanh tìm kiếm ở hàng trên (Desktop & Tablet) -->
        <form id="desktop-search-form" class="hidden md:flex flex-1 max-w-xl mx-4" onsubmit="handleSearchSubmit(event, 'desktop-search-input')">
          <div class="relative w-full flex">
            <input
              id="desktop-search-input"
              type="text"
              placeholder="Tìm dịch vụ bảo dưỡng, sửa động cơ, gầm phanh, phụ tùng..."
              class="w-full pl-4 pr-11 py-2 text-sm bg-brand-light border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary focus:bg-white transition"
            />
            <button type="submit" aria-label="Tìm kiếm" class="absolute right-0 top-0 bottom-0 px-3.5 bg-brand-primary text-white rounded-r-lg hover:bg-brand-dark transition flex items-center justify-center">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 1010.5 18a7.5 7.5 0 006.15-3.35z" />
              </svg>
            </button>
          </div>
        </form>

        <!-- Cụm nút Tìm kiếm (mobile) & Giỏ hàng (hàng trên, bên phải) -->
        <div class="flex items-center gap-1.5 sm:gap-3 shrink-0">
          <!-- Nút bật tìm kiếm nhanh trên mobile -->
          <button id="mobile-search-toggle" type="button" aria-label="Tìm kiếm" class="md:hidden p-2 rounded-lg text-brand-primary bg-brand-light hover:bg-gray-200 transition">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 1010.5 18a7.5 7.5 0 006.15-3.35z" />
            </svg>
          </button>

          <!-- Nút Giỏ hàng -->
          <button id="open-cart-btn" type="button" class="flex items-center gap-2 px-3 py-2 rounded-lg bg-brand-light hover:bg-gray-200 border border-gray-200 text-brand-primary transition">
            <div class="relative">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z" />
              </svg>
              <span id="cart-count-badge" class="absolute -top-2 -right-2 bg-brand-accent text-white text-[10px] font-bold w-4 h-4 rounded-full flex items-center justify-center">0</span>
            </div>
            <span class="hidden sm:inline text-xs font-semibold whitespace-nowrap">Giỏ hàng</span>
          </button>
        </div>

      </div>

      <!-- Ô tìm kiếm xổ xuống cho điện thoại -->
      <form id="mobile-search-box" class="hidden md:hidden mt-2.5" onsubmit="handleSearchSubmit(event, 'mobile-search-input')">
        <div class="relative flex w-full">
          <input
            id="mobile-search-input"
            type="text"
            placeholder="Tìm dịch vụ bảo dưỡng, sửa chữa..."
            class="w-full pl-3.5 pr-11 py-2 text-sm bg-brand-light border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary"
          />
          <button type="submit" aria-label="Tìm" class="absolute right-0 top-0 bottom-0 px-3.5 bg-brand-primary text-white rounded-r-lg">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 1010.5 18a7.5 7.5 0 006.15-3.35z" />
            </svg>
          </button>
        </div>
      </form>
    </div>

    <!-- [UX BUILDER: HÀNG 2 - THANH DANH MỤC TRÊN MÁY TÍNH (1 HÀNG DUY NHẤT, CHỮ GỌN, KHÔNG XUỐNG DÒNG)] -->
    <nav class="hidden lg:block bg-brand-primary text-white border-t border-white/10">
      <div class="container-95">
        <ul class="flex items-center justify-center gap-1 xl:gap-3 py-0 m-0 list-none">
          <li class="shrink-0">
            <a href="#trang-chu" class="block px-3.5 py-2.5 text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-accent transition rounded-t">
              Trang chủ
            </a>
          </li>
          <li class="shrink-0">
            <a href="#gioi-thieu" class="block px-3.5 py-2.5 text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-accent transition rounded-t">
              Giới thiệu
            </a>
          </li>
          <li class="relative nav-dropdown-parent shrink-0">
            <a href="#dich-vu" class="flex items-center gap-1 px-3.5 py-2.5 text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-accent transition rounded-t">
              <span>Dịch vụ sửa chữa</span>
              <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
              </svg>
            </a>
            <!-- Menu con 5 dịch vụ sửa chữa -->
            <ul class="nav-dropdown-menu absolute left-0 top-full w-72 bg-white text-gray-800 shadow-xl rounded-b-lg border border-gray-200 py-1.5 z-50 list-none">
              <li><a href="#dich-vu" onclick="filterProductsByCategory('bao-duong')" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-brand-light hover:text-brand-accent transition border-b border-gray-100">Bảo dưỡng định kỳ</a></li>
              <li><a href="#dich-vu" onclick="filterProductsByCategory('dong-co')" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-brand-light hover:text-brand-accent transition border-b border-gray-100">Sửa chữa Động cơ – Hộp số</a></li>
              <li><a href="#dich-vu" onclick="filterProductsByCategory('gam-lai-phanh')" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-brand-light hover:text-brand-accent transition border-b border-gray-100">Sửa chữa Hệ thống Gầm – Lái – Phanh</a></li>
              <li><a href="#dich-vu" onclick="filterProductsByCategory('dien-lanh')" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-brand-light hover:text-brand-accent transition border-b border-gray-100">Điện – Điện lạnh ô tô</a></li>
              <li><a href="#dich-vu" onclick="filterProductsByCategory('cuu-ho')" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-brand-light hover:text-brand-accent transition">Cứu hộ ô tô 24/7</a></li>
            </ul>
          </li>
          <li class="shrink-0">
            <a href="#bang-gia" class="block px-3.5 py-2.5 text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-accent transition rounded-t">
              Bảng giá
            </a>
          </li>
          <li class="shrink-0">
            <a href="#tin-tuc" class="block px-3.5 py-2.5 text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-accent transition rounded-t">
              Tin tức
            </a>
          </li>
          <li class="shrink-0">
            <a href="#lien-he" class="block px-3.5 py-2.5 text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-accent transition rounded-t">
              Liên hệ
            </a>
          </li>
        </ul>
      </div>
    </nav>
  </header>

  <!-- MENU TRƯỢT CHO ĐIỆN THOẠI (MOBILE DRAWER) -->
  <div id="mobile-drawer-overlay" class="fixed inset-0 bg-black/50 z-50 hidden" onclick="closeMobileMenu()"></div>
  <aside id="mobile-drawer" class="fixed top-0 left-0 bottom-0 w-72 max-w-[85vw] bg-white z-50 transform -translate-x-full transition-transform duration-200 shadow-2xl flex flex-col">
    <div class="flex items-center justify-between p-4 border-b border-gray-200 bg-brand-primary text-white">
      <span class="font-bold text-sm uppercase tracking-wide">Danh mục trang web</span>
      <button type="button" onclick="closeMobileMenu()" class="p-1.5 rounded-lg hover:bg-white/10">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </div>
    <nav class="flex-1 overflow-y-auto p-3">
      <ul class="space-y-1 list-none p-0 m-0 text-sm font-medium text-gray-800">
        <li><a href="#trang-chu" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-lg hover:bg-brand-light">Trang chủ</a></li>
        <li><a href="#gioi-thieu" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-lg hover:bg-brand-light">Giới thiệu</a></li>
        <li>
          <button type="button" onclick="toggleMobileSubmenu()" class="w-full flex items-center justify-between px-3 py-2.5 rounded-lg hover:bg-brand-light font-semibold text-brand-primary">
            <span>Dịch vụ sửa chữa</span>
            <svg id="mobile-sub-icon" class="w-4 h-4 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
            </svg>
          </button>
          <ul id="mobile-submenu" class="pl-4 mt-1 space-y-1 text-[13px] text-gray-600 list-none">
            <li><a href="#dich-vu" onclick="closeMobileMenu(); filterProductsByCategory('bao-duong')" class="block px-3 py-2 rounded-lg hover:bg-brand-light">• Bảo dưỡng định kỳ</a></li>
            <li><a href="#dich-vu" onclick="closeMobileMenu(); filterProductsByCategory('dong-co')" class="block px-3 py-2 rounded-lg hover:bg-brand-light">• Sửa chữa Động cơ – Hộp số</a></li>
            <li><a href="#dich-vu" onclick="closeMobileMenu(); filterProductsByCategory('gam-lai-phanh')" class="block px-3 py-2 rounded-lg hover:bg-brand-light">• Sửa chữa Hệ thống Gầm – Lái – Phanh</a></li>
            <li><a href="#dich-vu" onclick="closeMobileMenu(); filterProductsByCategory('dien-lanh')" class="block px-3 py-2 rounded-lg hover:bg-brand-light">• Điện – Điện lạnh ô tô</a></li>
            <li><a href="#dich-vu" onclick="closeMobileMenu(); filterProductsByCategory('cuu-ho')" class="block px-3 py-2 rounded-lg hover:bg-brand-light">• Cứu hộ ô tô 24/7</a></li>
          </ul>
        </li>
        <li><a href="#bang-gia" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-lg hover:bg-brand-light">Bảng giá</a></li>
        <li><a href="#tin-tuc" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-lg hover:bg-brand-light">Tin tức</a></li>
        <li><a href="#lien-he" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-lg hover:bg-brand-light">Liên hệ</a></li>
      </ul>
    </nav>
    <div class="p-4 border-t border-gray-200 bg-brand-light text-xs text-gray-600 space-y-1">
      <p class="font-semibold text-brand-primary">Hoàng Khải An Auto</p>
      <p>181 Lê Kim Lăng, Cẩm Lệ, Đà Nẵng</p>
      <p>Hotline / Zalo: 0935.315.316</p>
    </div>
  </aside>

  <main id="trang-chu" class="w-full overflow-x-hidden">

    <!-- [UX BUILDER: SECTION 1 - 2 BANNER TỰ TRƯỢT (DESKTOP 1920x1000 | MOBILE 300x250)] -->
    <section class="py-3 sm:py-4 bg-white">
      <div class="container-95">
        <div id="hero-slider" class="banner-viewport shadow-md select-none">

          <!-- Slide 1 -->
          <div class="hero-slide absolute inset-0 transition-opacity duration-700 opacity-100 z-10">
            <img
              src="https://lh3.googleusercontent.com/d/1jExzF72wBtUtRnMLuPbChR_xIO2amiqy=w1600"
              alt="Gara ô tô Hoàng Khải An Đà Nẵng"
              class="w-full h-full object-cover object-center"
              onerror="handleDriveImgError(this, '1jExzF72wBtUtRnMLuPbChR_xIO2amiqy', 'Hoang Khai An Auto')"
            />
            <!-- Lớp phủ tối giúp chữ luôn sắc nét -->
            <div class="absolute inset-0 bg-gradient-to-r from-[#081C38]/90 via-[#081C38]/75 to-[#081C38]/40"></div>
            <!-- Vùng an toàn cách xa viền banner trên cả điện thoại và máy tính -->
            <div class="absolute inset-0 flex items-center">
              <div class="w-full px-8 py-6 sm:px-14 sm:py-10 md:px-20 lg:px-28 max-w-4xl">
                <p class="text-[11px] sm:text-sm md:text-base font-semibold uppercase tracking-wider text-amber-300 mb-1 sm:mb-2">
                  Gara Ô Tô Uy Tín Tại Cẩm Lệ, Đà Nẵng
                </p>
                <h1 class="text-lg sm:text-3xl md:text-4xl lg:text-5xl font-extrabold text-white leading-snug mb-2 sm:mb-4">
                  HOÀNG KHẢI AN AUTO
                </h1>
                <p class="text-xs sm:text-sm md:text-lg text-gray-100 leading-relaxed mb-3 sm:mb-6 max-w-2xl">
                  Bảo dưỡng định kỳ, sửa chữa Động cơ – Hộp số, Gầm – Lái – Phanh và Điện lạnh chuẩn kỹ thuật, phụ tùng chính hãng, báo giá minh bạch.
                </p>
                <div class="flex flex-wrap items-center gap-2 sm:gap-3">
                  <a href="#bao-gia-form" class="inline-block px-3.5 py-2 sm:px-6 sm:py-3 bg-brand-accent hover:bg-brand-accentHover text-white text-xs sm:text-sm font-semibold rounded-lg transition">
                    Đặt lịch & Nhận báo giá
                  </a>
                  <a href="#dich-vu" class="inline-block px-3.5 py-2 sm:px-6 sm:py-3 bg-white/15 hover:bg-white/25 text-white border border-white/40 text-xs sm:text-sm font-semibold rounded-lg transition">
                    Xem dịch vụ
                  </a>
                </div>
              </div>
            </div>
          </div>

          <!-- Slide 2 -->
          <div class="hero-slide absolute inset-0 transition-opacity duration-700 opacity-0 z-0 pointer-events-none">
            <img
              src="https://lh3.googleusercontent.com/d/1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX=w1600"
              alt="Chẩn đoán sửa chữa động cơ hộp số và cứu hộ 24/7"
              class="w-full h-full object-cover object-center"
              onerror="handleDriveImgError(this, '1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX', 'Sua Chua Chuyen Sau')"
            />
            <div class="absolute inset-0 bg-gradient-to-r from-[#081C38]/90 via-[#081C38]/75 to-[#081C38]/40"></div>
            <div class="absolute inset-0 flex items-center">
              <div class="w-full px-8 py-6 sm:px-14 sm:py-10 md:px-20 lg:px-28 max-w-4xl">
                <p class="text-[11px] sm:text-sm md:text-base font-semibold uppercase tracking-wider text-amber-300 mb-1 sm:mb-2">
                  181 Lê Kim Lăng, Cẩm Lệ • Hotline 0935.315.316
                </p>
                <h2 class="text-lg sm:text-3xl md:text-4xl lg:text-5xl font-extrabold text-white leading-snug mb-2 sm:mb-4">
                  CHẨN ĐOÁN CHUYÊN SÂU & CỨU HỘ 24/7
                </h2>
                <p class="text-xs sm:text-sm md:text-lg text-gray-100 leading-relaxed mb-3 sm:mb-6 max-w-2xl">
                  Trang thiết bị đọc lỗi hiện đại, kỹ thuật viên lành nghề, hỗ trợ kích bình, thay lốp và cẩu kéo xe gặp sự cố nhanh chóng tại Đà Nẵng.
                </p>
                <div class="flex flex-wrap items-center gap-2 sm:gap-3">
                  <a href="#bang-gia" class="inline-block px-3.5 py-2 sm:px-6 sm:py-3 bg-brand-accent hover:bg-brand-accentHover text-white text-xs sm:text-sm font-semibold rounded-lg transition">
                    Xem bảng giá bảo dưỡng
                  </a>
                  <a href="#lien-he" class="inline-block px-3.5 py-2 sm:px-6 sm:py-3 bg-white/15 hover:bg-white/25 text-white border border-white/40 text-xs sm:text-sm font-semibold rounded-lg transition">
                    Chỉ đường đến gara
                  </a>
                </div>
              </div>
            </div>
          </div>

          <!-- Nút chuyển trái/phải gọn sát mép, không che chữ -->
          <button type="button" onclick="prevSlide()" aria-label="Banner trước" class="absolute left-2 sm:left-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/40 hover:bg-black/70 text-white flex items-center justify-center transition">
            <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
            </svg>
          </button>
          <button type="button" onclick="nextSlide()" aria-label="Banner tiếp theo" class="absolute right-2 sm:right-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/40 hover:bg-black/70 text-white flex items-center justify-center transition">
            <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
            </svg>
          </button>

          <!-- Chấm chỉ báo 2 slide -->
          <div class="absolute bottom-2.5 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
            <button type="button" onclick="goToSlide(0)" class="slider-dot w-6 h-1.5 sm:w-8 sm:h-2 rounded-full bg-white transition-all" aria-label="Slide 1"></button>
            <button type="button" onclick="goToSlide(1)" class="slider-dot w-2.5 h-1.5 sm:w-3 sm:h-2 rounded-full bg-white/50 transition-all" aria-label="Slide 2"></button>
          </div>
        </div>
      </div>
    </section>

    <!-- [UX BUILDER: THANH DANH MỤC NHANH TRANG CHỦ - CHỮ NHỎ GỌN, 1 HÀNG TRÊN MÁY TÍNH] -->
    <section class="py-3 bg-brand-light border-y border-gray-200">
      <div class="container-95">
        <div class="flex flex-wrap lg:flex-nowrap items-center justify-center gap-1.5 sm:gap-2">
          <a href="#dich-vu" onclick="filterProductsByCategory('bao-duong')" class="px-2.5 py-1.5 bg-white hover:bg-brand-primary hover:text-white text-brand-primary border border-gray-200 rounded-lg text-[11px] sm:text-xs font-semibold whitespace-nowrap transition">
            Bảo dưỡng định kỳ
          </a>
          <a href="#dich-vu" onclick="filterProductsByCategory('dong-co')" class="px-2.5 py-1.5 bg-white hover:bg-brand-primary hover:text-white text-brand-primary border border-gray-200 rounded-lg text-[11px] sm:text-xs font-semibold whitespace-nowrap transition">
            Động cơ – Hộp số
          </a>
          <a href="#dich-vu" onclick="filterProductsByCategory('gam-lai-phanh')" class="px-2.5 py-1.5 bg-white hover:bg-brand-primary hover:text-white text-brand-primary border border-gray-200 rounded-lg text-[11px] sm:text-xs font-semibold whitespace-nowrap transition">
            Gầm – Lái – Phanh
          </a>
          <a href="#dich-vu" onclick="filterProductsByCategory('dien-lanh')" class="px-2.5 py-1.5 bg-white hover:bg-brand-primary hover:text-white text-brand-primary border border-gray-200 rounded-lg text-[11px] sm:text-xs font-semibold whitespace-nowrap transition">
            Điện – Điện lạnh ô tô
          </a>
          <a href="#dich-vu" onclick="filterProductsByCategory('cuu-ho')" class="px-2.5 py-1.5 bg-white hover:bg-brand-primary hover:text-white text-brand-primary border border-gray-200 rounded-lg text-[11px] sm:text-xs font-semibold whitespace-nowrap transition">
            Cứu hộ ô tô 24/7
          </a>
          <a href="#bang-gia" class="px-2.5 py-1.5 bg-white hover:bg-brand-primary hover:text-white text-brand-primary border border-gray-200 rounded-lg text-[11px] sm:text-xs font-semibold whitespace-nowrap transition">
            Bảng giá dịch vụ
          </a>
        </div>
      </div>
    </section>

    <!-- [UX BUILDER: SECTION 2 - GIỚI THIỆU HOÀNG KHẢI AN AUTO] -->
    <section id="gioi-thieu" class="py-10 sm:py-14 bg-white">
      <div class="container-95">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-10 items-center">
          <!-- Cột trái: Ảnh xưởng thực tế -->
          <div class="lg:col-span-6">
            <div class="grid grid-cols-2 gap-3">
              <div class="col-span-2 rounded-xl overflow-hidden border border-gray-200 shadow-sm aspect-[16/10]">
                <img
                  src="https://lh3.googleusercontent.com/d/1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu=w1000"
                  alt="Xưởng sửa chữa ô tô Hoàng Khải An Đà Nẵng"
                  class="w-full h-full object-cover"
                  onerror="handleDriveImgError(this, '1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu', 'Xuong Hoang Khai An')"
                />
              </div>
              <div class="rounded-xl overflow-hidden border border-gray-200 shadow-sm aspect-[4/3]">
                <img
                  src="https://lh3.googleusercontent.com/d/19FKSSFk_7mhto7FhTzZSajWCLP2X7oby=w800"
                  alt="Khu vực bảo dưỡng xe tại Hoàng Khải An Auto"
                  class="w-full h-full object-cover"
                  onerror="handleDriveImgError(this, '19FKSSFk_7mhto7FhTzZSajWCLP2X7oby', 'Bao Duong Xe')"
                />
              </div>
              <div class="rounded-xl overflow-hidden border border-gray-200 shadow-sm aspect-[4/3]">
                <img
                  src="https://lh3.googleusercontent.com/d/1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB=w800"
                  alt="Đội ngũ kỹ thuật viên Hoàng Khải An Auto"
                  class="w-full h-full object-cover"
                  onerror="handleDriveImgError(this, '1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB', 'Ky Thuat Vien')"
                />
              </div>
            </div>
          </div>

          <!-- Cột phải: Nội dung giới thiệu -->
          <div class="lg:col-span-6 space-y-4">
            <div>
              <p class="text-xs sm:text-sm font-bold uppercase tracking-wider text-brand-accent mb-1">Về chúng tôi</p>
              <h2 class="text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-primary leading-tight">
                Công Ty TNHH Ô Tô Hoàng Khải An – Chăm Sóc Xế Yêu Toàn Diện
              </h2>
            </div>
            <p class="text-sm sm:text-base text-gray-600 leading-relaxed">
              Tọa lạc tại <strong>181 Lê Kim Lăng, quận Cẩm Lệ, TP. Đà Nẵng</strong>, <strong>Hoàng Khải An Auto</strong> là trung tâm bảo dưỡng, sửa chữa máy – gầm – điện lạnh và cứu hộ ô tô uy tín được đông đảo chủ xe tại Đà Nẵng tin chọn.
            </p>
            <p class="text-sm sm:text-base text-gray-600 leading-relaxed">
              Xưởng trang bị cầu nâng chuyên dụng, thiết bị chẩn đoán lỗi điện tử hiện đại cùng quy trình kiểm tra rõ ràng từng hạng mục. Chúng tôi cam kết báo giá minh bạch trước khi sửa chữa, phụ tùng nguồn gốc rõ ràng và bảo hành chu đáo.
            </p>

            <!-- 4 giá trị cốt lõi gọn gàng theo chuẩn mẫu otobaokhoa.com -->
            <div class="grid grid-cols-2 gap-3 pt-2">
              <div class="p-3.5 rounded-xl bg-brand-light border border-gray-200">
                <h3 class="text-sm font-bold text-brand-primary mb-1">Kỹ thuật viên lành nghề</h3>
                <p class="text-xs text-gray-600 leading-relaxed">Am hiểu đa dạng dòng xe từ phổ thông đến xe sang.</p>
              </div>
              <div class="p-3.5 rounded-xl bg-brand-light border border-gray-200">
                <h3 class="text-sm font-bold text-brand-primary mb-1">Minh bạch giá cả</h3>
                <p class="text-xs text-gray-600 leading-relaxed">Kiểm tra đúng lỗi, báo giá chi tiết trước khi thực hiện.</p>
              </div>
              <div class="p-3.5 rounded-xl bg-brand-light border border-gray-200">
                <h3 class="text-sm font-bold text-brand-primary mb-1">Phụ tùng chính hãng</h3>
                <p class="text-xs text-gray-600 leading-relaxed">Dầu nhớt, lọc và linh kiện đạt tiêu chuẩn nhà sản xuất.</p>
              </div>
              <div class="p-3.5 rounded-xl bg-brand-light border border-gray-200">
                <h3 class="text-sm font-bold text-brand-primary mb-1">Cứu hộ nhanh 24/7</h3>
                <p class="text-xs text-gray-600 leading-relaxed">Sẵn sàng hỗ trợ kích bình, thay lốp, cẩu kéo mọi lúc.</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- [UX BUILDER: SECTION 3 - 5 DỊCH VỤ SỬA CHỮA CHÍNH] -->
    <section id="dich-vu" class="py-10 sm:py-14 bg-brand-light border-t border-gray-200">
      <div class="container-95">
        <div class="text-center mb-8">
          <h2 class="flatsome-title text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-primary uppercase">
            Dịch Vụ Sửa Chữa Ô Tô
          </h2>
          <p class="text-xs sm:text-sm text-gray-600 mt-3 max-w-2xl mx-auto">
            Cung cấp giải pháp bảo dưỡng và sửa chữa toàn diện cho mọi dòng xe tại 181 Lê Kim Lăng, Cẩm Lệ, Đà Nẵng.
          </p>
        </div>

        <!-- Lưới 5 dịch vụ chính: 1 cột mobile hoặc 2 cột gọn, 3 cột desktop -->
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 sm:gap-6">

          <!-- Dịch vụ 1 -->
          <article class="bg-white rounded-xl border border-gray-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
            <div class="aspect-[16/10] w-full overflow-hidden bg-gray-100">
              <img
                src="https://lh3.googleusercontent.com/d/1a3CRD0OD18IqYnifu1aszKoBytwDypd0=w900"
                alt="Bảo dưỡng định kỳ ô tô"
                class="w-full h-full object-cover hover:scale-105 transition duration-300"
                onerror="handleDriveImgError(this, '1a3CRD0OD18IqYnifu1aszKoBytwDypd0', 'Bao Duong Dinh Ky')"
              />
            </div>
            <div class="p-4 sm:p-5 flex-1 flex flex-col">
              <h3 class="text-base sm:text-lg font-bold text-brand-primary mb-2">Bảo dưỡng định kỳ</h3>
              <p class="text-xs sm:text-sm text-gray-600 leading-relaxed flex-1">
                Thay nhớt, lọc nhớt, lọc gió, bảo dưỡng theo cấp (5.000km, 10.000km, 40.000km...) giúp động cơ vận hành bền bỉ, tiết kiệm nhiên liệu.
              </p>
              <div class="mt-4 pt-3 border-t border-gray-100 flex items-center justify-between gap-2">
                <a href="#san-pham-goi" onclick="filterProductsByCategory('bao-duong')" class="text-xs sm:text-sm font-semibold text-brand-accent hover:underline">Xem gói dịch vụ →</a>
                <a href="#bao-gia-form" onclick="selectServiceInForm('Bảo dưỡng định kỳ')" class="px-3 py-1.5 bg-brand-primary hover:bg-brand-dark text-white text-xs font-semibold rounded-lg transition">Đặt lịch</a>
              </div>
            </div>
          </article>

          <!-- Dịch vụ 2 -->
          <article class="bg-white rounded-xl border border-gray-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
            <div class="aspect-[16/10] w-full overflow-hidden bg-gray-100">
              <img
                src="https://lh3.googleusercontent.com/d/1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX=w900"
                alt="Sửa chữa Động cơ – Hộp số ô tô"
                class="w-full h-full object-cover hover:scale-105 transition duration-300"
                onerror="handleDriveImgError(this, '1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX', 'Dong Co Hop So')"
              />
            </div>
            <div class="p-4 sm:p-5 flex-1 flex flex-col">
              <h3 class="text-base sm:text-lg font-bold text-brand-primary mb-2">Sửa chữa Động cơ – Hộp số</h3>
              <p class="text-xs sm:text-sm text-gray-600 leading-relaxed flex-1">
                Đại tu máy, sửa chữa hộp số tự động/số sàn, xử lý chảy nhớt, máy yếu, hao xăng và rung giật động cơ chuyên sâu.
              </p>
              <div class="mt-4 pt-3 border-t border-gray-100 flex items-center justify-between gap-2">
                <a href="#san-pham-goi" onclick="filterProductsByCategory('dong-co')" class="text-xs sm:text-sm font-semibold text-brand-accent hover:underline">Xem gói dịch vụ →</a>
                <a href="#bao-gia-form" onclick="selectServiceInForm('Sửa chữa Động cơ – Hộp số')" class="px-3 py-1.5 bg-brand-primary hover:bg-brand-dark text-white text-xs font-semibold rounded-lg transition">Đặt lịch</a>
              </div>
            </div>
          </article>

          <!-- Dịch vụ 3 -->
          <article class="bg-white rounded-xl border border-gray-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
            <div class="aspect-[16/10] w-full overflow-hidden bg-gray-100">
              <img
                src="https://lh3.googleusercontent.com/d/1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0=w900"
                alt="Sửa chữa Hệ thống Gầm – Lái – Phanh"
                class="w-full h-full object-cover hover:scale-105 transition duration-300"
                onerror="handleDriveImgError(this, '1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0', 'Gam Lai Phanh')"
              />
            </div>
            <div class="p-4 sm:p-5 flex-1 flex flex-col">
              <h3 class="text-base sm:text-lg font-bold text-brand-primary mb-2">Sửa chữa Hệ thống Gầm – Lái – Phanh</h3>
              <p class="text-xs sm:text-sm text-gray-600 leading-relaxed flex-1">
                Cân chỉnh thước lái, thay phuộc giảm xóc, bảo dưỡng hệ thống phanh (thắng), thay rô-tuyn, xử lý tiếng kêu gầm êm ái.
              </p>
              <div class="mt-4 pt-3 border-t border-gray-100 flex items-center justify-between gap-2">
                <a href="#san-pham-goi" onclick="filterProductsByCategory('gam-lai-phanh')" class="text-xs sm:text-sm font-semibold text-brand-accent hover:underline">Xem gói dịch vụ →</a>
                <a href="#bao-gia-form" onclick="selectServiceInForm('Sửa chữa Hệ thống Gầm – Lái – Phanh')" class="px-3 py-1.5 bg-brand-primary hover:bg-brand-dark text-white text-xs font-semibold rounded-lg transition">Đặt lịch</a>
              </div>
            </div>
          </article>

          <!-- Dịch vụ 4 -->
          <article class="bg-white rounded-xl border border-gray-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
            <div class="aspect-[16/10] w-full overflow-hidden bg-gray-100">
              <img
                src="https://lh3.googleusercontent.com/d/1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ=w900"
                alt="Điện – Điện lạnh ô tô"
                class="w-full h-full object-cover hover:scale-105 transition duration-300"
                onerror="handleDriveImgError(this, '1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ', 'Dien Dien Lanh')"
              />
            </div>
            <div class="p-4 sm:p-5 flex-1 flex flex-col">
              <h3 class="text-base sm:text-lg font-bold text-brand-primary mb-2">Điện – Điện lạnh ô tô</h3>
              <p class="text-xs sm:text-sm text-gray-600 leading-relaxed flex-1">
                Sửa chữa hệ thống điều hòa (bơm gas, vệ sinh dàn lạnh), chẩn đoán lỗi bằng máy đọc lỗi chuyên dụng, sửa hệ thống khởi động/máy phát.
              </p>
              <div class="mt-4 pt-3 border-t border-gray-100 flex items-center justify-between gap-2">
                <a href="#san-pham-goi" onclick="filterProductsByCategory('dien-lanh')" class="text-xs sm:text-sm font-semibold text-brand-accent hover:underline">Xem gói dịch vụ →</a>
                <a href="#bao-gia-form" onclick="selectServiceInForm('Điện – Điện lạnh ô tô')" class="px-3 py-1.5 bg-brand-primary hover:bg-brand-dark text-white text-xs font-semibold rounded-lg transition">Đặt lịch</a>
              </div>
            </div>
          </article>

          <!-- Dịch vụ 5 -->
          <article class="bg-white rounded-xl border border-gray-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
            <div class="aspect-[16/10] w-full overflow-hidden bg-gray-100">
              <img
                src="https://lh3.googleusercontent.com/d/1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514=w900"
                alt="Cứu hộ ô tô 24/7 Đà Nẵng"
                class="w-full h-full object-cover hover:scale-105 transition duration-300"
                onerror="handleDriveImgError(this, '1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514', 'Cuu Ho 24/7')"
              />
            </div>
            <div class="p-4 sm:p-5 flex-1 flex flex-col">
              <h3 class="text-base sm:text-lg font-bold text-brand-primary mb-2">Cứu hộ ô tô 24/7</h3>
              <p class="text-xs sm:text-sm text-gray-600 leading-relaxed flex-1">
                Kích bình ắc quy, thay lốp dự phòng, cẩu kéo xe gặp sự cố dọc đường nhanh chóng 24/7 khu vực Đà Nẵng và lân cận.
              </p>
              <div class="mt-4 pt-3 border-t border-gray-100 flex items-center justify-between gap-2">
                <a href="#san-pham-goi" onclick="filterProductsByCategory('cuu-ho')" class="text-xs sm:text-sm font-semibold text-brand-accent hover:underline">Xem gói cứu hộ →</a>
                <a href="#bao-gia-form" onclick="selectServiceInForm('Cứu hộ ô tô 24/7')" class="px-3 py-1.5 bg-brand-primary hover:bg-brand-dark text-white text-xs font-semibold rounded-lg transition">Yêu cầu ngay</a>
              </div>
            </div>
          </article>

          <!-- Hộp liên hệ tư vấn nhanh cân đối bố cục 6 ô trên màn hình máy tính -->
          <div class="bg-brand-primary text-white rounded-xl p-5 sm:p-6 flex flex-col justify-between shadow-sm">
            <div>
              <h3 class="text-lg sm:text-xl font-bold mb-2">Cần kiểm tra xe hoặc báo giá nhanh?</h3>
              <p class="text-xs sm:text-sm text-gray-200 leading-relaxed mb-4">
                Gửi thông tin dòng xe và tình trạng hiện tại, kỹ thuật viên Hoàng Khải An Auto sẽ kiểm tra và gửi báo giá chi tiết từng hạng mục hoàn toàn miễn phí.
              </p>
              <ul class="space-y-2 text-xs sm:text-sm text-gray-100 list-none p-0 m-0">
                <li>• 181 Lê Kim Lăng, Cẩm Lệ, Đà Nẵng</li>
                <li>• Hotline / Zalo: <strong>0935.315.316</strong></li>
                <li>• Phục vụ tất cả các dòng xe du lịch & bán tải</li>
              </ul>
            </div>
            <div class="mt-5 pt-4 border-t border-white/15 flex flex-wrap gap-2">
              <a href="#bao-gia-form" class="flex-1 text-center px-4 py-2.5 bg-brand-accent hover:bg-brand-accentHover text-white text-xs sm:text-sm font-semibold rounded-lg transition">
                Gửi yêu cầu báo giá
              </a>
            </div>
          </div>

        </div>
      </div>
    </section>

    <!-- [UX BUILDER: SECTION 4 - GÓI DỊCH VỤ & PHỤ TÙNG (CHIA 2 CỘT TRÊN ĐIỆN THOẠI, TÊN KHÔNG TRÀN/THIẾU CHỮ)] -->
    <section id="san-pham-goi" class="py-10 sm:py-14 bg-white border-t border-gray-200">
      <div class="container-95">
        <div class="text-center mb-6">
          <h2 class="flatsome-title text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-primary uppercase">
            Gói Dịch Vụ & Phụ Tùng Bảo Dưỡng
          </h2>
          <p class="text-xs sm:text-sm text-gray-600 mt-3">
            Chọn gói dịch vụ hoặc phụ tùng cần thiết để thêm vào giỏ dự toán và đặt lịch hẹn nhanh tại xưởng.
          </p>
        </div>

        <!-- Bộ lọc danh mục sản phẩm/gói (1 hàng trên máy tính, gọn trên mobile) -->
        <div id="product-filter-tabs" class="flex flex-wrap lg:flex-nowrap items-center justify-center gap-1.5 sm:gap-2 mb-6">
          <button type="button" data-cat="all" onclick="filterProductsByCategory('all')" class="prod-tab active px-3 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap border transition bg-brand-primary text-white border-brand-primary">
            Tất cả
          </button>
          <button type="button" data-cat="bao-duong" onclick="filterProductsByCategory('bao-duong')" class="prod-tab px-3 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap border transition bg-white text-gray-700 border-gray-300 hover:border-brand-primary">
            Bảo dưỡng định kỳ
          </button>
          <button type="button" data-cat="dong-co" onclick="filterProductsByCategory('dong-co')" class="prod-tab px-3 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap border transition bg-white text-gray-700 border-gray-300 hover:border-brand-primary">
            Động cơ – Hộp số
          </button>
          <button type="button" data-cat="gam-lai-phanh" onclick="filterProductsByCategory('gam-lai-phanh')" class="prod-tab px-3 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap border transition bg-white text-gray-700 border-gray-300 hover:border-brand-primary">
            Gầm – Lái – Phanh
          </button>
          <button type="button" data-cat="dien-lanh" onclick="filterProductsByCategory('dien-lanh')" class="prod-tab px-3 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap border transition bg-white text-gray-700 border-gray-300 hover:border-brand-primary">
            Điện – Điện lạnh
          </button>
          <button type="button" data-cat="cuu-ho" onclick="filterProductsByCategory('cuu-ho')" class="prod-tab px-3 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap border transition bg-white text-gray-700 border-gray-300 hover:border-brand-primary">
            Cứu hộ 24/7
          </button>
        </div>

        <!-- Thông báo kết quả tìm kiếm nếu đang lọc từ khóa -->
        <div id="search-status-bar" class="hidden mb-5 p-3 rounded-lg bg-brand-light border border-gray-200 flex items-center justify-between text-xs sm:text-sm">
          <span id="search-status-text" class="text-gray-700"></span>
          <button type="button" onclick="resetSearch()" class="text-brand-accent font-semibold hover:underline ml-3 whitespace-nowrap">Xem tất cả</button>
        </div>

        <!-- Lưới sản phẩm: CHÍNH XÁC 2 CỘT TRÊN ĐIỆN THOẠI (grid-cols-2), 4 CỘT TRÊN MÁY TÍNH -->
        <div id="products-grid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-5">
          <!-- Render động qua JS từ dữ liệu chuẩn dịch vụ & ảnh Google Drive -->
        </div>
      </div>
    </section>

    <!-- [UX BUILDER: SECTION 5 - BẢNG GIÁ THAM KHẢO] -->
    <section id="bang-gia" class="py-10 sm:py-14 bg-brand-light border-t border-gray-200">
      <div class="container-95">
        <div class="text-center mb-8">
          <h2 class="flatsome-title text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-primary uppercase">
            Bảng Giá Dịch Vụ Tham Khảo
          </h2>
          <p class="text-xs sm:text-sm text-gray-600 mt-3 max-w-2xl mx-auto">
            Giá dịch vụ có thể thay đổi nhẹ tùy dòng xe và loại dầu nhớt/phụ tùng khách hàng lựa chọn. Luôn báo giá rõ ràng trước khi làm.
          </p>
        </div>

        <div class="bg-white rounded-xl border border-gray-200 shadow-sm overflow-hidden">
          <div class="w-full overflow-x-auto">
            <table class="w-full text-left border-collapse">
              <thead>
                <tr class="bg-brand-primary text-white text-xs sm:text-sm">
                  <th class="py-3.5 px-3 sm:px-5 font-semibold">Hạng mục dịch vụ</th>
                  <th class="py-3.5 px-3 sm:px-5 font-semibold hidden md:table-cell">Nội dung thực hiện</th>
                  <th class="py-3.5 px-3 sm:px-5 font-semibold text-right whitespace-nowrap">Giá tham khảo</th>
                  <th class="py-3.5 px-3 sm:px-5 font-semibold text-center whitespace-nowrap">Đặt lịch</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-gray-200 text-xs sm:text-sm">
                <tr class="hover:bg-gray-50">
                  <td class="py-3.5 px-3 sm:px-5 font-semibold text-brand-primary">
                    Bảo dưỡng định kỳ cấp 5.000km
                    <p class="md:hidden text-[11px] font-normal text-gray-500 mt-0.5">Thay nhớt máy, vệ sinh lọc gió, kiểm tra gầm & phanh</p>
                  </td>
                  <td class="py-3.5 px-3 sm:px-5 text-gray-600 hidden md:table-cell">Thay nhớt động cơ, vệ sinh lọc gió động cơ/điều hòa, kiểm tra 19 hạng mục an toàn</td>
                  <td class="py-3.5 px-3 sm:px-5 text-right font-bold text-brand-accent whitespace-nowrap">Từ 650.000đ</td>
                  <td class="py-3.5 px-3 sm:px-5 text-center">
                    <a href="#bao-gia-form" onclick="selectServiceInForm('Bảo dưỡng định kỳ')" class="inline-block px-2.5 py-1.5 bg-brand-light hover:bg-brand-primary hover:text-white text-brand-primary font-semibold rounded-lg text-xs transition whitespace-nowrap">Chọn</a>
                  </td>
                </tr>
                <tr class="hover:bg-gray-50">
                  <td class="py-3.5 px-3 sm:px-5 font-semibold text-brand-primary">
                    Bảo dưỡng định kỳ cấp 10.000km – 40.000km
                    <p class="md:hidden text-[11px] font-normal text-gray-500 mt-0.5">Thay nhớt, lọc nhớt, lọc gió, dầu phanh, bugi theo cấp</p>
                  </td>
                  <td class="py-3.5 px-3 sm:px-5 text-gray-600 hidden md:table-cell">Thay nhớt, lọc nhớt, lọc gió động cơ, lọc gió điều hòa, kiểm tra & bảo dưỡng phanh 4 bánh</td>
                  <td class="py-3.5 px-3 sm:px-5 text-right font-bold text-brand-accent whitespace-nowrap">Từ 1.250.000đ</td>
                  <td class="py-3.5 px-3 sm:px-5 text-center">
                    <a href="#bao-gia-form" onclick="selectServiceInForm('Bảo dưỡng định kỳ')" class="inline-block px-2.5 py-1.5 bg-brand-light hover:bg-brand-primary hover:text-white text-brand-primary font-semibold rounded-lg text-xs transition whitespace-nowrap">Chọn</a>
                  </td>
                </tr>
                <tr class="hover:bg-gray-50">
                  <td class="py-3.5 px-3 sm:px-5 font-semibold text-brand-primary">
                    Bảo dưỡng hệ thống Gầm – Lái – Phanh
                    <p class="md:hidden text-[11px] font-normal text-gray-500 mt-0.5">Cân chỉnh thước lái, bảo dưỡng phanh, kiểm tra rô-tuyn, phuộc</p>
                  </td>
                  <td class="py-3.5 px-3 sm:px-5 text-gray-600 hidden md:table-cell">Vệ sinh bảo dưỡng thắng 4 bánh, cân chỉnh thước lái, kiểm tra phuộc giảm xóc & rô-tuyn</td>
                  <td class="py-3.5 px-3 sm:px-5 text-right font-bold text-brand-accent whitespace-nowrap">Từ 450.000đ</td>
                  <td class="py-3.5 px-3 sm:px-5 text-center">
                    <a href="#bao-gia-form" onclick="selectServiceInForm('Sửa chữa Hệ thống Gầm – Lái – Phanh')" class="inline-block px-2.5 py-1.5 bg-brand-light hover:bg-brand-primary hover:text-white text-brand-primary font-semibold rounded-lg text-xs transition whitespace-nowrap">Chọn</a>
                  </td>
                </tr>
                <tr class="hover:bg-gray-50">
                  <td class="py-3.5 px-3 sm:px-5 font-semibold text-brand-primary">
                    Vệ sinh dàn lạnh & Bơm gas điều hòa ô tô
                    <p class="md:hidden text-[11px] font-normal text-gray-500 mt-0.5">Vệ sinh dàn lạnh, thay lọc gió điều hòa, nạp gas chuẩn</p>
                  </td>
                  <td class="py-3.5 px-3 sm:px-5 text-gray-600 hidden md:table-cell">Kiểm tra áp suất gas, vệ sinh dàn lạnh nội soi/tháo taplo, khử mùi và bơm gas lạnh chính hãng</td>
                  <td class="py-3.5 px-3 sm:px-5 text-right font-bold text-brand-accent whitespace-nowrap">Từ 550.000đ</td>
                  <td class="py-3.5 px-3 sm:px-5 text-center">
                    <a href="#bao-gia-form" onclick="selectServiceInForm('Điện – Điện lạnh ô tô')" class="inline-block px-2.5 py-1.5 bg-brand-light hover:bg-brand-primary hover:text-white text-brand-primary font-semibold rounded-lg text-xs transition whitespace-nowrap">Chọn</a>
                  </td>
                </tr>
                <tr class="hover:bg-gray-50">
                  <td class="py-3.5 px-3 sm:px-5 font-semibold text-brand-primary">
                    Kiểm tra & Đại tu Động cơ – Hộp số
                    <p class="md:hidden text-[11px] font-normal text-gray-500 mt-0.5">Đọc lỗi máy chuyên dụng, xử lý chảy nhớt, máy yếu, đại tu</p>
                  </td>
                  <td class="py-3.5 px-3 sm:px-5 text-gray-600 hidden md:table-cell">Chẩn đoán lỗi bằng máy đọc lỗi chuyên dụng, xử lý rò rỉ nhớt, đại tu máy & hộp số tự động/số sàn</td>
                  <td class="py-3.5 px-3 sm:px-5 text-right font-bold text-brand-accent whitespace-nowrap">Báo giá thực tế</td>
                  <td class="py-3.5 px-3 sm:px-5 text-center">
                    <a href="#bao-gia-form" onclick="selectServiceInForm('Sửa chữa Động cơ – Hộp số')" class="inline-block px-2.5 py-1.5 bg-brand-light hover:bg-brand-primary hover:text-white text-brand-primary font-semibold rounded-lg text-xs transition whitespace-nowrap">Chọn</a>
                  </td>
                </tr>
                <tr class="hover:bg-gray-50">
                  <td class="py-3.5 px-3 sm:px-5 font-semibold text-brand-primary">
                    Cứu hộ ô tô 24/7 tại Đà Nẵng
                    <p class="md:hidden text-[11px] font-normal text-gray-500 mt-0.5">Kích bình ắc quy, thay lốp dự phòng, cẩu kéo xe sự cố</p>
                  </td>
                  <td class="py-3.5 px-3 sm:px-5 text-gray-600 hidden md:table-cell">Kích bình ắc quy tận nơi, thay lốp dự phòng, cẩu kéo xe gặp sự cố về xưởng 24/7</td>
                  <td class="py-3.5 px-3 sm:px-5 text-right font-bold text-brand-accent whitespace-nowrap">Từ 250.000đ</td>
                  <td class="py-3.5 px-3 sm:px-5 text-center">
                    <a href="#bao-gia-form" onclick="selectServiceInForm('Cứu hộ ô tô 24/7')" class="inline-block px-2.5 py-1.5 bg-brand-light hover:bg-brand-primary hover:text-white text-brand-primary font-semibold rounded-lg text-xs transition whitespace-nowrap">Chọn</a>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </div>
    </section>

    <!-- [UX BUILDER: SECTION 6 - HÌNH ẢNH THỰC TẾ TẠI GARA HOÀNG KHẢI AN (9 ẢNH THỰC TẾ)] -->
    <section id="hinh-anh-gara" class="py-10 sm:py-14 bg-white border-t border-gray-200">
      <div class="container-95">
        <div class="text-center mb-8">
          <h2 class="flatsome-title text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-primary uppercase">
            Hình Ảnh Thực Tế Tại Gara
          </h2>
          <p class="text-xs sm:text-sm text-gray-600 mt-3">
            Không gian xưởng dịch vụ và quá trình tiếp nhận, bảo dưỡng xe thực tế tại 181 Lê Kim Lăng, Cẩm Lệ, Đà Nẵng.
          </p>
        </div>

        <div id="gallery-grid" class="grid grid-cols-2 sm:grid-cols-3 gap-2.5 sm:gap-4">
          <!-- Render tự động 9 ảnh Google Drive thực tế tại gara -->
        </div>
      </div>
    </section>

    <!-- [UX BUILDER: SECTION 7 - DANH MỤC CÁC BÀI VIẾT & TIN TỨC TRANG CHỦ] -->
    <section id="tin-tuc" class="py-10 sm:py-14 bg-brand-light border-t border-gray-200">
      <div class="container-95">
        <div class="text-center mb-6">
          <h2 class="flatsome-title text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-primary uppercase">
            Tin Tức & Cẩm Nang Chăm Sóc Xe
          </h2>
          <p class="text-xs sm:text-sm text-gray-600 mt-3">
            Chia sẻ kinh nghiệm bảo dưỡng, nhận biết dấu hiệu hư hỏng và kiến thức sử dụng ô tô an toàn.
          </p>
        </div>

        <!-- Danh mục các bài viết ngay ngoài trang chủ -->
        <div class="flex flex-wrap lg:flex-nowrap items-center justify-center gap-1.5 sm:gap-2 mb-7">
          <button type="button" data-news-cat="all" onclick="filterNews('all')" class="news-tab px-3 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap border transition bg-brand-primary text-white border-brand-primary">
            Tất cả bài viết
          </button>
          <button type="button" data-news-cat="bao-duong" onclick="filterNews('bao-duong')" class="news-tab px-3 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap border transition bg-white text-gray-700 border-gray-300 hover:border-brand-primary">
            Kinh nghiệm bảo dưỡng
          </button>
          <button type="button" data-news-cat="ky-thuat" onclick="filterNews('ky-thuat')" class="news-tab px-3 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap border transition bg-white text-gray-700 border-gray-300 hover:border-brand-primary">
            Kỹ thuật sửa chữa
          </button>
          <button type="button" data-news-cat="an-toan" onclick="filterNews('an-toan')" class="news-tab px-3 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap border transition bg-white text-gray-700 border-gray-300 hover:border-brand-primary">
            An toàn vận hành
          </button>
        </div>

        <!-- Danh sách bài viết (3 ảnh thực tế người dùng cung cấp) -->
        <div id="news-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5">
          <!-- Render qua JS -->
        </div>
      </div>
    </section>

    <!-- [UX BUILDER: SECTION 8 - FORM YÊU CẦU VÀ BÁO GIÁ TRANG CHỦ] -->
    <section id="bao-gia-form" class="py-10 sm:py-14 bg-white border-t border-gray-200">
      <div class="container-95">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-8 items-start">

          <!-- Thông tin liên hệ bên trái -->
          <div class="lg:col-span-5 bg-brand-primary text-white rounded-xl p-6 sm:p-8 shadow-sm">
            <h2 class="text-xl sm:text-2xl font-extrabold mb-3">Yêu Cầu Tư Vấn & Báo Giá</h2>
            <p class="text-xs sm:text-sm text-gray-200 leading-relaxed mb-6">
              Để lại thông tin dòng xe và nhu cầu bảo dưỡng/sửa chữa, Hoàng Khải An Auto sẽ liên hệ tư vấn và gửi bảng dự toán chi tiết trong thời gian sớm nhất.
            </p>
            <div class="space-y-4 text-sm">
              <div class="flex items-start gap-3">
                <div class="w-9 h-9 rounded-lg bg-white/10 flex items-center justify-center shrink-0">
                  <svg class="w-4 h-4 text-amber-300" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
                    <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
                  </svg>
                </div>
                <div>
                  <p class="text-xs text-gray-300">Địa chỉ gara</p>
                  <p class="font-semibold">181 Lê Kim Lăng, Cẩm Lệ, Đà Nẵng</p>
                </div>
              </div>
              <div class="flex items-start gap-3">
                <div class="w-9 h-9 rounded-lg bg-white/10 flex items-center justify-center shrink-0">
                  <svg class="w-4 h-4 text-amber-300" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
                  </svg>
                </div>
                <div>
                  <p class="text-xs text-gray-300">Hotline & Cứu hộ 24/7</p>
                  <a href="tel:0935315316" class="font-bold text-base hover:underline">0935.315.316</a>
                </div>
              </div>
              <div class="flex items-start gap-3">
                <div class="w-9 h-9 rounded-lg bg-white/10 flex items-center justify-center shrink-0">
                  <svg class="w-4 h-4 text-amber-300" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
                  </svg>
                </div>
                <div>
                  <p class="text-xs text-gray-300">Thời gian làm việc</p>
                  <p class="font-semibold">Thứ 2 – Thứ 7: 07:30 – 17:30 (Cứu hộ 24/7)</p>
                </div>
              </div>
              <div class="flex items-start gap-3">
                <div class="w-9 h-9 rounded-lg bg-white/10 flex items-center justify-center shrink-0">
                  <svg class="w-4 h-4 text-amber-300" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M21 12a9 9 0 01-9 9m9-9a9 9 0 00-9-9m9 9H3m9 9a9 9 0 01-9-9m9 9c1.657 0 3-4.03 3-9s-1.343-9-3-9m0 18c-1.657 0-3-4.03-3-9s1.343-9 3-9" />
                  </svg>
                </div>
                <div>
                  <p class="text-xs text-gray-300">Website</p>
                  <p class="font-semibold">hoangkhaian.com</p>
                </div>
              </div>
            </div>
          </div>

          <!-- Form yêu cầu & báo giá bên phải -->
          <div class="lg:col-span-7 bg-brand-light rounded-xl p-5 sm:p-8 border border-gray-200">
            <h3 class="text-lg sm:text-xl font-bold text-brand-primary mb-4">Gửi Thông Tin Yêu Cầu Báo Giá</h3>
            <form id="quote-form" onsubmit="handleQuoteSubmit(event)" class="space-y-4">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label for="q-name" class="block text-xs font-semibold text-gray-700 mb-1.5">Họ và tên *</label>
                  <input id="q-name" type="text" required placeholder="Nhập họ tên của bạn" class="w-full px-3.5 py-2.5 text-sm bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary" />
                </div>
                <div>
                  <label for="q-phone" class="block text-xs font-semibold text-gray-700 mb-1.5">Số điện thoại / Zalo *</label>
                  <input id="q-phone" type="tel" required placeholder="Ví dụ: 0935.315.316" class="w-full px-3.5 py-2.5 text-sm bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary" />
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label for="q-car" class="block text-xs font-semibold text-gray-700 mb-1.5">Dòng xe / Đời xe</label>
                  <input id="q-car" type="text" placeholder="Ví dụ: Mazda 3 2021, Toyota Vios..." class="w-full px-3.5 py-2.5 text-sm bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary" />
                </div>
                <div>
                  <label for="q-service" class="block text-xs font-semibold text-gray-700 mb-1.5">Dịch vụ cần báo giá *</label>
                  <select id="q-service" required class="w-full px-3.5 py-2.5 text-sm bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary">
                    <option value="Bảo dưỡng định kỳ">Bảo dưỡng định kỳ</option>
                    <option value="Sửa chữa Động cơ – Hộp số">Sửa chữa Động cơ – Hộp số</option>
                    <option value="Sửa chữa Hệ thống Gầm – Lái – Phanh">Sửa chữa Hệ thống Gầm – Lái – Phanh</option>
                    <option value="Điện – Điện lạnh ô tô">Điện – Điện lạnh ô tô</option>
                    <option value="Cứu hộ ô tô 24/7">Cứu hộ ô tô 24/7</option>
                    <option value="Tư vấn dịch vụ khác">Tư vấn dịch vụ khác</option>
                  </select>
                </div>
              </div>

              <div>
                <label for="q-note" class="block text-xs font-semibold text-gray-700 mb-1.5">Mô tả tình trạng xe hoặc yêu cầu chi tiết</label>
                <textarea id="q-note" rows="3" placeholder="Ví dụ: Xe đến mốc bảo dưỡng 40.000km, điều hòa mát yếu, kêu gầm khi đi qua ổ gà..." class="w-full px-3.5 py-2.5 text-sm bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary"></textarea>
              </div>

              <div class="flex flex-wrap items-center justify-between gap-3 pt-1">
                <button type="submit" class="w-full sm:w-auto px-7 py-3 bg-brand-accent hover:bg-brand-accentHover text-white text-sm font-bold rounded-lg transition shadow-sm">
                  Gửi yêu cầu báo giá ngay
                </button>
                <span class="text-xs text-gray-500">Hoặc gọi trực tiếp: <a href="tel:0935315316" class="font-bold text-brand-primary">0935.315.316</a></span>
              </div>
            </form>
          </div>
        </div>
      </div>
    </section>

    <!-- [UX BUILDER: SECTION 9 - BẢN ĐỒ GOOGLE MAPS & FANPAGE FACEBOOK NGOÀI TRANG CHỦ] -->
    <section id="lien-he" class="py-10 sm:py-14 bg-brand-light border-t border-gray-200">
      <div class="container-95">
        <div class="text-center mb-8">
          <h2 class="flatsome-title text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-primary uppercase">
            Bản Đồ Gara & Kết Nối Fanpage
          </h2>
          <p class="text-xs sm:text-sm text-gray-600 mt-3">
            Tìm đường nhanh đến 181 Lê Kim Lăng, Cẩm Lệ, Đà Nẵng và theo dõi hoạt động thực tế mỗi ngày tại Fanpage Hoàng Khải An Auto.
          </p>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">

          <!-- Bản đồ Google Map ngoài trang chủ -->
          <div class="lg:col-span-7 bg-white rounded-xl border border-gray-200 shadow-sm overflow-hidden flex flex-col">
            <div class="p-4 border-b border-gray-200 flex items-center justify-between gap-2">
              <div>
                <h3 class="text-sm sm:text-base font-bold text-brand-primary">Bản đồ Google Maps – Hoàng Khải An Auto</h3>
                <p class="text-xs text-gray-500">181 Lê Kim Lăng, P. Hòa Thọ Đông, Q. Cẩm Lệ, TP. Đà Nẵng</p>
              </div>
              <a href="https://www.google.com/maps/search/?api=1&query=181+L%C3%AA+Kim+L%C4%83ng,+C%E1%BA%A9m+L%E1%BB%87,+%C4%90%C3%A0+N%E1%BA%B5ng" target="_blank" rel="noopener noreferrer" class="px-3 py-1.5 bg-brand-primary hover:bg-brand-dark text-white text-xs font-semibold rounded-lg whitespace-nowrap transition">
                Chỉ đường
              </a>
            </div>
            <div class="w-full h-[320px] sm:h-[380px] flex-1 bg-gray-100">
              <iframe
                title="Bản đồ Hoàng Khải An Auto - 181 Lê Kim Lăng, Cẩm Lệ, Đà Nẵng"
                src="https://maps.google.com/maps?q=181%20L%C3%AA%20Kim%20L%C4%83ng,%20C%E1%BA%A9m%20L%E1%BB%87,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                width="100%"
                height="100%"
                style="border:0;"
                allowfullscreen=""
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>
          </div>

          <!-- Fanpage Facebook ngoài trang chủ -->
          <div class="lg:col-span-5 bg-white rounded-xl border border-gray-200 shadow-sm overflow-hidden flex flex-col">
            <div class="p-4 border-b border-gray-200 flex items-center justify-between gap-2">
              <div>
                <h3 class="text-sm sm:text-base font-bold text-brand-primary">Fanpage Facebook Chính Thức</h3>
                <p class="text-xs text-gray-500">Garage Hoàng Khải An – Đà Nẵng</p>
              </div>
              <a href="https://www.facebook.com/Garagehoangkhaian/" target="_blank" rel="noopener noreferrer" class="px-3 py-1.5 bg-[#1877F2] hover:bg-[#1465D1] text-white text-xs font-semibold rounded-lg whitespace-nowrap transition">
                Xem Fanpage
              </a>
            </div>
            <div class="p-3 sm:p-4 flex-1 flex flex-col justify-between bg-gray-50">
              <!-- Facebook Page Plugin chính thức -->
              <div class="w-full overflow-hidden rounded-lg bg-white border border-gray-200 flex justify-center">
                <iframe
                  title="Fanpage Garage Hoàng Khải An"
                  src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2FGaragehoangkhaian%2F&tabs=timeline&width=480&height=310&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                  width="100%"
                  height="310"
                  style="border:none;overflow:hidden;max-width:100%;"
                  scrolling="no"
                  frameborder="0"
                  allowfullscreen="true"
                  allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
                ></iframe>
              </div>
              <!-- Khối liên kết dự phòng hiển thị đẹp kể cả khi trình duyệt chặn cookie bên thứ 3 -->
              <div class="mt-3 pt-3 border-t border-gray-200 flex items-center justify-between gap-2">
                <div class="flex items-center gap-2.5 min-w-0">
                  <img
                    src="https://lh3.googleusercontent.com/d/1lKLO24B5Ae4m-RnGsoGJBL75MhYNcwyf=w200"
                    alt="Logo Fanpage Hoàng Khải An"
                    class="w-9 h-9 rounded-full object-contain border border-gray-200 bg-white p-0.5 shrink-0"
                    onerror="handleDriveImgError(this, '1lKLO24B5Ae4m-RnGsoGJBL75MhYNcwyf', 'HKA')"
                  />
                  <div class="min-w-0">
                    <p class="text-xs font-bold text-gray-800 truncate">Garage Hoàng Khải An</p>
                    <p class="text-[11px] text-gray-500 truncate">fb.com/Garagehoangkhaian</p>
                  </div>
                </div>
                <a href="https://www.facebook.com/Garagehoangkhaian/" target="_blank" rel="noopener noreferrer" class="text-xs font-semibold text-[#1877F2] hover:underline whitespace-nowrap">
                  Nhắn tin →
                </a>
              </div>
            </div>
          </div>

        </div>
      </div>
    </section>

  </main>

  <!-- [UX BUILDER: FOOTER 4 CỘT CHUẨN FLATSOME] -->
  <footer class="bg-brand-dark text-gray-300 pt-10 pb-6 border-t border-white/10">
    <div class="container-95">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8 pb-8 border-b border-white/10">
        <!-- Cột 1 -->
        <div class="space-y-3">
          <div class="flex items-center gap-2.5">
            <img
              src="https://lh3.googleusercontent.com/d/1lKLO24B5Ae4m-RnGsoGJBL75MhYNcwyf=w300"
              alt="Logo Hoàng Khải An Auto"
              class="h-10 w-auto object-contain bg-white rounded p-1"
              onerror="handleDriveImgError(this, '1lKLO24B5Ae4m-RnGsoGJBL75MhYNcwyf', 'HKA')"
            />
            <div>
              <p class="font-bold text-white text-sm">HOÀNG KHẢI AN AUTO</p>
              <p class="text-[11px] text-gray-400">hoangkhaian.com</p>
            </div>
          </div>
          <p class="text-xs leading-relaxed text-gray-400">
            Công ty TNHH Ô tô Hoàng Khải An – Trung tâm bảo dưỡng định kỳ, sửa chữa máy gầm điện lạnh và cứu hộ ô tô 24/7 uy tín tại Cẩm Lệ, Đà Nẵng.
          </p>
          <p class="text-xs text-gray-300"><strong>Địa chỉ:</strong> 181 Lê Kim Lăng, Cẩm Lệ, Đà Nẵng</p>
          <p class="text-xs text-gray-300"><strong>Hotline:</strong> <a href="tel:0935315316" class="text-white font-semibold hover:underline">0935.315.316</a></p>
        </div>

        <!-- Cột 2 -->
        <div>
          <h4 class="text-white font-bold text-sm uppercase mb-3">Dịch vụ sửa chữa</h4>
          <ul class="space-y-2 text-xs list-none p-0 m-0">
            <li><a href="#dich-vu" onclick="filterProductsByCategory('bao-duong')" class="hover:text-white transition">Bảo dưỡng định kỳ ô tô</a></li>
            <li><a href="#dich-vu" onclick="filterProductsByCategory('dong-co')" class="hover:text-white transition">Sửa chữa Động cơ – Hộp số</a></li>
            <li><a href="#dich-vu" onclick="filterProductsByCategory('gam-lai-phanh')" class="hover:text-white transition">Sửa chữa Gầm – Lái – Phanh</a></li>
            <li><a href="#dich-vu" onclick="filterProductsByCategory('dien-lanh')" class="hover:text-white transition">Điện – Điện lạnh ô tô</a></li>
            <li><a href="#dich-vu" onclick="filterProductsByCategory('cuu-ho')" class="hover:text-white transition">Cứu hộ ô tô 24/7 Đà Nẵng</a></li>
          </ul>
        </div>

        <!-- Cột 3 -->
        <div>
          <h4 class="text-white font-bold text-sm uppercase mb-3">Danh mục trang web</h4>
          <ul class="space-y-2 text-xs list-none p-0 m-0">
            <li><a href="#trang-chu" class="hover:text-white transition">Trang chủ</a></li>
            <li><a href="#gioi-thieu" class="hover:text-white transition">Giới thiệu</a></li>
            <li><a href="#bang-gia" class="hover:text-white transition">Bảng giá tham khảo</a></li>
            <li><a href="#tin-tuc" class="hover:text-white transition">Tin tức & Cẩm nang</a></li>
            <li><a href="#lien-he" class="hover:text-white transition">Liên hệ & Bản đồ</a></li>
          </ul>
        </div>

        <!-- Cột 4 -->
        <div>
          <h4 class="text-white font-bold text-sm uppercase mb-3">Giờ mở cửa & Kết nối</h4>
          <p class="text-xs text-gray-400 mb-2">Thứ 2 – Thứ 7: 07:30 – 17:30</p>
          <p class="text-xs text-gray-400 mb-4">Cứu hộ khẩn cấp: Phục vụ 24/7</p>
          <div class="flex flex-wrap gap-2">
            <a href="https://zalo.me/0935315316" target="_blank" rel="noopener noreferrer" class="px-3 py-1.5 bg-[#0068FF] text-white text-xs font-semibold rounded-lg hover:opacity-90 transition">Zalo</a>
            <a href="https://www.facebook.com/Garagehoangkhaian/" target="_blank" rel="noopener noreferrer" class="px-3 py-1.5 bg-[#1877F2] text-white text-xs font-semibold rounded-lg hover:opacity-90 transition">Facebook</a>
            <a href="tel:0935315316" class="px-3 py-1.5 bg-brand-accent text-white text-xs font-semibold rounded-lg hover:opacity-90 transition">Gọi 0935.315.316</a>
          </div>
        </div>
      </div>

      <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-gray-400">
        <p>© 2026 Hoàng Khải An Auto (hoangkhaian.com). Bảo lưu mọi quyền.</p>
        <p>181 Lê Kim Lăng, Cẩm Lệ, Đà Nẵng • Hotline: 0935.315.316</p>
      </div>
    </div>
  </footer>

  <!-- CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE (TƯƠNG THÍCH MÁY TÍNH & ĐIỆN THOẠI) -->
  <div class="fixed bottom-4 right-3 sm:bottom-6 sm:right-5 z-40 flex flex-col items-end gap-2.5">
    <!-- Facebook -->
    <a href="https://www.facebook.com/Garagehoangkhaian/" target="_blank" rel="noopener noreferrer" aria-label="Facebook Hoàng Khải An Auto" class="group flex items-center gap-2">
      <span class="hidden sm:inline-block bg-white text-gray-800 text-xs font-semibold px-2.5 py-1.5 rounded-lg shadow-md border border-gray-200 opacity-0 group-hover:opacity-100 transition">
        Fanpage Facebook
      </span>
      <span class="w-11 h-11 sm:w-12 sm:h-12 rounded-full bg-[#1877F2] text-white shadow-lg flex items-center justify-center hover:scale-105 transition">
        <svg class="w-5 h-5 sm:w-6 sm:h-6 fill-current" viewBox="0 0 24 24">
          <path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/>
        </svg>
      </span>
    </a>

    <!-- Zalo -->
    <a href="https://zalo.me/0935315316" target="_blank" rel="noopener noreferrer" aria-label="Chat Zalo 0935.315.316" class="group flex items-center gap-2">
      <span class="hidden sm:inline-block bg-white text-gray-800 text-xs font-semibold px-2.5 py-1.5 rounded-lg shadow-md border border-gray-200 opacity-0 group-hover:opacity-100 transition">
        Chat Zalo ngay
      </span>
      <span class="w-11 h-11 sm:w-12 sm:h-12 rounded-full bg-[#0068FF] text-white shadow-lg flex items-center justify-center font-extrabold text-xs sm:text-sm tracking-tight hover:scale-105 transition">
        Zalo
      </span>
    </a>

    <!-- Hotline -->
    <a href="tel:0935315316" aria-label="Gọi Hotline 0935.315.316" class="group flex items-center gap-2">
      <span class="bg-brand-accent text-white text-[11px] sm:text-xs font-bold px-2.5 py-1.5 rounded-lg shadow-md whitespace-nowrap">
        0935.315.316
      </span>
      <span class="relative hotline-pulse w-11 h-11 sm:w-12 sm:h-12 rounded-full bg-brand-accent text-white shadow-lg flex items-center justify-center hover:scale-105 transition">
        <svg class="w-5 h-5 sm:w-6 sm:h-6" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
        </svg>
      </span>
    </a>
  </div>

  <!-- NGĂN KÉO GIỎ HÀNG DỰ TOÁN (CART DRAWER) -->
  <div id="cart-overlay" class="fixed inset-0 bg-black/50 z-50 hidden" onclick="closeCart()"></div>
  <aside id="cart-drawer" class="fixed top-0 right-0 bottom-0 w-80 sm:w-96 max-w-[92vw] bg-white z-50 transform translate-x-full transition-transform duration-200 shadow-2xl flex flex-col">
    <div class="p-4 border-b border-gray-200 bg-brand-primary text-white flex items-center justify-between">
      <h3 class="font-bold text-sm uppercase">Giỏ dự toán dịch vụ</h3>
      <button type="button" onclick="closeCart()" class="p-1.5 rounded-lg hover:bg-white/10">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </div>
    <div id="cart-items-container" class="flex-1 overflow-y-auto p-4 space-y-3">
      <!-- Render động -->
    </div>
    <div class="p-4 border-t border-gray-200 bg-brand-light space-y-3">
      <div class="flex items-center justify-between text-sm">
        <span class="font-medium text-gray-600">Tạm tính:</span>
        <span id="cart-total-price" class="font-extrabold text-brand-accent text-base">0đ</span>
      </div>
      <button type="button" onclick="checkoutFromCart()" class="w-full py-2.5 bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-sm rounded-lg transition">
        Gửi đơn đặt lịch / báo giá
      </button>
    </div>
  </aside>

  <!-- MODAL XEM ẢNH PHÓNG TO (LIGHTBOX) -->
  <div id="lightbox-modal" class="fixed inset-0 bg-black/85 z-50 hidden items-center justify-center p-4" onclick="closeLightbox()">
    <div class="relative max-w-4xl w-full flex flex-col items-center" onclick="event.stopPropagation()">
      <button type="button" onclick="closeLightbox()" class="self-end mb-2 px-3 py-1.5 rounded-lg bg-white/15 hover:bg-white/25 text-white text-xs font-semibold">
        Đóng ✕
      </button>
      <img id="lightbox-img" src="" alt="Ảnh phóng to" class="max-h-[80vh] w-auto max-w-full rounded-xl shadow-2xl object-contain bg-black" />
      <p id="lightbox-caption" class="text-white text-xs sm:text-sm mt-3 text-center"></p>
    </div>
  </div>

  <!-- MODAL ĐỌC BÀI VIẾT TIN TỨC -->
  <div id="article-modal" class="fixed inset-0 bg-black/60 z-50 hidden items-center justify-center p-3 sm:p-5" onclick="closeArticleModal()">
    <div class="bg-white rounded-xl max-w-2xl w-full max-h-[88vh] overflow-y-auto shadow-2xl" onclick="event.stopPropagation()">
      <div class="sticky top-0 bg-white border-b border-gray-200 px-5 py-3.5 flex items-center justify-between">
        <span id="article-modal-cat" class="text-xs font-bold uppercase text-brand-accent"></span>
        <button type="button" onclick="closeArticleModal()" class="p-1.5 rounded-lg hover:bg-gray-100 text-gray-600">✕</button>
      </div>
      <div class="p-5 space-y-4">
        <h3 id="article-modal-title" class="text-lg sm:text-xl font-extrabold text-brand-primary leading-snug"></h3>
        <img id="article-modal-img" src="" alt="" class="w-full aspect-[16/10] object-cover rounded-xl border border-gray-200" />
        <div id="article-modal-content" class="text-sm text-gray-700 leading-relaxed space-y-3"></div>
        <div class="pt-4 border-t border-gray-200 flex flex-wrap items-center justify-between gap-2">
          <span class="text-xs text-gray-500">Hoàng Khải An Auto • 181 Lê Kim Lăng, Cẩm Lệ, Đà Nẵng</span>
          <a href="#bao-gia-form" onclick="closeArticleModal()" class="px-4 py-2 bg-brand-primary text-white text-xs font-semibold rounded-lg">Đặt lịch kiểm tra xe</a>
        </div>
      </div>
    </div>
  </div>

  <!-- HỘP THÔNG BÁO (THAY THẾ HOÀN TOÀN ALERT) -->
  <div id="toast-box" class="fixed top-20 right-4 z-50 hidden max-w-xs sm:max-w-sm bg-brand-primary text-white px-4 py-3 rounded-xl shadow-xl border border-white/15 text-xs sm:text-sm font-medium"></div>

  <script>
    /* =========================================================================
       1. HÀM XỬ LÝ DỰ PHÒNG ẢNH GOOGLE DRIVE (ĐẢM BẢO HIỂN THỊ ỔN ĐỊNH)
       ========================================================================= */
    function handleDriveImgError(imgEl, fileId, fallbackText) {
      try {
        const step = parseInt(imgEl.dataset.fallbackStep || '0', 10);
        if (step === 0) {
          imgEl.dataset.fallbackStep = '1';
          imgEl.src = 'https://drive.google.com/thumbnail?id=' + fileId + '&sz=w1000';
        } else if (step === 1) {
          imgEl.dataset.fallbackStep = '2';
          imgEl.src = 'https://placehold.co/800x600/0D2B52/FFFFFF?text=' + encodeURIComponent(fallbackText || 'Hoang Khai An Auto');
        }
      } catch (err) {
        console.error('Lỗi tải ảnh dự phòng:', err);
      }
    }

    function driveUrl(id, width = 900) {
      return `https://lh3.googleusercontent.com/d/${id}=w${width}`;
    }

    /* =========================================================================
       2. DỮ LIỆU SẢN PHẨM / GÓI DỊCH VỤ CHUẨN GARA HOÀNG KHẢI AN
       ========================================================================= */
    const PRODUCTS = [
      {
        id: 'bd-5k',
        category: 'bao-duong',
        catLabel: 'Bảo dưỡng định kỳ',
        name: 'Gói bảo dưỡng định kỳ cấp 5.000km (Nhớt máy & kiểm tra 19 hạng mục)',
        price: 650000,
        priceText: '650.000đ',
        imgId: '1a3CRD0OD18IqYnifu1aszKoBytwDypd0'
      },
      {
        id: 'bd-10k',
        category: 'bao-duong',
        catLabel: 'Bảo dưỡng định kỳ',
        name: 'Gói bảo dưỡng cấp 10.000km – 40.000km (Nhớt, lọc nhớt, lọc gió)',
        price: 1250000,
        priceText: '1.250.000đ',
        imgId: '1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r'
      },
      {
        id: 'dc-daitu',
        category: 'dong-co',
        catLabel: 'Động cơ – Hộp số',
        name: 'Kiểm tra xử lý chảy nhớt, máy yếu, hao xăng & cân chỉnh động cơ',
        price: 850000,
        priceText: 'Từ 850.000đ',
        imgId: '1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX'
      },
      {
        id: 'dc-hopso',
        category: 'dong-co',
        catLabel: 'Động cơ – Hộp số',
        name: 'Thay dầu hộp số tự động / số sàn & bảo dưỡng hộp số chuyên sâu',
        price: 1450000,
        priceText: 'Từ 1.450.000đ',
        imgId: '1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY'
      },
      {
        id: 'glp-phanh',
        category: 'gam-lai-phanh',
        catLabel: 'Gầm – Lái – Phanh',
        name: 'Bảo dưỡng hệ thống phanh 4 bánh, vệ sinh má phanh & tra mỡ chốt',
        price: 450000,
        priceText: '450.000đ',
        imgId: '1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0'
      },
      {
        id: 'glp-thuoclai',
        category: 'gam-lai-phanh',
        catLabel: 'Gầm – Lái – Phanh',
        name: 'Cân chỉnh thước lái, kiểm tra thay phuộc giảm xóc & rô-tuyn gầm',
        price: 600000,
        priceText: 'Từ 600.000đ',
        imgId: '1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr'
      },
      {
        id: 'dl-dieuhoa',
        category: 'dien-lanh',
        catLabel: 'Điện – Điện lạnh',
        name: 'Vệ sinh dàn lạnh điều hòa ô tô, thay lọc gió & bơm gas chuẩn hãng',
        price: 550000,
        priceText: 'Từ 550.000đ',
        imgId: '1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ'
      },
      {
        id: 'ch-247',
        category: 'cuu-ho',
        catLabel: 'Cứu hộ 24/7',
        name: 'Gói cứu hộ ô tô 24/7: Kích bình ắc quy, thay lốp dự phòng, cẩu kéo xe',
        price: 250000,
        priceText: 'Từ 250.000đ',
        imgId: '1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514'
      }
    ];

    /* =========================================================================
       3. DỮ LIỆU 9 ẢNH THỰC TẾ TẠI GARA
       ========================================================================= */
    const GALLERY_IMAGES = [
      { id: '1jExzF72wBtUtRnMLuPbChR_xIO2amiqy', caption: 'Khu vực xưởng dịch vụ Hoàng Khải An Auto tại 181 Lê Kim Lăng' },
      { id: '1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu', caption: 'Tiếp nhận và bảo dưỡng nhiều dòng xe tại xưởng' },
      { id: '19FKSSFk_7mhto7FhTzZSajWCLP2X7oby', caption: 'Kiểm tra kỹ thuật định kỳ trên cầu nâng chuyên dụng' },
      { id: '1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB', caption: 'Đội ngũ kỹ thuật viên giàu kinh nghiệm thực chiến' },
      { id: '1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r', caption: 'Thay nhớt và bảo dưỡng khoang động cơ tỉ mỉ' },
      { id: '1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY', caption: 'Kiểm tra hệ thống động cơ và hộp số chuẩn quy trình' },
      { id: '1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr', caption: 'Bảo dưỡng gầm, thước lái và hệ thống giảm xóc' },
      { id: '1ao5xVECmAkAeT1EviHnuARrHJY5Kq3AN', caption: 'Kiểm tra hệ thống điện và điều hòa ô tô' },
      { id: '1ExYuc2uQhI-YWtkyaXWa3-fpebEUr42Z', caption: 'Hoàn thiện kiểm tra an toàn trước khi bàn giao xe cho khách' }
    ];

    /* =========================================================================
       4. DỮ LIỆU TIN TỨC & CẨM NANG Ô TÔ (3 ẢNH NGƯỜI DÙNG CUNG CẤP)
       ========================================================================= */
    const NEWS_ARTICLES = [
      {
        id: 'n1',
        category: 'bao-duong',
        catLabel: 'Kinh nghiệm bảo dưỡng',
        date: '20/11/2026',
        title: 'Các mốc bảo dưỡng định kỳ 5.000km – 10.000km – 40.000km chủ xe cần nhớ',
        excerpt: 'Tuân thủ đúng lịch thay dầu nhớt, lọc nhớt, lọc gió và kiểm tra phanh giúp xe luôn vận hành êm ái, giảm thiểu hư hỏng nặng.',
        imgId: '1Q-SrJKiINXm4dsXyn8XqGn3lCTm2h7O1',
        content: [
          'Bảo dưỡng định kỳ là yếu tố quan trọng nhất để duy trì tuổi thọ động cơ và đảm bảo an toàn khi lưu thông trên đường. Tại điều kiện khí hậu và giao thông Đà Nẵng, chủ xe nên tuân thủ các cấp bảo dưỡng tiêu chuẩn.',
          'Ở mốc 5.000km: Cần thay dầu nhớt động cơ, vệ sinh lọc gió động cơ và lọc gió điều hòa, kiểm tra mực nước làm mát, dầu phanh và áp suất lốp.',
          'Ở mốc 10.000km: Thay dầu nhớt, thay lọc nhớt chính hãng, đảo lốp và kiểm tra hệ thống phanh 4 bánh. Ở mốc 40.000km (cấp lớn): Cần thay lọc nhiên liệu, dầu hộp số, dầu phanh, bugi và vệ sinh họng ga, kim phun toàn diện.'
        ]
      },
      {
        id: 'n2',
        category: 'ky-thuat',
        catLabel: 'Kỹ thuật sửa chữa',
        date: '14/11/2026',
        title: 'Dấu hiệu hệ thống Gầm – Lái – Phanh xuống cấp và cách xử lý kịp thời',
        excerpt: 'Xe bị nhao lái, kêu lục cục khi qua gờ giảm tốc hoặc đạp phanh rung lắc là cảnh báo cần kiểm tra rô-tuyn, phuộc và má phanh ngay.',
        imgId: '1tGP-z_UF1Of5n-yrcZ8xQcMy8I0Dcii1',
        content: [
          'Hệ thống gầm, lái và phanh chịu tác động trực tiếp từ mặt đường mỗi ngày. Nếu phát hiện vô lăng lệch, xe bị kéo sang một bên hoặc có tiếng kêu bất thường dưới gầm khi đi qua ổ gà, bạn nên đưa xe vào xưởng kiểm tra sớm.',
          'Các hạng mục cần rà soát gồm: độ rơ của rô-tuyn lái/rô-tuyn trụ, tình trạng chảy dầu phuộc giảm xóc, độ dày má phanh và bề mặt đĩa phanh.',
          'Tại Hoàng Khải An Auto (181 Lê Kim Lăng), chúng tôi kiểm tra gầm hoàn toàn miễn phí và báo giá rõ ràng từng chi tiết cần thay thế.'
        ]
      },
      {
        id: 'n3',
        category: 'an-toan',
        catLabel: 'An toàn vận hành',
        date: '05/11/2026',
        title: 'Cách sử dụng điều hòa ô tô mát sâu, không có mùi hôi và tiết kiệm xăng',
        excerpt: 'Vệ sinh dàn lạnh định kỳ, thay lọc gió điều hòa và kiểm tra áp suất gas giúp không khí trong xe luôn trong lành, dễ chịu.',
        imgId: '1xGMnyh1VJU2aUqWkzhdEE8DQ5VtI4weI',
        content: [
          'Hệ thống điều hòa hoạt động kém mát, có mùi ẩm mốc hoặc kêu to khi bật A/C thường xuất phát từ dàn lạnh bám bụi bẩn, lọc gió quá hạn hoặc thiếu gas lạnh.',
          'Chủ xe nên tắt nút A/C trước khi tắt máy 1-2 phút nhưng vẫn giữ quạt gió để làm khô dàn lạnh, hạn chế nấm mốc phát triển. Ngoài ra, nên vệ sinh dàn lạnh và kiểm tra gas định kỳ mỗi 12 tháng.',
          'Nếu xe gặp sự cố điện lạnh, yếu bình hoặc cần cứu hộ 24/7 tại Đà Nẵng, hãy gọi ngay 0935.315.316 để được kỹ thuật viên hỗ trợ tận tâm.'
        ]
      }
    ];

    /* =========================================================================
       5. LOGIC SLIDER 2 BANNER TỰ TRƯỢT + HỖ TRỢ VUỐT TRÊN ĐIỆN THOẠI
       ========================================================================= */
    let currentSlide = 0;
    let sliderTimer = null;
    const slides = document.querySelectorAll('.hero-slide');
    const dots = document.querySelectorAll('.slider-dot');

    function showSlide(index) {
      currentSlide = (index + slides.length) % slides.length;
      slides.forEach((slide, i) => {
        if (i === currentSlide) {
          slide.classList.remove('opacity-0', 'z-0', 'pointer-events-none');
          slide.classList.add('opacity-100', 'z-10');
        } else {
          slide.classList.remove('opacity-100', 'z-10');
          slide.classList.add('opacity-0', 'z-0', 'pointer-events-none');
        }
      });
      dots.forEach((dot, i) => {
        if (i === currentSlide) {
          dot.className = 'slider-dot w-6 h-1.5 sm:w-8 sm:h-2 rounded-full bg-white transition-all';
        } else {
          dot.className = 'slider-dot w-2.5 h-1.5 sm:w-3 sm:h-2 rounded-full bg-white/50 transition-all';
        }
      });
    }

    function nextSlide() {
      showSlide(currentSlide + 1);
      restartSliderTimer();
    }

    function prevSlide() {
      showSlide(currentSlide - 1);
      restartSliderTimer();
    }

    function goToSlide(idx) {
      showSlide(idx);
      restartSliderTimer();
    }

    function restartSliderTimer() {
      if (sliderTimer) clearInterval(sliderTimer);
      sliderTimer = setInterval(() => showSlide(currentSlide + 1), 5000);
    }

    // Hỗ trợ vuốt cảm ứng trái/phải trên điện thoại cho banner
    let touchStartX = 0;
    const sliderEl = document.getElementById('hero-slider');
    if (sliderEl) {
      sliderEl.addEventListener('touchstart', (e) => {
        touchStartX = e.changedTouches[0].screenX;
      }, { passive: true });
      sliderEl.addEventListener('touchend', (e) => {
        const diff = e.changedTouches[0].screenX - touchStartX;
        if (Math.abs(diff) > 40) {
          if (diff < 0) nextSlide();
          else prevSlide();
        }
      }, { passive: true });
    }

    /* =========================================================================
       6. RENDER SẢN PHẨM / GÓI DỊCH VỤ (2 CỘT TRÊN MOBILE, KHÔNG CẮT TÊN)
       ========================================================================= */
    let activeProductCategory = 'all';
    let currentSearchQuery = '';

    function renderProducts() {
      const grid = document.getElementById('products-grid');
      if (!grid) return;

      const filtered = PRODUCTS.filter((item) => {
        const matchCat = activeProductCategory === 'all' || item.category === activeProductCategory;
        const q = currentSearchQuery.trim().toLowerCase();
        const matchSearch = !q || item.name.toLowerCase().includes(q) || item.catLabel.toLowerCase().includes(q);
        return matchCat && matchSearch;
      });

      const statusBar = document.getElementById('search-status-bar');
      const statusText = document.getElementById('search-status-text');
      if (currentSearchQuery.trim()) {
        statusBar.classList.remove('hidden');
        statusText.textContent = `Tìm thấy ${filtered.length} dịch vụ phù hợp cho từ khóa "${currentSearchQuery.trim()}"`;
      } else {
        statusBar.classList.add('hidden');
      }

      if (filtered.length === 0) {
        grid.innerHTML = `
          <div class="col-span-2 md:col-span-3 lg:col-span-4 text-center py-10 bg-brand-light rounded-xl border border-gray-200">
            <p class="text-sm text-gray-600 mb-3">Không tìm thấy dịch vụ phù hợp với từ khóa của bạn.</p>
            <button type="button" onclick="resetSearch()" class="px-4 py-2 bg-brand-primary text-white text-xs font-semibold rounded-lg">Xem tất cả dịch vụ</button>
          </div>
        `;
        return;
      }

      grid.innerHTML = filtered.map((item) => `
        <div class="bg-white rounded-xl border border-gray-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
          <div class="aspect-[4/3] w-full overflow-hidden bg-gray-100">
            <img
              src="${driveUrl(item.imgId, 700)}"
              alt="${item.name}"
              class="w-full h-full object-cover hover:scale-105 transition duration-300"
              onerror="handleDriveImgError(this, '${item.imgId}', '${item.catLabel}')"
            />
          </div>
          <div class="p-2.5 sm:p-4 flex-1 flex flex-col justify-between">
            <div>
              <p class="text-[11px] text-gray-500 font-medium mb-1">${item.catLabel}</p>
              <h3 class="text-xs sm:text-sm font-bold text-gray-800 leading-snug break-words mb-2">
                ${item.name}
              </h3>
            </div>
            <div class="pt-2 border-t border-gray-100 mt-auto space-y-2">
              <p class="text-xs sm:text-sm font-extrabold text-brand-accent">${item.priceText}</p>
              <button
                type="button"
                onclick="addToCart('${item.id}')"
                class="w-full py-2 px-2 bg-brand-primary hover:bg-brand-dark text-white text-[11px] sm:text-xs font-semibold rounded-lg transition"
              >
                Thêm vào giỏ
              </button>
            </div>
          </div>
        </div>
      `).join('');
    }

    function filterProductsByCategory(cat) {
      activeProductCategory = cat;
      document.querySelectorAll('.prod-tab').forEach((btn) => {
        if (btn.dataset.cat === cat) {
          btn.className = 'prod-tab active px-3 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap border transition bg-brand-primary text-white border-brand-primary';
        } else {
          btn.className = 'prod-tab px-3 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap border transition bg-white text-gray-700 border-gray-300 hover:border-brand-primary';
        }
      });
      renderProducts();
    }

    function handleSearchSubmit(e, inputId) {
      e.preventDefault();
      const inputEl = document.getElementById(inputId);
      currentSearchQuery = inputEl ? inputEl.value : '';
      activeProductCategory = 'all';
      filterProductsByCategory('all');
      const sec = document.getElementById('san-pham-goi');
      if (sec) sec.scrollIntoView({ behavior: 'smooth' });
    }

    function resetSearch() {
      currentSearchQuery = '';
      const dInput = document.getElementById('desktop-search-input');
      const mInput = document.getElementById('mobile-search-input');
      if (dInput) dInput.value = '';
      if (mInput) mInput.value = '';
      filterProductsByCategory('all');
    }

    /* =========================================================================
       7. RENDER 9 ẢNH THỰC TẾ TẠI GARA + LIGHTBOX
       ========================================================================= */
    function renderGallery() {
      const grid = document.getElementById('gallery-grid');
      if (!grid) return;
      grid.innerHTML = GALLERY_IMAGES.map((img, idx) => `
        <button
          type="button"
          onclick="openLightbox(${idx})"
          class="group relative aspect-[4/3] w-full rounded-xl overflow-hidden border border-gray-200 bg-gray-100 focus:outline-none"
        >
          <img
            src="${driveUrl(img.id, 800)}"
            alt="${img.caption}"
            loading="lazy"
            class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
            onerror="handleDriveImgError(this, '${img.id}', 'Gara Hoang Khai An')"
          />
        </button>
      `).join('');
    }

    function openLightbox(index) {
      const item = GALLERY_IMAGES[index];
      if (!item) return;
      const modal = document.getElementById('lightbox-modal');
      const img = document.getElementById('lightbox-img');
      const caption = document.getElementById('lightbox-caption');
      img.src = driveUrl(item.id, 1400);
      caption.textContent = item.caption;
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeLightbox() {
      const modal = document.getElementById('lightbox-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    /* =========================================================================
       8. RENDER TIN TỨC & DANH MỤC BÀI VIẾT TRANG CHỦ
       ========================================================================= */
    function renderNews(cat = 'all') {
      const grid = document.getElementById('news-grid');
      if (!grid) return;

      const list = cat === 'all' ? NEWS_ARTICLES : NEWS_ARTICLES.filter((a) => a.category === cat);
      grid.innerHTML = list.map((art) => `
        <article class="bg-white rounded-xl border border-gray-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
          <div class="aspect-[16/10] w-full overflow-hidden bg-gray-100 cursor-pointer" onclick="openArticleModal('${art.id}')">
            <img
              src="${driveUrl(art.imgId, 800)}"
              alt="${art.title}"
              class="w-full h-full object-cover hover:scale-105 transition duration-300"
              onerror="handleDriveImgError(this, '${art.imgId}', 'Tin Tuc O To')"
            />
          </div>
          <div class="p-4 sm:p-5 flex-1 flex flex-col">
            <div class="flex items-center justify-between text-[11px] text-gray-500 mb-2">
              <span class="font-semibold text-brand-accent">${art.catLabel}</span>
              <span>${art.date}</span>
            </div>
            <h3 onclick="openArticleModal('${art.id}')" class="text-sm sm:text-base font-bold text-brand-primary leading-snug mb-2 cursor-pointer hover:text-brand-accent transition">
              ${art.title}
            </h3>
            <p class="text-xs sm:text-sm text-gray-600 leading-relaxed flex-1 mb-4">
              ${art.excerpt}
            </p>
            <button type="button" onclick="openArticleModal('${art.id}')" class="self-start text-xs sm:text-sm font-semibold text-brand-primary hover:text-brand-accent transition">
              Đọc chi tiết →
            </button>
          </div>
        </article>
      `).join('');
    }

    function filterNews(cat) {
      document.querySelectorAll('.news-tab').forEach((btn) => {
        if (btn.dataset.newsCat === cat) {
          btn.className = 'news-tab px-3 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap border transition bg-brand-primary text-white border-brand-primary';
        } else {
          btn.className = 'news-tab px-3 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap border transition bg-white text-gray-700 border-gray-300 hover:border-brand-primary';
        }
      });
      renderNews(cat);
    }

    function openArticleModal(articleId) {
      const art = NEWS_ARTICLES.find((a) => a.id === articleId);
      if (!art) return;
      document.getElementById('article-modal-cat').textContent = art.catLabel + ' • ' + art.date;
      document.getElementById('article-modal-title').textContent = art.title;
      const imgEl = document.getElementById('article-modal-img');
      imgEl.src = driveUrl(art.imgId, 1000);
      imgEl.alt = art.title;
      document.getElementById('article-modal-content').innerHTML = art.content.map((p) => `<p>${p}</p>`).join('');
      const modal = document.getElementById('article-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeArticleModal() {
      const modal = document.getElementById('article-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    /* =========================================================================
       9. GIỎ HÀNG DỰ TOÁN DỊCH VỤ (CART)
       ========================================================================= */
    let cart = [];

    function formatVND(num) {
      return num.toLocaleString('vi-VN') + 'đ';
    }

    function addToCart(productId) {
      const prod = PRODUCTS.find((p) => p.id === productId);
      if (!prod) return;
      const existing = cart.find((c) => c.id === productId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...prod, qty: 1 });
      }
      updateCartUI();
      showToast(`Đã thêm "${prod.name}" vào giỏ dự toán.`);
    }

    function changeCartQty(productId, delta) {
      const idx = cart.findIndex((c) => c.id === productId);
      if (idx === -1) return;
      cart[idx].qty += delta;
      if (cart[idx].qty <= 0) cart.splice(idx, 1);
      updateCartUI();
    }

    function updateCartUI() {
      const badge = document.getElementById('cart-count-badge');
      const container = document.getElementById('cart-items-container');
      const totalEl = document.getElementById('cart-total-price');

      const totalQty = cart.reduce((sum, i) => sum + i.qty, 0);
      const totalPrice = cart.reduce((sum, i) => sum + i.price * i.qty, 0);

      badge.textContent = totalQty;
      totalEl.textContent = formatVND(totalPrice);

      if (cart.length === 0) {
        container.innerHTML = `
          <div class="text-center py-10 text-gray-500 text-xs sm:text-sm">
            Chưa có gói dịch vụ nào trong giỏ dự toán.<br/>
            Hãy chọn dịch vụ bạn quan tâm để ước tính chi phí.
          </div>
        `;
        return;
      }

      container.innerHTML = cart.map((item) => `
        <div class="flex gap-3 p-2.5 bg-brand-light rounded-xl border border-gray-200">
          <img
            src="${driveUrl(item.imgId, 200)}"
            alt="${item.name}"
            class="w-16 h-16 rounded-lg object-cover shrink-0 bg-white"
            onerror="handleDriveImgError(this, '${item.imgId}', 'DV')"
          />
          <div class="flex-1 min-w-0">
            <p class="text-xs font-bold text-gray-800 leading-snug break-words">${item.name}</p>
            <p class="text-xs font-bold text-brand-accent mt-1">${item.priceText}</p>
            <div class="flex items-center gap-2 mt-2">
              <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 rounded bg-white border border-gray-300 text-xs font-bold hover:bg-gray-100">-</button>
              <span class="text-xs font-semibold">${item.qty}</span>
              <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 rounded bg-white border border-gray-300 text-xs font-bold hover:bg-gray-100">+</button>
            </div>
          </div>
        </div>
      `).join('');
    }

    function openCart() {
      document.getElementById('cart-overlay').classList.remove('hidden');
      document.getElementById('cart-drawer').classList.remove('translate-x-full');
    }

    function closeCart() {
      document.getElementById('cart-overlay').classList.add('hidden');
      document.getElementById('cart-drawer').classList.add('translate-x-full');
    }

    function checkoutFromCart() {
      if (cart.length === 0) {
        showToast('Giỏ dự toán đang trống. Vui lòng chọn dịch vụ trước.');
        return;
      }
      const summary = cart.map((i) => `${i.name} (x${i.qty})`).join('; ');
      const noteEl = document.getElementById('q-note');
      if (noteEl) {
        noteEl.value = 'Yêu cầu báo giá các dịch vụ đã chọn: ' + summary;
      }
      closeCart();
      document.getElementById('bao-gia-form').scrollIntoView({ behavior: 'smooth' });
      showToast('Đã chuyển danh sách dịch vụ sang form báo giá bên dưới.');
    }

    /* =========================================================================
       10. FORM YÊU CẦU BÁO GIÁ, MENU MOBILE & THÔNG BÁO TOAST
       ========================================================================= */
    function selectServiceInForm(serviceName) {
      const sel = document.getElementById('q-service');
      if (sel) sel.value = serviceName;
    }

    function handleQuoteSubmit(e) {
      e.preventDefault();
      const name = document.getElementById('q-name').value.trim();
      const phone = document.getElementById('q-phone').value.trim();
      const service = document.getElementById('q-service').value;
      if (!name || !phone) {
        showToast('Vui lòng nhập đầy đủ họ tên và số điện thoại.');
        return;
      }
      e.target.reset();
      showToast(`Cảm ơn ${name}! Hoàng Khải An Auto đã nhận yêu cầu "${service}" và sẽ liên hệ số ${phone} trong ít phút.`);
    }

    let toastTimeout = null;
    function showToast(msg) {
      const box = document.getElementById('toast-box');
      if (!box) return;
      box.textContent = msg;
      box.classList.remove('hidden');
      if (toastTimeout) clearTimeout(toastTimeout);
      toastTimeout = setTimeout(() => {
        box.classList.add('hidden');
      }, 4000);
    }

    // Menu mobile & thanh tìm kiếm mobile
    function openMobileMenu() {
      document.getElementById('mobile-drawer-overlay').classList.remove('hidden');
      document.getElementById('mobile-drawer').classList.remove('-translate-x-full');
    }
    function closeMobileMenu() {
      document.getElementById('mobile-drawer-overlay').classList.add('hidden');
      document.getElementById('mobile-drawer').classList.add('-translate-x-full');
    }
    function toggleMobileSubmenu() {
      const sub = document.getElementById('mobile-submenu');
      const icon = document.getElementById('mobile-sub-icon');
      sub.classList.toggle('hidden');
      icon.classList.toggle('rotate-180');
    }

    document.getElementById('mobile-menu-btn').addEventListener('click', openMobileMenu);
    document.getElementById('open-cart-btn').addEventListener('click', openCart);
    document.getElementById('mobile-search-toggle').addEventListener('click', () => {
      document.getElementById('mobile-search-box').classList.toggle('hidden');
    });

    // Khởi tạo toàn bộ giao diện khi tải trang
    window.addEventListener('DOMContentLoaded', () => {
      renderProducts();
      renderGallery();
      renderNews('all');
      updateCartUI();
      showSlide(0);
      restartSliderTimer();
    });
  </script>
</body>
</html>
