# Hướng Dẫn Sử Dụng SEO Machine (Tiếng Việt)

> **SEO Machine** là workspace Claude Code mã nguồn mở, chuyên tạo nội dung blog được tối ưu SEO. Hệ thống kết hợp lệnh tùy chỉnh, agent chuyên biệt và Python analytics để nghiên cứu, viết, tối ưu và xuất bản bài viết.

---

## Mục Lục

1. [Tổng Quan](#1-tổng-quan)
2. [Cài Đặt](#2-cài-đặt)
3. [Cấu Trúc Thư Mục](#3-cấu-trúc-thư-mục)
4. [Lệnh Cơ Bản](#4-lệnh-cơ-bản)
5. [Quy Trình Làm Việc Chi Tiết](#5-quy-trình-làm-việc-chi-tiết)
6. [Các Agent Chuyên Biệt](#6-các-agent-chuyên-biệt)
7. [Tối Ưu Hóa Nội Dung](#7-tối-ưu-hóa-nội-dung)
8. [Tiêu Chuẩn Chất Lượng](#8-tiêu-chuẩn-chất-lượng)
9. [Các Kỹ Năng Marketing](#9-các-kỹ-năng-marketing)
10. [Xử Lý Sự Cố](#10-xử-lý-sự-cố)

---

## 1. Tổng Quan

### SEO Machine Cung Cấp Gì?

- **26 lệnh tùy chỉnh**: `/research`, `/write`, `/rewrite`, `/optimize`, và nhiều hơn nữa
- **10+ Agent chuyên biệt**: Phân tích nội dung, tối ưu SEO, tạo meta, liên kết nội bộ
- **Marketing Skills**: 26 kỹ năng marketing cho copywriting, CRO, A/B testing, email
- **Python Analytics**: Phân tích search intent, keyword density, readability, CRO scoring
- **Tích Hợp Dữ Liệu**: Google Analytics 4, Google Search Console, DataForSEO
- **Context-Driven**: Brand voice, style guide, SEO guidelines định hướng mọi nội dung

---

## 2. Cài Đặt

### Bước 1: Clone Repository

```bash
git clone https://github.com/TheCraigHewitt/seomachine.git
cd seomachine
```

### Bước 2: Cài Đặt Dependencies

```bash
pip install -r data_sources/requirements.txt
```

### Bước 3: Mở Trong Claude Code

```bash
claude-code .
```

### Bước 4: Cấu Hình Context Files (QUAN TRỌNG!)

> **Đây là bước quan trọng nhất.** Tất cả context files là template — bạn **phải điền thông tin công ty của bạn** vào trước khi sản xuất nội dung.

Các file cần điền:

| File | Mô Tả |
|------|--------|
| `context/brand-voice.md` | Giọng điệu và thông điệp thương hiệu |
| `context/writing-examples.md` | 3-5 bài viết mẫu từ website của bạn |
| `context/features.md` | Tính năng sản phẩm/dịch vụ |
| `context/internal-links-map.md` | Các trang quan trọng để liên kết nội bộ |
| `context/style-guide.md` | Quy tắc viết và định dạng |
| `context/target-keywords.md` | Nghiên cứu từ khóa theo topic cluster |
| `context/competitor-analysis.md` | Phân tích đối thủ cạnh tranh |
| `context/seo-guidelines.md` | Yêu cầu SEO (xem lại và điều chỉnh) |

### Bước 5: Thiết Lập API Credentials

```bash
# Copy file mẫu
cp data_sources/config/.env.example data_sources/config/.env

# Điền các API keys:
# - GA4 credentials (đặt trong credentials/ga4-credentials.json)
# - GITHUB_TOKEN hoặc API keys cần thiết
```

### Tham Khảo Mẫu Hoàn Chỉnh

Xem thư mục `examples/castos/` để xem ví dụ hoàn chỉnh cho một công ty podcast hosting SaaS.

---

## 3. Cấu Trúc Thư Mục

```
seomachine/
├── .claude/
│   ├── commands/       # Lệnh slash (workflows)
│   ├── agents/        # Agent phân tích
│   └── skills/        # 26 marketing skills
├── data_sources/
│   ├── modules/       # 22 Python analysis modules
│   └── config/        # API credentials
├── context/           # Brand voice, SEO guidelines (ĐIỀN VÀO!)
├── topics/            # Ý tưởng chủ đề (điểm bắt đầu)
├── research/          # Báo cáo nghiên cứu
├── drafts/            # Bài viết đang làm
├── published/         # Bài viết đã xuất bản
├── rewrites/          # Bài viết cập nhật
└── output/            # Bài viết hoàn thiện cuối cùng
```

### Pipeline Nội Dung

```
topics/ → research/ → drafts/ → published/
                         ↓
                      rewrites/ (cập nhật bài có sẵn)
```

---

## 4. Lệnh Cơ Bản

### `/research [chủ đề]`
**Nghiên cứu từ khóa và đối thủ**

```bash
/research chiến lược content marketing cho B2B SaaS
```

**Kết quả**: Báo cáo nghiên cứu trong `research/brief-[chủ đề]-[ngày].md`

**Bao gồm**:
- Từ khóa chính và phụ
- Phân tích đối thủ (top 10)
- Cơ hội nội dung
- Outline đề xuất
- Chiến lược liên kết nội bộ
- Xem trước meta elements

---

### `/write [chủ đề]`
**Tạo bài viết dài 2000-3000+ từ**

```bash
/write chiến lược content marketing cho B2B SaaS
```

**Kết quả**: Bài viết trong `drafts/[chủ đề]-[ngày].md`

**Bao gồm**:
- Bài viết hoàn chỉnh với cấu trúc H1/H2/H3
- Nội dung tối ưu SEO
- Liên kết nội bộ và bên ngoài
- Meta elements (title, description, keywords)
- SEO checklist

**Auto-Triggers** (chạy tự động sau khi viết):
- SEO Optimizer agent
- Meta Creator agent
- Internal Linker agent
- Keyword Mapper agent

---

### `/rewrite [chủ đề]`
**Cập nhật và cải thiện nội dung có sẵn**

```bash
/rewrite hướng dẫn marketing
```

**Kết quả**: Bài viết cập nhật trong `rewrites/[chủ đề]-rewrite-[ngày].md`

---

### `/optimize [file]`
**Tối ưu SEO lần cuối trước khi xuất bản**

```bash
/optimize drafts/chiến-lược-content-marketing-2025-10-29.md
```

**Kết quả**: Báo cáo tối ưu trong `drafts/optimization-report-[chủ đề]-[ngày].md`

---

### `/analyze-existing [URL hoặc file]`
**Phân tích bài viết hiện có**

```bash
/analyze-existing https://yoursite.com/blog/marketing-guide
/analyze-existing published/marketing-guide-2024-01-15.md
```

**Kết quả**: Báo cáo phân tích trong `research/analysis-[chủ đề]-[ngày].md`

**Bao gồm**:
- Content health score (0-100)
- Quick wins (cải thiện ngay)
- Cải thiện chiến lược
- Ưu tiên rewrite

---

### `/publish-draft [file]`
**Xuất bản lên WordPress qua REST API**

```bash
/publish-draft drafts/bài-viết-mới.md
```

---

### `/cluster [chủ đề]`
**Xây dựng chiến lược topic cluster**

```bash
/cluster podcast advertising
```

Tạo pillar page + các bài viết hỗ trợ + sơ đồ liên kết.

---

### `/priorities`
**Ma trận ưu tiên nội dung từ analytics**

```bash
/priorities
```

Dựa trên dữ liệu GA4, GSC để xác định content tasks có impact cao nhất.

---

## 5. Quy Trình Làm Việc Chi Tiết

### Quy Trình 1: Tạo Nội Dung Mới

```
Bước 1:  /research [chủ đề]
          ↓
Bước 2:  Đọc báo cáo research trong research/
          ↓
Bước 3:  /write [chủ đề]
          ↓
Bước 4:  Đọc feedback từ agents trong drafts/
          ↓
Bước 5:  Chỉnh sửa theo khuyến nghị
          ↓
Bước 6:  /optimize [file]
          ↓
Bước 7:  /publish-draft [file]
```

### Quy Trình 2: Cập Nhật Nội Dung Có Sẵn

```
Bước 1:  /analyze-existing [URL]
          ↓
Bước 2:  Đọc báo cáo, kiểm tra content health score
          ↓
Bước 3:  /rewrite [chủ đề]
          ↓
Bước 4:  Đọc tóm tắt thay đổi
          ↓
Bước 5:  /optimize [file]
          ↓
Bước 6:  Di chuyển sang published/
```

### Quy Trình 3: Quick Content Audit

```bash
/analyze-existing https://yoursite.com/blog/post-1
/analyze-existing https://yoursite.com/blog/post-2
/analyze-existing https://yoursite.com/blog/post-3
```

Ưu tiên rewrites dựa trên:
- Health score thấp nhất
- Traffic potential cao nhất
- Tầm quan trọng chiến lược

---

## 6. Các Agent Chuyên Biệt

### Content Analyzer
**Phân tích nội dung toàn diện**

- Search intent classification
- Keyword density và clustering
- Content length comparison
- Readability scoring (Flesch Reading Ease)
- SEO quality rating (0-100)

### SEO Optimizer
**Phân tích và tối ưu on-page SEO**

- Keyword optimization
- Content structure
- Internal/external links
- Meta elements
- Readability

### Meta Creator
**Tạo meta title và description**

- 5 title variations (50-60 chars)
- 5 description variations (150-160 chars)
- SERP preview
- Conversion-optimized copy

### Internal Linker
**Chiến lược liên kết nội bộ**

- 3-5 đề xuất liên kết cụ thể
- Vị trí đặt chính xác
- Anchor text khuyến nghị

### Keyword Mapper
**Phân tích placement từ khóa**

- Keyword density và distribution
- Distribution heatmap
- Gap analysis
- Cannibalization risk

### Editor
**Cải thiện tính người của bài viết**

- Humanity score (0-100)
- Trước/sau comparisons
- Pattern analysis
- Inject personality

### CRO Analyst
**Phân tích landing page**

- Above-the-fold effectiveness
- CTA quality
- Trust signals
- Friction points

---

## 7. Tối Ưu Hóa Nội Dung

### Trước Khi Viết

1. **Luôn research trước**: `research` trước `write`
2. **Đọc context files**: Đọc `brand-voice.md` và `writing-examples.md`
3. **Kiểm tra keywords**: Xác nhận target keyword trong `target-keywords.md`
4. **Plan internal links**: Xem `internal-links-map.md` cho cơ hội liên kết

### Trong Khi Viết

1. **Theo brief**: Sử dụng research brief làm outline
2. **Tích hợp từ khóa tự nhiên**: Không nhồi nhét
3. **Thêm giá trị**: Mỗi section phải có actionable insights
4. **Dùng ví dụ**: Include scenarios thực tế
5. **Cite nguồn**: Liên kết đến statistics và data sources

### Sau Khi Viết

1. **Đọc agent output**: Đọc kỹ tất cả khuyến nghị
2. **Address high-priority**: Sửa critical issues trước
3. **Run optimize**: `/optimize` cho polish cuối cùng
4. **Self-edit**: Đọc như người đọc target
5. **Check quality**: Verify all checklist items

---

## 8. Tiêu Chuẩn Chất Lượng

### Nội Dung
- [ ] Tối thiểu 2,000 từ (2,500-3,000+ preferred)
- [ ] Giá trị độc đáo so với đối thủ
- [ ] Chính xác và cập nhật
- [ ] Actionable advice cho target audience
- [ ] Brand voice được duy trì

### SEO
- [ ] Primary keyword density: 1-2%
- [ ] Keyword trong H1, 100 từ đầu, 2-3 H2s
- [ ] 3-5 internal links với anchor text mô tả
- [ ] 2-3 external authority links
- [ ] Meta title: 50-60 ký tự
- [ ] Meta description: 150-160 ký tự
- [ ] Proper H1>H2>H3 hierarchy

### Readability
- [ ] Reading level: 8th-10th grade
- [ ] Average sentence length: 15-20 words
- [ ] Paragraphs: 2-4 sentences
- [ ] Subheadings mỗi 300-400 words
- [ ] Lists và formatting cho scannability

### Structure
- [ ] Compelling introduction (hook, problem, promise)
- [ ] Logical section flow
- [ ] Clear conclusion với CTA
- [ ] Examples và data included

---

## 9. Các Kỹ Năng Marketing

Truy cập qua slash commands:

| Danh Mục | Skills |
|----------|--------|
| **Copywriting** | `/copywriting`, `/copy-editing` |
| **CRO** | `/page-cro`, `/form-cro`, `/signup-flow-cro`, `/onboarding-cro`, `/popup-cro`, `/paywall-upgrade-cro` |
| **Strategy** | `/content-strategy`, `/pricing-strategy`, `/launch-strategy`, `/marketing-ideas` |
| **Channels** | `/email-sequence`, `/social-content`, `/paid-ads` |
| **SEO** | `/seo-audit`, `/schema-markup`, `/programmatic-seo`, `/competitor-alternatives` |
| **Analytics** | `/analytics-tracking`, `/ab-test-setup` |
| **Other** | `/referral-program`, `/free-tool-strategy`, `/marketing-psychology` |

---

## 10. Xử Lý Sự Cố

### "Content không nghe như thương hiệu của tôi"

**Giải pháp**:
- Cập nhật `context/brand-voice.md` với guidance cụ thể hơn
- Thêm diverse examples vào `context/writing-examples.md`
- Reference specific examples khi dùng `/write`

### "Keyword density quá cao/thấp"

**Giải pháp**:
- Xem lại `seo-guidelines.md` target density (1-2%)
- Dùng `/optimize` để get specific keyword placement suggestions
- Dùng Keyword Mapper agent cho distribution analysis

### "Internal links không relevant"

**Giải pháp**:
- Cập nhật `context/internal-links-map.md` với current pages
- Tổ chức theo topic cluster cho easier agent matching
- Provide more context về what each page covers

### "Articles quá giống đối thủ"

**Giải pháp**:
- Cập nhật `competitor-analysis.md` với differentiation opportunities
- Thêm unique advantages vào `brand-voice.md` và `features.md`
- Reference specific differentiation angles trong `/research`

---

## Maintenance Định Kỳ

### Hàng Tuần
- Thêm topic ideas mới vào `topics/`
- Cập nhật `target-keywords.md` với keyword opportunities mới
- Kiểm tra broken links trong `internal-links-map.md`

### Hàng Tháng
- Xem lại published content performance
- Cập nhật `writing-examples.md` nếu có better examples
- Thêm newly published content vào `internal-links-map.md`
- Track competitor activity trong `competitor-analysis.md`

### Hàng Quý
- Full audit của context files
- Cập nhật SEO guidelines dựa trên algorithm changes
- Comprehensive competitor analysis refresh
- Review và update topic clusters trong `target-keywords.md`

---

## Python Scripts

Chạy từ repo root:

```bash
# Content research
python3 research_quick_wins.py
python3 research_competitor_gaps.py
python3 research_performance_matrix.py
python3 research_priorities_comprehensive.py
python3 research_serp_analysis.py
python3 research_topic_clusters.py
python3 research_trending.py

# SEO analysis (cần config/competitors.json)
python3 seo_baseline_analysis.py
python3 seo_bofu_rankings.py
python3 seo_competitor_analysis.py

# Test API connectivity
python3 test_dataforseo.py
```

---

## Checklist Trước Khi Bắt Đầu

- [ ] Đã cài đặt `pip install -r data_sources/requirements.txt`
- [ ] Đã copy và điền `data_sources/config/.env`
- [ ] Đã điền tất cả context files (ít nhất: brand-voice, writing-examples, features, seo-guidelines)
- [ ] Đã đọc README này hoàn toàn
- [ ] Đã chạy `python3 test_dataforseo.py` để verify API connectivity

---

**Ready to start?**

1. Configure context files của bạn
2. Run `/research [your topic]`
3. Review the brief
4. Run `/write [your topic]`
5. Publish amazing content!

Chúc bạn viết content thành công! 🚀
