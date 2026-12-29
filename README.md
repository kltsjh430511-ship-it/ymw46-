<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nguyễn Thuỳ Linh - Portfolio Cá Nhân</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Quicksand:wght@400;500;600;700&family=Playfair+Display:ital,wght@0,700;1,600&display=swap" rel="stylesheet">
    <style>
        * {
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            font-family: 'Quicksand', Arial, sans-serif;
            background-color: #f3e8ff;
            background-image: linear-gradient(135deg, #f3e8ff 0%, #fae8ff 45%, #e9d5ff 100%);
            color: #2e1065;
            line-height: 1.7;
            overflow-x: hidden;
        }

        nav {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            z-index: 100;
            padding: 12px 4%;
            background-color: rgba(255, 255, 255, 0.88);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border-bottom: 2px solid #e9d5ff;
            box-shadow: 0 4px 20px rgba(76, 29, 149, 0.1);
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 10px;
        }

        nav a {
            text-decoration: none;
            color: #4c1d95;
            font-weight: 700;
            font-size: 0.95rem;
            padding: 7px 18px;
            border-radius: 30px;
            transition: all 0.3s ease;
        }

        nav a:hover {
            background-color: #7e22ce;
            color: #ffffff;
            transform: translateY(-2px);
            box-shadow: 0 4px 12px rgba(126, 34, 206, 0.25);
        }

        header {
            position: relative;
            width: 100%;
            min-height: 560px;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            padding: 120px 20px 80px;
            background-color: #581c87;
            background-image: url('https://i.ibb.co/SjfTc5j/IMG-6229.jpg');
            background-size: cover;
            background-position: center;
        }

        .hero-box {
            max-width: 720px;
            padding: 34px 44px;
            background-color: transparent;
            border: 1.5px solid rgba(255, 255, 255, 0.75);
            border-radius: 28px;
        }

        .badge-top {
            display: inline-block;
            background-color: rgba(255, 255, 255, 0.94);
            color: #7e22ce;
            font-weight: 700;
            font-size: 0.9rem;
            letter-spacing: 1.5px;
            text-transform: uppercase;
            padding: 6px 20px;
            border-radius: 30px;
            margin-bottom: 14px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.15);
        }

        header h1 {
            font-family: 'Playfair Display', Georgia, serif;
            font-size: clamp(2.6rem, 6vw, 4.2rem);
            margin: 0;
            color: #ffffff;
            text-shadow: 0 3px 16px rgba(0, 0, 0, 0.75), 0 1px 4px rgba(0, 0, 0, 0.9);
            line-height: 1.2;
        }

        header p {
            margin: 12px 0 0;
            font-size: 1.2rem;
            font-weight: 700;
            color: #ffffff;
            text-shadow: 0 2px 12px rgba(0, 0, 0, 0.8), 0 1px 3px rgba(0, 0, 0, 0.95);
        }

        main {
            width: 100%;
            padding: 28px 4% 60px;
        }

        section {
            width: 100%;
            background-color: rgba(255, 255, 255, 0.88);
            border: 1.5px solid #e9d5ff;
            border-radius: 24px;
            padding: 36px 4%;
            margin-bottom: 32px;
            box-shadow: 0 10px 30px rgba(88, 28, 135, 0.08);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            scroll-margin-top: 85px;
        }

        section:hover {
            transform: translateY(-3px);
            box-shadow: 0 14px 38px rgba(88, 28, 135, 0.12);
        }

        h2 {
            font-family: 'Playfair Display', Georgia, serif;
            font-size: 1.85rem;
            color: #4c1d95;
            margin: 0 0 24px;
            display: flex;
            align-items: center;
            gap: 14px;
        }

        h2::after {
            content: "";
            flex: 1;
            height: 2px;
            background-image: linear-gradient(90deg, #c084fc, transparent);
            border-radius: 2px;
        }

        h3 {
            color: #7e22ce;
            font-size: 1.25rem;
            margin: 30px 0 16px;
        }

        .info-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
            gap: 20px;
        }

        .info-item {
            background-color: #faf5ff;
            padding: 18px 24px;
            border-radius: 16px;
            border: 1px solid #e9d5ff;
        }

        .info-label {
            display: block;
            font-size: 0.85rem;
            font-weight: 700;
            text-transform: uppercase;
            color: #9333ea;
            letter-spacing: 0.5px;
            margin-bottom: 4px;
        }

        .info-value {
            font-size: 1.15rem;
            font-weight: 700;
            color: #4c1d95;
        }

        .traits-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 22px;
        }

        .trait-card {
            background-color: #faf5ff;
            background-image: linear-gradient(145deg, #ffffff, #f3e8ff);
            padding: 24px;
            border-radius: 18px;
            border: 1px solid #d8b4fe;
            transition: all 0.3s ease;
        }

        .trait-card:hover {
            border-color: #a855f7;
            transform: scale(1.015);
        }

        .trait-title {
            font-weight: 700;
            font-size: 1.2rem;
            color: #7e22ce;
            margin-bottom: 8px;
            display: block;
        }

        .hobby-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 28px;
            margin-bottom: 28px;
        }

        .hobby-card {
            background-color: #ffffff;
            border-radius: 20px;
            overflow: hidden;
            border: 1px solid #e9d5ff;
            box-shadow: 0 6px 20px rgba(107, 33, 168, 0.06);
            transition: transform 0.3s ease;
        }

        .hobby-card:hover {
            transform: translateY(-5px);
        }

        .hobby-card img {
            width: 100%;
            height: 300px;
            object-fit: cover;
            display: block;
        }

        .hobby-caption {
            padding: 18px 22px;
            background-color: #faf5ff;
        }

        .hobby-tag {
            font-size: 0.85rem;
            font-weight: 700;
            color: #9333ea;
            text-transform: uppercase;
            letter-spacing: 0.8px;
        }

        .hobby-name {
            margin: 4px 0 0;
            font-size: 1.2rem;
            font-weight: 700;
            color: #4c1d95;
        }

        .video-container {
            position: relative;
            width: 100%;
            aspect-ratio: 16 / 9;
            max-height: 580px;
            border-radius: 18px;
            overflow: hidden;
            box-shadow: 0 10px 28px rgba(76, 29, 149, 0.14);
            border: 3px solid #d8b4fe;
        }

        .video-container iframe {
            position: absolute;
            inset: 0;
            width: 100%;
            height: 100%;
            border: 0;
        }

        .dream-banner {
            background-color: #7e22ce;
            background-image: linear-gradient(135deg, #6b21a8, #9333ea);
            color: #ffffff;
            padding: 22px 28px;
            border-radius: 18px;
            margin-bottom: 22px;
            box-shadow: 0 8px 24px rgba(107, 33, 168, 0.22);
        }

        .dream-banner strong {
            font-size: 1.3rem;
            display: block;
            margin-bottom: 4px;
        }

        .club-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
            gap: 22px;
        }

        .club-card {
            background-color: #faf5ff;
            background-image: linear-gradient(160deg, #ffffff 0%, #f3e8ff 100%);
            border: 1.5px solid #d8b4fe;
            border-radius: 20px;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            box-shadow: 0 6px 18px rgba(107, 33, 168, 0.06);
            transition: transform 0.3s ease, border-color 0.3s ease;
        }

        .club-card:hover {
            transform: translateY(-4px);
            border-color: #9333ea;
        }

        .club-img {
            width: 100%;
            height: 220px;
            object-fit: cover;
            display: block;
        }

        .club-body {
            padding: 20px 22px 22px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            flex: 1;
            gap: 16px;
        }

        .club-tag {
            display: inline-block;
            font-size: 0.78rem;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 0.8px;
            color: #7e22ce;
            background-color: #e9d5ff;
            padding: 4px 12px;
            border-radius: 20px;
            margin-bottom: 10px;
        }

        .club-name {
            margin: 0 0 8px;
            font-size: 1.25rem;
            font-weight: 700;
            color: #4c1d95;
        }

        .club-cap {
            margin: 0;
            font-size: 0.98rem;
            color: #2e1065;
        }

        .club-link {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            text-decoration: none;
            font-weight: 700;
            font-size: 0.95rem;
            padding: 11px 18px;
            border-radius: 14px;
            background-color: #7e22ce;
            background-image: linear-gradient(135deg, #7e22ce, #a855f7);
            color: #ffffff;
            box-shadow: 0 4px 14px rgba(126, 34, 206, 0.22);
            transition: transform 0.25s ease, box-shadow 0.25s ease;
        }

        .club-link:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 20px rgba(126, 34, 206, 0.32);
        }

        .contact-links {
            display: flex;
            flex-wrap: wrap;
            gap: 18px;
        }

        .btn-contact {
            display: inline-flex;
            align-items: center;
            gap: 10px;
            padding: 15px 28px;
            border-radius: 16px;
            text-decoration: none;
            font-weight: 700;
            font-size: 1.05rem;
            transition: all 0.3s ease;
        }

        .btn-fb {
            background-color: #7e22ce;
            background-image: linear-gradient(135deg, #7e22ce, #a855f7);
            color: #ffffff;
            box-shadow: 0 6px 18px rgba(126, 34, 206, 0.25);
        }

        .btn-fb:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 24px rgba(126, 34, 206, 0.35);
        }

        .btn-phone {
            background-color: #faf5ff;
            color: #4c1d95;
            border: 2px solid #c084fc;
        }

        .btn-phone:hover {
            background-color: #f3e8ff;
            transform: translateY(-3px);
        }

        footer {
            width: 100%;
            text-align: center;
            padding: 28px 20px;
            background-color: #e9d5ff;
            color: #4c1d95;
            font-weight: 700;
            font-size: 1rem;
        }

        @media (max-width: 600px) {
            header { min-height: 440px; padding: 110px 16px 60px; }
            .hero-box { padding: 24px 18px; }
            main { padding: 16px 3% 40px; }
            section { padding: 22px 18px; }
            .hobby-card img { height: 220px; }
            .club-img { height: 195px; }
        }
    </style>
</head>
<body>

    <nav>
        <a href="#thongtin">Thông tin</a>
        <a href="#tinhcach">Tính cách</a>
        <a href="#sothich">Sở thích</a>
        <a href="#truongmo">Ước mơ HUST</a>
        <a href="#clb">Câu lạc bộ</a>
        <a href="#lienhe">Liên hệ</a>
    </nav>

    <header>
        <div class="hero-box">
            <span class="badge-top">12A4 • THPT Hòn Gai</span>
            <h1>Nguyễn Thuỳ Linh</h1>
            <p>Chào mừng bạn đến với góc nhỏ đầy sắc tím của mình ✨</p>
        </div>
    </header>

    <main>
        <section id="thongtin">
            <h2>1. Thông tin cá nhân</h2>
            <div class="info-grid">
                <div class="info-item">
                    <span class="info-label">Họ và tên</span>
                    <span class="info-value">Nguyễn Thuỳ Linh</span>
                </div>
                <div class="info-item">
                    <span class="info-label">Lớp</span>
                    <span class="info-value">12A4</span>
                </div>
                <div class="info-item">
                    <span class="info-label">Trường</span>
                    <span class="info-value">THPT Hòn Gai</span>
                </div>
                <div class="info-item">
                    <span class="info-label">Điện thoại</span>
                    <span class="info-value">0936826561</span>
                </div>
            </div>
        </section>

        <section id="tinhcach">
            <h2>2. Tính cách</h2>
            <div class="traits-grid">
                <div class="trait-card">
                    <span class="trait-title">✨ Thân thiện</span>
                    Luôn hòa đồng, vui vẻ và tạo cảm giác thoải mái, gần gũi khi trò chuyện cùng mọi người xung quanh.
                </div>
                <div class="trait-card">
                    <span class="trait-title">💜 Cởi mở</span>
                    Dễ tiếp thu những góc nhìn mới, sẵn sàng lắng nghe, học hỏi và đón nhận thử thách tích cực.
                </div>
                <div class="trait-card">
                    <span class="trait-title">🌟 Có trách nhiệm</span>
                    Luôn tận tâm, nghiêm túc và nỗ lực hoàn thành chu đáo mọi nhiệm vụ trong học tập lẫn tập thể.
                </div>
            </div>
        </section>

        <section id="sothich">
            <h2>3. Sở thích</h2>
            <div class="hobby-grid">
                <div class="hobby-card">
                    <img src="https://i.ibb.co/ccPQMvxg/IMG-6204.jpg" alt="Nhóm nhạc BTS">
                    <div class="hobby-caption">
                        <span class="hobby-tag">Nhóm nhạc yêu thích</span>
                        <p class="hobby-name">BTS (Bangtan Sonyeondan)</p>
                    </div>
                </div>
                <div class="hobby-card">
                    <img src="https://i.ibb.co/wXTtWZ6/IMG-6205.jpg" alt="Bộ phim Harry Potter">
                    <div class="hobby-caption">
                        <span class="hobby-tag">Bộ phim yêu thích</span>
                        <p class="hobby-name">Harry Potter</p>
                    </div>
                </div>
            </div>

            <h3>🎵 Bài hát yêu thích: BTS - Make It Right (feat. Lauv)</h3>
            <div class="video-container">
                <iframe src="https://www.youtube.com/embed/eXBu09fwe3I"
                        title="BTS (방탄소년단) 'Make It Right (feat. Lauv)' Official MV"
                        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
                        allowfullscreen></iframe>
            </div>
        </section>

        <section id="truongmo">
            <h2>4. Trường đại học mơ ước</h2>
            <div class="dream-banner">
                <strong>Đại học Bách khoa Hà Nội (HUST)</strong>
                <span>Mục tiêu chinh phục cánh cổng Bách khoa với môi trường học tập năng động, sáng tạo và hiện đại.</span>
            </div>
            <div class="video-container">
                <iframe src="https://www.youtube.com/embed/PF2_h2UgU6I"
                        title="Tổng quan khuôn viên Đại Học Bách Khoa Hà Nội"
                        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
                        allowfullscreen></iframe>
            </div>
        </section>

        <section id="clb">
            <h2>5. Các câu lạc bộ trường THPT Hòn Gai</h2>
            <div class="club-grid">
                <div class="club-card">
                    <img src="https://i.ibb.co/Q7r3Xbj9/IMG-6825.jpg" alt="Câu lạc bộ múa Lucasta" class="club-img">
                    <div class="club-body">
                        <div>
                            <span class="club-tag">Múa • Gen 10</span>
                            <h3 class="club-name">Câu lạc bộ múa Lucasta</h3>
                            <p class="club-cap">Dịu dàng trong từng nhịp chuyển động, tỏa sáng rực rỡ qua từng tiết mục nghệ thuật đầy cảm xúc.</p>
                        </div>
                        <a href="https://www.tiktok.com/@..lucasta?_r=1&_t=ZS-9CdLoCoxYmb" target="_blank" rel="noopener" class="club-link">
                            Xem TikTok Lucasta
                        </a>
                    </div>
                </div>

                <div class="club-card">
                    <img src="https://i.ibb.co/NdnTRKd7/IMG-6829.jpg" alt="CLB nhảy Crusher Z" class="club-img">
                    <div class="club-body">
                        <div>
                            <span class="club-tag">Nhảy • Gen 10</span>
                            <h3 class="club-name">CLB nhảy Crusher Z</h3>
                            <p class="club-cap">Bùng nổ năng lượng, cá tính mạnh mẽ và khuấy đảo mọi sân khấu học đường bằng những bước nhảy chất lừ.</p>
                        </div>
                        <a href="https://www.tiktok.com/@crzthetrasamset?_r=1&_t=ZS-9CdLqeRaOAb" target="_blank" rel="noopener" class="club-link">
                            Xem TikTok Crusher Z
                        </a>
                    </div>
                </div>

                <div class="club-card">
                    <img src="https://i.ibb.co/1GzxbQtG/IMG-6827.jpg" alt="Hòn Gai 360" class="club-img">
                    <div class="club-body">
                        <div>
                            <span class="club-tag">Nhiếp ảnh &amp; Kỹ thuật số</span>
                            <h3 class="club-name">Hòn Gai 360</h3>
                            <p class="club-cap">Lưu giữ thanh xuân qua từng khung hình, bắt trọn mọi khoảnh khắc đẹp nhất của mái trường Hòn Gai.</p>
                        </div>
                        <a href="https://www.facebook.com/share/1EJGXZTnok/?mibextid=wwXIfr" target="_blank" rel="noopener" class="club-link">
                            Xem Facebook Hòn Gai 360
                        </a>
                    </div>
                </div>

                <div class="club-card">
                    <img src="https://i.ibb.co/S4vyq6jZ/IMG-6824.jpg" alt="Radio Hòn Gai" class="club-img">
                    <div class="club-body">
                        <div>
                            <span class="club-tag">Truyền thông &amp; Âm thanh</span>
                            <h3 class="club-name">Radio Hòn Gai</h3>
                            <p class="club-cap">Gửi gắm tâm sự, giai điệu và những thông điệp ấm áp chạm đến trái tim học sinh mỗi ngày.</p>
                        </div>
                        <a href="https://www.facebook.com/share/1AWuP77Xcx/?mibextid=wwXIfr" target="_blank" rel="noopener" class="club-link">
                            Xem Facebook Radio Hòn Gai
                        </a>
                    </div>
                </div>

                <div class="club-card">
                    <img src="https://i.ibb.co/vvsctXL7/IMG-6828.jpg" alt="Đội Thanh Niên Xung Kích" class="club-img">
                    <div class="club-body">
                        <div>
                            <span class="club-tag">Hoạt động &amp; Nề nếp</span>
                            <h3 class="club-name">Đội Thanh Niên Xung Kích</h3>
                            <p class="club-cap">Tiên phong, nhiệt huyết và hết mình vì tập thể, góp phần giữ gìn nề nếp và sức trẻ THPT Hòn Gai.</p>
                        </div>
                        <a href="https://www.facebook.com/share/1FTgsfJWkn/?mibextid=wwXIfr" target="_blank" rel="noopener" class="club-link">
                            Xem Facebook Thanh Niên Xung Kích
                        </a>
                    </div>
                </div>
            </div>
        </section>

        <section id="lienhe">
            <h2>6. Kết nối với mình</h2>
            <div class="contact-links">
                <a href="https://www.facebook.com/share/1KXtcHeCnM/?mibextid=wwXIfr" target="_blank" rel="noopener" class="btn-contact btn-fb">
                    Facebook cá nhân của Linh
                </a>
                <a href="tel:0936826561" class="btn-contact btn-phone">
                    Gọi điện: 0936826561
                </a>
            </div>
        </section>
    </main>

    <footer>
        © 2026 Nguyễn Thuỳ Linh • Lớp 12A4, Trường THPT Hòn Gai
    </footer>

</body>
</html>
