# NEO RiskRadar — FINAL 01/12/2026

Nguyên mẫu học thuật giám sát rủi ro cổ phiếu đa chiều trong rổ VN30, dành cho nhà đầu tư cá nhân và người phân tích cần ưu tiên các mã cần theo dõi. NEO API là nguồn tạo cảnh báo chính; SSI FastConnect chỉ bổ trợ hồ sơ rủi ro lịch sử. Không đặt lệnh, không dự báo chắc chắn chiều giá, không phải khuyến nghị đầu tư.

## 1. Cài đặt

Môi trường phát triển: Windows, Python 3.14.7. Mở PowerShell tại thư mục gốc chứa `app_final.py`. Cài trong môi trường riêng nếu cần tái lập (không thay đổi môi trường Collector đang vận hành):

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\python.exe -m pytest tests -q
```

Các phiên bản trong requirements.txt được ghi nhận từ máy phát triển; cần xác nhận cài thành công trong môi trường mới. Nếu đã có môi trường tương thích, dùng `python` thay cho đường dẫn Python trong .venv. Không chạy pytest toàn thư mục vì `test_neo_api.py` là chương trình thử kết nối tương tác, không phải unit test.

## 2. Chạy nhanh không cần tài khoản API

Bản nộp cần chứa `data/riskradar.db`, `data/processed/` và 31 CSV SSI trong `data/historical/ssi/full_v2/` hoặc một thư mục con chứa trọn bộ. Chạy:

```powershell
python -m streamlit run app_final.py
```

Mở địa chỉ Local URL do Streamlit cung cấp. Chọn Tổng quan thị trường để xem chỉ số và độ rộng; Risk Screener để lọc mức cảnh báo, ngày, thời điểm và xuất CSV; phân tích chuyên sâu để xem diễn biến nội phiên, lịch sử cảnh báo và hồ sơ SSI. Thời điểm quan sát cảnh báo LO có thể sớm hơn thời điểm thu thập cuối ngày. Dữ liệu lưu không chứng minh API đang kết nối. Chế độ offline không cần đăng nhập API.

## 3. Thu thập dữ liệu mới (tùy chọn)

Cần tài khoản VPBankS được cấp quyền NEO API và IP được duyệt. Không chia sẻ tài khoản sinh viên. Nhập thông tin tại Terminal; mật khẩu được nhập bằng getpass. Thử kết nối:

```powershell
python test_neo_api.py
python collector_v2.py
```

Collector V2: mode 2 thử một chu kỳ REST; mode 3 thu thập trong ngày đến snapshot cuối sau 15:10. Mode 1 chỉ nhập JSON mẫu ngày 25/11/2026, yêu cầu các file mẫu đúng tên tại data/; không cần thiết để chạy bản offline có sẵn SQLite. Không chạy đồng thời nhiều Collector. Chu kỳ nghỉ 30 giây cộng thời gian gọi API; nghỉ trưa không thu snapshot thường xuyên. Theo đề thi giới hạn 5 yêu cầu/giây/máy khách; chương trình gọi tuần tự, có khoảng nghỉ giữa các chỉ số, timeout và xử lý HTTP 401/429; chưa có bộ giới hạn tốc độ toàn cục. Kiểm tra log khi lỗi, không lặp lại yêu cầu dồn dập. Dùng Ctrl+C để dừng; dữ liệu đã commit được giữ lại.

Các endpoint NEO: `/stock/stockDetailByIndex` (VN30), `/market/marketIndexDetail` (VNINDEX/VN30), `/market/marketStatus` (HOSE), `/market/intradayMarketIndex` (sau đóng cửa). `test_neo_api.py` còn thử `/stock/stockDetail` (VPB). Collector lưu thời điểm thu thập UTC+7, không coi đó là timestamp từng lệnh tại sở.

SSI: `src/ssi_historical_v2.py` nhập API Key và Secret qua getpass, gọi dữ liệu OHLC ngày và securitiesSummary; không cần tải lại để chạy bản nộp. Chỉ dùng khóa có quyền dữ liệu; không bật giao dịch. Xem `.env.example` để hiểu cấu hình, không phải file bí mật đang được chương trình đọc.

## 4. Tái lập kết quả phân tích

Từ thư mục gốc, ưu tiên chạy khi Collector đã dừng để dữ liệu cố định:

```powershell
python src/historical_risk.py
python src/intraday_analytics_v2.py
python src/alert_engine_v2.py
python src/alert_history.py
python src/validation.py
python -m pytest tests -q
python -m streamlit run app_final.py
```

Nếu có nhiều thư mục SSI đầy đủ, chỉ định `python src/historical_risk.py --input "data/historical/ssi/full_v2/nén"` (đổi thành đường dẫn thực tế). Historical risk tạo 60 dòng (30 mã × 2 cửa sổ). Các module cảnh báo, lịch sử, hậu kiểm tạo 9 CSV chính; cùng historical risk là 10 file. Nút cập nhật trên Dashboard chạy lại ba module NEO này, không tải lại SSI. Các CSV V1 và intraday riêng là kết quả phụ; không dùng thay cho cảnh báo V2.

Auto-refresh mặc định tắt; khi bật chỉ xem mốc mới nhất trong LO ngày thường, snapshot mới không quá 120 giây, kiểm tra theo chu kỳ 120 giây. Không phải luồng đẩy tick realtime. Có thể cập nhật thủ công khi ngoài phiên. Các CSV được dựng trong thư mục tạm trước khi công bố từng file; chưa bảo đảm giao dịch nguyên tử toàn bộ file.

## 5. Cấu trúc

| Thành phần | Chức năng |
|---|---|
| test_neo_api.py | Xác thực JWT, thử API |
| collector.py | Khởi tạo SQLite, ghi snapshot và log; phụ thuộc của V2 |
| collector_v2.py | Thu thập Stock/Market, kiểm tra chất lượng |
| src/realtime_risk.py | Spread, OBI, depth, lợi suất |
| src/intraday_analytics_v2.py | Phân phiên, biến động và Z-score |
| src/alert_engine_v2.py | Ghép chỉ số, cảnh báo bốn chiều |
| src/alert_history.py | Episode và thống kê lịch sử |
| src/validation.py | Độ nhạy, xác nhận liên tiếp, hậu kiểm |
| src/historical_risk.py | Beta, Sharpe, Volatility, MDD, VaR/CVaR từ SSI |
| app_final.py, dashboard_utils.py, refresh_policy.py | Giao diện và chính sách làm mới |
| .streamlit/config.toml | Giao diện sáng |
| tests/ | Kiểm thử tự động |
| DATA_DICTIONARY.md, docs/ARCHITECTURE.md | Định nghĩa dữ liệu, luồng xử lý |

## 6. Kiểm tra và xử lý lỗi

- HTTP 401: nhập lại thông tin xác thực; 403: kiểm tra quyền và whitelist; 429: dừng/giảm tần suất và xem giới hạn nhà cung cấp; timeout: kiểm tra mạng và log.
- Thiếu CSV: chạy lại pipeline theo mục 4; thiếu SQLite: khôi phục bản sao hợp lệ, không tạo dữ liệu giả.
- Kiểm tra SQLite: `python -c "import sqlite3; c=sqlite3.connect('file:data/riskradar.db?mode=ro',uri=True); print(c.execute('PRAGMA integrity_check').fetchone()); c.close()"`.
- Dữ liệu không đầy đủ: INSUFFICIENT_DATA không đồng nghĩa rủi ro thấp; xem coverage và missing_dimensions.
- Không ghi bí mật vào code, log, ZIP, ảnh/video; không gửi raw response xác thực. Chỉ chia sẻ dữ liệu thị trường theo quyền sử dụng của nhà cung cấp.

## 7. Giới hạn và phạm vi minh chứng

Bản FINAL: dữ liệu NEO từ 25/11 đến 01/12/2026, gồm hai snapshot thử nghiệm ngoài phiên ngày 25/11 và bốn phiên nội phiên đầy đủ (26, 27, 30/11 và 01/12). Tổng 2.075 snapshot, 62.250 bản ghi cổ phiếu, 4.150 bản ghi chỉ số, 3.478 bản ghi diễn biến chỉ số và 6 bản ghi trạng thái thị trường; 6.232 log SUCCESS và 2.074 bản ghi chất lượng. SQLite và backup được xác nhận integrity_check = ok; không có snapshot thiếu 30 mã. SSI gồm 21.526 bản ghi đến 25/11/2026. Tổng số bản ghi thị trường NEO và SSI: 91.410 (không tính log và bảng chất lượng).

Intraday V2: 56.550 quan sát ATO/LO/ATC; cảnh báo LO: 49.950 quan sát, gồm NORMAL 30.138, WATCH 11.801, WARNING 1.934, HIGH 179 và INSUFFICIENT_DATA 5.898. Có 1.422 đợt WARNING/HIGH. Snapshot LO cuối: 01/12/2026 14:29:59 UTC+7. Snapshot SQLite cuối ngày: 15:10:00 UTC+7. Kết quả kiểm thử trên máy phát triển ngày 01/12: 77 passed in 2.01s. Chưa xác nhận cài đặt môi trường sạch hoặc auto-refresh trong phiên thực tế.

Hậu kiểm khoảng 5 phút: tỷ lệ giảm ít nhất 0,5% trên quan sát hợp lệ là NORMAL 3,01%, WATCH 4,15%, WARNING 4,89%, HIGH 13,33%. Lợi suất trung bình HIGH vẫn dương 0,0743%. Cấu hình ngưỡng giữ nguyên cho hai phiên kiểm chứng mới 30/11 và 01/12; phân vị chéo vẫn tính theo từng snapshot. Kết quả mô tả, không chứng minh dự báo, nhân quả hay hiệu quả giao dịch.

SSI chưa xác minh trạng thái điều chỉnh giá; lãi suất phi rủi ro giả định 0%; lịch sử các mã không đồng đều. Rổ VN30 cố định theo tập mã thu thập, không tái dựng thành phần lịch sử. Các quan sát hậu kiểm có thể chồng lấn; chưa tính phí/trượt giá; lịch ngày nghỉ chưa tự động hóa. Cảnh báo không phải xác suất tổn thất.

## 8. Nguồn và minh bạch học thuật

- VPBankS NEO API: https://neoinvest.vpbanks.com.vn/neo-openapi/docs/overview
- SSI FastConnect: https://developers.ssi.com.vn/
- Đề đồ án cá nhân Gói phần mềm ứng dụng cho tài chính 1, UEL, HK1 2026–2027.
- AI hỗ trợ phát triển, rà soát mã, thiết kế giao diện và biên tập tài liệu. Sinh viên chịu trách nhiệm kiểm thử, hiểu công thức và xác minh kết quả. Báo cáo trình bày phần tham khảo bài khóa trước và mẫu GV; không coi các tài liệu đó là nguồn dữ liệu của hệ thống.
