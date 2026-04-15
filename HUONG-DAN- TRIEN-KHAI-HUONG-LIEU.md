# Hướng Dẫn Triển Khai SEO Machine — Ngành Hương Liệu F&B

> **Cho**: Nhà sản xuất và cung cấp hương liệu thực phẩm & đồ uống (B2B)
> **Thị trường**: Việt Nam + Xuất khẩu
> **Tình trạng**: Đã có website WordPress

---

## Mục Lục

1. [Tổng Quan Dự Án](#1-tổng-quan-dự-án)
2. [Bước 1: Setup Hệ Thống](#2-bước-1-setup-hệ-thống)
3. [Bước 2: Điền Context Files](#3-bước-2-điền-context-files)
4. [Bước 3: Nghiên Cứu Từ Khóa Ngành](#4-bước-3-nghiên-cứu-từ-khóa-ngành)
5. [Bước 4: Viết Nội Dung Đầu Tiên](#5-bước-4-viết-nội-dung-đầu-tiên)
6. [Bước 5: Tối Ưu & Xuất Bản](#6-bước-5-tối-ưu--xuất-bản)
7. [Bước 6: Monitoring & Cải Thiện](#7-bước-6-monitoring--cải-thiện)
8. [Lịch Trình Nội Dung](#8-lịch-trình-nội-dung)
9. [Case Study Mẫu](#9-case-study-mẫu)
10. [FAQ Triển Khai](#10-faq-triển-khai)

---

## 1. Tổng Quan Dự Án

### Mục Tiêu SEO

| Mục tiêu | Thời gian | KPI |
|---------|-----------|-----|
| Index 50 bài blog chất lượng | 6 tháng | Indexed pages |
| Top 10 Google cho 20 từ khóa | 6-12 tháng | SERP position |
| Tăng organic traffic | 12 tháng | GA4 sessions |
| Lead F&B inquiries từ website | 3-6 tháng | Contact form submissions |

### Content Pillars Cho Ngành Hương Liệu

```
Pillar 1: Hương Liệu Cơ Bản
├── Hướng dẫn chọn hương liệu
├── Bảng giá hương liệu
└── Tiêu chuẩn chất lượng

Pillar 2: Hương Liệu Theo Ngành
├── Hương cho đồ uống
├── Hương cho bánh kẹo
└── Hương cho dược phẩm

Pillar 3: Dịch Vụ & Kỹ Thuật
├── Quy trình OEM
├── Case studies
└── Hướng dẫn kỹ thuật

Pillar 4: Xuất Khẩu & Compliance
├── Tiêu chuẩn FDA/EFSA
├── Hướng dẫn xuất khẩu
└── Certification guide
```

---

## 2. Bước 1: Setup Hệ Thống

### 2.1 Cài Đặt SEO Machine

```bash
# 1. Clone/Copy SEO Machine vào máy
cd D:\seomachine

# 2. Cài Python dependencies
pip install -r data_sources/requirements.txt

# 3. Copy và cấu hình .env
copy data_sources\config\.env.example data_sources\config\.env
```

### 2.2 Cấu Hình WordPress Integration

```bash
# Trong data_sources\config\.env, điền:

WP_URL=https://yoursite.com
WP_USERNAME=your_admin_username
WP_APP_PASSWORD=your_application_password
```

**Cách lấy WordPress App Password:**
1. WordPress Dashboard → Users → Profile
2. Application Passwords → Tạo password mới
3. Copy password vào `.env`

### 2.3 Cài MU-Plugin Cho Yoast SEO

```bash
# Copy file vào WordPress mu-plugins/
# File: wordpress/seo-machine-yoast-rest.php
```

### 2.4 Verify Kết Nối

```bash
# Chạy test để xác nhận mọi thứ hoạt động
python3 test_dataforseo.py
```

**Kết quả mong đợi:**
```
✅ DataForSEO: Connected
✅ WordPress: Connected
✅ GA4: [Config/Not Configured - OK]
✅ GSC: [Config/Not Configured - OK]
```

---

## 3. Bước 2: Điền Context Files

### Thứ Tự Ưu Tiên

| Thứ tự | File | Quan trọng | Thời gian |
|--------|------|-----------|-----------|
| 1 | `context/brand-voice.md` | ⭐⭐⭐ | 2-4 giờ |
| 2 | `context/features.md` | ⭐⭐⭐ | 1-2 giờ |
| 3 | `context/seo-guidelines.md` | ⭐⭐ | 1 giờ |
| 4 | `context/target-keywords.md` | ⭐⭐⭐ | 2-4 giờ (nghiên cứu) |
| 5 | `context/internal-links-map.md` | ⭐⭐ | 1-2 giờ |
| 6 | `context/competitor-analysis.md` | ⭐⭐ | 2-3 giờ (nghiên cứu) |
| 7 | `context/style-guide.md` | ⭐ | 30 phút |

### 3.1 Điền `brand-voice.md`

**Những gì cần điền:**

```markdown
# [TÊN THƯƠNG HIỆU] Brand Voice

## Brand Voice Pillars

### 1. [Tên pillar — ví dụ: Chuyên Môn & Uy Tín]
- What it means: [Mô tả]
- How it sounds: [Giọng điệu cụ thể]
- Example: [Viết 1-2 câu ví dụ]
- Avoid: [Những gì không nên]

### 2-4: [Các pillar tiếp theo]
```

**Template cụ thể cho ngành hương liệu:**

| Pillar | Ví dụ nội dung |
|--------|----------------|
| Chuyên môn | "Hương vanilla với nồng độ vanillin 2.5% tạo mùi ngọt thanh, bền vững trong 48 giờ" |
| Minh bạch | "100% nguyên liệu có nguồn gốc rõ ràng, chứng nhận ISO 22000" |
| Giải pháp | "Chúng tôi đã giúp [X] khách hàng tìm được công thức hoàn hảo" |
| Đam mê | "Khám phá 10 hương tropical đang trending trong F&B 2025" |

### 3.2 Điền `features.md`

**Những gì cần điền:**

```markdown
## Danh Mục Sản Phẩm

### Hương Liệu Đồ Uống
- [ ] Hương [tên cụ thể — ví dụ: cam Valencia]

### Hương Liệu Bánh Kẹo
- [ ] Hương [tên cụ thể]
```

**Danh sách sản phẩm cần có sẵn:**
- [ ] Hương vanilla (vanillin)
- [ ] Hương chocolate
- [ ] Hương caramel
- [ ] Hương citrus (cam, chanh, bưởi)
- [ ] Hương tropical (xoài, thanh long, dừa)
- [ ] Hương trà
- [ ] Hương cà phê
- [ ] Hương sữa

### 3.3 Điền `target-keywords.md`

**Công việc:**
1. Sử dụng Google Keyword Planner hoặc Ahrefs
2. Research từ khóa trong bảng có sẵn
3. Thêm từ khóa cụ thể của công ty

**Từ khóa khởi đầu:**

| Cluster | Từ khóa ưu tiên |
|---------|-----------------|
| Hương cơ bản | "hương liệu thực phẩm", "bán hương liệu" |
| Đồ uống | "hương liệu nước giải khát", "hương trà" |
| Bánh kẹo | "hương vanilla cho bánh", "hương chocolate" |
| OEM | "hương liệu OEM", "công thức độc quyền" |

---

## 4. Bước 3: Nghiên Cứu Từ Khóa Ngành

### 4.1 Chạy Nghiên Cứu SERP

```bash
# Nghiên cứu từ khóa chính
/research-serp hương liệu thực phẩm

/research-serp hương liệu đồ uống

/research-serp hương vanilla
```

### 4.2 Phân Tích Đối Thủ

```bash
# Phân tích nội dung đối thủ
/research-gaps

# Phân tích competitor nếu có URL
/analyze-existing https://[competitor-site].com
```

### 4.3 Xác Định Content Gaps

| Gap | Đối thủ ranking? | Cơ hội |
|-----|------------------|--------|
| "Hướng dẫn phối trộn hương liệu" | ❌ | ⭐⭐⭐ |
| "Bảng giá hương liệu" | ⚠️ Yếu | ⭐⭐⭐ |
| "Case study OEM" | ❌ | ⭐⭐ |
| "Tiêu chuẩn FDA hương liệu" | ⚠️ Yếu | ⭐⭐ |

---

## 5. Bước 4: Viết Nội Dung Đầu Tiên

### Thứ Tự Ưu Tiên Viết Bài

| Tuần | Bài viết | Cluster | Priority |
|------|---------|---------|----------|
| 1 | "Hướng Dẫn Toàn Diện Về Hương Liệu Thực Phẩm [Năm]" | Pillar 1 | P0 |
| 1 | "Cách Chọn Hương Liệu Phù Hợp Theo Ngành F&B" | Pillar 1 | P0 |
| 2 | "Top 10 Hương Đồ Uống Đang Thịnh Hành 2025-2026" | Pillar 2 | P1 |
| 2 | "Hướng Dẫn Sử Dụng Hương Vanilla Cho Người Mới Bắt Đầu" | Pillar 2 | P1 |
| 3 | "Quy Trình OEM Hương Liệu: Từ Brief Đến Sản Phẩm" | Pillar 3 | P1 |
| 3 | "Case Study: [Khách hàng] Tăng Doanh Thu Nhờ Hương Độc Quyền" | Pillar 3 | P2 |

### 5.1 Viết Bài Đầu Tiên

```bash
# Bắt đầu với bài pillar
/research hướng dẫn hương liệu thực phẩm

# Sau khi research xong
/write hướng dẫn hương liệu thực phẩm cho ngành F&B Việt Nam
```

**Output mong đợi:**
- Research brief: `research/brief-huong-lieu-thuc-pham-[date].md`
- Article draft: `drafts/huong-lieu-thuc-pham-[date].md`

### 5.2 Tối Ưu Bài Viết

```bash
# Sau khi có draft
/optimize drafts/huong-lieu-thuc-pham-[date].md
```

**Checklist sau optimize:**
- [ ] Meta title 50-60 ký tự ✓
- [ ] Meta description 150-160 ký tự ✓
- [ ] Keyword density 1-2% ✓
- [ ] Internal links 3-5 ✓
- [ ] H1-H2-H3 structure ✓
- [ ] FAQ section ✓

---

## 6. Bước 5: Tối Ưu & Xuất Bản

### 6.1 On-Page SEO Checklist

**Trước khi xuất bản lên WordPress:**

```
On-Page Element    | Target                          | Check
--------------------|---------------------------------|------
Title (H1)          | Primary keyword, <60 chars       | [ ]
Meta Title          | Primary + brand, 50-60 chars     | [ ]
Meta Description    | Keyword + CTA, 150-160 chars     | [ ]
URL                 | /huong-lieu-[slug]/              | [ ]
Internal Links      | 3-5 links với anchor text đa dạng| [ ]
External Links      | 2-3 links đến nguồn uy tín      | [ ]
Images              | Alt text có keyword, <200KB      | [ ]
Schema              | FAQ schema cho bài FAQ           | [ ]
```

### 6.2 Xuất Bản Lên WordPress

```bash
# Xuất bản bài đã optimize
/publish-draft drafts/huong-lieu-thuc-pham-[date].md
```

**Sau khi publish:**
- Bài xuất hiện trên WordPress với Yoast SEO metadata
- URL: `https://yoursite.com/blog/huong-lieu-thuc-pham-[date]/`

### 6.3 Các Bước Sau Xuất Bản

1. **Submit URL lên Google**
   - Google Search Console → URL Inspection → Request Indexing

2. **Thêm internal links từ các bài cũ**
   - Khi viết bài mới, thêm links đến bài mới từ 2-3 bài cũ

3. **Share lên mạng xã hội**
   - LinkedIn (B2B quan trọng)
   - Facebook page công ty

---

## 7. Bước 6: Monitoring & Cải Thiện

### 7.1 Theo Dõi Rankings

```bash
# Chạy research performance định kỳ
/research-performance
```

### 7.2 Cập Nhật Nội Dung Cũ

```bash
# Phân tích bài có thứ hạng tốt nhưng cần cải thiện
/analyze-existing https://yoursite.com/blog/[slug]

# Cập nhật nếu cần
/rewrite [slug]
```

### 7.3 Monthly Content Audit

**Checklist hàng tháng:**

- [ ] Số bài blog mới: [target: 8-12/tháng]
- [ ] Organic traffic: [tăng/thay đổi]
- [ ] Top 10 keywords: [danh sách]
- [ ] Keywords cần cải thiện: [danh sách]
- [ ] Bài cần update: [danh sách]

---

## 8. Lịch Trình Nội Dung

### Lịch Trình Mẫu (Tuần)

| Ngày | Hoạt động | Thời gian |
|------|-----------|-----------|
| Thứ 2 | Nghiên cứu từ khóa mới | 1 giờ |
| Thứ 3 | Viết bài #1 + Research | 3-4 giờ |
| Thứ 4 | Optimize + viết bài #2 | 3-4 giờ |
| Thứ 6 | Xuất bản + submit indexing | 1 giờ |

### Content Mix

| Loại bài | Tỷ lệ | Ví dụ |
|---------|-------|-------|
| Giáo dục/Hướng dẫn | 40% | "Cách chọn hương liệu" |
| Xu hướng | 20% | "Top 10 hương trending 2025" |
| Case study | 20% | "Khách hàng A tăng doanh thu" |
| Kỹ thuật | 10% | "GC-MS trong phân tích hương" |
| FAQ | 10% | "10 câu hỏi về hương liệu" |

---

## 9. Case Study Mẫu

### Ngành: Nước Giải Khát

**Brief ban đầu:**
```
Khách hàng: Nhà máy nước giải khát quy mô vừa
Sản phẩm: Nước ép trái cây các loại
Thách thức: Cần hương tự nhiên, bền vững trong điều kiện nhiệt độ cao
Ngân sách: 50 triệu VND/năm
Timeline: 3 tháng
```

**Quy trình triển khai:**

```
Tháng 1: Nghiên cứu & Phát triển
├── Phân tích sản phẩm hiện tại
├── Nghiên cứu hương tự nhiên phù hợp
├── Phát triển 5 công thức sample
└── Đánh giá cảm quan

Tháng 2: Testing & Điều chỉnh
├── Shelf-life testing (6 tuần)
├── Scale-up testing
├── Điều chỉnh công thức theo feedback
└── Finalize công thức

Tháng 3: Sản xuất & Hỗ trợ
├── Giao hàng batch đầu tiên
├── Technical support cho production
└── Documentation hoàn chỉnh
```

**Kết quả:**
- ✅ 3 hương được chọn cho dòng sản phẩm mới
- ✅ Shelf-life đạt 12 tháng
- ✅ Tiết kiệm 15% chi phí so với nhà cung cấp cũ
- ✅ Doanh thu dòng sản phẩm tăng 30% trong năm đầu

---

## 10. FAQ Triển Khai

### Q: Cần bao nhiêu bài viết để bắt đầu?

**A:** Bắt đầu với **5-10 bài chất lượng cao** thay vì 50 bài chất lượng thấp. Ưu tiên:
1. 1 bài pillar (Hướng dẫn toàn diện)
2. 3-4 bài cluster (theo ngành)
3. 1-2 case study

---

### Q: Làm sao để tạo case study nếu chưa có khách hàng lớn?

**A:** Có thể viết case study với:
- Khách hàng đã cho phép (dù quy mô nhỏ)
- Dự án nội bộ
- Mô phỏng scenario với số liệu giả định (có disclaimer)
- Focus vào quy trình và methodology

---

### Q: Từ khóa quá cạnh tranh, bắt đầu từ đâu?

**A:** Bắt đầu với **long-tail keywords**:
- Thay vì "hương liệu thực phẩm" → "hương vanilla cho bánh kem mini"
- Thay vì "bán hương liệu" → "mua hương cà phê cho nước giải khát"

---

### Q: Cần bao nhiêu tiền để triển khai?

**A:** Chi phí tối thiểu:

| Hạng mục | Chi phí |
|---------|---------|
| SEO Machine (Claude Code subscription) | Theo plan Claude |
| API credentials (tùy chọn) | Miễn phí - $50/tháng |
| WordPress hosting | $10-30/tháng |
| **Tổng minimum** | **~$20-40/tháng** |

---

### Q: Bao lâu để thấy kết quả SEO?

**A:** Timeline thực tế:**

| Giai đoạn | Kết quả mong đợi |
|----------|------------------|
| 1-3 tháng | Indexing hoàn tất, initial rankings |
| 3-6 tháng | Top 50-100 cho một số từ khóa |
| 6-12 tháng | Top 20-30, organic traffic tăng |
| 12+ tháng | Top 10, significant traffic growth |

---

### Q: Nên viết bằng tiếng Việt hay tiếng Anh?

**A:** Với thị trường Việt Nam + xuất khẩu:

| Ngôn ngữ | Mục đích | Tỷ lệ |
|---------|----------|--------|
| Tiếng Việt | Thị trường nội địa | 70% |
| Tiếng Anh | Thị trường quốc tế, B2B | 30% |

---

## Checklist Triển Khai Hoàn Chỉnh

### Setup (Ngày 1)

- [ ] Clone/setup SEO Machine
- [ ] Cài Python dependencies
- [ ] Cấu hình WordPress credentials
- [ ] Test kết nối (`test_dataforseo.py`)

### Context Files (Ngày 2-3)

- [ ] Điền `brand-voice.md` hoàn chỉnh
- [ ] Điền `features.md` hoàn chỉnh
- [ ] Research và điền `target-keywords.md`
- [ ] Điền `internal-links-map.md`
- [ ] Điền `competitor-analysis.md`

### Content Đầu Tiên (Tuần 1-2)

- [ ] Viết bài pillar #1
- [ ] Optimize và xuất bản bài #1
- [ ] Viết bài pillar #2
- [ ] Optimize và xuất bản bài #2

### Scaling (Tháng 1-3)

- [ ] 8-12 bài viết mới
- [ ] Indexing hoàn tất
- [ ] Initial rankings theo dõi
- [ ] Điều chỉnh content strategy

---

**Ready to start?**

```bash
# Bước 1: Research từ khóa đầu tiên
/research hướng dẫn hương liệu thực phẩm

# Bước 2: Viết bài đầu tiên
/write hướng dẫn hương liệu cho ngành F&B Việt Nam
```
