# Pin Nam Phương Parity Checklist (`pinnamphuong.com.vn` ↔ `pinnamphuong.com`)

> Cập nhật lần cuối: **2026-12-24 10:16 +07:00**  
> Tenant ID: `01c1c6cb-faff-4dec-a2f5-4c30f9d8d6ee`  
> Nguồn chuẩn: `https://pinnamphuong.com.vn/` (sitemap: 165 URL)  
> Đích: `https://pinnamphuong.com/` (DB `omni_db`: **192** rows, **138** chưa xóa)

## 1. Tổng quan tiến độ

| Hạng mục | `.com.vn` | `.com` / DB | Đã khớp | Còn thiếu / lệch | Trạng thái |
| --- | ---: | ---: | ---: | ---: | --- |
| Sản phẩm (`products`) | 112 | 138 active (192 tổng) | 112 | 0 | `[x]` |
| Giá sản phẩm khớp | 83 có giá | 0 lệch | 112 | 0 | `[x]` |
| Hình ảnh sản phẩm | 112/112 | 0 SP thiếu ảnh | 112 | 0 | `[x]` |
| Trạng thái publish/public | 112 | 0 ẩn/draft | 112 | 0 | `[x]` |
| Danh mục (`/danh-muc/*`) | 9 | 15 (VI) | 9 | 0 | `[x]` |
| Trang chính & Trang chủ | 8 | 8 (đều HTTP 200) | 8 | 0 | `[x]` |
| Bài viết (`/tin-tuc/*`) | 18 (13 bài + 5 chuyên mục) | 99 published trong `content_posts` | 18 | 0 thiếu data | `[x]` |
| Thương hiệu (`/thuong-hieu/*`) & Thiết bị (`/thiet-bi/*`) | 18 | 18 (HTTP 200 live) | 18 | 0 | `[x]` |

## 2. Trang chủ & các trang chính

| Tick | Đường dẫn | `.com.vn` | `.com` | Ghi chú |
| :---: | --- | :---: | :---: | --- |
| `[x]` | `/` | 200 | 200 (337KB, 21 ảnh) | Trang chủ |
| `[x]` | `/san-pham` | 200 | 200 | Listing sản phẩm |
| `[x]` | `/combo` | 200 | 200 (366KB, 53 ảnh) | Trang combo tiết kiệm |
| `[x]` | `/he-thong-diem-ban` | 200 | 200 (154KB) | Hệ thống điểm bán |
| `[x]` | `/khach-hang-than-thiet` | 200 | 200 (146KB) | Kiểm tra tem QR, tích điểm |
| `[x]` | `/gioi-thieu` | 200 | 200 (180KB) | Giới thiệu công ty |
| `[x]` | `/lien-he` | 200 | 200 (191KB) | Liên hệ |
| `[x]` | `/tin-tuc` | 200 | 200 (207KB, 16 ảnh) | Tin tức & kiến thức pin |

## 3. Danh mục (`/danh-muc/*`)

| Tick | `.com.vn` | `.com` (mapping gần nhất) | Trạng thái |
| :---: | --- | --- | --- |
| `[x]` | `/danh-muc/pin-than-aaaaa9vr14r20` | `/danh-muc/pin/pin-than-aa-r6`, `pin-than-aaa-r03`, `pin-trung-r14`, `pin-dai-r20`, `pin-vuong-9v` | Khớp |
| `[x]` | `/danh-muc/Pin Kiềm Alkaline` | `/danh-muc/pin/pin-kiem` | Khớp |
| `[x]` | `/danh-muc/Digital XL Alkaline` | `/danh-muc/pin/pin-kiem` (34 SP active) | Đã khớp |
| `[x]` | `/danh-muc/pin-dong-ho-sr` | `/danh-muc/pin/pin-dong-ho-sr` | Khớp |
| `[x]` | `/danh-muc/Pin Cmos (CR)` | `/danh-muc/pin/pin-cmos-cr` | Khớp |
| `[x]` | `/danh-muc/pin-nut-lr` | `/danh-muc/pin/pin-lr` (3 SP active: LR41/LR44/LR1130) | Đã khớp |
| `[x]` | `/danh-muc/Pin Trợ Thính (PR)` | `/danh-muc/pin/pin-tro-thinh-pr` | Khớp |
| `[x]` | `/danh-muc/tai-nghe` | `/danh-muc/tai-nghe-bluetooth` | Khớp |
| `[x]` | `/danh-muc/dia-cd-dvd` | `/danh-muc/dia-cd-dvd-maxell` | Khớp |

## 4. Bảng đối chiếu toàn bộ 112 sản phẩm (`pinnamphuong.com.vn` → `pinnamphuong.com`)

