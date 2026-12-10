<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>Thiên Phúc Auto - Nâng Cấp Nội Ngoại Thất &amp; Độ Xe Ô Tô Điện Bàn, Đà Nẵng</title>
  <meta name="description" content="Thiên Phúc Auto (thienphucauto.com) - Trung tâm nâng cấp nội ngoại thất ô tô uy tín tại 186 Phan Thúc Duyện, Điện Bàn, Đà Nẵng. Chuyên màn hình Android, Camera 360, độ loa, bọc ghế da, dán phim 3M, độ đèn Bi Laser chính hãng. Hotline: 0828.131.289." />

  <!-- Meta Open Graph & Thumbnail chia sẻ link là Logo Thiên Phúc Auto -->
  <meta property="og:type" content="website" />
  <meta property="og:site_name" content="Thiên Phúc Auto" />
  <meta property="og:url" content="https://thienphucauto.com/" />
  <meta property="og:title" content="Thiên Phúc Auto - Nâng Cấp Nội Ngoại Thất Ô Tô Điện Bàn, Đà Nẵng" />
  <meta property="og:description" content="Chuyên lắp đặt màn hình Android, Android Box, Camera 360, Độ loa, Bọc ghế da Nappa, Phim cách nhiệt 3M, Độ đèn chính hãng tại 186 Phan Thúc Duyện, Điện Bàn, Đà Nẵng." />
  <meta property="og:image" content="https://lh3.googleusercontent.com/d/1NUYyYt29UnGmZi7dRXigpwBGGGwg3VCs=w1200" />
  <meta property="og:image:width" content="1200" />
  <meta property="og:image:height" content="630" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="Thiên Phúc Auto - thienphucauto.com" />
  <meta name="twitter:description" content="Trung tâm nâng cấp nội ngoại thất ô tô chuyên nghiệp tại Điện Bàn, Đà Nẵng - 0828.131.289." />
  <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1NUYyYt29UnGmZi7dRXigpwBGGGwg3VCs=w1200" />
  <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1NUYyYt29UnGmZi7dRXigpwBGGGwg3VCs=w128" />

  <!-- Google Fonts: Inter -->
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
              red: '#C8102E',
              redDark: '#9E0B23',
              dark: '#141417',
              charcoal: '#1F2128',
              gold: '#D4A017',
              light: '#F7F8FA',
            }
          }
        }
      }
    }
  </script>

  <style>
    /* =====================================================================
       THIÊN PHÚC AUTO - CHUẨN GIAO DIỆN FLATSOME UX BUILDER
       Chống tràn viền tuyệt đối, chuẩn 98% chiều ngang trên máy tính
       ===================================================================== */
    *, *::before, *::after {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
      overflow-x: hidden;
      width: 100%;
      max-width: 100%;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: #F7F8FA;
      color: #1F2937;
      overflow-x: hidden;
      width: 100%;
      max-width: 100%;
      margin: 0;
      padding: 0;
      -webkit-font-smoothing: antialiased;
    }

    /* Khung Container chuẩn 98% màn hình máy tính, không tràn viền */
    .tp-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 10px;
      padding-right: 10px;
    }

    @media (min-width: 1024px) {
      .tp-container {
        width: 98%;
        max-width: 98%;
        padding-left: 12px;
        padding-right: 12px;
      }
    }

    /* =====================================================================
       BANNER TỶ LỆ CHUẨN:
       - Điện thoại: 300 x 250 px (tỷ lệ 6:5)
       - Máy tính: 1920 x 1000 px (tỷ lệ 1.92:1)
       ===================================================================== */
    .hero-banner-frame {
      position: relative;
      width: 100%;
      aspect-ratio: 300 / 250;
      overflow: hidden;
      background-color: #141417;
    }

    @media (min-width: 768px) {
      .hero-banner-frame {
        aspect-ratio: 1920 / 1000;
      }
    }

    .hero-slide {
      position: absolute;
      inset: 0;
      opacity: 0;
      visibility: hidden;
      transition: opacity 0.65s ease-in-out, visibility 0.65s ease-in-out;
      z-index: 1;
    }

    .hero-slide.active {
      opacity: 1;
      visibility: visible;
      z-index: 2;
    }

    /* =====================================================================
       MENU DESKTOP DROPDOWN CHUẨN FLATSOME (KHÔNG XUỐNG DÒNG TÊN DANH MỤC)
       ===================================================================== */
    .nav-item {
      position: relative;
    }

    .nav-dropdown {
      display: none;
      position: absolute;
      top: 100%;
      left: 0;
      min-width: 245px;
      background: #FFFFFF;
      border: 1px solid #E5E7EB;
      border-top: 2px solid #C8102E;
      box-shadow: 0 12px 28px rgba(0, 0, 0, 0.12);
      border-radius: 0 0 8px 8px;
      z-index: 60;
      padding: 6px 0;
    }

    .nav-item:hover > .nav-dropdown,
    .nav-item:focus-within > .nav-dropdown {
      display: block;
    }

    /* Đảm bảo dropdown các mục bên phải không tràn viền phải */
    .nav-item.dropdown-right > .nav-dropdown {
      left: auto;
      right: 0;
    }

    /* Thanh tiêu đề chuẩn Flatsome Section Title */
    .flatsome-title-wrap {
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 2px solid #E5E7EB;
      margin-bottom: 16px;
      gap: 10px;
      flex-wrap: wrap;
    }

    .flatsome-title-text {
      position: relative;
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding-bottom: 8px;
      margin-bottom: -2px;
      border-bottom: 2px solid #C8102E;
      color: #141417;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 0.01em;
    }

    /* Nhãn % giảm giá góc trên bên trái chuẩn Flatsome */
    .flatsome-sale-badge {
      position: absolute;
      top: 8px;
      left: 8px;
      z-index: 10;
      background-color: #C8102E;
      color: #FFFFFF;
      font-weight: 700;
      font-size: 11px;
      line-height: 1;
      padding: 5px 7px;
      border-radius: 4px;
      box-shadow: 0 2px 6px rgba(200, 16, 46, 0.35);
    }

    /* Thẻ sản phẩm chuẩn Flatsome */
    .product-card {
      background: #FFFFFF;
      border: 1px solid #EAECEF;
      border-radius: 8px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
    }

    .product-card:hover {
      transform: translateY(-2px);
      box-shadow: 0 10px 24px rgba(17, 24, 39, 0.08);
      border-color: #D1D5DB;
    }

    /* Hiệu ứng rung nhẹ cho nút Hotline nổi */
    @keyframes pulseRing {
      0% { transform: scale(1); opacity: 0.7; }
      100% { transform: scale(1.45); opacity: 0; }
    }
    .hotline-pulse::before {
      content: '';
      position: absolute;
      inset: 0;
      border-radius: 9999px;
      background-color: #C8102E;
      animation: pulseRing 1.8s infinite ease-out;
      z-index: -1;
    }

    /* Ẩn thanh cuộn ngang cho thanh filter mobile */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>
