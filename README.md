<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Địa Lý 11 - Công Thức & Máy Tính</title>
    <meta name="description" content="Tổng hợp công thức địa lý 11, máy tính tự động cho Tự nhiên, Dân cư, Kinh tế, Trái Đất.">
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Segoe UI', sans-serif; }
        body { background: #f4f7f6; color: #333; line-height: 1.6; }
        header { background: #1a5276; color: white; padding: 15px 5%; display: flex; justify-content: space-between; align-items: center; position: sticky; top: 0; z-index: 100; box-shadow: 0 2px 10px rgba(0,0,0,0.1); flex-wrap: wrap; gap: 10px; }
        .logo { font-size: 20px; font-weight: bold; }
        nav a { color: white; text-decoration: none; margin-left: 15px; font-size: 14px; }
        nav a:hover { color: #f1c40f; }
        .hero { background: linear-gradient(135deg, #1a5276, #2980b9); color: white; text-align: center; padding: 60px 20px; }
        .hero h1 { font-size: 28px; margin-bottom: 10px; }
        .hero p { font-size: 15px; opacity: 0.9; }
        .section { padding: 40px 5%; max-width: 1100px; margin: 0 auto; }
        .section h2 { color: #1a5276; margin-bottom: 20px; border-bottom: 2px solid #2980b9; padding-bottom: 8px; font-size: 22px; }
        .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 20px; }
        .card { background: white; padding: 20px; border-radius: 10px; box-shadow: 0 3px 8px rgba(0,0,0,0.06); }
        .card h3 { color: #2980b9; margin-bottom: 6px; font-size: 17px; }
        .card p.desc { font-size: 13px; color: #7f8c8d; font-style: italic; margin-bottom: 12px; }
        .card input { width: 100%; padding: 9px; margin-bottom: 8px; border: 1px solid #ddd; border-radius: 5px; font-size: 14px; }
        .card button { width: 100%; padding: 10px; background: #2980b9; color: white; border: none; border-radius: 5px; cursor: pointer; font-size: 15px; }
        .card button:hover { background: #1a5276; }
        .result { margin-top: 10px; font-weight: bold; color: #27ae60; font-size: 14px; }
        table { width: 100%; border-collapse: collapse; background: white; border-radius: 8px; overflow: hidden; margin-bottom: 20px; }
        th, td { padding: 10px; border-bottom: 1px solid #eee; text-align: left; font-size: 14px; }
        th { background: #ecf0f1; color: #1a5276; }
        footer { background: #1a5276; color: white; text-align: center; padding: 20px; margin-top: 40px; font-size: 13px; }
        .formula-item { background: white; padding: 12px 15px; margin-bottom: 8px; border-radius: 6px; border-left: 4px solid #2980b9; }
        .formula-item h4 { color: #1a5276; font-size: 15px; margin-bottom: 3px; }
        .formula-item p { font-size: 13px; color: #555; }
        @media (max-width: 600px) { .hero h1 { font-size: 22px; } nav a { margin-left: 8px; font-size: 13px; } }
    </style>
</head>
<body>
    <header>
        <div class="logo">🌍 Địa Lý 11</div>
        <nav>
            <a href="#tu-nhien">Tự nhiên</a>
            <a href="#dan-cu">Dân cư</a>
            <a href="#kinh-te">Kinh tế</a>
            <a href="#trai-dat">Trái Đất</a>
            <a href="#tra-cuu">Tra cứu</a>
        </nav>
    </header>

    <section class="hero">
        <h1>Máy Tính & Công Thức Địa Lý 11</h1>
        <p>Nhập số liệu - Nhận kết quả ngay lập tức</p>
    </section>

    <!-- TỰ NHIÊN -->
    <section class="section" id="tu-nhien">
        <h2>🌿 Chủ đề Tự Nhiên</h2>
        <div class="grid">
            <div class="card">
                <h3>Nhiệt độ đỉnh núi (sườn đón gió)</h3>
                <p class="desc">Cứ lên 100m giảm 0,6°C</p>
                <input type="number" id="nd-chan" placeholder="Nhiệt độ chân núi (°C)">
                <input type="number" id="nd-cao" placeholder="Độ cao núi (m)">
                <button onclick="tinhNhietDo()">Tính toán</button>
                <p class="result" id="kq-nhiet-do"></p>
            </div>
            <div class="card">
                <h3>Cân bằng ẩm</h3>
                <p class="desc">Cân bằng ẩm = Lượng mưa - Bốc hơi</p>
                <input type="number" id="am-mua" placeholder="Lượng mưa (mm)">
                <input type="number" id="am-boc-hoi" placeholder="Lượng bốc hơi (mm)">
                <button onclick="tinhCanBangAm()">Tính toán</button>
                <p class="result" id="kq-am"></p>
            </div>
            <div class="card">
                <h3>Biên độ nhiệt</h3>
                <p class="desc">= Nhiệt độ cao nhất - Thấp nhất</p>
                <input type="number" id="bien-cao" placeholder="Nhiệt độ cao nhất (°C)">
                <input type="number" id="bien-thap" placeholder="Nhiệt độ thấp nhất (°C)">
                <button onclick="tinhBienDo()">Tính toán</button>
                <p class="result" id="kq-bien-do"></p>
            </div>
        </div>
    </section>

    <!-- DÂN CƯ -->
    <section class="section" id="dan-cu">
        <h2>👥 Chủ đề Dân Cư - Xã Hội</h2>
        <div class="grid">
            <div class="card">
                <h3>Mật độ dân số</h3>
                <p class="desc">MĐDS = Dân số / Diện tích</p>
                <input type="number" id="md-dan-so" placeholder="Tổng số dân (người)">
                <input type="number" id="md-dien-tich" placeholder="Diện tích (km²)">
                <button onclick="tinhMatDo()">Tính toán</button>
                <p class="result" id="kq-mat-do"></p>
            </div>
            <div class="card">
                <h3>Gia tăng tự nhiên</h3>
                <p class="desc">= Tỉ suất sinh - Tỉ suất tử</p>
                <input type="number" id="gt-sinh" placeholder="Tỉ suất sinh (‰)">
                <input type="number" id="gt-tu" placeholder="Tỉ suất tử (‰)">
                <button onclick="tinhGiaTang()">Tính toán</button>
                <p class="result" id="kq-gia-tang"></p>
            </div>
            <div class="card">
                <h3>Tỉ số giới tính</h3>
                <p class="desc">= (Nam / Nữ) x 100</p>
                <input type="number" id="gioi-nam" placeholder="Dân số nam">
                <input type="number" id="gioi-nu" placeholder="Dân số nữ">
                <button onclick="tinhGioiTinh()">Tính toán</button>
                <p class="result" id="kq-gioi-tinh"></p>
            </div>
        </div>
    </section>

    <!-- KINH TẾ -->
    <section class="section" id="kinh-te">
        <h2>💰 Chủ đề Kinh Tế</h2>
        <div class="grid">
            <div class="card">
                <h3>Tốc độ tăng trưởng (%)</h3>
                <p class="desc">= ((Năm sau - Năm gốc) / Năm gốc) x 100</p>
                <input type="number" id="tt-goc" placeholder="Giá trị năm gốc">
                <input type="number" id="tt-sau" placeholder="Giá trị năm sau">
                <button onclick="tinhTangTruong()">Tính toán</button>
                <p class="result" id="kq-tang-truong"></p>
            </div>
            <div class="card">
                <h3>Bình quân thu nhập</h3>
                <p class="desc">= Tổng thu nhập / Số dân</p>
                <input type="number" id="tn-tong" placeholder="Tổng thu nhập (USD)">
                <input type="number" id="tn-dan-so" placeholder="Số dân (người)">
                <button onclick="tinhThuNhap()">Tính toán</button>
                <p class="result" id="kq-thu-nhap"></p>
            </div>
            <div class="card">
                <h3>Cán cân XNK</h3>
                <p class="desc">= Xuất khẩu - Nhập khẩu</p>
                <input type="number" id="xnk-xuat" placeholder="Giá trị xuất khẩu">
                <input type="number" id="xnk-nhap" placeholder="Giá trị nhập khẩu">
                <button onclick="tinhCanCan()">Tính toán</button>
                <p class="result" id="kq-can-can"></p>
            </div>
        </div>
    </section>

    <!-- TRÁI ĐẤT -->
    <section class="section" id="trai-dat">
        <h2>🌍 Chủ đề Địa Lí Trái Đất</h2>
        <div class="grid">
            <div class="card">
                <h3>Tính múi giờ</h3>
                <p class="desc">Giờ B = Giờ GMT + Múi giờ</p>
                <input type="number" id="gio-gmt" placeholder="Giờ GMT (0-23)">
                <input type="number" id="mui-gio" placeholder="Múi giờ (VN = 7)">
                <button onclick="tinhMuiGio()">Tính toán</button>
                <p class="result" id="kq-mui-gio"></p>
            </div>
            <div class="card">
                <h3>Khoảng cách thực tế</h3>
                <p class="desc">= Khoảng cách bản đồ x Tỉ lệ</p>
                <input type="number" id="kc-ban-do" placeholder="Khoảng cách trên bản đồ (cm)">
                <input type="number" id="kc-ti-le" placeholder="Tỉ lệ (VD: 1000000)">
                <button onclick="tinhKhoangCach()">Tính toán</button>
                <p class="result" id="kq-khoang-cach"></p>
            </div>
        </div>
    </section>

    <!-- TRA CỨU CÔNG THỨC -->
    <section class="section" id="tra-cuu">
        <h2>📖 Tổng Hợp Công Thức</h2>
        <div id="danh-sach-cong-thuc"></div>
    </section>

    <footer>
        <p>© 2026 Địa Lý 11 - Tổng hợp công thức & Máy tính tính toán.</p>
        <p>Dựa trên tài liệu Tổng ôn công thức Địa lí.</p>
    </footer>

    <script>
        function show(id, text, err=false) {
            const el = document.getElementById(id);
            el.innerText = text;
            el.style.color = err ? "red" : "#27ae60";
        }
        function val(id) { return parseFloat(document.getElementById(id).value); }

        // Tự nhiên
        function tinhNhietDo() {
            const nd = val('nd-chan'), cao = val('nd-cao');
            if (isNaN(nd) || isNaN(cao)) return show('kq-nhiet-do', "Nhập sai số liệu!", true);
            show('kq-nhiet-do', `Nhiệt độ đỉnh: ${(nd - (cao/100)*0.6).toFixed(1)}°C`);
        }
        function tinhCanBangAm() {
            const mua = val('am-mua'), bh = val('am-boc-hoi');
            if (isNaN(mua) || isNaN(bh)) return show('kq-am', "Nhập sai số liệu!", true);
            show('kq-am', `Cân bằng ẩm: ${(mua - bh).toFixed(1)} mm`);
        }
        function tinhBienDo() {
            const cao = val('bien-cao'), thap = val('bien-thap');
            if (isNaN(cao) || isNaN(thap)) return show('kq-bien-do', "Nhập sai số liệu!", true);
            show('kq-bien-do', `Biên độ nhiệt: ${(cao - thap).toFixed(1)}°C`);
        }

        // Dân cư
        function tinhMatDo() {
            const ds = val('md-dan-so'), dt = val('md-dien-tich');
            if (isNaN(ds) || isNaN(dt) || dt === 0) return show('kq-mat-do', "Nhập sai số liệu!", true);
            show('kq-mat-do', `Mật độ: ${(ds/dt).toFixed(2)} người/km²`);
        }
        function tinhGiaTang() {
            const s = val('gt-sinh'), t = val('gt-tu');
            if (isNaN(s) || isNaN(t)) return show('kq-gia-tang', "Nhập sai số liệu!", true);
            show('kq-gia-tang', `Gia tăng: ${(s - t)}‰ (${((s-t)/10).toFixed(2)}%)`);
        }
        function tinhGioiTinh() {
            const nam = val('gioi-nam'), nu = val('gioi-nu');
            if (isNaN(nam) || isNaN(nu) || nu === 0) return show('kq-gioi-tinh', "Nhập sai số liệu!", true);
            show('kq-gioi-tinh', `Tỉ số giới tính: ${((nam/nu)*100).toFixed(0)} nam/100 nữ`);
        }

        // Kinh tế
        function tinhTangTruong() {
            const goc = val('tt-goc'), sau = val('tt-sau');
            if (isNaN(goc) || isNaN(sau) || goc === 0) return show('kq-tang-truong', "Nhập sai số liệu!", true);
            show('kq-tang-truong', `Tốc độ: ${(((sau-goc)/goc)*100).toFixed(2)}%`);
        }
        function tinhThuNhap() {
            const tong = val('tn-tong'), ds = val('tn-dan-so');
            if (isNaN(tong) || isNaN(ds) || ds === 0) return show('kq-thu-nhap', "Nhập sai số liệu!", true);
            show('kq-thu-nhap', `Bình quân: ${(tong/ds).toFixed(2)} USD/người`);
        }
        function tinhCanCan() {
            const xuat = val('xnk-xuat'), nhap = val('xnk-nhap');
            if (isNaN(xuat) || isNaN(nhap)) return show('kq-can-can', "Nhập sai số liệu!", true);
            show('kq-can-can', `Cán cân: ${(xuat - nhap).toFixed(2)}`);
        }

        // Trái Đất
        function tinhMuiGio() {
            const gmt = val('gio-gmt'), m = val('mui-gio');
            if (isNaN(gmt) || isNaN(m)) return show('kq-mui-gio', "Nhập sai số liệu!", true);
            let gio = gmt + m;
            if (gio < 0) gio += 24;
            if (gio >= 24) gio -= 24;
            show('kq-mui-gio', `Giờ tại múi ${m}: ${gio.toFixed(0)} giờ`);
        }
        function tinhKhoangCach() {
            const kc = val('kc-ban-do'), tiLe = val('kc-ti-le');
            if (isNaN(kc) || isNaN(tiLe)) return show('kq-khoang-cach', "Nhập sai số liệu!", true);
            show('kq-khoang-cach', `Thực tế: ${((kc * tiLe)/100000).toFixed(2)} km`);
        }

        // Dữ liệu công thức
        const congThuc = [
            { nhom: "Dân cư - Xã hội", items: [
                ["Mật độ dân số", "MĐDS = Dân số / Diện tích (người/km²)"],
                ["Tỉ suất sinh thô", "= (Số trẻ sinh / Dân số TB) × 1000 (‰)"],
                ["Tỉ suất tử thô", "= (Số người chết / Dân số TB) × 1000 (‰)"],
                ["Gia tăng tự nhiên", "= Tỉ suất sinh - Tỉ suất tử (‰)"],
                ["Gia tăng cơ học", "= Tỉ suất nhập cư - Tỉ suất xuất cư"],
                ["Tỉ số giới tính", "= (Nam / Nữ) × 100"],
                ["Tỉ lệ phụ thuộc", "= (0-14 + >65) / (15-64) × 100 (%)"]
            ]},
            { nhom: "Kinh tế", items: [
                ["Năng suất", "= Sản lượng / Diện tích (tạ/ha)"],
                ["Bình quân thu nhập", "= Tổng thu nhập / Số dân"],
                ["Tổng kim ngạch XNK", "= Xuất khẩu + Nhập khẩu"],
                ["Cán cân XNK", "= Xuất khẩu - Nhập khẩu"],
                ["Tỉ lệ XNK", "= (Xuất khẩu / Nhập khẩu) × 100 (%)"],
                ["GDP bình quân", "= GDP / Tổng số dân"]
            ]},
            { nhom: "Tự nhiên", items: [
                ["Nhiệt độ TB năm", "= Tổng nhiệt 12 tháng / 12"],
                ["Biên độ nhiệt năm", "= Nhiệt cao nhất - Thấp nhất"],
                ["Tổng lượng mưa năm", "= Tổng lượng mưa 12 tháng"],
                ["Cân bằng ẩm", "= Lượng mưa - Bốc hơi"],
                ["Tỉ lệ che phủ rừng", "= (DT rừng / DT tự nhiên) × 100"],
                ["Nhiệt đỉnh núi", "= Nhiệt chân - (Độ cao × 0,6)/100"],
                ["Lưu lượng dòng chảy", "Q = S × V"]
            ]},
            { nhom: "Trái Đất", items: [
                ["Tính múi giờ", "Tm = T0 + m"],
                ["Múi giờ BC Đông", "= Kinh độ / 15°"],
                ["Múi giờ BC Tây", "= Kinh độ / 15° (thêm dấu trừ)"],
                ["Tỉ lệ bản đồ", "1:n → 1cm = n cm thực tế"]
            ]}
        ];

        const container = document.getElementById('danh-sach-cong-thuc');
        congThuc.forEach(nhom => {
            const h = document.createElement('h3');
            h.style.cssText = "color:#2980b9; margin:20px 0 10px; font-size:18px;";
            h.innerText = nhom.nhom;
            container.appendChild(h);
            nhom.items.forEach(item => {
                const div = document.createElement('div');
                div.className = 'formula-item';
                div.innerHTML = `<h4>${item[0]}</h4><p>${item[1]}</p>`;
                container.appendChild(div);
            });
        });
    </script>
</body>
</html>