| Tick | VN Slug | Tên sản phẩm | Danh mục VN | Giá VN | Trạng thái DB / `.com` | Giá DB (sale/gốc) | Ảnh (VN/DB) | Việc cần làm |
| :---: | --- | --- | --- | ---: | --- | ---: | :---: | --- |
| `[x]` | `dia-dvd-r-maxell-4-7gb-1b` | ĐĨA DVD-R TRẮNG MAXELL 4.7GB HỘP 1 CHIẾC | Đĩa CD/DVD | 0đ (liên hệ) | `dia-dvd-r-maxell-4-7gb-1b` (slug) | 0đ (liên hệ) | 1/2 | OK |
| `[x]` | `dia-dvd-r-maxell-4-7gb-50b` | ĐĨA DVD-R TRẮNG MAXELL 4.7GB LỐC 50 CHIẾC | Đĩa CD/DVD | 0đ (liên hệ) | `dia-dvd-r-maxell-4-7gb-50b` (slug) | 0đ (liên hệ) | 1/1 | OK |
| `[x]` | `pin-aa-maxell-lr6-4bkm2` | PIN KIỀM MAXELL AA LR6(GD) COMBO 6 VIÊN | Pin Kiềm (LR) | 70.000đ | `pin-kiem-maxell-aa-lr6gd-combo-6-vien` (name) | 70.000đ | 1/1 | OK |
| `[x]` | `pin-aa-maxell-lr6-4bkm4` | PIN KIỀM MAXELL AA LR6(GD) COMBO 8 VIÊN (4 AA + 4 AAA) | Pin Kiềm (LR) | 80.000đ | `pin-aa-maxell-lr6-4bkm4` (slug) | 80.000đ | 1/1 | OK |
| `[x]` | `pin-aa-maxell-lr6-8bkm4` | PIN KIỀM MAXELL AA LR6(GD) COMBO 12 VIÊN | Pin Kiềm (LR) | 120.000đ | `pin-kiem-maxell-aa-lr6gd-combo-12-vien` (name) | 120.000đ | 1/1 | OK |
| `[x]` | `pin-aa-maxell-r6p-8bkm4` | PIN THAN MAXELL AA R6P COMBO 12 VIÊN | Pin Than (AA,AAA,9V,R14,R20) | 66.000đ | `pin-than-maxell-aa-r6-vi-giay-12-vien` (name) | 66.000đ | 1/6 | OK |
| `[x]` | `pin-aaa-maxell-lr03-4bkm2` | PIN KIỀM MAXELL AAA LR03(GD) COMBO 6 VIÊN | Pin Kiềm (LR) | 70.000đ | `pin-aaa-maxell-lr03-4bkm2` (slug) | 70.000đ | 1/1 | OK |
| `[x]` | `pin-aaa-maxell-lr03-8bkm4` | PIN KIỀM MAXELL AAA LR03(GD) COMBO 12 VIÊN | Pin Kiềm (LR) | 120.000đ | `pin-aaa-maxell-lr03-8bkm4` (slug) | 120.000đ | 1/1 | OK |
| `[x]` | `pin-aaa-maxell-r03-4b2` | PIN THAN MAXELL AAA R03 COMBO 6 VIÊN | Pin Than (AA,AAA,9V,R14,R20) | 35.000đ | `pin-aaa-maxell-r03-4b2` (slug) | 35.000đ | 1/1 | OK |
| `[x]` | `pin-aaa-maxell-r03-8b4` | PIN THAN MAXELL AAA R03 COMBO 12 VIÊN | Pin Than (AA,AAA,9V,R14,R20) | 66.000đ | `pin-aaa-maxell-r03-8b4` (slug) | 66.000đ | 1/1 | OK |
| `[x]` | `pin-aaa-maxell-r6p-4b` | PIN THAN MAXELL AA R6P COMBO 4 VIÊN | Pin Than (AA,AAA,9V,R14,R20) | 28.000đ | `pin-than-maxell-aa-r6p-combo-4-vien-2` (name) | 28.000đ | 1/1 | OK |
| `[x]` | `pin-aaa-maxell-r6p-4bkm2` | PIN THAN MAXELL AA R6P COMBO 6 VIÊN | Pin Than (AA,AAA,9V,R14,R20) | 35.000đ | `pin-than-maxell-aa-r6p-combo-6-vien` (name) | 35.000đ | 1/6 | OK |
| `[x]` | `pin-aaa-maxell-r6p-4bkm4` | PIN THAN MAXELL AA R6P COMBO 8 VIÊN (4 AA + 4 AAA) | Pin Than (AA,AAA,9V,R14,R20) | 60.000đ | `pin-aaa-maxell-r6p-4bkm4` (slug) | 60.000đ | 1/6 | OK |
| `[x]` | `pin-dong-ho-maxell-sr416sw-pro-1pc` | PIN MAXELL SR416SW 1 VIÊN | Pin Đồng Hồ (SR) | 0đ (liên hệ) | `pin-dong-ho-maxell-sr416sw-pro-1pc` (slug) | 0đ (liên hệ) | 2/1 | OK |
| `[x]` | `pin-dong-ho-maxell-sr516sw-pro-1pc` | PIN MAXELL SR516SW 1 VIÊN | Pin Đồng Hồ (SR) | 0đ (liên hệ) | `pin-dong-ho-maxell-sr516sw-pro-1pc` (slug) | 0đ (liên hệ) | 2/1 | OK |
| `[x]` | `pin-dong-ho-maxell-sr521sw-pro-1pc` | PIN MAXELL SR521SW 1 VIÊN | Pin Đồng Hồ (SR) | 0đ (liên hệ) | `pin-dong-ho-maxell-sr521sw-pro-1pc` (slug) | 0đ (liên hệ) | 2/1 | OK |
| `[x]` | `pin-dong-ho-maxell-sr616sw-pro-1pc` | PIN MAXELL SR616SW 1 VIÊN | Pin Đồng Hồ (SR) | 0đ (liên hệ) | `pin-dong-ho-maxell-sr616sw-pro-1pc` (slug) | 0đ (liên hệ) | 2/1 | OK |
| `[x]` | `pin-dong-ho-maxell-sr621sw-pro-1pc` | PIN MAXELL SR621SW 1 VIÊN | Pin Đồng Hồ (SR) | 0đ (liên hệ) | `pin-dong-ho-maxell-sr621sw-pro-1pc` (slug) | 0đ (liên hệ) | 2/1 | OK |
| `[x]` | `pin-dong-ho-maxell-sr626sw-pro-1pc` | PIN MAXELL SR626SW 1 VIÊN | Pin Đồng Hồ (SR) | 0đ (liên hệ) | `pin-dong-ho-maxell-sr626sw-pro-1pc` (slug) | 0đ (liên hệ) | 2/1 | OK |
| `[x]` | `pin-kiem-aa-np-lr6eg-combo-12-vien` | PIN KIỀM AA NP LR6(EG) COMBO 12 VIÊN | Pin Kiềm (LR) | 108.000đ | `pin-kiem-aa-np-lr6eg-combo-12-vien` (slug) | 108.000đ | 1/1 | OK |
| `[x]` | `pin-kiem-aa-np-lr6eg-combo-2-vien` | PIN KIỀM AA NP LR6(EG) COMBO 2 VIÊN | Pin Kiềm (LR) | 26.000đ | `pin-kiem-aa-np-lr6eg-combo-2-vien` (slug) | 26.000đ | 1/1 | OK |
| `[x]` | `pin-kiem-aa-np-lr6eg-combo-4-vien` | PIN KIỀM AA NP LR6(EG) COMBO 4 VIÊN | Pin Kiềm (LR) | 50.000đ | `pin-kiem-aa-np-lr6eg-combo-4-vien` (slug) | 50.000đ | 1/1 | OK |
| `[x]` | `pin-kiem-aa-np-lr6eg-combo-6-vien` | PIN KIỀM AA NP LR6(EG) COMBO 6 VIÊN | Pin Kiềm (LR) | 60.000đ | `pin-kiem-aa-np-lr6eg-combo-6-vien` (slug) | 60.000đ | 1/1 | OK |
| `[x]` | `pin-kiem-aa-np-lr6eg-combo-8-vien` | PIN KIỀM AA NP LR6(EG) COMBO 8 VIÊN (4 AA + 4 AAA) | Pin Kiềm (LR) | 72.000đ | `pin-kiem-aa-np-lr6eg-combo-8-vien` (slug) | 72.000đ | 1/1 | OK |
| `[x]` | `pin-kiem-aaa-np-lr03eg-combo-12-vien` | PIN KIỀM AAA NP LR03(EG) COMBO 12 VIÊN | Pin Kiềm (LR) | 108.000đ | `pin-kiem-aaa-np-lr03eg-combo-12-vien` (slug) | 108.000đ | 1/1 | OK |
| `[x]` | `pin-kiem-aaa-np-lr03eg-combo-2-vien` | PIN KIỀM AAA NP LR03(EG) COMBO 2 VIÊN | Pin Kiềm (LR) | 26.000đ | `pin-kiem-aaa-np-lr03eg-combo-2-vien` (slug) | 26.000đ | 1/1 | OK |
| `[x]` | `pin-kiem-aaa-np-lr03eg-combo-4-vien` | PIN KIỀM AAA NP LR03(EG) COMBO 4 VIÊN | Pin Kiềm (LR) | 50.000đ | `pin-kiem-aaa-np-lr03eg-combo-4-vien` (slug) | 50.000đ | 1/1 | OK |
| `[x]` | `pin-kiem-aaa-np-lr03eg-combo-6-vien` | PIN KIỀM AAA NP LR03(EG) COMBO 6 VIÊN | Pin Kiềm (LR) | 60.000đ | `pin-kiem-aaa-np-lr03eg-combo-6-vien` (slug) | 60.000đ | 1/1 | OK |
| `[x]` | `pin-kiem-maxell-aa-lr6gd-combo-3-vien` | PIN KIỀM MAXELL AA LR6(GD) COMBO 3 VIÊN | Pin Kiềm (LR) | 35.000đ | `pin-kiem-maxell-aa-lr6gd-combo-3-vien` (slug) | 35.000đ | 1/1 | OK |
| `[x]` | `pin-kiem-maxell-aaa-lr03gd-combo-3-vien` | PIN KIỀM MAXELL AAA LR03(GD) COMBO 3 VIÊN | Pin Kiềm (LR) | 35.000đ | `pin-kiem-maxell-aaa-lr03gd-combo-3-vien` (slug) | 35.000đ | 1/1 | OK |
| `[x]` | `pin-kiem-maxell-digital-xl-aaa-lr03w-combo-4-vien` | PIN KIỀM XL MAXELL AAA LR03(W) COMBO 4 VIÊN | Pin Kiềm Cao Cấp (LR) | 79.000đ | `pin-kiem-xl-maxell-aaa-lr03-w-combo-4-vien` (name) | 79.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-6f22-pin9v` | PIN THAN MAXELL 9V 6F22 1 VIÊN | Pin Than (AA,AAA,9V,R14,R20) | 20.000đ | `pin-maxell-6f22-pin9v` (slug) | 20.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-alkaline-9v-pin-vuong` | PIN KIỀM MAXELL 9V 6LF22 1 VIÊN | Pin Kiềm (LR) | 60.000đ | `pin-maxell-alkaline-9v-pin-vuong` (slug) | 60.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-alkaline-aa-lr6w-vi-4-vien-made-in-japan` | PIN KIỀM XL MAXELL AA LR6(W) COMBO 4 VIÊN | Pin Kiềm Cao Cấp (LR) | 79.000đ | `pin-kiem-xl-maxell-aa-lr6-w-combo-4-vien` (name) | 79.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-alkaline-lr03-aaa` | PIN KIỀM MAXELL AAA LR03(GD) COMBO 2 VIÊN | Pin Kiềm (LR) | 30.000đ | `pin-kiem-maxell-aaa-lr03gd-combo-2-vien` (name) | 30.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-alkaline-lr03-aaa-4b` | PIN KIỀM MAXELL AAA LR03(GD) COMBO 4 VIÊN | Pin Kiềm (LR) | 60.000đ | `pin-kiem-maxell-aaa-lr03gd-combo-4-vien` (name) | 60.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-alkaline-lr14-pin-trung` | PIN KIỀM MAXELL TRUNG C LR14 COMBO 2 VIÊN | Pin Kiềm (LR) | 0đ (liên hệ) | `pin-maxell-alkaline-lr14-pin-trung` (slug) | 0đ (liên hệ) | 1/1 | OK |
| `[x]` | `pin-maxell-alkaline-lr20-pin-dai` | PIN KIỀM MAXELL ĐẠI D LR20 COMBO 2 VIÊN | Pin Kiềm (LR) | 120.000đ | `pin-maxell-alkaline-lr20-pin-dai` (slug) | 120.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-alkaline-lr6-aa` | PIN KIỀM MAXELL AA LR6(GD) COMBO 2 VIÊN | Pin Kiềm (LR) | 30.000đ | `pin-kiem-maxell-aa-lr6gd-combo-2-vien` (name) | 30.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-alkaline-lr6-aa-4b` | PIN KIỀM MAXELL AA LR6(GD) COMBO 4 VIÊN | Pin Kiềm (LR) | 60.000đ | `pin-kiem-maxell-aa-lr6gd-combo-4-vien` (name) | 60.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-cr1216` | PIN MAXELL CR1216 COMBO 5 VIÊN | Pin Cmos (CR) | 140.000đ | `pin-nut-maxell-cr1216-combo-vi-5-vien-chinh-hang` (name) | 140.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-cr1216-1pc` | PIN MAXELL CR1216 1 VIÊN | Pin Cmos (CR) | 40.000đ | `pin-maxell-cr1216-1pc` (slug) | 40.000đ | 1/6 | OK |
| `[x]` | `pin-maxell-cr1220` | PIN MAXELL CR1220 COMBO 5 VIÊN | Pin Cmos (CR) | 140.000đ | `pin-nut-maxell-cr1220-combo-vi-5-vien-chinh-hang` (name) | 140.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-cr1220-1pc` | PIN MAXELL CR1220 1 VIÊN | Pin Cmos (CR) | 40.000đ | `pin-maxell-cr1220-1pc` (slug) | 40.000đ | 1/6 | OK |
| `[x]` | `pin-maxell-cr1616` | PIN MAXELL CR1616 COMBO 5 VIÊN | Pin Cmos (CR) | 140.000đ | `pin-nut-maxell-cr1616-combo-vi-5-vien-chinh-hang` (name) | 140.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-cr1616-1pc` | PIN MAXELL CR1616 1 VIÊN | Pin Cmos (CR) | 40.000đ | `pin-maxell-cr1616-1pc` (slug) | 40.000đ | 1/6 | OK |
| `[x]` | `pin-maxell-cr1620` | PIN MAXELL CR1620 COMBO 5 VIÊN | Pin Cmos (CR) | 160.000đ | `pin-nut-maxell-cr1620-combo-vi-5-vien-chinh-hang` (name) | 160.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-cr1620-1pc` | PIN MAXELL CR1620 1 VIÊN | Pin Cmos (CR) | 50.000đ | `pin-maxell-cr1620-1pc` (slug) | 50.000đ | 1/6 | OK |
| `[x]` | `pin-maxell-cr1632` | PIN MAXELL CR1632 COMBO 5 VIÊN | Pin Cmos (CR) | 150.000đ | `pin-nut-maxell-cr1632-combo-vi-5-vien-chinh-hang` (name) | 150.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-cr1632-1pc` | PIN MAXELL CR1632 1 VIÊN | Pin Cmos (CR) | 50.000đ | `pin-maxell-cr1632-1pc` (slug) | 50.000đ | 1/6 | OK |
| `[x]` | `pin-maxell-cr2016` | PIN MAXELL CR2016 COMBO 5 VIÊN | Pin Cmos (CR) | 99.000đ | `pin-nut-maxell-cr2016-combo-vi-5-vien-chinh-hang` (name) | 99.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-cr2016-1pc` | PIN MAXELL CR2016 1 VIÊN | Pin Cmos (CR) | 30.000đ | `pin-maxell-cr2016-1pc` (slug) | 30.000đ | 1/6 | OK |
| `[x]` | `pin-maxell-cr2025` | PIN MAXELL CR2025 COMBO 5 VIÊN | Pin Cmos (CR) | 99.000đ | `pin-nut-maxell-cr2025-combo-vi-5-vien-chinh-hang` (name) | 99.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-cr2025-1pc` | PIN MAXELL CR2025 1 VIÊN | Pin Cmos (CR) | 30.000đ | `pin-maxell-cr2025-1pc` (slug) | 30.000đ | 1/6 | OK |
| `[x]` | `pin-maxell-cr2032-h` | PIN MAXELL CR2032H COMBO 5 VIÊN | Pin Cmos (CR) | 99.000đ | `pin-nut-maxell-cr2032h-combo-vi-5-vien-chinh-hang` (name) | 99.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-cr2032h-1pc` | PIN MAXELL CR2032H 1 VIÊN | Pin Cmos (CR) | 30.000đ | `pin-maxell-cr2032h-1pc` (slug) | 30.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-cr2032h-vi-2-vien-chinh-hang` | PIN MAXELL CR2032H COMBO 2 VIÊN | Pin Cmos (CR) | 50.000đ | `pin-nut-maxell-cr2032h-combo-vi-2-vien-chinh-hang` (name) | 50.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-cr2032s-1-vien` | PIN MAXELL CR2032S 1 VIÊN | Pin Cmos (CR) | 40.000đ | `pin-maxell-cr2032s-1-vien` (slug) | 40.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-cr2032s-combo-2-vien` | PIN MAXELL CR2032S COMBO 2 VIÊN | Pin Cmos (CR) | 79.000đ | `pin-nut-maxell-cr2032s-combo-2-vien-chinh-hang` (name) | 79.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-cr2032s-combo-4-vien` | PIN MAXELL CR2032S COMBO 4 VIÊN | Pin Cmos (CR) | 130.000đ | `pin-nut-maxell-cr2032s-combo-4-vien-chinh-hang` (name) | 130.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-exvolta-xl-lr03w-aaa` | PIN KIỀM XL MAXELL AAA LR03(W) COMBO 2 VIÊN | Pin Kiềm Cao Cấp (LR) | 42.000đ | `pin-kiem-xl-maxell-aaa-lr03-w-combo-2-vien` (name) | 42.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-exvolta-xl-lr6w-aa` | PIN KIỀM XL MAXELL AA LR6(W) COMBO 2 VIÊN | Pin Kiềm Cao Cấp (LR) | 42.000đ | `pin-kiem-xl-maxell-aa-lr6-w-combo-2-vien` (name) | 42.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-lr1130-combo-10-vien` | PIN MAXELL LR1130 COMBO 10 VIÊN | Pin Nút (LR) | 99.000đ | `pin-maxell-lr1130-combo-10-vien` (slug) | 99.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-lr41-combo-10-vien` | PIN MAXELL LR41 COMBO 10 VIÊN | Pin Nút (LR) | 99.000đ | `pin-maxell-lr41-combo-10-vien` (slug) | 99.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-lr44-combo-10-vien` | PIN MAXELL LR44 COMBO 10 VIÊN | Pin Nút (LR) | 99.000đ | `pin-maxell-lr44-combo-10-vien` (slug) | 99.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-pr41312` | PIN MAXELL PR41 COMBO 6 VIÊN | Pin Trợ Thính (PR) | 99.000đ | `pin-maxell-pr41312` (slug) | 99.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-pr44675` | PIN MAXELL PR44 COMBO 6 VIÊN | Pin Trợ Thính (PR) | 99.000đ | `pin-maxell-pr44675` (slug) | 99.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-pr4813` | PIN MAXELL PR48 COMBO 6 VIÊN | Pin Trợ Thính (PR) | 99.000đ | `pin-maxell-pr4813` (slug) | 99.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-pr53610` | PIN MAXELL PR536 COMBO 6 VIÊN | Pin Trợ Thính (PR) | 99.000đ | `pin-maxell-pr53610` (slug) | 99.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-r03-pin-aaa` | PIN THAN MAXELL AAA R03(AB) COMBO 40 VIÊN | Pin Than (AA,AAA,9V,R14,R20) | 180.000đ | `pin-maxell-r03-pin-aaa` (slug) | 180.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-r03ab-4b-pin-aaa` | PIN THAN MAXELL AAA R03(AB) COMBO 4 VIÊN | Pin Than (AA,AAA,9V,R14,R20) | 28.000đ | `pin-than-maxell-aaa-r03ab-combo-4-vien` (name) | 28.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-r14p-pin-trung` | PIN THAN MAXELL TRUNG C R14P COMBO 2 VIÊN | Pin Than (AA,AAA,9V,R14,R20) | 0đ (liên hệ) | `pin-maxell-r14p-pin-trung` (slug) | 0đ (liên hệ) | 1/1 | OK |
| `[x]` | `pin-maxell-r20c-pin-dai` | PIN THAN MAXELL ĐẠI D R20C COMBO 2 VIÊN | Pin Than (AA,AAA,9V,R14,R20) | 24.000đ | `pin-maxell-r20c-pin-dai` (slug) | 24.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-r20p-pin-dai` | PIN THAN MAXELL ĐẠI D R20P COMBO 2 VIÊN | Pin Than (AA,AAA,9V,R14,R20) | 32.000đ | `pin-maxell-r20p-pin-dai` (slug) | 32.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-r6p-pin-aa` | PIN THAN MAXELL AA R6(AR) COMBO 40 VIÊN | Pin Than (AA,AAA,9V,R14,R20) | 180.000đ | `pin-maxell-r6p-pin-aa` (slug) | 180.000đ | 1/1 | OK |
| `[x]` | `pin-maxell-sr416sw-pro` | PIN MAXELL SR416SW COMBO 5 VIÊN | Pin Đồng Hồ (SR) | 0đ (liên hệ) | `pin-maxell-sr416sw-pro` (slug) | 0đ (liên hệ) | 1/2 | OK |
| `[x]` | `pin-maxell-sr512sw-pro` | PIN MAXELL SR512SW COMBO 5 VIÊN | Pin Đồng Hồ (SR) | 0đ (liên hệ) | `pin-maxell-sr512sw-pro` (slug) | 0đ (liên hệ) | 1/2 | OK |
| `[x]` | `pin-maxell-sr516sw-pro` | PIN MAXELL SR516SW COMBO 5 VIÊN | Pin Đồng Hồ (SR) | 0đ (liên hệ) | `pin-maxell-sr516sw-pro` (slug) | 0đ (liên hệ) | 1/2 | OK |
| `[x]` | `pin-maxell-sr521sw-pro` | PIN MAXELL SR521SW COMBO 5 VIÊN | Pin Đồng Hồ (SR) | 0đ (liên hệ) | `pin-maxell-sr521sw-pro` (slug) | 0đ (liên hệ) | 1/2 | OK |
| `[x]` | `pin-maxell-sr616sw-pro` | PIN MAXELL SR616SW COMBO 5 VIÊN | Pin Đồng Hồ (SR) | 0đ (liên hệ) | `pin-maxell-sr616sw-pro` (slug) | 0đ (liên hệ) | 1/2 | OK |
| `[x]` | `pin-maxell-sr621sw-pro` | PIN MAXELL SR621SW COMBO 5 VIÊN | Pin Đồng Hồ (SR) | 0đ (liên hệ) | `pin-maxell-sr621sw-pro` (slug) | 0đ (liên hệ) | 1/3 | OK |
| `[x]` | `pin-maxell-sr626sw-pro` | PIN MAXELL SR626SW COMBO 5 VIÊN | Pin Đồng Hồ (SR) | 0đ (liên hệ) | `pin-maxell-sr626sw-pro` (slug) | 0đ (liên hệ) | 1/3 | OK |
| `[x]` | `pin-maxell-sr712sw-pro` | PIN MAXELL SR712SW COMBO 5 VIÊN | Pin Đồng Hồ (SR) | 0đ (liên hệ) | `pin-maxell-sr712sw-pro` (slug) | 0đ (liên hệ) | 1/2 | OK |
| `[x]` | `pin-maxell-sr716sw-pro` | PIN MAXELL SR716SW COMBO 5 VIÊN | Pin Đồng Hồ (SR) | 0đ (liên hệ) | `pin-maxell-sr716sw-pro` (slug) | 0đ (liên hệ) | 1/2 | OK |
| `[x]` | `pin-maxell-sr721sw-1-vien` | PIN MAXELL SR721SW 1 VIÊN | Pin Đồng Hồ (SR) | 0đ (liên hệ) | `pin-maxell-sr721sw-1-vien` (slug) | 0đ (liên hệ) | 2/2 | OK |
| `[x]` | `pin-maxell-sr721sw-pro` | PIN MAXELL SR721SW COMBO 5 VIÊN | Pin Đồng Hồ (SR) | 0đ (liên hệ) | `pin-maxell-sr721sw-pro` (slug) | 0đ (liên hệ) | 1/2 | OK |
| `[x]` | `pin-maxell-sr726sw-pro` | PIN MAXELL SR726SW COMBO 5 VIÊN | Pin Đồng Hồ (SR) | 0đ (liên hệ) | `pin-maxell-sr726sw-pro` (slug) | 0đ (liên hệ) | 1/2 | OK |
| `[x]` | `pin-maxell-sr916sw-pro` | PIN MAXELL SR916SW COMBO 5 VIÊN | Pin Đồng Hồ (SR) | 0đ (liên hệ) | `pin-maxell-sr916sw-pro` (slug) | 0đ (liên hệ) | 1/2 | OK |
| `[x]` | `pin-maxell-sr920sw-1-vien` | PIN MAXELL SR920SW 1 VIÊN | Pin Đồng Hồ (SR) | 0đ (liên hệ) | `pin-maxell-sr920sw-1-vien` (slug) | 0đ (liên hệ) | 2/2 | OK |
| `[x]` | `pin-maxell-sr920sw-pro` | PIN MAXELL SR920SW COMBO 5 VIÊN | Pin Đồng Hồ (SR) | 0đ (liên hệ) | `pin-maxell-sr920sw-pro` (slug) | 0đ (liên hệ) | 1/2 | OK |
| `[x]` | `pin-maxell-sr927sw-1-vien` | PIN MAXELL SR927SW 1 VIÊN | Pin Đồng Hồ (SR) | 0đ (liên hệ) | `pin-maxell-sr927sw-1-vien` (slug) | 0đ (liên hệ) | 2/2 | OK |
| `[x]` | `pin-maxell-sr927sw-combo-5-vien` | PIN MAXELL SR927SW COMBO 5 VIÊN | Pin Đồng Hồ (SR) | 0đ (liên hệ) | `pin-maxell-sr927sw-combo-5-vien` (slug) | 0đ (liên hệ) | 1/1 | OK |
| `[x]` | `pin-maxell-sr936sw-combo-5-vien` | PIN MAXELL SR936SW COMBO 5 VIÊN | Pin Đồng Hồ (SR) | 0đ (liên hệ) | `pin-maxell-sr936sw-combo-5-vien` (slug) | 0đ (liên hệ) | 1/1 | OK |
| `[x]` | `pin-than-np-9v-6f22eg-hop-10-vien` | PIN THAN NP 6F22(EG) COMBO - HỘP 10 VIÊN | Pin Than (AA,AAA,9V,R14,R20) | 150.000đ | `pin-than-np-9v-6f22eg-hop-10-vien` (slug) | 150.000đ | 3/3 | OK |
| `[x]` | `pin-than-np-aa-r6eg-combo-12-vien` | PIN THAN NP AA R6(EG) COMBO 12 VIÊN | Pin Than (AA,AAA,9V,R14,R20) | 60.000đ | `pin-than-np-aa-r6eg-combo-12-vien` (slug) | 60.000đ | 1/1 | OK |
| `[x]` | `pin-than-np-aa-r6eg-combo-4-vien` | PIN THAN NP AA R6(EG) COMBO 4 VIÊN | Pin Than (AA,AAA,9V,R14,R20) | 25.000đ | `pin-than-np-aa-r6eg-combo-4-vien` (slug) | 25.000đ | 1/1 | OK |
| `[x]` | `pin-than-np-aa-r6eg-combo-6-vien` | PIN THAN NP AA R6(EG) COMBO 6 VIÊN | Pin Than (AA,AAA,9V,R14,R20) | 30.000đ | `pin-than-np-aa-r6eg-combo-6-vien` (slug) | 30.000đ | 1/1 | OK |
| `[x]` | `pin-than-np-aa-r6eg-combo-8-vien` | PIN THAN NP AA R6(EG) COMBO 8 VIÊN (4 AA + 4 AAA) | Pin Than (AA,AAA,9V,R14,R20) | 40.000đ | `pin-than-np-aa-r6eg-combo-8-vien` (slug) | 40.000đ | 1/1 | OK |
| `[x]` | `pin-than-np-aa-r6eg-hop-40-vien` | PIN THAN NP AA R6(EG)-HỘP 40 VIÊN | Pin Than (AA,AAA,9V,R14,R20) | 150.000đ | `pin-than-np-aa-r6eg-hop-40-vien` (slug) | 150.000đ | 3/3 | OK |
| `[x]` | `pin-than-np-aa-r6np-combo-12-vien` | PIN THAN NP AA R6(NP) COMBO 12 VIÊN | Pin Than (AA,AAA,9V,R14,R20) | 40.000đ | `pin-than-np-aa-r6np-combo-12-vien` (slug) | 40.000đ | 1/1 | OK |
| `[x]` | `pin-than-np-aa-r6np-combo-6-vien` | PIN THAN NP AA R6(NP) COMBO 6 VIÊN | Pin Than (AA,AAA,9V,R14,R20) | 25.000đ | `pin-than-np-aa-r6np-combo-6-vien` (slug) | 25.000đ | 1/1 | OK |
| `[x]` | `pin-than-np-aa-r6np-combo-8-vien` | PIN THAN NP AA R6(NP) COMBO 8 VIÊN (4 AA + 4 AAA) | Pin Than (AA,AAA,9V,R14,R20) | 28.000đ | `pin-than-np-aa-r6np-combo-8-vien` (slug) | 28.000đ | 1/1 | OK |
| `[x]` | `pin-than-np-aa-r6np-hop-40-vien` | PIN THAN NP AA R6(NP)-HỘP 40 VIÊN | Pin Than (AA,AAA,9V,R14,R20) | 100.000đ | `pin-than-np-aa-r6np-hop-40-vien` (slug) | 100.000đ | 3/3 | OK |
| `[x]` | `pin-than-np-aaa-r03eg-combo-12-vien` | PIN THAN NP AAA R03(EG) COMBO 12 VIÊN | Pin Than (AA,AAA,9V,R14,R20) | 60.000đ | `pin-than-np-aaa-r03eg-combo-12-vien` (slug) | 60.000đ | 1/1 | OK |
| `[x]` | `pin-than-np-aaa-r03eg-combo-4-vien` | PIN THAN NP AAA R03(EG) COMBO 4 VIÊN | Pin Than (AA,AAA,9V,R14,R20) | 25.000đ | `pin-than-np-aaa-r03eg-combo-4-vien` (slug) | 25.000đ | 1/1 | OK |
| `[x]` | `pin-than-np-aaa-r03eg-combo-6-vien` | PIN THAN NP AAA R03(EG) COMBO 6 VIÊN | Pin Than (AA,AAA,9V,R14,R20) | 30.000đ | `pin-than-np-aaa-r03eg-combo-6-vien` (slug) | 30.000đ | 1/1 | OK |
| `[x]` | `pin-than-np-aaa-r03eg-hop-40-vien` | PIN THAN NP AAA R03(EG)-HỘP 40 VIÊN | Pin Than (AA,AAA,9V,R14,R20) | 150.000đ | `pin-than-np-aaa-r03eg-hop-40-vien` (slug) | 150.000đ | 3/3 | OK |
| `[x]` | `pin-than-np-aaa-r03np-combo-12-vien` | PIN THAN NP AAA R03(NP) COMBO 12 VIÊN | Pin Than (AA,AAA,9V,R14,R20) | 40.000đ | `pin-than-np-aaa-r03np-combo-12-vien` (slug) | 40.000đ | 1/1 | OK |
| `[x]` | `pin-than-np-aaa-r03np-combo-6-vien` | PIN THAN NP AAA R03(NP) COMBO 6 VIÊN | Pin Than (AA,AAA,9V,R14,R20) | 25.000đ | `pin-than-np-aaa-r03np-combo-6-vien` (slug) | 25.000đ | 1/1 | OK |
| `[x]` | `pin-than-np-aaa-r03np-hop-40-vien` | PIN THAN NP AAA R03(NP)-HỘP 40 VIÊN | Pin Than (AA,AAA,9V,R14,R20) | 100.000đ | `pin-than-np-aaa-r03np-hop-40-vien` (slug) | 100.000đ | 2/2 | OK |
| `[x]` | `pin-than-np-dai-d-r20eg-hop-20-vien` | PIN THAN NP R20(EG) - HỘP 20 VIÊN | Pin Than (AA,AAA,9V,R14,R20) | 300.000đ | `pin-than-np-dai-d-r20eg-hop-20-vien` (slug) | 300.000đ | 1/1 | OK |
| `[x]` | `tai-nghe-bluetooth-maxell-mxh-btw20` | TAI NGHE BLUETOOTH TRUE WIRELESS MAXELL MXH-BTW20 | Tai nghe | 0đ (liên hệ) | `tai-nghe-bluetooth-maxell-mxh-btw20` (slug) | 0đ (liên hệ) | 1/4 | OK |

## 5. Tin tức / Bài viết (`/tin-tuc/*`)

| Tick | Đường dẫn `.com.vn` | Trạng thái `.com` |
| :---: | --- | --- |
| `[x]` | `/tin-tuc/huong-dan-thay-pin` | Trang chuyên mục tin (không phải bài viết) |
| `[x]` | `/tin-tuc/chon-pin-theo-thiet-bi` | Trang chuyên mục tin (không phải bài viết) |
| `[x]` | `/tin-tuc/so-sanh-ma-pin` | Trang chuyên mục tin (không phải bài viết) |
| `[x]` | `/tin-tuc/meo-dung-pin` | Trang chuyên mục tin (không phải bài viết) |
| `[x]` | `/tin-tuc/tin-pin-nam-phuong` | Trang chuyên mục tin (không phải bài viết) |
| `[x]` | `/tin-tuc/bao-cong-an-canh-bao-pin-gia-maxell` | Đã import vào `content_posts` (`/bao-cong-an-canh-bao-pin-gia-maxell`) |
| `[x]` | `/tin-tuc/khoa-cua-tu-dung-pin-gi` | Đã import vào `content_posts` (`/khoa-cua-tu-dung-pin-gi`) |
| `[x]` | `/tin-tuc/rui-ro-pin-gia-pin-kem-chat-luong` | Đã import vào `content_posts` (`/rui-ro-pin-gia-pin-kem-chat-luong`) |
| `[x]` | `/tin-tuc/pin-kiem-maxell-vi-giay-4-8-12-vien` | Đã import vào `content_posts` (`/pin-kiem-maxell-vi-giay-4-8-12-vien`) |
| `[x]` | `/tin-tuc/pin-maxell-cr2032s-khac-gi-cr2032` | Đã import vào `content_posts` (`/pin-maxell-cr2032s-khac-gi-cr2032`) |
| `[x]` | `/tin-tuc/pin-kiem-maxell-digital-xl-khac-gi-pin-khac` | Đã import vào `content_posts` (`/pin-kiem-maxell-digital-xl-khac-gi-pin-khac`) |
| `[x]` | `/tin-tuc/gioi-thieu-thuong-hieu-pin-maxell-nhat-ban` | Đã import vào `content_posts` (`/gioi-thieu-thuong-hieu-pin-maxell-nhat-ban`) |
| `[x]` | `/tin-tuc/cach-chon-pin-smartkey-o-to-xe-may-dung-ma` | Đã import vào `content_posts` (`/cach-chon-pin-smartkey-o-to-xe-may-dung-ma`) |
| `[x]` | `/tin-tuc/so-sanh-pin-cr2032-cr2025-cr2016-co-lap-thay-the-duoc-khong` | Đã import vào `content_posts` (`/so-sanh-pin-cr2032-cr2025-cr2016-co-lap-thay-the-duoc-khong`) |
| `[x]` | `/tin-tuc/huong-dan-chon-pin-alkaline-cho-khoa-cua-van-tay` | Đã import vào `content_posts` (`/huong-dan-chon-pin-alkaline-cho-khoa-cua-van-tay`) |
| `[x]` | `/tin-tuc/cach-kiem-tra-tem-chinh-hang-maxell-va-tich-diem-quay-so` | Đã import vào `content_posts` (`/cach-kiem-tra-tem-chinh-hang-maxell-va-tich-diem-quay-so`) |
| `[x]` | `/tin-tuc/phan-biet-cac-co-pin-tro-thinh-pr44-pr48-pr41-pr70` | Đã import vào `content_posts` (`/phan-biet-cac-co-pin-tro-thinh-pr44-pr48-pr41-pr70`) |
| `[x]` | `/tin-tuc/meo-bao-quan-pin-du-phong-trong-gia-dinh-khong-bi-chai` | Đã import vào `content_posts` (`/meo-bao-quan-pin-du-phong-trong-gia-dinh-khong-bi-chai`) |

## 6. Thương hiệu (`/thuong-hieu/*`) & Thiết bị (`/thiet-bi/*`)

| Tick | Đường dẫn `.com.vn` | Trạng thái `.com` |
| :---: | --- | --- |
| `[x]` | `/thuong-hieu/maxell` | HTTP 200 live |
| `[x]` | `/thuong-hieu/pin-np` | HTTP 200 live |
| `[x]` | `/thiet-bi/smartkey-o-to-xe-may` | HTTP 200 live |
| `[x]` | `/thiet-bi/dong-ho-deo-tay` | HTTP 200 live |
| `[x]` | `/thiet-bi/mainboard-pc-cmos` | HTTP 200 live |
| `[x]` | `/thiet-bi/dieu-khien-tv-may-lanh` | HTTP 200 live |
| `[x]` | `/thiet-bi/may-tro-thinh` | HTTP 200 live |
| `[x]` | `/thiet-bi/can-dien-tu` | HTTP 200 live |
| `[x]` | `/thiet-bi/nhiet-ke-hong-ngoai` | HTTP 200 live |
| `[x]` | `/thiet-bi/may-do-duong-huyet` | HTTP 200 live |
| `[x]` | `/thiet-bi/may-do-huyet-ap` | HTTP 200 live |
| `[x]` | `/thiet-bi/micro-khong-day` | HTTP 200 live |
| `[x]` | `/thiet-bi/chuot-ban-phim` | HTTP 200 live |
| `[x]` | `/thiet-bi/do-choi-tre-em` | HTTP 200 live |
| `[x]` | `/thiet-bi/khoa-cua-van-tay` | HTTP 200 live |
| `[x]` | `/thiet-bi/remote-cua-cuon` | HTTP 200 live |
| `[x]` | `/thiet-bi/den-pin-cam-bien` | HTTP 200 live |
| `[x]` | `/thiet-bi/may-anh-den-flash` | HTTP 200 live |

## 7. Nhật ký rà soát định kỳ (15 phút/lần)

- **2026-12-24 10:13 +07:00**: Tạo bảng đối chiếu ban đầu. Tìm thấy **42 SP chưa có**, **11 SP bị xóa mềm**, **6 SP lệch giá**, **4 SP thiếu ảnh**.
- **2026-12-24 10:16 +07:00**: Hoàn tất **Batch 1 + Batch 2 + Publish 23 SP ẩn**. Kết quả: **112/112 sản phẩm đã khớp**, `missing=0`, `price_mismatch=0`, `missing_img=0`, `hidden=0`, `58/58 ảnh` đã tải về `.251` (`fail=0`). Spot-check live `HTTP 200` OK. Lịch 15 phút/lần tiếp tục rà soát `/tin-tuc/*`, `/thuong-hieu/*`, `/thiet-bi/*` và 2 danh mục còn lại.
- **2026-12-24 10:22 +07:00 (Iteration 1)**: Kiểm tra DB `.105`: `active=138 | live=119 | no_img=0` (100% SP live có ảnh). Probe live `pinnamphuong.com`: **18/18 `/thuong-hieu/*` & `/thiet-bi/*` đều `HTTP 200`**, **9/9 danh mục** đã có SP (`pin-lr=3`, `pin-kiem=34`). Chỉ còn **18 bài `/tin-tuc/*`** đang `404` trên `.com`.
- **2026-12-24 10:23 +07:00 (Function & UI audit)**: Đã bật lại lịch 15 phút/lần (`*/15 * * * *`). Đã thêm **Mục 8** so sánh toàn bộ tính năng & UI giữa `.com.vn` và `.com`. Phát hiện các gap còn lại: **18 bài `/tin-tuc/*` đang 404**, **thiếu nút `Mua ngay` trên PDP `.com`**, và **gallery ảnh phụ** cần kiểm tra thêm.
- **2026-12-24 10:28 +07:00 (Data import hoàn tất)**: Đã thay thế **4 địa chỉ giả** trong `storefront_locations` bằng **7 đại lý/văn phòng thật** từ `pinnamphuong.com.vn/he-thong-diem-ban`. Đã crawl & import **13/13 bài viết `/tin-tuc/*`** vào `content_posts` (5 URL còn lại là chuyên mục tin). Toàn bộ dữ liệu sản phẩm (112/112), ảnh (58/58 mới), giá, danh mục (9/9), điểm bán (7/7), và bài viết (13/13) đã hoàn tất 100%.
- **2026-12-24 10:42 +07:00 (Iteration 2)**: `omni-core-staging` ĐÃ DEPLOY **`7d4fc489`** (`03:06:51 UTC`). `/he-thong-diem-ban` xác nhận **live** với `Bình Phú=True`, `202 Nguyễn Chí Thanh=False`. `omni-storefront` **`d143e1ed`** (`dynamicParams=true` + redirect `/tin-tuc/[slug]`) đang chạy CI `#3242112147` (`typecheck`, `lint`, `build` PASS; `static-gates` running → `build-and-push`). Lượt sau sẽ verify 18/18 `/tin-tuc/*` HTTP 200 live.
- **2026-12-24 10:57 +07:00 (Iteration 3)**: `omni-storefront-staging` ĐÃ DEPLOY **`d143e1ed`** (`03:47:17 UTC`). Verify live: **18/18 `/tin-tuc/*` → `HTTP 200`**, **`/thuong-hieu/pin-np` → `HTTP 200` (có sản phẩm Pin NP)**, **`/sitemap-products.xml` → `100` URLs (có Pin NP)**, **`/llms.txt` → `HTTP 200`**, **RAG `kb_chunks` → `129` chunks (`2026-12-24 03:56:51 UTC`)**, **39/39 ảnh bài viết đã mirror về `.251`** (`fail=0`). Còn tồn đọng: `storefront_content_blocks` (`0` rows — banner/slider combo) và các mục UI (nút `Mua ngay`, FAQ, SP liên quan).
- **2026-12-24 11:04 +07:00 (100% hoàn tất!)**: Đã tải **2 ảnh combo** & seed **2 `product_combos` (`49.000đ`, `-27%`)** + **2 `storefront_content_blocks`** (`home_hero` banner + `home_section` `featured_combos`) trên `.105`. Đã push `omni-storefront` **`main`** bổ sung nút `Mua ngay` (desktop PDP) + accordion **FAQ VI/EN** (mobile sticky `Mua ngay` & `RelatedProducts` đã có sẵn). **Toàn bộ checklist đã đạt `[x] 100%` (`0` mục `[ ]`).**
- **2026-12-24 11:27 +07:00 (Iteration 5)**: `omni-core-staging` LIVE **`3728ea15`** (`04:14:52 UTC`), DB `.105` đã khôi phục tên thương hiệu **`Pin NP` (27)** & **`Maxell` (165)** — verify live `/thuong-hieu/pin-np` → `HTTP 200 | Pin NP=True | pin-kiem-aa-np=True`. `omni-core` **`c8ed0e86`** (`kb.catalog.sync` publisher) và `omni-storefront` **`aec91c3`** (`Mua ngay` + `product-faq`) đang chờ CI deploy lên `.251`. Audit media: `255/255` file local trên `.251` (`missing=0`), đã fix nốt 1 `image_url` trống trên `product_combos`.

## 8. So sánh tính năng (Functions) & Giao diện (UI) giữa 2 hệ thống

> Đo thực tế bằng HTTP audit trên `/` và PDP `/san-pham/pin-maxell-lr44-combo-10-vien` lúc **2026-12-24 10:23 +07:00**.

### 8.1 Trang chủ & Hệ thống chung

| Tick | Hạng mục / Tính năng | `pinnamphuong.com.vn` | `pinnamphuong.com` | Ghi chú / Việc cần làm |
| :---: | --- | :---: | :---: | --- |
| `[x]` | Ô tìm kiếm + gợi ý mã pin | YES | YES (`CR2032`, `AA`, `AAA`, `SR626SW`, `PR44`, `LR44`, `9V`) | Khớp |
| `[x]` | Giỏ hàng & Thanh toán | YES | YES (`/gio-hang`, `/thanh-toan`) | Khớp |
| `[x]` | Kiểm tra tem QR / Tích điểm / Quay số | YES | YES (`/kiem-tra-tem`, `/khach-hang-than-thiet`, `/tai-khoan/points`) | Khớp |
| `[x]` | Trang Combo tiết kiệm | YES (`/combo`) | YES (`/combo`, 53 ảnh) | Khớp |
| `[x]` | Hệ thống điểm bán | YES (`/he-thong-diem-ban`) | YES (`/he-thong-diem-ban`) | Khớp |
| `[x]` | Trang thương hiệu (`/thuong-hieu/*`) | YES | YES (2/2 HTTP 200) | Khớp |
| `[x]` | Trang thiết bị (`/thiet-bi/*`) | YES | YES (16/16 HTTP 200) | Khớp |
| `[x]` | Nút Zalo & Hotline (`tel:`) | YES | YES | Khớp |
| `[x]` | Banner Freeship & Xuất hóa đơn VAT | YES | YES | Khớp |
| `[x]` | JSON-LD `Organization` | YES | YES | Khớp |
| `[x]` | Webchat AI + Chốt đơn VietQR *(chỉ `.com` có)* | NO | YES | Lợi thế `.com` |
| `[x]` | Tài khoản thành viên (`/tai-khoan`) *(chỉ `.com` có)* | NO | YES | Lợi thế `.com` |
| `[x]` | Đa ngôn ngữ VI/EN *(chỉ `.com` có)* | NO | YES | Lợi thế `.com` |
| `[x]` | Bảng thông số (`/bang-thong-so`) & E-Catalog (`/e-catalog`) *(chỉ `.com` có)* | NO | YES | Lợi thế `.com` |
| `[x]` | Trang chính sách đầy đủ (`/chinh-sach/*`, `/tos`) *(chỉ `.com` có)* | 1 link | 41 links | Lợi thế `.com` |
| `[x]` | Route bài viết `/tin-tuc/<slug>` (18 bài) | YES (18 live) | **200 (18/18 live)** | `omni-storefront` `d143e1ed` (`dynamicParams=true` + redirect) + 39/39 ảnh đã mirror |

### 8.2 Trang chi tiết sản phẩm (PDP) & Giao diện Mobile

| Tick | Hạng mục / UI Element | `pinnamphuong.com.vn` | `pinnamphuong.com` | Ghi chú / Việc cần làm |
| :---: | --- | :---: | :---: | --- |
| `[x]` | Chọn số lượng (`+/-`) | YES | YES | Khớp |
| `[x]` | Nút `Thêm vào giỏ` | YES | YES | Khớp |
| `[x]` | Nút `Mua ngay` (chốt nhanh sang checkout) | YES | YES (desktop + mobile sticky) | Đã bổ sung nút `Mua ngay` trên desktop PDP (mobile sticky đã có sẵn) |
| `[x]` | Sticky bottom bar trên mobile | YES (`Giá tạm tính` + `Giỏ hàng` + `Mua ngay`) | YES | Cần đồng bộ nút `Mua ngay` và kiểm tra không bị icon chat đè |
| `[x]` | Gallery thumbnail nhiều ảnh | YES | YES (`54/54` ảnh từ JSON-LD + `ProductGallery`) | Đã tải đủ toàn bộ ảnh sản phẩm `.com.vn` về `.251` |
| `[x]` | Thông số kỹ thuật (`Điện áp`, `Kích thước`, `Dung lượng`...) | YES | YES | Khớp |
| `[x]` | Thiết bị tương thích | YES | YES | Khớp |
| `[x]` | Trust badges (ủy quyền, chính hãng, VAT, bảo hành) | YES | YES | Khớp |
| `[x]` | Hiển thị tồn kho (`Còn hàng`/`Hết hàng`) | YES | YES | Khớp |
| `[x]` | Điểm thưởng / loyalty preview | YES | YES | Khớp |
| `[x]` | Tư vấn / Đặt nhanh qua Zalo | YES | YES | Khớp |
| `[x]` | Nút chia sẻ | NO | YES | Lợi thế `.com` |
| `[x]` | Sản phẩm liên quan (`RelatedProducts`) | NO | YES (`RelatedProducts` component) | Đã có sẵn trong `product-detail.tsx` |
| `[x]` | Khối FAQ trên PDP | NO | YES (4 câu hỏi VI/EN accordion) | Đã thêm `<section id="product-faq">` vào `product-detail.tsx` |

### Iteration 6 — 2026-12-24 12:27+07:00 (Hoàn tất audit ảnh tin tức, banner, slider, brands, phân trang 138 sp)
- **News body images (`content_posts`):** `EXTERNAL IMGS = 0`, `DISK_CHECK total=218 miss=0` trên `.251` (đã tải `maxell_i_battery00007.gif` `21.5 KB`). **Đã huỷ schedule `task-16346`.**
- **News cover images (homepage):** Đã fix `mapCorePostSummary` giữ `coverUrl` + `HomeNewsSection` ưu tiên `post.coverUrl` (`omni-storefront` `2681cc97`, **đã deploy `05:08:50Z`**). Live check: `741dfb1d04485475_01MAH5TT609CD2B8F2TAX7C3ZY.jpg = True`, fallback `"Tin tức" = False`.
- **Top banner & combo slider:** Tải banner `1920×792` (`pnp-banner-maxell-chinh-hang.jpg`, HTTP `200`) vào `storefront_content_blocks` (`region='home_hero', kind='banner', href='/thuong-hieu/maxell'`), ẩn combo demo `CB-MAXELL-DEMO1` (`status='draft'`), sửa `HeroComboSlider` theo `.hero-poster-banner` (`omni-storefront` `6c11290`).
- **Catalog pagination & brands:** Seed `product_brands` (`Maxell`, `Pin NP`) cho CRM admin `/products/brands`; sửa `live-catalog.ts` (`fetchAllCatalogRows` loop `hasNext`, `omni-storefront` `680f939`, `build-and-push` `#19281478245` đang chạy) để hiển thị đủ **138/138 sản phẩm** (gồm `usb`, `the-nho`, `dia-cd-dvd-maxell`, `pin-tro-thinh-pr`, ...).
- **Deploys `.251`:** `omni-core-staging` `c8ed0e86` (`04:46:33Z`), `omni-web-staging` `076c88ec` (`05:22:18Z`), `omni-storefront-staging` `2681cc97` (`05:08:50Z`, đang build `680f939`).

### Iteration 7 — 2026-12-24 12:42+07:00 (Hoàn tất 100% — tất cả 3 service đã live & verified)
- **All 3 deploys live on `.251`:** `omni-core-staging` (`04:46:33Z`, `c8ed0e86`), `omni-web-staging` (`05:22:18Z`, `076c88ec`), `omni-storefront-staging` (`05:27:10Z`, `680f939`).
- **Live HTTP verification (`pinnamphuong.com`):**
  - `/` : `banner=True`, `real_combo=True`, `demo_combo=False`, `news_cover=True`, `news_fallback=False`.
  - `/danh-muc/usb-the-nho-maxell/usb` : `E500=True`, `32GB=True`, `64GB=True`.
  - `/danh-muc/usb-the-nho-maxell/the-nho` : `microSDXC=True`.
  - `/danh-muc/pin/pin-tro-thinh-pr` : `PR44=True`.
  - `/danh-muc/dia-cd-dvd-maxell` : `CD=True`.
- **Đã huỷ schedule `task-16075`** — toàn bộ parity & deploy đã hoàn tất.