<body class="bg-[#F7F8FA] text-gray-800">

  <!-- =====================================================================
       [UX BUILDER: HEADER]
       Hàng 1: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng (KHÔNG có nút gọi ngay)
       Hàng 2: Thanh Danh mục sản phẩm & Điều hướng (1 hàng gọn gàng trên PC)
       ===================================================================== -->
  <header id="site-header" class="sticky top-0 z-50 bg-white shadow-sm border-b border-gray-200 w-full">

    <!-- HÀNG TRÊN: LOGO + TÌM KIẾM + GIỎ HÀNG -->
    <div class="tp-container py-2.5">
      <div class="flex items-center justify-between gap-2 sm:gap-4">

        <!-- Nút mở menu trên điện thoại + Logo gọn nhỏ -->
        <div class="flex items-center gap-2 shrink-0">
          <button
            id="mobile-menu-btn"
            type="button"
            aria-label="Mở danh mục"
            class="lg:hidden inline-flex items-center justify-center w-9 h-9 rounded-lg border border-gray-200 text-gray-800 hover:bg-gray-100 active:bg-gray-200 transition"
          >
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
            </svg>
          </button>

          <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group" title="Thiên Phúc Auto - thienphucauto.com">
            <img
              src="https://lh3.googleusercontent.com/d/1NUYyYt29UnGmZi7dRXigpwBGGGwg3VCs=w400"
              alt="Logo Thiên Phúc Auto"
              data-gdrive="1NUYyYt29UnGmZi7dRXigpwBGGGwg3VCs"
              onerror="handleDriveImgError(this, 'Thien Phuc Auto')"
              class="h-8 sm:h-10 w-auto max-w-[115px] sm:max-w-[140px] object-contain rounded"
            />
            <div class="hidden sm:flex flex-col leading-tight">
              <span class="text-sm font-extrabold tracking-tight text-[#141417] group-hover:text-[#C8102E] transition">THIÊN PHÚC AUTO</span>
              <span class="text-[10px] font-medium text-gray-500">thienphucauto.com</span>
            </div>
          </a>
        </div>

        <!-- Thanh tìm kiếm sản phẩm (ở giữa hàng trên) -->
        <div class="relative flex-1 max-w-2xl mx-1 sm:mx-3">
          <form id="header-search-form" class="flex items-center w-full bg-[#F3F4F6] border border-gray-300 focus-within:border-[#C8102E] focus-within:bg-white rounded-full overflow-hidden transition">
            <input
              id="search-input"
              type="text"
              autocomplete="off"
              placeholder="Tìm màn hình Android, camera 360, loa, phim 3M..."
              class="w-full bg-transparent px-3 sm:px-4 py-1.5 sm:py-2 text-xs sm:text-sm text-gray-800 placeholder-gray-400 focus:outline-none"
            />
            <button
              type="submit"
              aria-label="Tìm kiếm"
              class="bg-[#C8102E] hover:bg-[#9E0B23] text-white px-3 sm:px-4 py-1.5 sm:py-2 flex items-center justify-center shrink-0 transition"
            >
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.3" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 103.5 10.5a7.5 7.5 0 0013.15 6.15z" />
              </svg>
            </button>
          </form>

          <!-- Gợi ý kết quả tìm kiếm trực tiếp -->
          <div id="search-results-dropdown" class="hidden absolute left-0 right-0 top-full mt-1.5 bg-white border border-gray-200 rounded-xl shadow-xl z-50 max-h-80 overflow-y-auto divide-y divide-gray-100"></div>
        </div>

        <!-- Nút Giỏ hàng (hàng trên bên phải - KHÔNG để nút gọi ngay để tránh tràn viền) -->
        <div class="flex items-center shrink-0">
          <button
            id="open-cart-btn"
            type="button"
            class="relative inline-flex items-center gap-1.5 bg-[#141417] hover:bg-[#C8102E] text-white px-2.5 sm:px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold transition shrink-0"
          >
            <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z" />
            </svg>
            <span class="hidden sm:inline whitespace-nowrap">Giỏ hàng</span>
            <span id="cart-count-badge" class="inline-flex items-center justify-center min-w-[18px] h-[18px] px-1 text-[10px] font-bold bg-[#C8102E] text-white rounded-full border border-white/20">0</span>
          </button>
        </div>

      </div>
    </div>

    <!-- HÀNG DƯỚI: THANH DANH MỤC MÁY TÍNH (CHỮ NHỎ GỌN, VIẾT LIỀN KHÔNG XUỐNG DÒNG TÊN DANH MỤC) -->
    <nav aria-label="Danh mục chính" class="hidden lg:block bg-[#141417] text-white border-t border-white/10 w-full">
      <div class="tp-container">
        <ul class="flex flex-wrap items-center justify-center gap-x-0.5 xl:gap-x-1.5 py-0.5">

          <li class="nav-item">
            <a href="#trang-chu" class="inline-flex items-center px-2 xl:px-2.5 py-2.5 text-[11px] xl:text-[12px] font-semibold uppercase tracking-tight whitespace-nowrap hover:text-[#F5B041] transition">
              TRANG CHỦ
            </a>
          </li>

          <li class="nav-item">
            <a href="#gioi-thieu" class="inline-flex items-center px-2 xl:px-2.5 py-2.5 text-[11px] xl:text-[12px] font-semibold uppercase tracking-tight whitespace-nowrap hover:text-[#F5B041] transition">
              GIỚI THIỆU
            </a>
          </li>

          <li class="nav-item">
            <a href="#san-pham" class="inline-flex items-center gap-1 px-2 xl:px-2.5 py-2.5 text-[11px] xl:text-[12px] font-semibold uppercase tracking-tight whitespace-nowrap hover:text-[#F5B041] transition">
              SẢN PHẨM
              <svg class="w-3 h-3 opacity-75" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
            </a>
            <ul class="nav-dropdown text-gray-800">
              <li><a href="#cat-man-hinh" class="block px-4 py-2 text-xs font-medium hover:bg-red-50 hover:text-[#C8102E] transition">Màn hình &amp; Âm thanh</a></li>
              <li><a href="#cat-camera" class="block px-4 py-2 text-xs font-medium hover:bg-red-50 hover:text-[#C8102E] transition">Camera &amp; Thiết bị an toàn</a></li>
              <li><a href="#cat-noi-that" class="block px-4 py-2 text-xs font-medium hover:bg-red-50 hover:text-[#C8102E] transition">Nội thất &amp; Tiện nghi trong xe</a></li>
              <li><a href="#cat-do-den" class="block px-4 py-2 text-xs font-medium hover:bg-red-50 hover:text-[#C8102E] transition">Độ đèn &amp; Ngoại thất</a></li>
            </ul>
          </li>

          <li class="nav-item">
            <a href="#cat-man-hinh" class="inline-flex items-center gap-1 px-2 xl:px-2.5 py-2.5 text-[11px] xl:text-[12px] font-semibold tracking-tight whitespace-nowrap hover:text-[#F5B041] transition">
              Màn hình &amp; Âm thanh
              <svg class="w-3 h-3 opacity-75" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
            </a>
            <ul class="nav-dropdown text-gray-800">
              <li><a href="#cat-man-hinh" onclick="filterCategory('man-hinh','Màn hình Android ô tô')" class="block px-4 py-2 text-xs font-medium hover:bg-red-50 hover:text-[#C8102E]">Màn hình Android ô tô</a></li>
              <li><a href="#cat-man-hinh" onclick="filterCategory('man-hinh','Android Box ô tô')" class="block px-4 py-2 text-xs font-medium hover:bg-red-50 hover:text-[#C8102E]">Android Box ô tô</a></li>
              <li><a href="#cat-man-hinh" onclick="filterCategory('man-hinh','Độ loa & Âm thanh')" class="block px-4 py-2 text-xs font-medium hover:bg-red-50 hover:text-[#C8102E]">Độ loa &amp; Âm thanh</a></li>
            </ul>
          </li>

          <li class="nav-item">
            <a href="#cat-camera" class="inline-flex items-center gap-1 px-2 xl:px-2.5 py-2.5 text-[11px] xl:text-[12px] font-semibold tracking-tight whitespace-nowrap hover:text-[#F5B041] transition">
              Camera &amp; Thiết bị an toàn
              <svg class="w-3 h-3 opacity-75" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
            </a>
            <ul class="nav-dropdown text-gray-800">
              <li><a href="#cat-camera" onclick="filterCategory('camera','Camera hành trình')" class="block px-4 py-2 text-xs font-medium hover:bg-red-50 hover:text-[#C8102E]">Camera hành trình (Vietmap, 70mai...)</a></li>
              <li><a href="#cat-camera" onclick="filterCategory('camera','Camera 360 độ ô tô')" class="block px-4 py-2 text-xs font-medium hover:bg-red-50 hover:text-[#C8102E]">Camera 360 độ ô tô</a></li>
              <li><a href="#cat-camera" onclick="filterCategory('camera','Cảm biến áp suất lốp')" class="block px-4 py-2 text-xs font-medium hover:bg-red-50 hover:text-[#C8102E]">Cảm biến áp suất lốp (TPMS)</a></li>
              <li><a href="#cat-camera" onclick="filterCategory('camera','Cảm biến va chạm')" class="block px-4 py-2 text-xs font-medium hover:bg-red-50 hover:text-[#C8102E]">Cảm biến va chạm / Điểm mù</a></li>
            </ul>
          </li>

          <li class="nav-item">
            <a href="#cat-noi-that" class="inline-flex items-center gap-1 px-2 xl:px-2.5 py-2.5 text-[11px] xl:text-[12px] font-semibold tracking-tight whitespace-nowrap hover:text-[#F5B041] transition">
              Nội thất &amp; Tiện nghi trong xe
              <svg class="w-3 h-3 opacity-75" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
            </a>
            <ul class="nav-dropdown text-gray-800">
              <li><a href="#cat-noi-that" onclick="filterCategory('noi-that','Bọc ghế da ô tô')" class="block px-4 py-2 text-xs font-medium hover:bg-red-50 hover:text-[#C8102E]">Bọc ghế da ô tô</a></li>
              <li><a href="#cat-noi-that" onclick="filterCategory('noi-that','Thảm lót sàn')" class="block px-4 py-2 text-xs font-medium hover:bg-red-50 hover:text-[#C8102E]">Thảm lót sàn ô tô</a></li>
              <li><a href="#cat-noi-that" onclick="filterCategory('noi-that','Độ trần sao')" class="block px-4 py-2 text-xs font-medium hover:bg-red-50 hover:text-[#C8102E]">Độ trần sao / Bọc trần da lộn</a></li>
              <li><a href="#cat-noi-that" onclick="filterCategory('noi-that','Cửa hít tự động')" class="block px-4 py-2 text-xs font-medium hover:bg-red-50 hover:text-[#C8102E]">Cửa hít tự động / Cốp điện</a></li>
              <li><a href="#cat-noi-that" onclick="filterCategory('noi-that','Đề nổ từ xa Smartkey')" class="block px-4 py-2 text-xs font-medium hover:bg-red-50 hover:text-[#C8102E]">Đề nổ từ xa Smartkey</a></li>
            </ul>
          </li>

          <li class="nav-item dropdown-right">
            <a href="#cat-do-den" class="inline-flex items-center gap-1 px-2 xl:px-2.5 py-2.5 text-[11px] xl:text-[12px] font-semibold tracking-tight whitespace-nowrap hover:text-[#F5B041] transition">
              Độ đèn &amp; Ngoại thất
              <svg class="w-3 h-3 opacity-75" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
            </a>
            <ul class="nav-dropdown text-gray-800">
              <li><a href="#cat-do-den" onclick="filterCategory('do-den','Độ đèn tăng sáng')" class="block px-4 py-2 text-xs font-medium hover:bg-red-50 hover:text-[#C8102E]">Độ đèn tăng sáng (Bi Laser, Bi LED)</a></li>
              <li><a href="#cat-do-den" onclick="filterCategory('do-den','Đèn LED nội thất')" class="block px-4 py-2 text-xs font-medium hover:bg-red-50 hover:text-[#C8102E]">Đèn LED nội thất (Ambient Light)</a></li>
              <li><a href="#cat-do-den" onclick="filterCategory('do-den','Dán phim cách nhiệt')" class="block px-4 py-2 text-xs font-medium hover:bg-red-50 hover:text-[#C8102E]">Dán phim cách nhiệt (3M, Llumar...)</a></li>
              <li><a href="#cat-do-den" onclick="filterCategory('do-den','Phụ kiện trang trí')" class="block px-4 py-2 text-xs font-medium hover:bg-red-50 hover:text-[#C8102E]">Phụ kiện trang trí ngoại thất</a></li>
            </ul>
          </li>

          <li class="nav-item">
            <a href="#dich-vu" class="inline-flex items-center px-2 xl:px-2.5 py-2.5 text-[11px] xl:text-[12px] font-semibold tracking-tight whitespace-nowrap hover:text-[#F5B041] transition">
              Dịch vụ lắp đặt &amp; Độ xe
            </a>
          </li>

          <li class="nav-item">
            <a href="#tin-tuc" class="inline-flex items-center px-2 xl:px-2.5 py-2.5 text-[11px] xl:text-[12px] font-semibold tracking-tight whitespace-nowrap hover:text-[#F5B041] transition">
              Tin tức
            </a>
          </li>

          <li class="nav-item">
            <a href="#lien-he" class="inline-flex items-center px-2 xl:px-2.5 py-2.5 text-[11px] xl:text-[12px] font-semibold tracking-tight whitespace-nowrap hover:text-[#F5B041] transition">
              Liên hệ
            </a>
          </li>

        </ul>
      </div>
    </nav>

    <!-- THANH DANH MỤC NHANH TRÊN ĐIỆN THOẠI (VUỐT NGANG GỌN ĐẸP, KHÔNG TRÀN VIỀN) -->
    <div class="lg:hidden bg-[#141417] text-white border-t border-white/10">
      <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar px-2.5 py-2">
        <a href="#cat-man-hinh" class="shrink-0 whitespace-nowrap px-2.5 py-1 rounded-full bg-white/10 hover:bg-[#C8102E] text-[11px] font-medium transition">Màn hình &amp; Âm thanh</a>
        <a href="#cat-camera" class="shrink-0 whitespace-nowrap px-2.5 py-1 rounded-full bg-white/10 hover:bg-[#C8102E] text-[11px] font-medium transition">Camera &amp; An toàn</a>
        <a href="#cat-noi-that" class="shrink-0 whitespace-nowrap px-2.5 py-1 rounded-full bg-white/10 hover:bg-[#C8102E] text-[11px] font-medium transition">Nội thất &amp; Tiện nghi</a>
        <a href="#cat-do-den" class="shrink-0 whitespace-nowrap px-2.5 py-1 rounded-full bg-white/10 hover:bg-[#C8102E] text-[11px] font-medium transition">Độ đèn &amp; Ngoại thất</a>
        <a href="#dich-vu" class="shrink-0 whitespace-nowrap px-2.5 py-1 rounded-full bg-white/10 hover:bg-[#C8102E] text-[11px] font-medium transition">Dịch vụ lắp đặt</a>
        <a href="#tin-tuc" class="shrink-0 whitespace-nowrap px-2.5 py-1 rounded-full bg-white/10 hover:bg-[#C8102E] text-[11px] font-medium transition">Tin tức</a>
        <a href="#lien-he" class="shrink-0 whitespace-nowrap px-2.5 py-1 rounded-full bg-white/10 hover:bg-[#C8102E] text-[11px] font-medium transition">Liên hệ</a>
      </div>
    </div>
  </header>

  <!-- =====================================================================
       MOBILE DRAWER MENU (DANH MỤC ĐẦY ĐỦ TRÊN ĐIỆN THOẠI)
       ===================================================================== -->
  <div id="mobile-drawer-overlay" class="fixed inset-0 bg-black/60 z-[70] hidden transition-opacity"></div>
  <aside id="mobile-drawer" class="fixed top-0 left-0 bottom-0 w-[85%] max-w-[320px] bg-white z-[80] transform -translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
    <div class="flex items-center justify-between px-4 py-3 bg-[#141417] text-white">
      <div class="flex items-center gap-2">
        <img
          src="https://lh3.googleusercontent.com/d/1NUYyYt29UnGmZi7dRXigpwBGGGwg3VCs=w300"
          alt="Thiên Phúc Auto"
          data-gdrive="1NUYyYt29UnGmZi7dRXigpwBGGGwg3VCs"
          onerror="handleDriveImgError(this, 'Logo')"
          class="h-7 w-auto object-contain rounded"
        />
        <span class="font-bold text-xs uppercase tracking-wide">Danh mục sản phẩm</span>
      </div>
      <button id="close-mobile-drawer" type="button" aria-label="Đóng menu" class="p-1.5 rounded-lg hover:bg-white/10">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
      </button>
    </div>

    <div class="flex-1 overflow-y-auto divide-y divide-gray-100 text-sm">
      <a href="#trang-chu" class="mobile-nav-link block px-4 py-3 font-semibold text-gray-900 hover:bg-gray-50">TRANG CHỦ</a>
      <a href="#gioi-thieu" class="mobile-nav-link block px-4 py-3 font-semibold text-gray-900 hover:bg-gray-50">GIỚI THIỆU</a>

      <!-- Accordion 1: Màn hình & Âm thanh -->
      <div class="mobile-acc">
        <button type="button" class="mobile-acc-btn w-full flex items-center justify-between px-4 py-3 font-semibold text-gray-900 hover:bg-gray-50">
          <span>Màn hình &amp; Âm thanh</span>
          <svg class="w-4 h-4 text-gray-500 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
        </button>
        <div class="mobile-acc-panel hidden bg-gray-50 pl-6 pr-4 py-1.5 space-y-2 text-xs text-gray-700">
          <a href="#cat-man-hinh" onclick="filterCategory('man-hinh','Màn hình Android ô tô')" class="mobile-nav-link block py-1 hover:text-[#C8102E]">• Màn hình Android ô tô</a>
          <a href="#cat-man-hinh" onclick="filterCategory('man-hinh','Android Box ô tô')" class="mobile-nav-link block py-1 hover:text-[#C8102E]">• Android Box ô tô</a>
          <a href="#cat-man-hinh" onclick="filterCategory('man-hinh','Độ loa & Âm thanh')" class="mobile-nav-link block py-1 hover:text-[#C8102E]">• Độ loa &amp; Âm thanh</a>
        </div>
      </div>

      <!-- Accordion 2: Camera & Thiết bị an toàn -->
      <div class="mobile-acc">
        <button type="button" class="mobile-acc-btn w-full flex items-center justify-between px-4 py-3 font-semibold text-gray-900 hover:bg-gray-50">
          <span>Camera &amp; Thiết bị an toàn</span>
          <svg class="w-4 h-4 text-gray-500 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
        </button>
        <div class="mobile-acc-panel hidden bg-gray-50 pl-6 pr-4 py-1.5 space-y-2 text-xs text-gray-700">
          <a href="#cat-camera" onclick="filterCategory('camera','Camera hành trình')" class="mobile-nav-link block py-1 hover:text-[#C8102E]">• Camera hành trình (Vietmap, 70mai...)</a>
          <a href="#cat-camera" onclick="filterCategory('camera','Camera 360 độ ô tô')" class="mobile-nav-link block py-1 hover:text-[#C8102E]">• Camera 360 độ ô tô</a>
          <a href="#cat-camera" onclick="filterCategory('camera','Cảm biến áp suất lốp')" class="mobile-nav-link block py-1 hover:text-[#C8102E]">• Cảm biến áp suất lốp (TPMS)</a>
          <a href="#cat-camera" onclick="filterCategory('camera','Cảm biến va chạm')" class="mobile-nav-link block py-1 hover:text-[#C8102E]">• Cảm biến va chạm / Điểm mù</a>
        </div>
      </div>

      <!-- Accordion 3: Nội thất & Tiện nghi trong xe -->
      <div class="mobile-acc">
        <button type="button" class="mobile-acc-btn w-full flex items-center justify-between px-4 py-3 font-semibold text-gray-900 hover:bg-gray-50">
          <span>Nội thất &amp; Tiện nghi trong xe</span>
          <svg class="w-4 h-4 text-gray-500 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
        </button>
        <div class="mobile-acc-panel hidden bg-gray-50 pl-6 pr-4 py-1.5 space-y-2 text-xs text-gray-700">
          <a href="#cat-noi-that" onclick="filterCategory('noi-that','Bọc ghế da ô tô')" class="mobile-nav-link block py-1 hover:text-[#C8102E]">• Bọc ghế da ô tô</a>
          <a href="#cat-noi-that" onclick="filterCategory('noi-that','Thảm lót sàn')" class="mobile-nav-link block py-1 hover:text-[#C8102E]">• Thảm lót sàn ô tô</a>
          <a href="#cat-noi-that" onclick="filterCategory('noi-that','Độ trần sao')" class="mobile-nav-link block py-1 hover:text-[#C8102E]">• Độ trần sao / Bọc trần da lộn</a>
          <a href="#cat-noi-that" onclick="filterCategory('noi-that','Cửa hít tự động')" class="mobile-nav-link block py-1 hover:text-[#C8102E]">• Cửa hít tự động / Cốp điện</a>
          <a href="#cat-noi-that" onclick="filterCategory('noi-that','Đề nổ từ xa Smartkey')" class="mobile-nav-link block py-1 hover:text-[#C8102E]">• Đề nổ từ xa Smartkey</a>
        </div>
      </div>

      <!-- Accordion 4: Độ đèn & Ngoại thất -->
      <div class="mobile-acc">
        <button type="button" class="mobile-acc-btn w-full flex items-center justify-between px-4 py-3 font-semibold text-gray-900 hover:bg-gray-50">
          <span>Độ đèn &amp; Ngoại thất</span>
          <svg class="w-4 h-4 text-gray-500 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
        </button>
        <div class="mobile-acc-panel hidden bg-gray-50 pl-6 pr-4 py-1.5 space-y-2 text-xs text-gray-700">
          <a href="#cat-do-den" onclick="filterCategory('do-den','Độ đèn tăng sáng')" class="mobile-nav-link block py-1 hover:text-[#C8102E]">• Độ đèn tăng sáng (Bi Laser, Bi LED)</a>
          <a href="#cat-do-den" onclick="filterCategory('do-den','Đèn LED nội thất')" class="mobile-nav-link block py-1 hover:text-[#C8102E]">• Đèn LED nội thất (Ambient Light)</a>
          <a href="#cat-do-den" onclick="filterCategory('do-den','Dán phim cách nhiệt')" class="mobile-nav-link block py-1 hover:bg-red-50 hover:text-[#C8102E]">• Dán phim cách nhiệt 3M</a>
          <a href="#cat-do-den" onclick="filterCategory('do-den','Phụ kiện trang trí')" class="mobile-nav-link block py-1 hover:text-[#C8102E]">• Phụ kiện trang trí ngoại thất</a>
        </div>
      </div>

      <a href="#dich-vu" class="mobile-nav-link block px-4 py-3 font-semibold text-gray-900 hover:bg-gray-50">Dịch vụ lắp đặt &amp; Độ xe</a>
      <a href="#tin-tuc" class="mobile-nav-link block px-4 py-3 font-semibold text-gray-900 hover:bg-gray-50">Tin tức</a>
      <a href="#lien-he" class="mobile-nav-link block px-4 py-3 font-semibold text-gray-900 hover:bg-gray-50">Liên hệ &amp; Báo giá</a>
    </div>

    <div class="p-4 bg-gray-50 border-t border-gray-200 text-xs text-gray-600 space-y-1">
      <p class="font-bold text-gray-900">THIÊN PHÚC AUTO</p>
      <p>186 Phan Thúc Duyện, Điện Bàn, Đà Nẵng</p>
      <p class="font-semibold text-[#C8102E]">Hotline / Zalo: 0828.131.289</p>
    </div>
  </aside>

  <!-- =====================================================================
       [UX BUILDER: UX SLIDER - 2 BANNER CHUYÊN NGHIỆP TỰ TRƯỢT 3 GIÂY]
       Tỷ lệ máy tính: 1920 x 1000 px | Tỷ lệ điện thoại: 300 x 250 px
       Chữ và hình ảnh nằm hoàn toàn bên trong, cách xa viền, không mất chữ
       ===================================================================== -->
  <main id="trang-chu" class="w-full">
    <section aria-label="Banner khuyến mãi Thiên Phúc Auto" class="tp-container pt-2 sm:pt-3 pb-4">
      <div id="hero-slider" class="hero-banner-frame rounded-xl shadow-md select-none">

        <!-- SLIDE 1: TRUNG TÂM NÂNG CẤP NỘI NGOẠI THẤT Ô TÔ CHÍNH HÃNG -->
        <div class="hero-slide active">
          <img
            src="https://lh3.googleusercontent.com/d/1AQ3z62u0eAuSIJrF6lDnBRwcE1NjROtK=w1920"
            alt="Trung tâm chăm sóc và nâng cấp ô tô Thiên Phúc Auto"
            data-gdrive="1AQ3z62u0eAuSIJrF6lDnBRwcE1NjROtK"
            onerror="handleDriveImgError(this, 'Thien Phuc Auto Center')"
            class="w-full h-full object-cover object-center"
          />
          <!-- Lớp phủ gradient tối để chữ luôn sắc nét và dễ đọc -->
          <div class="absolute inset-0 bg-gradient-to-r from-[#0D0E12]/90 via-[#0D0E12]/72 to-[#0D0E12]/35"></div>

          <!-- Nội dung nằm trọn trong khung an toàn, cách xa 4 viền trên cả điện thoại và máy tính -->
          <div class="absolute inset-0 flex items-center">
            <div class="w-full h-full flex flex-col justify-center px-6 py-5 sm:px-14 sm:py-10 lg:px-24 lg:py-16 max-w-4xl">
              <p class="text-[10px] sm:text-xs lg:text-sm font-bold uppercase tracking-widest text-[#F5B041] mb-1.5 sm:mb-3">
                THIÊN PHÚC AUTO • ĐIỆN BÀN, ĐÀ NẴNG
              </p>
              <h1 class="text-[17px] sm:text-3xl lg:text-5xl font-extrabold text-white leading-tight mb-2 sm:mb-4">
                NÂNG CẤP NỘI &amp; NGOẠI THẤT Ô TÔ CHÍNH HÃNG
              </h1>
              <p class="text-[11px] sm:text-sm lg:text-lg text-gray-200 leading-relaxed mb-3 sm:mb-6 max-w-2xl">
                Chuyên Màn hình Android, Camera 360, Độ loa, Bọc ghế da Nappa, Độ đèn Bi Laser &amp; Phim cách nhiệt 3M. Lắp đặt cắm giắc zin 100%, bảo hành điện tử.
              </p>
              <div class="flex flex-wrap items-center gap-2 sm:gap-3">
                <a href="#san-pham" class="inline-flex items-center justify-center bg-[#C8102E] hover:bg-[#9E0B23] text-white font-bold text-[11px] sm:text-sm lg:text-base px-3.5 sm:px-6 py-2 sm:py-3 rounded-lg shadow transition">
                  Xem sản phẩm
                </a>
                <a href="#bao-gia" class="inline-flex items-center justify-center bg-white/15 hover:bg-white/25 backdrop-blur-sm border border-white/40 text-white font-semibold text-[11px] sm:text-sm lg:text-base px-3.5 sm:px-6 py-2 sm:py-3 rounded-lg transition">
                  Nhận báo giá
                </a>
              </div>
            </div>
          </div>
        </div>

        <!-- SLIDE 2: ƯU ĐÃI LẮP ĐẶT COMBO CÔNG NGHỆ & ĐỘ ĐÈN TĂNG SÁNG -->
        <div class="hero-slide">
          <img
            src="https://lh3.googleusercontent.com/d/1WquHTL7DgcQTBlADUmZiGPuA9vpplzBT=w1920"
            alt="Xưởng dịch vụ lắp đặt đồ chơi ô tô Thiên Phúc Auto"
            data-gdrive="1WquHTL7DgcQTBlADUmZiGPuA9vpplzBT"
            onerror="handleDriveImgError(this, 'Thien Phuc Auto Workshop')"
            class="w-full h-full object-cover object-center"
          />
          <div class="absolute inset-0 bg-gradient-to-r from-[#141417]/92 via-[#141417]/75 to-[#C8102E]/35"></div>

          <div class="absolute inset-0 flex items-center">
            <div class="w-full h-full flex flex-col justify-center px-6 py-5 sm:px-14 sm:py-10 lg:px-24 lg:py-16 max-w-4xl">
              <p class="text-[10px] sm:text-xs lg:text-sm font-bold uppercase tracking-widest text-[#F5B041] mb-1.5 sm:mb-3">
                CAM KẾT 100% CHÍNH HÃNG • NÓI KHÔNG VỚI HÀNG NHÁI
              </p>
              <h2 class="text-[17px] sm:text-3xl lg:text-5xl font-extrabold text-white leading-tight mb-2 sm:mb-4">
                ƯU ĐÃI LẮP ĐẶT MÀN HÌNH, CAMERA &amp; ĐỘ ĐÈN ĐẾN 34%
              </h2>
              <p class="text-[11px] sm:text-sm lg:text-lg text-gray-200 leading-relaxed mb-3 sm:mb-6 max-w-2xl">
                Đội ngũ kỹ thuật viên tay nghề cao tại 186 Phan Thúc Duyện. Miễn phí công lắp đặt hoàn thiện, căn chỉnh chuẩn xác theo từng dòng xe.
              </p>
              <div class="flex flex-wrap items-center gap-2 sm:gap-3">
                <a href="#cat-man-hinh" class="inline-flex items-center justify-center bg-[#C8102E] hover:bg-[#9E0B23] text-white font-bold text-[11px] sm:text-sm lg:text-base px-3.5 sm:px-6 py-2 sm:py-3 rounded-lg shadow transition">
                  Khám phá ưu đãi
                </a>
                <a href="#hinh-anh-thuc-te" class="inline-flex items-center justify-center bg-white/15 hover:bg-white/25 backdrop-blur-sm border border-white/40 text-white font-semibold text-[11px] sm:text-sm lg:text-base px-3.5 sm:px-6 py-2 sm:py-3 rounded-lg transition">
                  Ảnh xe thực tế
                </a>
              </div>
            </div>
          </div>
        </div>

        <!-- Nút điều hướng Slide (nhỏ gọn, nằm sát mép ngoài vùng chữ) -->
        <button id="slider-prev" type="button" aria-label="Slide trước" class="hidden sm:flex absolute left-3 top-1/2 -translate-y-1/2 z-20 w-9 h-9 rounded-full bg-black/45 hover:bg-[#C8102E] text-white items-center justify-center transition">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"/></svg>
        </button>
        <button id="slider-next" type="button" aria-label="Slide tiếp theo" class="hidden sm:flex absolute right-3 top-1/2 -translate-y-1/2 z-20 w-9 h-9 rounded-full bg-black/45 hover:bg-[#C8102E] text-white items-center justify-center transition">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/></svg>
        </button>

        <!-- Chấm chỉ báo Slide -->
        <div class="absolute bottom-2.5 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
          <button type="button" class="slider-dot w-6 h-1.5 rounded-full bg-[#C8102E] transition-all" data-slide="0" aria-label="Banner 1"></button>
          <button type="button" class="slider-dot w-2.5 h-1.5 rounded-full bg-white/60 hover:bg-white transition-all" data-slide="1" aria-label="Banner 2"></button>
        </div>

      </div>
    </section>

    <!-- =====================================================================
         [UX BUILDER: ROW 4 COL - CAM KẾT DỊCH VỤ GỌN SẠCH]
         ===================================================================== -->
    <section class="tp-container pb-6">
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-2.5 sm:gap-4">
        <div class="bg-white rounded-lg border border-gray-200 p-3 sm:p-4 flex items-center gap-2.5 sm:gap-3">
          <div class="w-9 h-9 sm:w-10 sm:h-10 rounded-lg bg-red-50 text-[#C8102E] flex items-center justify-center shrink-0">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/></svg>
          </div>
          <div class="min-w-0">
            <h3 class="text-xs sm:text-sm font-bold text-gray-900 leading-tight">100% Chính Hãng</h3>
            <p class="text-[11px] text-gray-500 mt-0.5 leading-snug">Nói không với hàng nhái</p>
          </div>
        </div>

        <div class="bg-white rounded-lg border border-gray-200 p-3 sm:p-4 flex items-center gap-2.5 sm:gap-3">
          <div class="w-9 h-9 sm:w-10 sm:h-10 rounded-lg bg-red-50 text-[#C8102E] flex items-center justify-center shrink-0">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M13 10V3L4 14h7v7l9-11h-7z"/></svg>
          </div>
          <div class="min-w-0">
            <h3 class="text-xs sm:text-sm font-bold text-gray-900 leading-tight">Cắm Giắc Zin 100%</h3>
            <p class="text-[11px] text-gray-500 mt-0.5 leading-snug">An toàn hệ thống điện xe</p>
          </div>
        </div>

        <div class="bg-white rounded-lg border border-gray-200 p-3 sm:p-4 flex items-center gap-2.5 sm:gap-3">
          <div class="w-9 h-9 sm:w-10 sm:h-10 rounded-lg bg-red-50 text-[#C8102E] flex items-center justify-center shrink-0">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"/><path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/></svg>
          </div>
          <div class="min-w-0">
            <h3 class="text-xs sm:text-sm font-bold text-gray-900 leading-tight">Kỹ Thuật Tay Nghề Cao</h3>
            <p class="text-[11px] text-gray-500 mt-0.5 leading-snug">Lắp đặt tỉ mỉ, thẩm mỹ</p>
          </div>
        </div>

        <div class="bg-white rounded-lg border border-gray-200 p-3 sm:p-4 flex items-center gap-2.5 sm:gap-3">
          <div class="w-9 h-9 sm:w-10 sm:h-10 rounded-lg bg-red-50 text-[#C8102E] flex items-center justify-center shrink-0">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
          </div>
          <div class="min-w-0">
            <h3 class="text-xs sm:text-sm font-bold text-gray-900 leading-tight">Bảo Hành Điện Tử</h3>
            <p class="text-[11px] text-gray-500 mt-0.5 leading-snug">Hậu mãi tận tâm dài lâu</p>
          </div>
        </div>
      </div>
    </section>

    <!-- =====================================================================
         [UX BUILDER: SECTION SẢN PHẨM - CHIA THEO 4 NHÓM DANH MỤC CHÍNH]
         Điện thoại: 2 cột (grid-cols-2) | Máy tính: 4-5 cột
         Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn viền, không mất chữ
         ===================================================================== -->
    <div id="san-pham" class="space-y-8 pb-8">

      <!-- NHÓM 1: MÀN HÌNH & ÂM THANH -->
      <section id="cat-man-hinh" class="tp-container scroll-mt-28">
        <div class="flatsome-title-wrap">
          <h2 class="flatsome-title-text text-sm sm:text-base lg:text-lg">
            Màn hình &amp; Âm thanh
          </h2>
          <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar pb-1.5" data-filter-group="man-hinh">
            <button type="button" onclick="filterCategory('man-hinh','all')" data-sub="all" class="filter-tab active shrink-0 px-2.5 py-1 rounded text-[11px] sm:text-xs font-semibold bg-[#C8102E] text-white transition">Tất cả</button>
            <button type="button" onclick="filterCategory('man-hinh','Màn hình Android ô tô')" data-sub="Màn hình Android ô tô" class="filter-tab shrink-0 px-2.5 py-1 rounded text-[11px] sm:text-xs font-medium bg-white border border-gray-200 text-gray-700 hover:border-[#C8102E] hover:text-[#C8102E] transition">Màn hình Android</button>
            <button type="button" onclick="filterCategory('man-hinh','Android Box ô tô')" data-sub="Android Box ô tô" class="filter-tab shrink-0 px-2.5 py-1 rounded text-[11px] sm:text-xs font-medium bg-white border border-gray-200 text-gray-700 hover:border-[#C8102E] hover:text-[#C8102E] transition">Android Box</button>
            <button type="button" onclick="filterCategory('man-hinh','Độ loa & Âm thanh')" data-sub="Độ loa & Âm thanh" class="filter-tab shrink-0 px-2.5 py-1 rounded text-[11px] sm:text-xs font-medium bg-white border border-gray-200 text-gray-700 hover:border-[#C8102E] hover:text-[#C8102E] transition">Độ loa &amp; Âm thanh</button>
          </div>
        </div>
        <div id="grid-man-hinh" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2.5 sm:gap-4"></div>
      </section>

      <!-- NHÓM 2: CAMERA & THIẾT BỊ AN TOÀN -->
      <section id="cat-camera" class="tp-container scroll-mt-28">
        <div class="flatsome-title-wrap">
          <h2 class="flatsome-title-text text-sm sm:text-base lg:text-lg">
            Camera &amp; Thiết bị an toàn
          </h2>
          <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar pb-1.5" data-filter-group="camera">
            <button type="button" onclick="filterCategory('camera','all')" data-sub="all" class="filter-tab active shrink-0 px-2.5 py-1 rounded text-[11px] sm:text-xs font-semibold bg-[#C8102E] text-white transition">Tất cả</button>
            <button type="button" onclick="filterCategory('camera','Camera hành trình')" data-sub="Camera hành trình" class="filter-tab shrink-0 px-2.5 py-1 rounded text-[11px] sm:text-xs font-medium bg-white border border-gray-200 text-gray-700 hover:border-[#C8102E] hover:text-[#C8102E] transition">Camera hành trình</button>
            <button type="button" onclick="filterCategory('camera','Camera 360 độ ô tô')" data-sub="Camera 360 độ ô tô" class="filter-tab shrink-0 px-2.5 py-1 rounded text-[11px] sm:text-xs font-medium bg-white border border-gray-200 text-gray-700 hover:border-[#C8102E] hover:text-[#C8102E] transition">Camera 360 độ</button>
            <button type="button" onclick="filterCategory('camera','Cảm biến áp suất lốp')" data-sub="Cảm biến áp suất lốp" class="filter-tab shrink-0 px-2.5 py-1 rounded text-[11px] sm:text-xs font-medium bg-white border border-gray-200 text-gray-700 hover:border-[#C8102E] hover:text-[#C8102E] transition">Áp suất lốp TPMS</button>
            <button type="button" onclick="filterCategory('camera','Cảm biến va chạm')" data-sub="Cảm biến va chạm" class="filter-tab shrink-0 px-2.5 py-1 rounded text-[11px] sm:text-xs font-medium bg-white border border-gray-200 text-gray-700 hover:border-[#C8102E] hover:text-[#C8102E] transition">Cảm biến va chạm</button>
          </div>
        </div>
        <div id="grid-camera" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2.5 sm:gap-4"></div>
      </section>

      <!-- NHÓM 3: NỘI THẤT & TIỆN NGHI TRONG XE -->
      <section id="cat-noi-that" class="tp-container scroll-mt-28">
        <div class="flatsome-title-wrap">
          <h2 class="flatsome-title-text text-sm sm:text-base lg:text-lg">
            Nội thất &amp; Tiện nghi trong xe
          </h2>
          <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar pb-1.5" data-filter-group="noi-that">
            <button type="button" onclick="filterCategory('noi-that','all')" data-sub="all" class="filter-tab active shrink-0 px-2.5 py-1 rounded text-[11px] sm:text-xs font-semibold bg-[#C8102E] text-white transition">Tất cả</button>
            <button type="button" onclick="filterCategory('noi-that','Bọc ghế da ô tô')" data-sub="Bọc ghế da ô tô" class="filter-tab shrink-0 px-2.5 py-1 rounded text-[11px] sm:text-xs font-medium bg-white border border-gray-200 text-gray-700 hover:border-[#C8102E] hover:text-[#C8102E] transition">Bọc ghế da</button>
            <button type="button" onclick="filterCategory('noi-that','Thảm lót sàn')" data-sub="Thảm lót sàn" class="filter-tab shrink-0 px-2.5 py-1 rounded text-[11px] sm:text-xs font-medium bg-white border border-gray-200 text-gray-700 hover:border-[#C8102E] hover:text-[#C8102E] transition">Thảm lót sàn</button>
            <button type="button" onclick="filterCategory('noi-that','Độ trần sao')" data-sub="Độ trần sao" class="filter-tab shrink-0 px-2.5 py-1 rounded text-[11px] sm:text-xs font-medium bg-white border border-gray-200 text-gray-700 hover:border-[#C8102E] hover:text-[#C8102E] transition">Độ trần sao</button>
            <button type="button" onclick="filterCategory('noi-that','Cửa hít tự động')" data-sub="Cửa hít tự động" class="filter-tab shrink-0 px-2.5 py-1 rounded text-[11px] sm:text-xs font-medium bg-white border border-gray-200 text-gray-700 hover:border-[#C8102E] hover:text-[#C8102E] transition">Cửa hít / Cốp điện</button>
            <button type="button" onclick="filterCategory('noi-that','Đề nổ từ xa Smartkey')" data-sub="Đề nổ từ xa Smartkey" class="filter-tab shrink-0 px-2.5 py-1 rounded text-[11px] sm:text-xs font-medium bg-white border border-gray-200 text-gray-700 hover:border-[#C8102E] hover:text-[#C8102E] transition">Smartkey</button>
          </div>
        </div>
        <div id="grid-noi-that" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2.5 sm:gap-4"></div>
      </section>

      <!-- NHÓM 4: ĐỘ ĐÈN & NGOẠI THẤT -->
      <section id="cat-do-den" class="tp-container scroll-mt-28">
        <div class="flatsome-title-wrap">
          <h2 class="flatsome-title-text text-sm sm:text-base lg:text-lg">
            Độ đèn &amp; Ngoại thất
          </h2>
          <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar pb-1.5" data-filter-group="do-den">
            <button type="button" onclick="filterCategory('do-den','all')" data-sub="all" class="filter-tab active shrink-0 px-2.5 py-1 rounded text-[11px] sm:text-xs font-semibold bg-[#C8102E] text-white transition">Tất cả</button>
            <button type="button" onclick="filterCategory('do-den','Độ đèn tăng sáng')" data-sub="Độ đèn tăng sáng" class="filter-tab shrink-0 px-2.5 py-1 rounded text-[11px] sm:text-xs font-medium bg-white border border-gray-200 text-gray-700 hover:border-[#C8102E] hover:text-[#C8102E] transition">Độ đèn tăng sáng</button>
            <button type="button" onclick="filterCategory('do-den','Đèn LED nội thất')" data-sub="Đèn LED nội thất" class="filter-tab shrink-0 px-2.5 py-1 rounded text-[11px] sm:text-xs font-medium bg-white border border-gray-200 text-gray-700 hover:border-[#C8102E] hover:text-[#C8102E] transition">LED nội thất</button>
            <button type="button" onclick="filterCategory('do-den','Dán phim cách nhiệt')" data-sub="Dán phim cách nhiệt" class="filter-tab shrink-0 px-2.5 py-1 rounded text-[11px] sm:text-xs font-medium bg-white border border-gray-200 text-gray-700 hover:border-[#C8102E] hover:text-[#C8102E] transition">Phim cách nhiệt</button>
            <button type="button" onclick="filterCategory('do-den','Phụ kiện trang trí')" data-sub="Phụ kiện trang trí" class="filter-tab shrink-0 px-2.5 py-1 rounded text-[11px] sm:text-xs font-medium bg-white border border-gray-200 text-gray-700 hover:border-[#C8102E] hover:text-[#C8102E] transition">Phụ kiện trang trí</button>
          </div>
        </div>
        <div id="grid-do-den" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2.5 sm:gap-4"></div>
      </section>

    </div>

    <!-- =====================================================================
         [UX BUILDER: ROW 2 COL - DỊCH VỤ LẮP ĐẶT & ĐỘ XE]
         ===================================================================== -->
    <section id="dich-vu" class="tp-container pb-10 scroll-mt-28">
      <div class="flatsome-title-wrap">
        <h2 class="flatsome-title-text text-sm sm:text-base lg:text-lg">
          Dịch vụ lắp đặt &amp; Độ xe chuyên nghiệp
        </h2>
      </div>

      <div class="bg-white rounded-xl border border-gray-200 overflow-hidden shadow-sm">
        <div class="grid grid-cols-1 lg:grid-cols-12">
          <div class="lg:col-span-5 relative bg-[#141417]">
            <img
              src="https://lh3.googleusercontent.com/d/14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz=w1000"
              alt="Dịch vụ lắp đặt và độ xe ô tô Thiên Phúc Auto"
              data-gdrive="14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz"
              onerror="handleDriveImgError(this, 'Dich vu lap dat & Do xe')"
              class="w-full h-full min-h-[220px] max-h-[380px] object-cover"
            />
          </div>
          <div class="lg:col-span-7 p-5 sm:p-7 flex flex-col justify-center">
            <h3 class="text-base sm:text-xl font-extrabold text-gray-900 mb-2">
              Quy trình thi công chuẩn kỹ thuật tại Thiên Phúc Auto
            </h3>
            <p class="text-xs sm:text-sm text-gray-600 leading-relaxed mb-4">
              Chúng tôi chuyên lắp đặt hoàn thiện các hạng mục công nghệ, âm thanh, ánh sáng và nội ngoại thất cho mọi dòng xe từ phổ thông đến xe sang. Toàn bộ quy trình sử dụng giắc cắm zin theo xe, đi dây gọn gàng thẩm mỹ, đảm bảo giữ nguyên hệ thống điện và chế độ bảo hành hãng.
            </p>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 mb-5">
              <div class="p-3 rounded-lg bg-[#F7F8FA] border border-gray-100">
                <p class="text-xs font-bold text-[#C8102E] mb-0.5">01. Kiểm tra &amp; Tư vấn đúng nhu cầu</p>
                <p class="text-[11px] sm:text-xs text-gray-600">Đánh giá hiện trạng xe, tư vấn cấu hình phù hợp ngân sách.</p>
              </div>
              <div class="p-3 rounded-lg bg-[#F7F8FA] border border-gray-100">
                <p class="text-xs font-bold text-[#C8102E] mb-0.5">02. Thi công chuẩn zin an toàn</p>
                <p class="text-[11px] sm:text-xs text-gray-600">Che chắn bảo vệ nội thất, không cắt trích dây điện nguyên bản.</p>
              </div>
              <div class="p-3 rounded-lg bg-[#F7F8FA] border border-gray-100">
                <p class="text-xs font-bold text-[#C8102E] mb-0.5">03. Căn chỉnh &amp; Kiểm thử thực tế</p>
                <p class="text-[11px] sm:text-xs text-gray-600">Căn chỉnh ánh sáng đèn, góc camera 360 và âm thanh DSP chi tiết.</p>
              </div>
              <div class="p-3 rounded-lg bg-[#F7F8FA] border border-gray-100">
                <p class="text-xs font-bold text-[#C8102E] mb-0.5">04. Bàn giao &amp; Bảo hành dài hạn</p>
                <p class="text-[11px] sm:text-xs text-gray-600">Hướng dẫn sử dụng tận tình, kích hoạt bảo hành điện tử chính hãng.</p>
              </div>
            </div>
            <div class="flex flex-wrap gap-2.5">
              <a href="#bao-gia" class="inline-flex items-center justify-center bg-[#C8102E] hover:bg-[#9E0B23] text-white text-xs sm:text-sm font-bold px-5 py-2.5 rounded-lg transition">
                Đặt lịch lắp đặt ngay
              </a>
              <a href="tel:0828131289" class="inline-flex items-center justify-center bg-gray-100 hover:bg-gray-200 text-gray-900 text-xs sm:text-sm font-bold px-5 py-2.5 rounded-lg transition">
                Tư vấn: 0828.131.289
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =====================================================================
         [UX BUILDER: SECTION GIỚI THIỆU TRUNG TÂM THIÊN PHÚC AUTO]
         Hiển thị 2 ảnh thực tế trung tâm
         ===================================================================== -->
    <section id="gioi-thieu" class="tp-container pb-10 scroll-mt-28">
      <div class="flatsome-title-wrap">
        <h2 class="flatsome-title-text text-sm sm:text-base lg:text-lg">
          Giới thiệu Trung tâm Thiên Phúc Auto
        </h2>
      </div>

      <div class="bg-white rounded-xl border border-gray-200 p-4 sm:p-6 shadow-sm">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-center">
          <div class="lg:col-span-6 space-y-3">
            <h3 class="text-base sm:text-xl font-extrabold text-gray-900">
              Thiên Phúc Auto – Nâng cấp nội, ngoại thất ô tô uy tín tại Điện Bàn, Đà Nẵng
            </h3>
            <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">
              Tọa lạc tại <strong>186 Phan Thúc Duyện, Điện Bàn, Đà Nẵng</strong>, Thiên Phúc Auto (F1 Car Spa) là địa chỉ tin cậy được đông đảo anh em chủ xe tại Điện Bàn, Quảng Nam và Đà Nẵng lựa chọn khi có nhu cầu chăm sóc, làm đẹp và nâng cấp trang bị cho xế cưng.
            </p>
            <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">
              Với phương châm <strong>“Chuyên nghiệp – Tận tâm – Chính hãng”</strong>, chúng tôi là đại lý lắp đặt các thương hiệu hàng đầu như Zestech, OledPro, Gotech, Teyes, TexPad, Vietmap, 70mai, Audison, Rainbow, X-Light, Phim cách nhiệt 3M, Kata, Kardo... Mức giá niêm yết minh bạch, phù hợp với mọi phân khúc khách hàng.
            </p>
            <div class="grid grid-cols-3 gap-2 pt-2">
              <div class="text-center p-2.5 bg-[#F7F8FA] rounded-lg border border-gray-100">
                <p class="text-base sm:text-xl font-extrabold text-[#C8102E]">100%</p>
                <p class="text-[11px] text-gray-600 font-medium">Hàng chính hãng</p>
              </div>
              <div class="text-center p-2.5 bg-[#F7F8FA] rounded-lg border border-gray-100">
                <p class="text-base sm:text-xl font-extrabold text-[#C8102E]">5.0★</p>
                <p class="text-[11px] text-gray-600 font-medium">Khách hàng tin chọn</p>
              </div>
              <div class="text-center p-2.5 bg-[#F7F8FA] rounded-lg border border-gray-100">
                <p class="text-base sm:text-xl font-extrabold text-[#C8102E]">24-36T</p>
                <p class="text-[11px] text-gray-600 font-medium">Bảo hành điện tử</p>
              </div>
            </div>
          </div>

          <!-- 2 ảnh trung tâm thực tế -->
          <div class="lg:col-span-6 grid grid-cols-2 gap-3">
            <div class="overflow-hidden rounded-lg border border-gray-200 cursor-pointer group" onclick="openLightbox('1AQ3z62u0eAuSIJrF6lDnBRwcE1NjROtK', 'Trung tâm Thiên Phúc Auto - 186 Phan Thúc Duyện, Điện Bàn, Đà Nẵng')">
              <img
                src="https://lh3.googleusercontent.com/d/1AQ3z62u0eAuSIJrF6lDnBRwcE1NjROtK=w800"
                alt="Không gian trung tâm Thiên Phúc Auto"
                data-gdrive="1AQ3z62u0eAuSIJrF6lDnBRwcE1NjROtK"
                onerror="handleDriveImgError(this, 'Trung tam Thien Phuc Auto 1')"
                class="w-full h-40 sm:h-56 object-cover group-hover:scale-105 transition duration-300"
              />
            </div>
            <div class="overflow-hidden rounded-lg border border-gray-200 cursor-pointer group" onclick="openLightbox('1WquHTL7DgcQTBlADUmZiGPuA9vpplzBT', 'Khu vực thi công & chăm sóc xe chuyên nghiệp Thiên Phúc Auto')">
              <img
                src="https://lh3.googleusercontent.com/d/1WquHTL7DgcQTBlADUmZiGPuA9vpplzBT=w800"
                alt="Khu vực kỹ thuật Thiên Phúc Auto"
                data-gdrive="1WquHTL7DgcQTBlADUmZiGPuA9vpplzBT"
                onerror="handleDriveImgError(this, 'Trung tam Thien Phuc Auto 2')"
                class="w-full h-40 sm:h-56 object-cover group-hover:scale-105 transition duration-300"
              />
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =====================================================================
         [UX BUILDER: UX GALLERY - 10 HÌNH ẢNH THI CÔNG THỰC TẾ]
         ===================================================================== -->
    <section id="hinh-anh-thuc-te" class="tp-container pb-10 scroll-mt-28">
      <div class="flatsome-title-wrap">
        <h2 class="flatsome-title-text text-sm sm:text-base lg:text-lg">
          Hình ảnh thi công thực tế tại xưởng
        </h2>
        <span class="text-[11px] sm:text-xs text-gray-500 pb-1.5">Bấm vào ảnh để phóng to</span>
      </div>

      <div id="real-gallery-grid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-5 gap-2.5 sm:gap-3"></div>
    </section>

    <!-- =====================================================================
         [UX BUILDER: BLOG POSTS - DANH MỤC CÁC BÀI VIẾT TRANG CHỦ]
         ===================================================================== -->
    <section id="tin-tuc" class="tp-container pb-10 scroll-mt-28">
      <div class="flatsome-title-wrap">
        <h2 class="flatsome-title-text text-sm sm:text-base lg:text-lg">
          Tin tức &amp; Kinh nghiệm nâng cấp xe
        </h2>
      </div>

      <div id="news-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4"></div>
    </section>

    <!-- =====================================================================
         [UX BUILDER: ROW 3 COL - FORM BÁO GIÁ + GOOGLE MAP + FACEBOOK FANPAGE]
         Hiển thị trực tiếp ngoài trang chủ, tối ưu trên cả PC và Mobile
         ===================================================================== -->
    <section id="lien-he" class="tp-container pb-12 scroll-mt-28">
      <div class="flatsome-title-wrap">
        <h2 class="flatsome-title-text text-sm sm:text-base lg:text-lg">
          Yêu cầu báo giá &amp; Kết nối Thiên Phúc Auto
        </h2>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-4">

        <!-- CỘT 1: FORM YÊU CẦU & BÁO GIÁ -->
        <div id="bao-gia" class="lg:col-span-4 bg-white rounded-xl border border-gray-200 p-4 sm:p-5 shadow-sm flex flex-col">
          <h3 class="text-sm sm:text-base font-extrabold text-gray-900 uppercase mb-1">
            Đăng ký tư vấn &amp; Báo giá nhanh
          </h3>
          <p class="text-xs text-gray-500 mb-4">
            Để lại thông tin dòng xe và hạng mục cần nâng cấp, kỹ thuật viên Thiên Phúc Auto sẽ báo giá chi tiết trong 5 phút.
          </p>

          <form id="quote-form" class="space-y-3 flex-1 flex flex-col">
            <div>
              <label for="q-name" class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên *</label>
              <input id="q-name" type="text" required placeholder="Nhập họ tên của bạn" class="w-full px-3 py-2 text-xs sm:text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-[#C8102E]" />
            </div>

            <div>
              <label for="q-phone" class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
              <input id="q-phone" type="tel" required placeholder="VD: 0905 xxx xxx" class="w-full px-3 py-2 text-xs sm:text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-[#C8102E]" />
            </div>

            <div>
              <label for="q-car" class="block text-xs font-semibold text-gray-700 mb-1">Dòng xe &amp; Đời xe</label>
              <input id="q-car" type="text" placeholder="VD: Hyundai Accent 2023, Mazda CX-5..." class="w-full px-3 py-2 text-xs sm:text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-[#C8102E]" />
            </div>

            <div>
              <label for="q-service" class="block text-xs font-semibold text-gray-700 mb-1">Hạng mục quan tâm</label>
              <select id="q-service" class="w-full px-3 py-2 text-xs sm:text-sm border border-gray-300 rounded-lg bg-white focus:outline-none focus:border-[#C8102E]">
                <option value="Màn hình Android / Android Box">Màn hình Android / Android Box</option>
                <option value="Độ loa & Âm thanh ô tô">Độ loa &amp; Âm thanh ô tô</option>
                <option value="Camera hành trình / Camera 360">Camera hành trình / Camera 360</option>
                <option value="Cảm biến áp suất lốp / Cảm biến lùi">Cảm biến áp suất lốp / Cảm biến va chạm</option>
                <option value="Bọc ghế da / Thảm lót sàn / Trần sao">Bọc ghế da / Thảm lót sàn / Độ trần sao</option>
                <option value="Cửa hít / Cốp điện / Smartkey">Cửa hít tự động / Cốp điện / Smartkey</option>
                <option value="Độ đèn Bi Laser / LED nội thất">Độ đèn tăng sáng / LED nội thất</option>
                <option value="Dán phim cách nhiệt 3M / Phụ kiện">Dán phim cách nhiệt 3M / Phụ kiện ngoại thất</option>
              </select>
            </div>

            <div>
              <label for="q-note" class="block text-xs font-semibold text-gray-700 mb-1">Ghi chú thêm</label>
              <textarea id="q-note" rows="2" placeholder="Yêu cầu cụ thể hoặc khung giờ muốn ghé xưởng..." class="w-full px-3 py-2 text-xs sm:text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-[#C8102E]"></textarea>
            </div>

            <button type="submit" class="w-full mt-auto bg-[#C8102E] hover:bg-[#9E0B23] text-white font-bold text-xs sm:text-sm py-2.5 px-4 rounded-lg shadow transition">
              Gửi yêu cầu báo giá
            </button>
          </form>
        </div>

        <!-- CỘT 2: BẢN ĐỒ GOOGLE MAPS TRỰC TIẾP RA TRANG CHỦ -->
        <div class="lg:col-span-4 bg-white rounded-xl border border-gray-200 p-4 sm:p-5 shadow-sm flex flex-col">
          <h3 class="text-sm sm:text-base font-extrabold text-gray-900 uppercase mb-1">
            Bản đồ chỉ đường Google Maps
          </h3>
          <p class="text-xs text-gray-600 mb-3">
            <strong>Địa chỉ:</strong> 186 Phan Thúc Duyện, Điện Bàn, Đà Nẵng
          </p>

          <div class="relative w-full flex-1 min-h-[290px] rounded-lg overflow-hidden border border-gray-200 bg-gray-100">
            <iframe
              title="Bản đồ Thiên Phúc Auto - 186 Phan Thúc Duyện, Điện Bàn, Đà Nẵng"
              src="https://maps.google.com/maps?q=186+Phan+Th%C3%BAc+Duy%E1%BB%87n,+%C4%90i%E1%BB%87n+B%C3%A0n,+%C4%90%C3%A0+N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
              class="w-full h-full min-h-[290px] border-0"
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
              allowfullscreen
            ></iframe>
          </div>

          <a
            href="https://www.google.com/maps/search/?api=1&query=186+Phan+Thuc+Duyen,+Dien+Ban,+Da+Nang"
            target="_blank"
            rel="noopener noreferrer"
            class="mt-3 w-full inline-flex items-center justify-center gap-2 bg-[#141417] hover:bg-[#C8102E] text-white text-xs sm:text-sm font-semibold py-2.5 px-4 rounded-lg transition"
          >
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/><path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/></svg>
            Mở chỉ đường trên Google Maps
          </a>
        </div>

        <!-- CỘT 3: FANPAGE FACEBOOK TRỰC TIẾP RA TRANG CHỦ -->
        <div class="lg:col-span-4 bg-white rounded-xl border border-gray-200 p-4 sm:p-5 shadow-sm flex flex-col">
          <h3 class="text-sm sm:text-base font-extrabold text-gray-900 uppercase mb-1">
            Fanpage Facebook Chính Thức
          </h3>
          <p class="text-xs text-gray-600 mb-3">
            Theo dõi hình ảnh xe nâng cấp mới nhất &amp; ưu đãi hàng tuần tại Thiên Phúc Auto.
          </p>

          <!-- Khung nhúng Facebook Page Plugin chuẩn + giao diện dự phòng đẹp mắt -->
          <div class="relative w-full flex-1 min-h-[290px] rounded-lg overflow-hidden border border-gray-200 bg-[#F0F2F5] flex flex-col">
            <div class="p-3 bg-gradient-to-r from-[#1877F2] to-[#0D5EC2] text-white flex items-center gap-2.5">
              <img
                src="https://lh3.googleusercontent.com/d/1NUYyYt29UnGmZi7dRXigpwBGGGwg3VCs=w200"
                alt="Thiên Phúc Auto Fanpage"
                data-gdrive="1NUYyYt29UnGmZi7dRXigpwBGGGwg3VCs"
                onerror="handleDriveImgError(this, 'FB')"
                class="w-10 h-10 rounded-full object-contain bg-white p-0.5 shrink-0"
              />
              <div class="min-w-0 flex-1">
                <p class="text-xs sm:text-sm font-bold truncate">Thiên Phúc Auto - F1 Car Spa</p>
                <p class="text-[11px] text-white/85 truncate">facebook.com/F1carspa8489</p>
              </div>
            </div>

            <div class="relative flex-1 min-h-[225px] bg-white">
              <iframe
                title="Fanpage Facebook Thiên Phúc Auto"
                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2FF1carspa8489&tabs=timeline&width=380&height=240&small_header=true&adapt_container_width=true&hide_cover=false&show_facepile=true"
                class="w-full h-[240px] border-0 overflow-hidden"
                scrolling="no"
                frameborder="0"
                allowfullscreen="true"
                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
              ></iframe>
            </div>
          </div>

          <a
            href="https://www.facebook.com/F1carspa8489"
            target="_blank"
            rel="noopener noreferrer"
            class="mt-3 w-full inline-flex items-center justify-center gap-2 bg-[#1877F2] hover:bg-[#145DBF] text-white text-xs sm:text-sm font-semibold py-2.5 px-4 rounded-lg transition"
          >
            <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24"><path d="M22 12a10 10 0 10-11.56 9.88v-6.99H7.9V12h2.54V9.8c0-2.51 1.49-3.89 3.78-3.89 1.09 0 2.24.2 2.24.2v2.46h-1.26c-1.24 0-1.63.77-1.63 1.56V12h2.78l-.44 2.89h-2.34v6.99A10 10 0 0022 12z"/></svg>
            Truy cập Fanpage Thiên Phúc Auto
          </a>
        </div>

      </div>
    </section>
  </main>

  <!-- =====================================================================
       [UX BUILDER: FOOTER - CHUẨN FLATSOME 4 CỘT]
       ===================================================================== -->
  <footer class="bg-[#141417] text-gray-300 border-t-4 border-[#C8102E] w-full">
    <div class="tp-container py-10">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 lg:gap-8">

        <!-- Cột 1: Thông tin thương hiệu -->
        <div>
          <div class="flex items-center gap-2.5 mb-3">
            <img
              src="https://lh3.googleusercontent.com/d/1NUYyYt29UnGmZi7dRXigpwBGGGwg3VCs=w300"
              alt="Logo Thiên Phúc Auto"
              data-gdrive="1NUYyYt29UnGmZi7dRXigpwBGGGwg3VCs"
              onerror="handleDriveImgError(this, 'Logo')"
              class="h-9 w-auto object-contain bg-white rounded p-1"
            />
            <div>
              <p class="text-sm font-extrabold text-white">THIÊN PHÚC AUTO</p>
              <p class="text-[11px] text-[#F5B041]">thienphucauto.com</p>
            </div>
          </div>
          <p class="text-xs text-gray-400 leading-relaxed mb-3">
            Trung tâm nâng cấp nội ngoại thất, âm thanh, ánh sáng và chăm sóc xe ô tô chuyên nghiệp tại Điện Bàn, Đà Nẵng. Cam kết chính hãng 100%, lắp đặt an toàn, hậu mãi chu đáo.
          </p>
          <ul class="space-y-1.5 text-xs">
            <li><span class="text-white font-semibold">Địa chỉ:</span> 186 Phan Thúc Duyện, Điện Bàn, Đà Nẵng</li>
            <li><span class="text-white font-semibold">Hotline / Zalo:</span> <a href="tel:0828131289" class="text-[#F5B041] font-bold hover:underline">0828.131.289</a></li>
            <li><span class="text-white font-semibold">Website:</span> thienphucauto.com</li>
            <li><span class="text-white font-semibold">Giờ mở cửa:</span> 08:00 - 18:00 (Thứ 2 - CN)</li>
          </ul>
        </div>

        <!-- Cột 2: Danh mục sản phẩm -->
        <div>
          <h4 class="text-xs font-extrabold uppercase tracking-wider text-white pb-2 mb-3 border-b border-white/10">
            Danh mục sản phẩm
          </h4>
          <ul class="space-y-2 text-xs">
            <li><a href="#cat-man-hinh" class="hover:text-[#F5B041] transition">Màn hình Android &amp; Android Box</a></li>
            <li><a href="#cat-man-hinh" class="hover:text-[#F5B041] transition">Độ loa Sub, loa cánh &amp; Âm thanh</a></li>
            <li><a href="#cat-camera" class="hover:text-[#F5B041] transition">Camera hành trình &amp; Camera 360</a></li>
            <li><a href="#cat-camera" class="hover:text-[#F5B041] transition">Cảm biến áp suất lốp &amp; Va chạm</a></li>
            <li><a href="#cat-noi-that" class="hover:text-[#F5B041] transition">Bọc ghế da Nappa &amp; Thảm lót sàn</a></li>
            <li><a href="#cat-do-den" class="hover:text-[#F5B041] transition">Độ đèn Bi Laser &amp; Phim cách nhiệt 3M</a></li>
          </ul>
        </div>

        <!-- Cột 3: Hỗ trợ khách hàng -->
        <div>
          <h4 class="text-xs font-extrabold uppercase tracking-wider text-white pb-2 mb-3 border-b border-white/10">
            Chính sách &amp; Hỗ trợ
          </h4>
          <ul class="space-y-2 text-xs">
            <li><a href="#dich-vu" class="hover:text-[#F5B041] transition">Quy trình lắp đặt chuẩn zin 100%</a></li>
            <li><a href="#bao-gia" class="hover:text-[#F5B041] transition">Đăng ký báo giá &amp; đặt lịch thi công</a></li>
            <li><a href="#gioi-thieu" class="hover:text-[#F5B041] transition">Chính sách bảo hành điện tử chính hãng</a></li>
            <li><a href="#hinh-anh-thuc-te" class="hover:text-[#F5B041] transition">Thư viện hình ảnh thi công thực tế</a></li>
            <li><a href="#tin-tuc" class="hover:text-[#F5B041] transition">Kinh nghiệm chăm sóc &amp; độ xe</a></li>
          </ul>
        </div>

        <!-- Cột 4: Kết nối nhanh -->
        <div>
          <h4 class="text-xs font-extrabold uppercase tracking-wider text-white pb-2 mb-3 border-b border-white/10">
            Kết nối với chúng tôi
          </h4>
          <p class="text-xs text-gray-400 leading-relaxed mb-3">
            Nhắn tin trực tiếp qua Zalo hoặc Fanpage để được kỹ thuật viên gửi mẫu thực tế và báo giá ưu đãi cho dòng xe của bạn.
          </p>
          <div class="flex flex-wrap gap-2">
            <a href="https://zalo.me/0828131289" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 bg-[#0068FF] hover:bg-[#0055D4] text-white text-xs font-semibold px-3 py-2 rounded-lg transition">
              Chat Zalo
            </a>
            <a href="https://www.facebook.com/F1carspa8489" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 bg-[#1877F2] hover:bg-[#145DBF] text-white text-xs font-semibold px-3 py-2 rounded-lg transition">
              Facebook
            </a>
            <a href="tel:0828131289" class="inline-flex items-center gap-1.5 bg-[#C8102E] hover:bg-[#9E0B23] text-white text-xs font-semibold px-3 py-2 rounded-lg transition">
              0828.131.289
            </a>
          </div>
        </div>

      </div>
    </div>

    <div class="bg-[#0D0E11] border-t border-white/10 py-3.5">
      <div class="tp-container flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] text-gray-400">
        <p>© 2026 <strong class="text-white">Thiên Phúc Auto</strong> (thienphucauto.com). Đã đăng ký bản quyền.</p>
        <p>186 Phan Thúc Duyện, Điện Bàn, Đà Nẵng • Hotline: 0828.131.289</p>
      </div>
    </div>
  </footer>

  <!-- =====================================================================
       CỤM NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE (PC & ĐIỆN THOẠI)
       ===================================================================== -->
  <div class="fixed right-3 bottom-4 z-50 flex flex-col items-center gap-2.5">
    <!-- Nút Zalo -->
    <a
      href="https://zalo.me/0828131289"
      target="_blank"
      rel="noopener noreferrer"
      title="Chat Zalo Thiên Phúc Auto: 0828.131.289"
      class="group relative w-11 h-11 sm:w-12 sm:h-12 rounded-full bg-[#0068FF] hover:bg-[#0052CC] text-white shadow-lg flex items-center justify-center transition-transform hover:scale-105"
    >
      <span class="font-extrabold text-[11px] sm:text-xs tracking-tight">Zalo</span>
      <span class="hidden lg:block absolute right-14 bg-[#141417] text-white text-xs font-semibold px-2.5 py-1 rounded-md whitespace-nowrap opacity-0 group-hover:opacity-100 pointer-events-none transition shadow">
        Zalo: 0828.131.289
      </span>
    </a>

    <!-- Nút Facebook -->
    <a
      href="https://www.facebook.com/F1carspa8489"
      target="_blank"
      rel="noopener noreferrer"
      title="Fanpage Facebook Thiên Phúc Auto"
      class="group relative w-11 h-11 sm:w-12 sm:h-12 rounded-full bg-[#1877F2] hover:bg-[#145DBF] text-white shadow-lg flex items-center justify-center transition-transform hover:scale-105"
    >
      <svg class="w-5 h-5 sm:w-6 sm:h-6 fill-current" viewBox="0 0 24 24">
        <path d="M22 12a10 10 0 10-11.56 9.88v-6.99H7.9V12h2.54V9.8c0-2.51 1.49-3.89 3.78-3.89 1.09 0 2.24.2 2.24.2v2.46h-1.26c-1.24 0-1.63.77-1.63 1.56V12h2.78l-.44 2.89h-2.34v6.99A10 10 0 0022 12z"/>
      </svg>
      <span class="hidden lg:block absolute right-14 bg-[#141417] text-white text-xs font-semibold px-2.5 py-1 rounded-md whitespace-nowrap opacity-0 group-hover:opacity-100 pointer-events-none transition shadow">
        Fanpage Facebook
      </span>
    </a>

    <!-- Nút Hotline -->
    <a
      href="tel:0828131289"
      title="Gọi Hotline Thiên Phúc Auto: 0828.131.289"
      class="hotline-pulse group relative w-11 h-11 sm:w-12 sm:h-12 rounded-full bg-[#C8102E] hover:bg-[#9E0B23] text-white shadow-lg flex items-center justify-center transition-transform hover:scale-105"
    >
      <svg class="w-5 h-5 sm:w-6 sm:h-6" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
      </svg>
      <span class="hidden lg:block absolute right-14 bg-[#C8102E] text-white text-xs font-bold px-2.5 py-1 rounded-md whitespace-nowrap opacity-0 group-hover:opacity-100 pointer-events-none transition shadow">
        Hotline: 0828.131.289
      </span>
    </a>
  </div>

  <!-- =====================================================================
       MODAL XEM CHI TIẾT SẢN PHẨM (FLATSOME QUICK VIEW)
       ===================================================================== -->
  <div id="product-modal" class="fixed inset-0 z-[90] hidden items-center justify-center bg-black/65 p-3 sm:p-5">
    <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
      <button id="close-product-modal" type="button" aria-label="Đóng" class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-gray-100 hover:bg-gray-200 text-gray-700 flex items-center justify-center">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
      </button>
      <div id="product-modal-body" class="p-4 sm:p-6"></div>
    </div>
  </div>

  <!-- =====================================================================
       MODAL XEM BÀI VIẾT TIN TỨC
       ===================================================================== -->
  <div id="article-modal" class="fixed inset-0 z-[90] hidden items-center justify-center bg-black/65 p-3 sm:p-5">
    <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
      <button id="close-article-modal" type="button" aria-label="Đóng" class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-gray-100 hover:bg-gray-200 text-gray-700 flex items-center justify-center">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
      </button>
      <div id="article-modal-body" class="p-4 sm:p-6"></div>
    </div>
  </div>

  <!-- =====================================================================
       LIGHTBOX XEM PHÓNG TO ẢNH THỰC TẾ
       ===================================================================== -->
  <div id="lightbox-modal" class="fixed inset-0 z-[95] hidden items-center justify-center bg-black/85 p-3 sm:p-6">
    <button id="close-lightbox" type="button" aria-label="Đóng ảnh" class="absolute top-4 right-4 w-10 h-10 rounded-full bg-white/15 hover:bg-white/30 text-white flex items-center justify-center">
      <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
    </button>
    <div class="max-w-4xl w-full flex flex-col items-center">
      <img id="lightbox-img" src="" alt="" class="max-h-[80vh] w-auto max-w-full rounded-lg shadow-2xl object-contain" />
      <p id="lightbox-caption" class="mt-3 text-xs sm:text-sm text-gray-200 text-center font-medium"></p>
    </div>
  </div>

  <!-- =====================================================================
       CART DRAWER (GIỎ HÀNG FLATSOME BÊN PHẢI)
       ===================================================================== -->
  <div id="cart-overlay" class="fixed inset-0 bg-black/55 z-[85] hidden"></div>
  <aside id="cart-drawer" class="fixed top-0 right-0 bottom-0 w-[90%] max-w-[380px] bg-white z-[90] transform translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
    <div class="px-4 py-3.5 bg-[#141417] text-white flex items-center justify-between">
      <h3 class="text-sm font-bold uppercase tracking-wide">Giỏ hàng của bạn</h3>
      <button id="close-cart-btn" type="button" aria-label="Đóng giỏ hàng" class="p-1.5 rounded hover:bg-white/10">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
      </button>
    </div>

    <div id="cart-items-list" class="flex-1 overflow-y-auto p-4 divide-y divide-gray-100"></div>

    <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
      <div class="flex items-center justify-between text-sm">
        <span class="font-semibold text-gray-700">Tạm tính:</span>
        <span id="cart-total-price" class="text-base font-extrabold text-[#C8102E]">0₫</span>
      </div>
      <button id="cart-checkout-btn" type="button" class="w-full bg-[#C8102E] hover:bg-[#9E0B23] text-white font-bold text-xs sm:text-sm py-2.5 rounded-lg transition">
        Gửi đơn đặt lịch lắp đặt
      </button>
    </div>
  </aside>

  <!-- =====================================================================
       HỘP THÔNG BÁO TOAST (KHÔNG DÙNG ALERT)
       ===================================================================== -->
  <div id="toast-box" class="fixed top-20 right-3 z-[100] max-w-xs sm:max-w-sm pointer-events-none space-y-2"></div>

  <!-- =====================================================================
       JAVASCRIPT XỬ LÝ DỮ LIỆU SẢN PHẨM, TÌM KIẾM, SLIDER, GIỎ HÀNG & FORM
       ===================================================================== -->
  <script>
    // ---------------------------------------------------------------------
    // 1. HÀM TẠO LINK ẢNH GOOGLE DRIVE ỔN ĐỊNH + DỰ PHÒNG FALLBACK
    // ---------------------------------------------------------------------
    function gdriveUrl(fileId, width = 800) {
      return `https://lh3.googleusercontent.com/d/${fileId}=w${width}`;
    }

    function handleDriveImgError(imgEl, fallbackText) {
      const step = parseInt(imgEl.dataset.fallbackStep || '0', 10);
      const id = imgEl.dataset.gdrive;
      if (step === 0 && id) {
        imgEl.dataset.fallbackStep = '1';
        imgEl.src = `https://drive.google.com/thumbnail?id=${id}&sz=w800`;
      } else if (step === 1) {
        imgEl.dataset.fallbackStep = '2';
        imgEl.src = `https://placehold.co/600x600/1F2128/F8FAFC?text=${encodeURIComponent(fallbackText || 'Thien Phuc Auto')}`;
      }
    }

    function formatVND(amount) {
      return amount.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + '₫';
    }

    // ---------------------------------------------------------------------
    // 2. DANH SÁCH TOÀN BỘ SẢN PHẨM CHÍNH XÁC THEO DANH MỤC & ẢNH CUNG CẤP
    // ---------------------------------------------------------------------
    const PRODUCTS = [
      // === NHÓM 1: MÀN HÌNH & ÂM THANH ===
      {
        id: 'sp-01',
        cat: 'man-hinh',
        sub: 'Màn hình Android ô tô',
        name: 'Màn Hình Z100 Zestech',
        gdriveId: '1LzU7l66kXTclnBLUJcEV1PgZ9s0lRwNg',
        originalPrice: 8400000,
        salePrice: 7400000,
        warranty: 'Bảo hành điện tử 24 tháng',
        desc: 'Màn hình Android Zestech Z100 chính hãng, điều khiển giọng nói Kiki thông minh, tích hợp bản đồ cảnh báo tốc độ, tặng kèm quà tặng hấp dẫn khi lắp tại Thiên Phúc Auto.'
      },
      {
        id: 'sp-02',
        cat: 'man-hinh',
        sub: 'Màn hình Android ô tô',
        name: 'Màn Hình DVD Android OledPro A3 PlaTinum',
        gdriveId: '1tZC9e54fy_V52g31HKq3MqvNLmComkRC',
        originalPrice: 4500000,
        salePrice: 2990000,
        warranty: 'Bảo hành chính hãng 18 tháng',
        desc: 'Dòng màn hình Android quốc dân tầm giá tốt, màn hình QLED sắc nét, chạy đa nhiệm mượt mà, hỗ trợ kết nối 4G, Apple CarPlay và camera lùi/360.'
      },
      {
        id: 'sp-03',
        cat: 'man-hinh',
        sub: 'Màn hình Android ô tô',
        name: 'Màn hình ô tô thông minh Gotech G3',
        gdriveId: '14rvKFzdePxGGwnTkt-nEpg1_Q_9NoPvF',
        originalPrice: 6200000,
        salePrice: 5700000,
        warranty: 'Bảo hành 24 tháng 1 đổi 1',
        desc: 'Màn hình thông minh Gotech G3 cấu hình chip 8 nhân ổn định, tích hợp trợ lý Gotech GPT, giải trí đa phương tiện không giới hạn, lắp đặt cắm giắc zin 100%.'
      },
      {
        id: 'sp-04',
        cat: 'man-hinh',
        sub: 'Màn hình Android ô tô',
        name: 'Màn Hình Teyes CC4 Pro',
        gdriveId: '1TaiIihAQVy2N-zHEvZw99XhYloiNvsxv',
        originalPrice: 25990000,
        salePrice: 22990000,
        warranty: 'Bảo hành chính hãng 24 tháng',
        desc: 'Siêu phẩm màn hình Android phân khúc cao cấp Teyes CC4 Pro: màn hình 2K siêu nét, hiệu ứng 3D sống động, chip xử lý âm thanh DSP cao cấp cho trải nghiệm đỉnh cao.'
      },
      {
        id: 'sp-05',
        cat: 'man-hinh',
        sub: 'Android Box ô tô',
        name: 'Android Box Texpad TP650 Plus',
        gdriveId: '1lzzCpPziESmFucaObp6M-ZVho3eYKE8q',
        originalPrice: 7800000,
        salePrice: 6800000,
        warranty: 'Bảo hành 24 tháng',
        desc: 'Biến màn hình zin theo xe thành màn hình Android thông minh chỉ trong 10 giây qua cổng USB CarPlay. Giữ nguyên 100% màn hình và âm thanh nguyên bản.'
      },
      {
        id: 'sp-06',
        cat: 'man-hinh',
        sub: 'Độ loa & Âm thanh',
        name: 'Loa Sub ô tô Audison APBX 10DS',
        gdriveId: '1H3diUFgbZoVctUdN1hFFoMQdDNXvrvdT',
        originalPrice: 10000000,
        salePrice: 8500000,
        warranty: 'Bảo hành chính hãng 24 tháng',
        desc: 'Loa Sub hơi cao cấp thương hiệu Audison (Ý), cho dải âm trầm sâu, chắc gọn và uy lực, thiết kế thùng siêu mỏng tối ưu không gian khoang xe.'
      },
      {
        id: 'sp-07',
        cat: 'man-hinh',
        sub: 'Độ loa & Âm thanh',
        name: 'Loa cánh Rainbow SL C6.2',
        gdriveId: '1lFGu32Ejw8_AWZ4Ip2LHSZwxm7kz-GNt',
        originalPrice: 7000000,
        salePrice: 6600000,
        warranty: 'Bảo hành chính hãng 24 tháng',
        desc: 'Loa cánh 2 đường tiếng thương hiệu Rainbow (Đức), tái tạo giọng hát trong trẻo, chi tiết sắc nét, lắp vừa vặn vị trí zin cánh cửa xe.'
      },

      // === NHÓM 2: CAMERA & THIẾT BỊ AN TOÀN ===
      {
        id: 'sp-08',
        cat: 'camera',
        sub: 'Camera hành trình',
        name: 'Camera hành trình Vietmap S720',
        gdriveId: '1rJTqf-IudE7Z-I9PNF_d9SloT7XOeYuR',
        originalPrice: 4490000,
        salePrice: 3990000,
        warranty: 'Bảo hành chính hãng 12 tháng',
        desc: 'Camera hành trình ghi hình kép trước 4K siêu nét & sau Full HD, tích hợp cảnh báo biển báo giao thông bằng giọng nói chuẩn xác từ dữ liệu Vietmap.'
      },
      {
        id: 'sp-09',
        cat: 'camera',
        sub: 'Camera hành trình',
        name: 'Camera hành trình 70mai A800SE SpeedEye',
        gdriveId: '1y7tzFaEj9B0_47ZOA7vFBUIIRW_DzdW-',
        originalPrice: 3990000,
        salePrice: 3590000,
        warranty: 'Bảo hành chính hãng 12 tháng',
        desc: 'Camera hành trình 70mai A800SE ghi hình chuẩn 4K UHD sắc nét ngày đêm, tích hợp GPS, cảnh báo lái xe an toàn ADAS và kết nối App điện thoại nhanh chóng.'
      },
      {
        id: 'sp-10',
        cat: 'camera',
        sub: 'Camera 360 độ ô tô',
        name: 'Camera 360 ô tô TexPad Zone 4 Plus',
        gdriveId: '1cVhdCOBPo1PBcysohPNzWues-typv640',
        originalPrice: 16560000,
        salePrice: 13800000,
        warranty: 'Bảo hành 24 tháng',
        desc: 'Hệ thống 4 mắt camera Sony sắc nét toàn cảnh xóa sạch điểm mù xung quanh xe, kiêm ghi hình hành trình 4 phía, cắm giắc zin an toàn cho mọi dòng xe.'
      },
      {
        id: 'sp-11',
        cat: 'camera',
        sub: 'Cảm biến áp suất lốp',
        name: 'Cảm Biến Áp Suất Lốp Ô Tô TexPad TX900',
        gdriveId: '1grVSNuxtImpuFVIvnDrUikuaaJ00GA2Q',
        originalPrice: 3000000,
        salePrice: 2700000,
        warranty: 'Bảo hành 36 tháng',
        desc: 'Sử dụng chip cảm biến Infineon của Đức, 4 van gắn trong bền bỉ, cảnh báo tức thì khi lốp non hơi hoặc quá nhiệt giúp bảo vệ an toàn trên mọi cung đường.'
      },
      {
        id: 'sp-12',
        cat: 'camera',
        sub: 'Cảm biến va chạm',
        name: 'Cảm biến lùi TexPad Zone 3 Sensor',
        gdriveId: '1QrWiXWd-GC15sU3o5Y8jpiheFbtMyVTp',
        originalPrice: 2500000,
        salePrice: 2000000,
        warranty: 'Bảo hành 24 tháng',
        desc: 'Cảm biến cảnh báo vật cản phía trước/sau chính xác cao, âm thanh cảnh báo theo khoảng cách giúp lùi đỗ xe trong hẻm nhỏ dễ dàng, hạn chế trầy xước cản xe.'
      },

      // === NHÓM 3: NỘI THẤT & TIỆN NGHI TRONG XE ===
      {
        id: 'sp-13',
        cat: 'noi-that',
        sub: 'Bọc ghế da ô tô',
        name: 'Bọc Ghế Da Ô Tô Nappa',
        gdriveId: '1gHpjY5t6n2WyMBIHO5VSk-S3-QT46akc',
        originalPrice: 9000000,
        salePrice: 8000000,
        warranty: 'Bảo hành da 36 tháng',
        desc: 'Chất liệu da Nappa cao cấp siêu mềm mịn, thoáng khí, không mùi, may đo ôm form zin từng dòng xe mang lại khoang nội thất sang trọng chuẩn xe sang.'
      },
      {
        id: 'sp-14',
        cat: 'noi-that',
        sub: 'Bọc ghế da ô tô',
        name: 'Bọc ghế da công nghiệp cho ô tô',
        gdriveId: '1Nb5-cO3brIj2ezYl0DM2FeToraLmQPUN',
        originalPrice: 5500000,
        salePrice: 4800000,
        warranty: 'Bảo hành da 24 tháng',
        desc: 'Da công nghiệp loại 1 chống bám bẩn, dễ vệ sinh, bền màu trước khí hậu nóng ẩm miền Trung, đa dạng phối màu thể thao theo yêu cầu.'
      },
      {
        id: 'sp-15',
        cat: 'noi-that',
        sub: 'Thảm lót sàn',
        name: 'Thảm Lót Sàn ô tô Kata',
        gdriveId: '1lg3cEcllr-CQMEXT4vCo3EIiejl74Ip2',
        originalPrice: 2290000,
        salePrice: 1990000,
        warranty: 'Bảo hành 24 tháng',
        desc: 'Thảm lót sàn Kata cắt CNC chuẩn kích thước từng đời xe, chất liệu PVC nguyên sinh an toàn không mùi, chống trơn trượt, dễ xịt rửa vệ sinh.'
      },
      {
        id: 'sp-16',
        cat: 'noi-that',
        sub: 'Thảm lót sàn',
        name: 'Thảm lót sàn ô tô Kardo',
        gdriveId: '1AWSosI9HzvhRmlz5FkRY0CCtgurHa-A6',
        originalPrice: 2400000,
        salePrice: 2000000,
        warranty: 'Bảo hành 18 tháng',
        desc: 'Thảm khuôn đúc TPE cao cấp thương hiệu Kardo, thành thảm cao chống tràn nước và bụi bẩn tuyệt đối, ôm khít sàn xe sang trọng, độ bền trên 5 năm.'
      },
      {
        id: 'sp-17',
        cat: 'noi-that',
        sub: 'Độ trần sao',
        name: 'Led trần sao rơi (360 bóng)',
        gdriveId: '1DG7Gt4dP9Zhkc4D1NexfMX48CtneVjOA',
        originalPrice: 4500000,
        salePrice: 3800000,
        warranty: 'Bảo hành 24 tháng',
        desc: 'Hệ thống 360 sợi quang đổi 64 màu kết hợp hiệu ứng sao băng rơi lung linh điều khiển qua App điện thoại, tạo không gian thư giãn đẳng cấp như Rolls-Royce.'
      },
      {
        id: 'sp-18',
        cat: 'noi-that',
        sub: 'Cửa hít tự động',
        name: 'Cửa hít ô tô tự động Master Door',
        gdriveId: '1Yu_EACTGqjhRSOd1hFlC5PZKncWrW1nW',
        originalPrice: 16000000,
        salePrice: 14000000,
        warranty: 'Bảo hành 36 tháng',
        desc: 'Đóng cửa nhẹ nhàng êm ái không gây tiếng ồn, cảm biến chống kẹt thông minh bảo vệ trẻ nhỏ, lắp đặt Plug & Play giữ zin 100% cơ cấu khóa cửa xe.'
      },
      {
        id: 'sp-19',
        cat: 'noi-that',
        sub: 'Đề nổ từ xa Smartkey',
        name: 'Smartkey Ô Tô DSmart - Chìa Khóa Thông Minh Thế Hệ Mới',
        gdriveId: '16-iOHohmiLJS43Rglte04zGcrSRyZvlT',
        originalPrice: 6500000,
        salePrice: 5500000,
        warranty: 'Bảo hành 24 tháng',
        desc: 'Nâng cấp nút bấm Start/Stop, đề nổ làm mát khoang xe từ xa cực tiện lợi cho mùa nắng nóng, tự động khóa/mở cửa khi lại gần hoặc rời xa xe.'
      },

      // === NHÓM 4: ĐỘ ĐÈN & NGOẠI THẤT ===
      {
        id: 'sp-20',
        cat: 'do-den',
        sub: 'Độ đèn tăng sáng',
        name: 'Đèn bi Laser Mini Xlight F+ Ultra',
        gdriveId: '1cJXv9u8ruNaqqHia9vMtct-HHPs81cwm',
        originalPrice: 11500000,
        salePrice: 10500000,
        warranty: 'Bảo hành chính hãng 24 tháng',
        desc: 'Bi Laser Mini X-Light F+ Ultra kích thước 1.8 inch nhỏ gọn chuyên trị chóa đèn hẹp, ánh sáng Cos rộng bám đường, pha Laser chiếu xa vượt trội không gây chói mắt xe đối diện.'
      },
      {
        id: 'sp-21',
        cat: 'do-den',
        sub: 'Đèn LED nội thất',
        name: 'Bộ đèn LED khoang nội thất Ambient light V3 cao cấp',
        gdriveId: '1RyV6gmXqICgSLpfOFsGL2SHiPeZ6agkx',
        originalPrice: 5500000,
        salePrice: 4500000,
        warranty: 'Bảo hành 18 tháng',
        desc: 'Bộ đèn LED viền nội thất Ambient Light V3 với 18 chi tiết phát sáng sắc nét, hiệu ứng chạy màu nước chảy, nháy theo nhịp nhạc điều chỉnh dễ dàng qua điện thoại.'
      },
      {
        id: 'sp-22',
        cat: 'do-den',
        sub: 'Dán phim cách nhiệt',
        name: 'Phim Cách Nhiệt 3M CR20 Cho Kính Sườn Giữa Xe Ô Tô',
        gdriveId: '1yTAntL8hY5wy3nkVgvMleeqsfP_MZVpV',
        originalPrice: 2600000,
        salePrice: 2000000,
        warranty: 'Bảo hành điện tử 10 năm',
        desc: 'Phim cách nhiệt 3M Crystalline CR20 công nghệ quang học 200 lớp chính hãng Mỹ, loại bỏ 99.9% tia UV, cản nhiệt vượt trội, tạo không gian riêng tư mát mẻ.'
      },
      {
        id: 'sp-23',
        cat: 'do-den',
        sub: 'Phụ kiện trang trí',
        name: 'Vè che mưa xe Chevrolet Aveo (2011-2025) ABS cao cấp viền Inox',
        gdriveId: '1ulCe8i9-TnMJLsFirqc7Wa8p4zA3Q61I',
        originalPrice: 580000,
        salePrice: 450000,
        warranty: 'Bảo hành keo dán 12 tháng',
        desc: 'Bộ 4 chi tiết vè che mưa nhựa ABS nguyên sinh dẻo bền, viền nẹp Inox sáng bóng sang trọng, giúp hé kính thông gió khi trời mưa không lo nước tạt vào khoang xe.'
      }
    ];

    // ---------------------------------------------------------------------
    // 3. DANH SÁCH 10 ẢNH THI CÔNG THỰC TẾ TẠI XƯỞNG
    // ---------------------------------------------------------------------
    const REAL_GALLERY = [
      { id: '1MNb6aSWUDnvmTpBsEkFSINoWqw-baB8F', title: 'Lắp đặt hoàn thiện trang bị nội thất ô tô tại Thiên Phúc Auto' },
      { id: '1-cOVeygdnAjZKZh9qKAqkYu9_A0Oq5ZG', title: 'Thi công nâng cấp phụ kiện chính hãng chuẩn giắc zin' },
      { id: '1zAxv0NsNXjnYdAxOqhk7UV7Vyu0G12i8', title: 'Nâng cấp màn hình & tiện nghi công nghệ trên xe khách hàng' },
      { id: '1BGTBC42ViRdZ_x7rtrHaCT2MAGS8W1_3', title: 'Hoàn thiện hạng mục độ đèn & tăng sáng tại xưởng' },
      { id: '1rkxNAaXAOtlq8cc2EfadGJZhEwicVsaQ', title: 'Thi công hệ thống âm thanh & chăm sóc khoang nội thất' },
      { id: '1k6BtZB1YwuObW0aXq4DTPIi4OwntG4rv', title: 'Lắp đặt camera an toàn & thiết bị hỗ trợ lái xe' },
      { id: '1n8yc-U7EmXg2r21HtTsMaFVM1-jthRQx', title: 'Bọc ghế da & hoàn thiện thảm lót sàn ôm form chuẩn xác' },
      { id: '1joDyCJEgLyoIp4Sofge_dGFmTln2Y1V-', title: 'Dán phim cách nhiệt & chăm sóc ngoại thất chuyên sâu' },
      { id: '1dVHP6XVChVjierGMDZE3IwHHKs0Kh0Jm', title: 'Kỹ thuật viên kiểm tra căn chỉnh chi tiết trước khi bàn giao' },
      { id: '152EvEMm724f4NKb5hm0b65odkey_FCYX', title: 'Bàn giao xe sau khi nâng cấp hoàn thiện tại Thiên Phúc Auto' }
    ];

    // ---------------------------------------------------------------------
    // 4. DANH MỤC CÁC BÀI VIẾT TIN TỨC TRANG CHỦ
    // ---------------------------------------------------------------------
    const NEWS_ARTICLES = [
      {
        id: 'news-1',
        title: 'Kinh nghiệm chọn màn hình Android ô tô phù hợp nhu cầu và ngân sách',
        date: '05/12/2026',
        gdriveId: '1LzU7l66kXTclnBLUJcEV1PgZ9s0lRwNg',
        summary: 'So sánh chi tiết các dòng màn hình Zestech, OledPro, Gotech, Teyes và Android Box giúp chủ xe chọn đúng cấu hình mượt mà nhất.',
        content: `
          <p class="mb-3">Nâng cấp màn hình Android hoặc Android Box là hạng mục được nhiều chủ xe ưu tiên hàng đầu nhờ sự tiện lợi: ra lệnh giọng nói rảnh tay, dẫn đường cảnh báo tốc độ và giải trí đa phương tiện.</p>
          <p class="mb-3"><strong>1. Tầm giá phổ thông (3 - 6 triệu):</strong> OledPro A3 Platinum hoặc Gotech G3 là lựa chọn tối ưu, đáp ứng đầy đủ nhu cầu nghe nhạc, xem bản đồ và kết nối camera lùi.</p>
          <p class="mb-3"><strong>2. Tầm trung &amp; cao cấp (7 - 23 triệu):</strong> Zestech Z100, Teyes CC4 Pro hoặc Android Box TexPad TP650 Plus (giữ màn zin) mang lại tốc độ xử lý nhanh, màn hình QLED/2K siêu nét và âm thanh DSP vượt trội.</p>
          <p>Tại <strong>Thiên Phúc Auto (186 Phan Thúc Duyện, Điện Bàn)</strong>, toàn bộ màn hình đều sử dụng mặt dưỡng và giắc cắm zin 100%, không cắt đấu dây điện xe.</p>
        `
      },
      {
        id: 'news-2',
        title: 'Vì sao nên dán phim cách nhiệt 3M Crystalline chính hãng cho ô tô?',
        date: '28/11/2026',
        gdriveId: '1yTAntL8hY5wy3nkVgvMleeqsfP_MZVpV',
        summary: 'Khí hậu nắng gắt tại Đà Nẵng - Quảng Nam đòi hỏi phim cách nhiệt có khả năng cản tia hồng ngoại và tia UV vượt trội.',
        content: `
          <p class="mb-3">Với điều kiện thời tiết nắng nóng kéo dài tại khu vực miền Trung, khoang nội thất ô tô dễ bị hầm nóng, nhanh bạc màu taplo và gây hại da nếu không dán phim cách nhiệt đạt chuẩn.</p>
          <p class="mb-3"><strong>Phim cách nhiệt 3M Crystalline (CR60, CR40, CR20)</strong> nổi bật nhờ công nghệ quang học 200 lớp phi kim loại: không cản sóng GPS/4G, loại bỏ đến 99.9% tia UV và bảo hành điện tử chính hãng 10 năm.</p>
          <p>Ghé ngay Thiên Phúc Auto để được đo test thông số cản nhiệt trực tiếp bằng máy chuyên dụng trước khi thi công.</p>
        `
      },
      {
        id: 'news-3',
        title: 'Độ loa ô tô & nâng cấp âm thanh giữ zin điện xe cần lưu ý gì?',
        date: '19/11/2026',
        gdriveId: '1H3diUFgbZoVctUdN1hFFoMQdDNXvrvdT',
        summary: 'Bí quyết nâng cấp loa cánh Rainbow, loa Sub Audison cho âm bass chắc gọn, giọng hát tách bạch mà vẫn bảo toàn thẩm mỹ nội thất.',
        content: `
          <p class="mb-3">Hệ thống loa nguyên bản trên nhiều dòng xe phổ thông thường bị thiếu dải trầm (bass) và âm trung chưa rõ nét. Việc nâng cấp thêm loa Sub Audison kết hợp cặp loa cánh Rainbow giúp cải thiện rõ rệt trải nghiệm âm nhạc.</p>
          <p class="mb-3">Quy trình độ loa chuẩn tại Thiên Phúc Auto luôn gồm: kiểm tra hệ thống âm thanh gốc, tư vấn phối ghép hợp gu nhạc, thi công đi dây có cầu chì bảo vệ riêng và căn chỉnh kỹ lưỡng trên nhiều thể loại nhạc trước khi bàn giao.</p>
        `
      },
      {
        id: 'news-4',
        title: 'Combo an toàn cần thiết cho xe mới: Camera 360, Camera hành trình & TPMS',
        date: '10/11/2026',
        gdriveId: '1cVhdCOBPo1PBcysohPNzWues-typv640',
        summary: 'Trang bị đầy đủ mắt thần quan sát toàn cảnh và cảm biến áp suất lốp giúp các bác tài vững tay lái trong phố đông và đường trường.',
        content: `
          <p class="mb-3">Để mỗi hành trình luôn an tâm tuyệt đối, bộ 3 thiết bị an toàn được khuyên lắp ngay khi nhận xe gồm:</p>
          <ul class="list-disc pl-5 space-y-1.5 mb-3">
            <li><strong>Camera hành trình Vietmap S720 / 70mai A800SE:</strong> Ghi hình 4K rõ biển số, lưu bằng chứng quan trọng và cảnh báo tốc độ.</li>
            <li><strong>Camera 360 TexPad Zone 4 Plus:</strong> Xóa điểm mù 4 phía, dễ dàng đi vào ngõ hẹp và cập lề không trầy mâm.</li>
            <li><strong>Cảm biến áp suất lốp TexPad TX900:</strong> Theo dõi áp suất và nhiệt độ 4 bánh liên tục theo thời gian thực.</li>
          </ul>
          <p>Liên hệ Hotline <strong>0828.131.289</strong> để nhận báo giá gói combo ưu đãi giảm sâu tại Thiên Phúc Auto.</p>
        `
      }
    ];

    // ---------------------------------------------------------------------
    // 5. HIỂN THỊ DANH SÁCH SẢN PHẨM CHUẨN FLATSOME
    // ---------------------------------------------------------------------
    function createProductCardHTML(p) {
      const discountPercent = Math.round(((p.originalPrice - p.salePrice) / p.originalPrice) * 100);
      return `
        <article class="product-card group">
          <div class="relative aspect-square bg-white overflow-hidden cursor-pointer border-b border-gray-100" onclick="openProductModal('${p.id}')">
            ${discountPercent > 0 ? `<span class="flatsome-sale-badge">-${discountPercent}%</span>` : ''}
            <img
              src="${gdriveUrl(p.gdriveId, 600)}"
              alt="${p.name}"
              loading="lazy"
              data-gdrive="${p.gdriveId}"
              onerror="handleDriveImgError(this, '${p.name.replace(/'/g, '')}')"
              class="w-full h-full object-contain p-2 sm:p-3 group-hover:scale-105 transition duration-300"
            />
          </div>

          <div class="p-2.5 sm:p-3 flex flex-col flex-1 justify-between gap-2">
            <div>
              <p class="text-[10px] text-gray-400 uppercase tracking-wide mb-0.5 truncate">${p.sub}</p>
              <h3
                onclick="openProductModal('${p.id}')"
                class="text-[12px] sm:text-[13px] font-medium text-gray-800 hover:text-[#C8102E] leading-snug break-words cursor-pointer transition"
              >
                ${p.name}
              </h3>
            </div>

            <div class="pt-1 space-y-2">
              <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">
                <span class="text-[11px] sm:text-xs text-gray-400 line-through">${formatVND(p.originalPrice)}</span>
                <span class="text-[13px] sm:text-sm font-bold text-[#C8102E]">${formatVND(p.salePrice)}</span>
              </div>

              <div class="grid grid-cols-2 gap-1.5">
                <button
                  type="button"
                  onclick="addToCart('${p.id}')"
                  class="bg-[#C8102E] hover:bg-[#9E0B23] text-white text-[11px] font-semibold py-1.5 px-2 rounded transition text-center"
                >
                  Thêm giỏ
                </button>
                <button
                  type="button"
                  onclick="openProductModal('${p.id}')"
                  class="bg-gray-100 hover:bg-gray-200 text-gray-800 text-[11px] font-semibold py-1.5 px-2 rounded transition text-center"
                >
                  Chi tiết
                </button>
              </div>
            </div>
          </div>
        </article>
      `;
    }

    function renderCategoryGrid(catKey, subFilter = 'all') {
      const container = document.getElementById(`grid-${catKey}`);
      if (!container) return;
      const items = PRODUCTS.filter(p => p.cat === catKey && (subFilter === 'all' || p.sub === subFilter));
      container.innerHTML = items.map(createProductCardHTML).join('');
    }

    function filterCategory(catKey, subFilter) {
      renderCategoryGrid(catKey, subFilter);
      const tabGroup = document.querySelector(`[data-filter-group="${catKey}"]`);
      if (tabGroup) {
        tabGroup.querySelectorAll('.filter-tab').forEach(btn => {
          const isMatch = btn.dataset.sub === subFilter;
          btn.className = isMatch
            ? 'filter-tab active shrink-0 px-2.5 py-1 rounded text-[11px] sm:text-xs font-semibold bg-[#C8102E] text-white transition'
            : 'filter-tab shrink-0 px-2.5 py-1 rounded text-[11px] sm:text-xs font-medium bg-white border border-gray-200 text-gray-700 hover:border-[#C8102E] hover:text-[#C8102E] transition';
        });
      }
    }

    // ---------------------------------------------------------------------
    // 6. HIỂN THỊ THƯ VIỆN ẢNH THỰC TẾ & BÀI VIẾT TIN TỨC
    // ---------------------------------------------------------------------
    function renderRealGallery() {
      const grid = document.getElementById('real-gallery-grid');
      if (!grid) return;
      grid.innerHTML = REAL_GALLERY.map(item => `
        <div
          onclick="openLightbox('${item.id}', '${item.title.replace(/'/g, "\\'")}')"
          class="group relative aspect-[4/3] rounded-lg overflow-hidden border border-gray-200 bg-gray-100 cursor-pointer shadow-sm"
        >
          <img
            src="${gdriveUrl(item.id, 600)}"
            alt="${item.title}"
            loading="lazy"
            data-gdrive="${item.id}"
            onerror="handleDriveImgError(this, 'Anh thuc te')"
            class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
          />
          <div class="absolute inset-x-0 bottom-0 bg-gradient-to-t from-black/75 via-black/30 to-transparent p-2 opacity-0 group-hover:opacity-100 transition">
            <p class="text-[11px] text-white leading-tight line-clamp-2">${item.title}</p>
          </div>
        </div>
      `).join('');
    }

    function renderNews() {
      const grid = document.getElementById('news-grid');
      if (!grid) return;
      grid.innerHTML = NEWS_ARTICLES.map(art => `
        <article
          onclick="openArticleModal('${art.id}')"
          class="bg-white rounded-xl border border-gray-200 overflow-hidden shadow-sm hover:shadow-md transition cursor-pointer flex flex-col group"
        >
          <div class="aspect-[16/10] bg-gray-100 overflow-hidden border-b border-gray-100">
            <img
              src="${gdriveUrl(art.gdriveId, 600)}"
              alt="${art.title}"
              loading="lazy"
              data-gdrive="${art.gdriveId}"
              onerror="handleDriveImgError(this, 'Tin tuc')"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
            />
          </div>
          <div class="p-3.5 flex flex-col flex-1">
            <span class="text-[11px] text-gray-400 mb-1">${art.date} • Thiên Phúc Auto</span>
            <h3 class="text-xs sm:text-sm font-bold text-gray-900 group-hover:text-[#C8102E] leading-snug mb-1.5 transition">
              ${art.title}
            </h3>
            <p class="text-[11px] sm:text-xs text-gray-600 leading-relaxed flex-1">
              ${art.summary}
            </p>
            <span class="mt-2.5 inline-flex items-center gap-1 text-xs font-semibold text-[#C8102E]">
              Đọc chi tiết
              <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/></svg>
            </span>
          </div>
        </article>
      `).join('');
    }

    // ---------------------------------------------------------------------
    // 7. SLIDER BANNER TỰ TRƯỢT 3 GIÂY + HỖ TRỢ VUỐT CẢM ỨNG MOBILE
    // ---------------------------------------------------------------------
    let currentSlide = 0;
    let slideTimer = null;

    function showSlide(index) {
      const slides = document.querySelectorAll('.hero-slide');
      const dots = document.querySelectorAll('.slider-dot');
      if (!slides.length) return;

      currentSlide = (index + slides.length) % slides.length;
      slides.forEach((s, i) => s.classList.toggle('active', i === currentSlide));
      dots.forEach((d, i) => {
        if (i === currentSlide) {
          d.classList.add('w-6', 'bg-[#C8102E]');
          d.classList.remove('w-2.5', 'bg-white/60');
        } else {
          d.classList.remove('w-6', 'bg-[#C8102E]');
          d.classList.add('w-2.5', 'bg-white/60');
        }
      });
    }

    function startAutoSlide() {
      stopAutoSlide();
      slideTimer = setInterval(() => {
        showSlide(currentSlide + 1);
      }, 3000); // Tự trượt đúng 3 giây
    }

    function stopAutoSlide() {
      if (slideTimer) {
        clearInterval(slideTimer);
        slideTimer = null;
      }
    }

    // ---------------------------------------------------------------------
    // 8. GIỎ HÀNG & THÔNG BÁO TOAST
    // ---------------------------------------------------------------------
    let cart = [];

    function showToast(message, type = 'success') {
      const box = document.getElementById('toast-box');
      const el = document.createElement('div');
      const bg = type === 'success' ? 'bg-[#141417] border-l-4 border-[#C8102E]' : 'bg-red-700';
      el.className = `${bg} text-white text-xs sm:text-sm font-medium px-4 py-3 rounded-lg shadow-xl pointer-events-auto transition-all`;
      el.textContent = message;
      box.appendChild(el);
      setTimeout(() => {
        el.style.opacity = '0';
        setTimeout(() => el.remove(), 300);
      }, 3200);
    }

    function addToCart(productId) {
      const prod = PRODUCTS.find(p => p.id === productId);
      if (!prod) return;
      const existing = cart.find(item => item.id === productId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...prod, qty: 1 });
      }
      updateCartUI();
      showToast(`Đã thêm "${prod.name}" vào giỏ hàng.`);
    }

    function updateCartQty(productId, delta) {
      const idx = cart.findIndex(item => item.id === productId);
      if (idx === -1) return;
      cart[idx].qty += delta;
      if (cart[idx].qty <= 0) {
        cart.splice(idx, 1);
      }
      updateCartUI();
    }

    function updateCartUI() {
      const badge = document.getElementById('cart-count-badge');
      const list = document.getElementById('cart-items-list');
      const totalEl = document.getElementById('cart-total-price');

      const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
      const totalPrice = cart.reduce((sum, item) => sum + item.salePrice * item.qty, 0);

      badge.textContent = totalQty;
      totalEl.textContent = formatVND(totalPrice);

      if (cart.length === 0) {
        list.innerHTML = `
          <div class="py-12 text-center text-gray-400">
            <svg class="w-12 h-12 mx-auto mb-2 opacity-40" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"/></svg>
            <p class="text-xs sm:text-sm font-medium">Giỏ hàng của bạn đang trống</p>
          </div>
        `;
        return;
      }

      list.innerHTML = cart.map(item => `
        <div class="py-3 flex gap-3 items-center">
          <img
            src="${gdriveUrl(item.gdriveId, 200)}"
            alt="${item.name}"
            data-gdrive="${item.gdriveId}"
            onerror="handleDriveImgError(this, 'SP')"
            class="w-14 h-14 object-contain rounded border border-gray-200 p-1 shrink-0 bg-white"
          />
          <div class="flex-1 min-w-0">
            <p class="text-xs font-semibold text-gray-900 leading-snug break-words">${item.name}</p>
            <p class="text-xs font-bold text-[#C8102E] mt-0.5">${formatVND(item.salePrice)}</p>
            <div class="flex items-center gap-2 mt-1.5">
              <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-gray-300 text-xs font-bold hover:bg-gray-100">-</button>
              <span class="text-xs font-semibold w-5 text-center">${item.qty}</span>
              <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-gray-300 text-xs font-bold hover:bg-gray-100">+</button>
            </div>
          </div>
        </div>
      `).join('');
    }

    function openCartDrawer() {
      document.getElementById('cart-overlay').classList.remove('hidden');
      document.getElementById('cart-drawer').classList.remove('translate-x-full');
    }

    function closeCartDrawer() {
      document.getElementById('cart-overlay').classList.add('hidden');
      document.getElementById('cart-drawer').classList.add('translate-x-full');
    }

    // ---------------------------------------------------------------------
    // 9. MODAL CHI TIẾT SẢN PHẨM, BÀI VIẾT & LIGHTBOX ẢNH
    // ---------------------------------------------------------------------
    function openProductModal(productId) {
      const p = PRODUCTS.find(item => item.id === productId);
      if (!p) return;
      const discount = Math.round(((p.originalPrice - p.salePrice) / p.originalPrice) * 100);
      const modal = document.getElementById('product-modal');
      const body = document.getElementById('product-modal-body');

      body.innerHTML = `
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 items-start">
          <div class="relative aspect-square bg-gray-50 rounded-lg border border-gray-200 overflow-hidden flex items-center justify-center p-3">
            ${discount > 0 ? `<span class="flatsome-sale-badge">-${discount}%</span>` : ''}
            <img
              src="${gdriveUrl(p.gdriveId, 800)}"
              alt="${p.name}"
              data-gdrive="${p.gdriveId}"
              onerror="handleDriveImgError(this, '${p.name.replace(/'/g, '')}')"
              class="w-full h-full object-contain"
            />
          </div>

          <div class="space-y-3">
            <p class="text-[11px] font-semibold uppercase tracking-wide text-[#C8102E]">${p.sub}</p>
            <h3 class="text-base sm:text-lg font-extrabold text-gray-900 leading-snug">${p.name}</h3>
            <div class="flex items-baseline gap-2.5 py-2 border-y border-gray-100">
              <span class="text-sm text-gray-400 line-through">${formatVND(p.originalPrice)}</span>
              <span class="text-xl font-extrabold text-[#C8102E]">${formatVND(p.salePrice)}</span>
            </div>
            <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">${p.desc}</p>
            <div class="text-xs text-gray-700 bg-gray-50 p-3 rounded-lg border border-gray-100 space-y-1">
              <p><strong>Chế độ bảo hành:</strong> ${p.warranty}</p>
              <p><strong>Lắp đặt:</strong> Miễn phí công lắp đặt tại 186 Phan Thúc Duyện, Điện Bàn, Đà Nẵng.</p>
            </div>
            <div class="grid grid-cols-2 gap-2.5 pt-1">
              <button type="button" onclick="addToCart('${p.id}'); closeProductModal(); openCartDrawer();" class="bg-[#C8102E] hover:bg-[#9E0B23] text-white font-bold text-xs sm:text-sm py-2.5 px-3 rounded-lg transition">
                Thêm vào giỏ hàng
              </button>
              <a href="https://zalo.me/0828131289" target="_blank" rel="noopener noreferrer" class="bg-[#0068FF] hover:bg-[#0052CC] text-white font-bold text-xs sm:text-sm py-2.5 px-3 rounded-lg transition text-center">
                Tư vấn qua Zalo
              </a>
            </div>
          </div>
        </div>
      `;
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeProductModal() {
      const modal = document.getElementById('product-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function openArticleModal(articleId) {
      const art = NEWS_ARTICLES.find(a => a.id === articleId);
      if (!art) return;
      const modal = document.getElementById('article-modal');
      const body = document.getElementById('article-modal-body');

      body.innerHTML = `
        <p class="text-xs text-gray-400 mb-1">${art.date} • Kiến thức nâng cấp xe</p>
        <h3 class="text-lg sm:text-xl font-extrabold text-gray-900 leading-snug mb-3">${art.title}</h3>
        <img
          src="${gdriveUrl(art.gdriveId, 900)}"
          alt="${art.title}"
          data-gdrive="${art.gdriveId}"
          onerror="handleDriveImgError(this, 'Tin tuc')"
          class="w-full max-h-72 object-cover rounded-lg mb-4 border border-gray-200"
        />
        <div class="text-xs sm:text-sm text-gray-700 leading-relaxed">${art.content}</div>
        <div class="mt-5 pt-4 border-t border-gray-100 flex flex-wrap gap-2">
          <a href="#bao-gia" onclick="closeArticleModal()" class="bg-[#C8102E] hover:bg-[#9E0B23] text-white text-xs font-bold px-4 py-2 rounded-lg transition">Đăng ký tư vấn ngay</a>
          <a href="tel:0828131289" class="bg-gray-100 hover:bg-gray-200 text-gray-800 text-xs font-bold px-4 py-2 rounded-lg transition">Hotline: 0828.131.289</a>
        </div>
      `;
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeArticleModal() {
      const modal = document.getElementById('article-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function openLightbox(fileId, caption) {
      const modal = document.getElementById('lightbox-modal');
      const img = document.getElementById('lightbox-img');
      const cap = document.getElementById('lightbox-caption');
      img.dataset.gdrive = fileId;
      img.dataset.fallbackStep = '0';
      img.src = gdriveUrl(fileId, 1400);
      img.onerror = function() { handleDriveImgError(img, caption); };
      cap.textContent = caption;
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeLightbox() {
      const modal = document.getElementById('lightbox-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    // ---------------------------------------------------------------------
    // 10. TÌM KIẾM SẢN PHẨM TRỰC TIẾP TRÊN HEADER
    // ---------------------------------------------------------------------
    function initSearch() {
      const input = document.getElementById('search-input');
      const dropdown = document.getElementById('search-results-dropdown');
      const form = document.getElementById('header-search-form');

      function performSearch(query) {
        const q = query.trim().toLowerCase();
        if (!q) {
          dropdown.classList.add('hidden');
          dropdown.innerHTML = '';
          return;
        }
        const matched = PRODUCTS.filter(p =>
          p.name.toLowerCase().includes(q) ||
          p.sub.toLowerCase().includes(q)
        );
        if (matched.length === 0) {
          dropdown.innerHTML = `<div class="p-3 text-xs text-gray-500 text-center">Không tìm thấy sản phẩm phù hợp với "${query}".</div>`;
        } else {
          dropdown.innerHTML = matched.slice(0, 7).map(p => `
            <div onclick="openProductModal('${p.id}'); document.getElementById('search-results-dropdown').classList.add('hidden');" class="p-2.5 flex items-center gap-3 hover:bg-gray-50 cursor-pointer transition">
              <img src="${gdriveUrl(p.gdriveId, 150)}" alt="${p.name}" data-gdrive="${p.gdriveId}" onerror="handleDriveImgError(this, 'SP')" class="w-11 h-11 object-contain rounded border border-gray-100 p-0.5 shrink-0 bg-white" />
              <div class="min-w-0 flex-1">
                <p class="text-xs font-semibold text-gray-900 leading-snug break-words">${p.name}</p>
                <p class="text-xs font-bold text-[#C8102E] mt-0.5">${formatVND(p.salePrice)}</p>
              </div>
            </div>
          `).join('');
        }
        dropdown.classList.remove('hidden');
      }

      input.addEventListener('input', e => performSearch(e.target.value));
      form.addEventListener('submit', e => {
        e.preventDefault();
        performSearch(input.value);
      });

      document.addEventListener('click', e => {
        if (!form.contains(e.target) && !dropdown.contains(e.target)) {
          dropdown.classList.add('hidden');
        }
      });
    }

    // ---------------------------------------------------------------------
    // 11. KHỞI TẠO TOÀN BỘ SỰ KIỆN KHI TẢI TRANG
    // ---------------------------------------------------------------------
    window.addEventListener('DOMContentLoaded', () => {
      try {
        // Render 4 nhóm sản phẩm
        renderCategoryGrid('man-hinh');
        renderCategoryGrid('camera');
        renderCategoryGrid('noi-that');
        renderCategoryGrid('do-den');

        // Render ảnh thực tế & bài viết
        renderRealGallery();
        renderNews();
        updateCartUI();
        initSearch();

        // Khởi chạy slider tự trượt 3 giây
        startAutoSlide();

        const sliderEl = document.getElementById('hero-slider');
        document.getElementById('slider-prev').addEventListener('click', () => {
          showSlide(currentSlide - 1);
          startAutoSlide();
        });
        document.getElementById('slider-next').addEventListener('click', () => {
          showSlide(currentSlide + 1);
          startAutoSlide();
        });
        document.querySelectorAll('.slider-dot').forEach(dot => {
          dot.addEventListener('click', () => {
            showSlide(parseInt(dot.dataset.slide, 10));
            startAutoSlide();
          });
        });

        // Hỗ trợ vuốt cảm ứng trên điện thoại cho Banner
        let touchStartX = 0;
        sliderEl.addEventListener('touchstart', e => {
          touchStartX = e.changedTouches[0].screenX;
          stopAutoSlide();
        }, { passive: true });
        sliderEl.addEventListener('touchend', e => {
          const diff = touchStartX - e.changedTouches[0].screenX;
          if (Math.abs(diff) > 40) {
            showSlide(diff > 0 ? currentSlide + 1 : currentSlide - 1);
          }
          startAutoSlide();
        }, { passive: true });

        // Mobile Drawer Menu
        const drawer = document.getElementById('mobile-drawer');
        const overlay = document.getElementById('mobile-drawer-overlay');
        function openMobileMenu() {
          overlay.classList.remove('hidden');
          drawer.classList.remove('-translate-x-full');
        }
        function closeMobileMenu() {
          overlay.classList.add('hidden');
          drawer.classList.add('-translate-x-full');
        }
        document.getElementById('mobile-menu-btn').addEventListener('click', openMobileMenu);
        document.getElementById('close-mobile-drawer').addEventListener('click', closeMobileMenu);
        overlay.addEventListener('click', closeMobileMenu);
        document.querySelectorAll('.mobile-nav-link').forEach(link => {
          link.addEventListener('click', closeMobileMenu);
        });
        document.querySelectorAll('.mobile-acc-btn').forEach(btn => {
          btn.addEventListener('click', () => {
            const panel = btn.nextElementSibling;
            const icon = btn.querySelector('svg');
            panel.classList.toggle('hidden');
            icon.classList.toggle('rotate-180');
          });
        });

        // Cart Drawer
        document.getElementById('open-cart-btn').addEventListener('click', openCartDrawer);
        document.getElementById('close-cart-btn').addEventListener('click', closeCartDrawer);
        document.getElementById('cart-overlay').addEventListener('click', closeCartDrawer);
        document.getElementById('cart-checkout-btn').addEventListener('click', () => {
          if (cart.length === 0) {
            showToast('Vui lòng chọn ít nhất 1 sản phẩm trước khi gửi đơn.', 'error');
            return;
          }
          const summary = cart.map(i => `${i.name} (x${i.qty})`).join(', ');
          document.getElementById('q-note').value = `Đặt lắp đặt các sản phẩm: ${summary}`;
          closeCartDrawer();
          document.getElementById('bao-gia').scrollIntoView({ behavior: 'smooth' });
          showToast('Đã chuyển danh sách sản phẩm sang Form đăng ký báo giá!');
        });

        // Modals đóng khi bấm nút X hoặc nền tối
        document.getElementById('close-product-modal').addEventListener('click', closeProductModal);
        document.getElementById('product-modal').addEventListener('click', e => {
          if (e.target.id === 'product-modal') closeProductModal();
        });
        document.getElementById('close-article-modal').addEventListener('click', closeArticleModal);
        document.getElementById('article-modal').addEventListener('click', e => {
          if (e.target.id === 'article-modal') closeArticleModal();
        });
        document.getElementById('close-lightbox').addEventListener('click', closeLightbox);
        document.getElementById('lightbox-modal').addEventListener('click', e => {
          if (e.target.id === 'lightbox-modal') closeLightbox();
        });

        // Xử lý Form Yêu cầu & Báo giá
        document.getElementById('quote-form').addEventListener('submit', e => {
          e.preventDefault();
          const name = document.getElementById('q-name').value.trim();
          const phone = document.getElementById('q-phone').value.trim();
          if (!name || !phone) {
            showToast('Vui lòng nhập đầy đủ Họ tên và Số điện thoại.', 'error');
            return;
          }
          showToast(`Cảm ơn ${name}! Thiên Phúc Auto đã nhận yêu cầu và sẽ gọi lại số ${phone} sớm nhất.`);
          e.target.reset();
        });

      } catch (err) {
        console.error('Lỗi khởi tạo giao diện Thiên Phúc Auto:', err);
      }
    });
  </script>
</body>
</html>
