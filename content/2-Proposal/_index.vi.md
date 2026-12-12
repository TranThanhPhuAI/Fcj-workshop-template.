---
title: "Bản đề xuất"
date: 2026-11-28
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# PROPOSAL: HỆ THỐNG GỢI Ý HẸN HÒ VÀ LỊCH TRÌNH CHO CẶP ĐÔI

## Triển khai hệ thống lên AWS: kiến trúc, chi phí và kế hoạch 8 tuần

**Thực hiện bởi:** **WeLoveAWS** – FPT University Ho Chi Minh City

**Ngày:** 27 tháng 11 năm 2026

### 1. Bối cảnh và động cơ

#### 1.1 Tóm tắt điều hành

**Thông tin khách hàng.** CoupleLife AI phục vụ các cặp đôi tại TP. Hồ Chí Minh muốn tìm địa điểm hẹn hò và sắp xếp lịch trình trong ngày. Mỗi người trong cặp có khẩu vị, ngân sách và tính cách khác nhau, trong khi các ứng dụng bản đồ thông thường chỉ xếp hạng theo điểm sao và không cân bằng sở thích của hai người. CoupleLife AI kết hợp tìm kiếm ngữ nghĩa (BGE-M3), xếp hạng đa tiêu chí TOPSIS dành cho cặp đôi và phân tích cảm xúc theo khía cạnh (ABSA) trên 853 quán và 20.924 đánh giá, kèm lập lộ trình nhiều điểm dừng và AI chỉnh sửa lịch trình.

**Mục tiêu kinh doanh và kỹ thuật:**

Việc chuyển đổi hệ thống CoupleLife AI từ môi trường cục bộ sang AWS mang lại những lợi thế vượt trội:

- **Về mặt kinh doanh:** AWS cho phép ứng dụng phục vụ lượng người dùng tăng dần mà không phải đầu tư phần cứng riêng, giúp chi phí vận hành minh bạch (trả theo mức sử dụng, kiểm soát bằng ngân sách và cảnh báo AWS Budgets) và đảm bảo hiệu năng ổn định cho người dùng tại TP. Hồ Chí Minh nhờ vùng Singapore và mạng phân phối CloudFront.
- **Về mặt kỹ thuật:** AWS cung cấp mạng riêng tư và bảo mật dữ liệu nhiều lớp (WAF, Security Group, Secrets Manager, IAM). Việc áp dụng kiến trúc 2 lớp (CloudFront + S3, ALB, EC2 chạy container, RDS PostgreSQL) cùng hạ tầng khai báo bằng Terraform giúp triển khai lặp lại được, tăng tốc quá trình phát triển và giảm chi phí bảo trì. Hệ thống tích hợp giám sát toàn diện (CloudWatch, CloudTrail, AWS Budgets) và CI/CD tự động.

**Tóm tắt các trường hợp sử dụng chính**

| Vai trò | Chức năng chính | Mô tả ngắn |
| :- | :- | :- |
| Khách | Truy cập công khai | Xem trang chủ, nhận gợi ý quán và thử lập lộ trình mà không cần đăng nhập. |
| Thành viên | Đăng ký / Đăng nhập, quản lý hồ sơ | Tạo tài khoản, cập nhật hồ sơ và sở thích cá nhân. |
| Thành viên | Lưu và quản lý lịch trình | Lưu lịch trình đã lập, xem lại và thêm quán yêu thích. |
| Thành viên | Góc tình yêu | Dùng tarot và thần số học dành cho cặp đôi (nội dung giải trí). |
| Quản trị viên (vận hành) | Quản trị hệ thống | Quản lý hạ tầng AWS, nạp dữ liệu địa điểm, theo dõi nhật ký và chi phí. |

**Các luồng chính trong bản demo** (giao diện hiển thị tên "Couple Assistant")

1.  **Trang chủ:** giới thiệu và danh sách "Địa điểm hẹn hò biểu tượng".
2.  **Lên kế hoạch hẹn hò:** chọn điểm xuất phát và điểm đến theo quận, phương tiện (xe máy, ô tô, đi bộ), phong cách hẹn hò, ngân sách cho 2 người và yêu cầu thêm bằng lời.
3.  **Lộ trình trên bản đồ:** OSRM vẽ tuyến đường và tính thời gian, quãng đường; hệ thống tìm điểm dừng dọc hành lang tuyến đường.
4.  **Sắp xếp lịch trình:** kéo thả để đổi thứ tự điểm dừng, xem giờ đến, giờ đi, thời gian lưu lại và giờ mở cửa.
5.  **AI phân tích và tinh chỉnh:** AI nhận xét lịch trình, cảnh báo khi vượt ngân sách hoặc thời gian, đề xuất thay quán đắt bằng quán hợp ngân sách; người dùng áp dụng hoặc bỏ qua.
6.  **Lưu lịch trình:** lưu và xem lại bất cứ lúc nào trong Hồ sơ cá nhân, cùng danh sách quán yêu thích.
7.  **Góc tình yêu:** tarot sự nghiệp và tài chính, thần số học (nội dung giải trí).

**Tóm tắt các dịch vụ chuyên nghiệp của đối tác.** Nhóm thực hiện sẽ đánh giá ứng dụng cục bộ hiện tại, hoàn thiện các mục còn tồn đọng, thiết kế và triển khai kiến trúc trên AWS, thiết lập CI/CD tự động và bàn giao kèm tài liệu vận hành chi tiết.

#### 1.2 Tiêu chí thành công của dự án

- **Chức năng:** 100% luồng cốt lõi (gợi ý quán, lập lộ trình, tìm điểm dừng dọc đường, AI tinh chỉnh lịch trình, đăng nhập, lưu lịch trình) hoạt động ổn định trên AWS, không phát sinh lỗi hồi quy so với bản chạy cục bộ.
- **Độ tin cậy:** hệ thống đạt thời gian hoạt động liên tục ≥ 99% trong 21 ngày vận hành liên tục (tuần 6–8), đo bằng phép kiểm tra đầu cuối qua CloudFront định kỳ (xem bảng kiểm chứng ở mục 2.2).
- **Hiệu năng:** thời gian phản hồi của yêu cầu gợi ý quán đạt p95 dưới 5 giây, được xác nhận bằng kiểm thử tải với 20 người dùng ảo đồng thời trong 10 phút (xem bảng kiểm chứng ở mục 2.2).
- **Chi phí:** tổng chi phí hạ tầng cho cả 8 tuần dự kiến khoảng 133,21 USD (tính theo thời gian tồn tại thực tế của tài nguyên, xem mục 4), nằm trong ngân sách mục tiêu 130 USD cộng biên cho phép 10 USD; dừng khẩn cấp tại 150 USD.
- **Trải nghiệm người dùng:** tỷ lệ chấp nhận UAT tối thiểu 95% cho tất cả vai trò người dùng, tính bằng số bước kiểm thử đạt chia cho tổng số bước trong bộ kịch bản UAT ở mục 7.2.
- **Bảo mật:** tuân thủ yêu cầu về mã hóa dữ liệu, quản lý truy cập (IAM) và bảo mật API: máy chủ ứng dụng không có IP công khai, không mở SSH, bí mật lưu trong Secrets Manager, mã hóa HTTPS cho mọi kết nối công khai, TLS tới RDS, lưu lượng nội bộ giữa ALB, Backend và AI Service được cô lập bằng VPC và Security Group, và WAF được bật.
- **Vận hành:** quy trình CI/CD tự động có bước phê duyệt thủ công trước khi lên production, thời gian triển khai dưới 10 phút (đo trên GitHub Actions từ lúc đẩy mã đến khi kiểm tra sức khỏe đạt); hệ thống giám sát bao phủ 100% dịch vụ quan trọng; có runbook và quy trình hủy tài nguyên.

#### 1.3 Giả định

**Các giả định về kỹ thuật và kiến trúc**

- **Mã nguồn:** Ứng dụng hiện có (giao diện, backend và AI service) đã hoàn thiện về mặt chức năng. Dự án tập trung vào thiết kế và triển khai trên AWS, không bao gồm phát triển tính năng mới.
- **Vùng AWS:** toàn bộ hạ tầng được triển khai tại Singapore (ap-southeast-1) để tối ưu độ trễ cho người dùng tại Việt Nam.
- **Giới hạn dịch vụ:** tài khoản AWS sử dụng các giới hạn mặc định (soft limit); việc nâng giới hạn sẽ được phê duyệt khi cần thiết.
- **Tích hợp bên thứ ba:** hệ thống sử dụng Cloudflare Workers AI (embedding BGE-M3), Groq API (mô hình GPT-OSS 20B), OSRM (định tuyến), OpenStreetMap và Google Places; giả định các dịch vụ này khả dụng và còn hạn mức.
- **Quyền truy cập:** nhóm được cấp quyền quản trị (vai trò IAM) để cấp phát tài nguyên và có quyền trên kho mã nguồn GitHub.

**Các giả định về hoạt động và tài chính**

- **Tên miền:** nhóm đăng ký một tên miền riêng (ví dụ `api.<tên miền>`) dùng làm địa chỉ origin API cho ALB, để CloudFront kết nối HTTPS tới ALB với chứng chỉ ACM hợp lệ. Giao diện dùng tên miền CloudFront mặc định; sau nghiệm thu, khách hàng có thể sở hữu và cấu hình DNS.
- **Chi phí:** ước tính theo giá niêm yết vùng Singapore cho lưu lượng demo thấp; phần lớn chi phí tính theo giờ nên ít phụ thuộc lưu lượng. Nguồn chi trả là khoảng 170 USD credits AWS, vận hành demo liên tục 21 ngày (tuần 6–8) sau giai đoạn dựng và hủy hạ tầng theo buổi (tuần 1–5, riêng RDS giữ liên tục), tỷ giá 1 USD = 25.000 VND. Các dịch vụ ngoài AWS (Cloudflare Workers AI, Groq) giả định dùng gói miễn phí; phần vượt hạn mức không nằm trong ước tính.

### 2. Giải pháp kiến trúc / Sơ đồ kiến trúc

#### 2.1 Sơ đồ kiến trúc kỹ thuật

Hệ thống CoupleLife AI dùng kiến trúc 2 lớp trên AWS Singapore: giao diện tĩnh phân phối qua CloudFront, hai dịch vụ FastAPI (Backend và AI Service) chạy trên EC2 riêng tư, dữ liệu lưu trong RDS PostgreSQL.

![Sơ đồ kiến trúc CoupleLife AI trên AWS](/images/2-Proposal/architecture.png)

**Các thành phần chính**

- **Dịch vụ biên và giao diện:** Route 53 (DNS công khai và riêng tư), ACM (chứng chỉ TLS), AWS WAF và CloudFront. Giao diện React nằm trong S3 riêng tư, chỉ truy cập qua CloudFront bằng Origin Access Control; đường `/*` về S3, đường `/api/*` đi qua Internet Gateway tới ALB.
- **Hạ tầng mạng (VPC 10.0.0.0/16):** 2 AZ; mỗi AZ có subnet công khai (NAT Gateway), subnet ứng dụng riêng tư và subnet cơ sở dữ liệu riêng tư. ALB công khai trải trên hai AZ; S3 Gateway Endpoint cho phép đường truy cập S3 riêng tư từ VPC.
- **Ứng dụng:** Backend FastAPI (cổng 8080) và AI Service FastAPI (cổng 8000) chạy dưới dạng container Docker trên 2 EC2 (mỗi AZ một máy, thuộc Auto Scaling Group), mỗi EC2 chạy cả hai container; ALB chỉ chuyển lưu lượng tới Backend (cổng 8080) trên các EC2 này; AI Service (cổng 8000) không công khai, chỉ Backend gọi nội bộ trên cùng máy.
- **Cơ sở dữ liệu:** Amazon RDS PostgreSQL chạy cặp Primary và Standby ở hai AZ, đồng bộ (sync replication) trong subnet CSDL riêng tư; Backend truy cập qua SQL.
- **Dịch vụ ngoài:** AI Service gọi ra Internet qua NAT Gateway và Internet Gateway tới Cloudflare Workers AI (BGE-M3), Groq API (GPT-OSS 20B) và OSRM.
- **Triển khai và truy cập:** Amazon ECR (image), Systems Manager (triển khai lên EC2), Secrets Manager và IAM.
- **Giám sát và chi phí:** CloudWatch (nhật ký, cảnh báo), CloudTrail (nhật ký kiểm toán), SNS gửi email cảnh báo, Cost Explorer và AWS Budgets.
- **CI/CD:** GitHub Actions (kiểm thử, quét, build; xác thực OIDC) đẩy image Docker lên ECR, triển khai bằng SSM Run Command và đồng bộ giao diện lên S3 kèm làm mới CloudFront.

**Lưu ý.** Sơ đồ trên là kiến trúc mục tiêu. Bản demo trong mục 4 chạy cấu hình tối thiểu (2 EC2 như sơ đồ, RDS một AZ và một NAT Gateway dùng chung) để giữ chi phí dưới ngân sách.

**Kiến trúc mục tiêu và kiến trúc demo**

| **Hạng mục** | **Kiến trúc mục tiêu (sơ đồ)** | **Kiến trúc demo (mục 4)** |
| :- | :- | :- |
| EC2 | Auto Scaling Group trải 2 AZ, tối thiểu 2 EC2 | 2 × t3.micro cố định (mỗi AZ một máy), ASG giữ đủ 2 máy và tự thay máy lỗi |
| Container | Mỗi EC2 chạy Backend (8080) và AI Service (8000) | Giống kiến trúc mục tiêu |
| Auto Scaling | Có chính sách mở rộng theo tải | Chưa bật chính sách mở rộng (ngoài phạm vi, mục 3.2) |
| NAT Gateway | 2 cái, mỗi AZ một cái | 1 cái dùng chung |
| RDS PostgreSQL | Primary và Standby (Multi-AZ) | db.t3.micro, 20 GB, một AZ, sao lưu tự động 7 ngày |
| ALB | Trải 2 AZ, chỉ chuyển tới Backend | Giống kiến trúc mục tiêu |
| Chi phí chuẩn 30 ngày | Cao hơn demo khoảng 60 USD (thêm 1 NAT Gateway và RDS Multi-AZ) | Khoảng 131,17 USD |

**Luồng yêu cầu và mã hóa trên từng chặng**

| **Chặng** | **Giao thức** | **Ghi chú** |
| :- | :- | :- |
| Người dùng → CloudFront | HTTPS (TLS 1.2 trở lên), tự chuyển hướng HTTP sang HTTPS | Tên miền CloudFront mặc định (`*.cloudfront.net`) với chứng chỉ do CloudFront cấp; giao diện gọi API cùng tên miền qua đường `/api/*` |
| CloudFront → S3 | HTTPS qua Origin Access Control | Bucket riêng tư, không có truy cập công khai |
| CloudFront → ALB (đường `/api/*`) | HTTPS, chính sách origin "HTTPS only" | ALB lắng nghe cổng 443 với chứng chỉ ACM (vùng Singapore) gắn tên miền `api.<tên miền>` của nhóm (Route 53 trỏ về ALB); origin của CloudFront dùng đúng tên miền này để TLS được xác thực |
| ALB → Backend (EC2, cổng 8080) | HTTP trong VPC | Nằm trong subnet riêng tư, Security Group chỉ nhận từ ALB; nâng lên HTTPS ở mục 3.3 |
| Backend → AI Service (cổng 8000) | HTTP nội bộ trên cùng EC2 | Không qua ALB, không mở ra Internet, kèm header X-Internal-Token |
| Backend → RDS (cổng 5432) | TLS (sslmode=require) | Subnet cơ sở dữ liệu không có route ra Internet |
| AI Service → Cloudflare Workers AI, Groq, OSRM | HTTPS | Đi ra qua NAT Gateway và Internet Gateway |

Yêu cầu AI đi theo một đường duy nhất: trình duyệt gọi API công khai, ALB chuyển tới Backend, Backend xác thực người dùng rồi gọi AI Service nội bộ và trả kết quả về. Người dùng không gọi trực tiếp AI Service.

#### 2.2 Kế hoạch kỹ thuật

Quá trình triển khai kỹ thuật theo phương pháp Hạ tầng dưới dạng mã (Infrastructure-as-Code):

- **Tự động hóa hạ tầng:** dùng Terraform để cấp phát VPC, EC2, RDS, ALB, S3, CloudFront và WAF, đảm bảo tính nhất quán giữa các lần triển khai; mọi thay đổi đều đi qua bước lập kế hoạch (terraform plan) trước khi áp dụng.
- **Phát triển ứng dụng:** đóng gói Backend và AI Service thành container Docker, lưu trên Amazon ECR (gắn mã commit). Các biến môi trường và thông tin nhạy cảm (token nội bộ, khóa API, thông tin RDS) được lưu an toàn trong AWS Secrets Manager.
- **Quy trình CI/CD:**
- Nguồn (GitHub) → Build, kiểm thử, quét (GitHub Actions) → Đẩy image (ECR) → Triển khai (SSM Run Command lên EC2) → Kiểm tra sức khỏe và hoàn tác khi lỗi.
- Giao diện: build bằng Vite → đồng bộ lên S3 → làm mới bộ nhớ đệm CloudFront.
- Bao gồm bước phê duyệt thủ công trước khi triển khai lên môi trường production.
- **Chiến lược kiểm thử:** kiểm thử đơn vị cho frontend, backend và AI service; kiểm thử tích hợp cho các API; kiểm thử tải để đảm bảo khả năng đáp ứng.

**Kiểm chứng chỉ tiêu thành công**

| **Chỉ tiêu** | **Mục tiêu** | **Cách đo** |
| :- | :- | :- |
| Thời gian hoạt động | ≥ 99% trong 21 ngày | Route 53 health check HTTPS mỗi 30 giây qua CloudFront đến một API đọc dữ liệu từ RDS, có dò chuỗi trong phản hồi (kiểm tra cả giao diện, ALB, Backend và RDS); uptime = số lần thành công chia tổng số lần. HealthyHostCount của ALB dùng để chẩn đoán |
| Hiệu năng | p95 dưới 5 giây | k6 chạy 20 người dùng ảo đồng thời trong 10 phút trên bản AWS, kịch bản gợi ý quán; đối chiếu với TargetResponseTime của ALB; chạy cuối Sprint 3 và Sprint 4 |
| Chấp nhận UAT | ≥ 95% | 7 kịch bản ở mục 7.2, chia thành các bước đạt hoặc không đạt ghi trên phiếu UAT; Khách hàng thực hiện trên bản AWS |
| Triển khai | Dưới 10 phút | Thời gian workflow GitHub Actions từ lúc đẩy mã đến khi kiểm tra sức khỏe đạt; lấy trung bình 5 lần chạy gần nhất |
| Chi phí | Dưới 140 USD, dừng khẩn cấp tại 150 USD | AWS Budgets cảnh báo qua SNS ở các ngưỡng 130, 140, 150 USD; Cost Explorer theo dõi theo ngày |

Rủi ro bộ nhớ trên t3.micro: mỗi máy chỉ có 1 GiB RAM nhưng chạy Docker, Backend và AI Service. Trong Sprint 2, nhóm đo bộ nhớ (docker stats và CloudWatch agent) khi chạy k6 với 20 người dùng ảo. Tiêu chí đạt: bộ nhớ sử dụng dưới 85%, không có tiến trình bị hệ thống dừng do hết bộ nhớ (OOM kill) và p95 dưới 5 giây. Cách giảm rủi ro: đặt giới hạn bộ nhớ cho từng container, bật swap; nếu vẫn không đạt thì nâng lên t3.small, chi phí tăng khoảng 13 USD cho 21 ngày demo và được báo cho Khách hàng.

**Khôi phục khi có sự cố**

- EC2 hỏng: ALB loại máy lỗi khỏi nhóm đích, máy ở AZ còn lại tiếp tục phục vụ; Auto Scaling Group tạo máy thay thế, tự kéo image từ ECR và khởi động hai container.
- Triển khai lỗi: kiểm tra sức khỏe sau triển khai không đạt thì pipeline tự hoàn tác về image trước đó.
- Cơ sở dữ liệu: sao lưu tự động 7 ngày và ảnh chụp (snapshot) thủ công trước mỗi đợt thay đổi lớn; khôi phục bằng restore từ snapshot, dữ liệu 853 địa điểm có thể nạp lại bằng script. Kiến trúc mục tiêu dùng Multi-AZ để tự chuyển đổi dự phòng.
- Dịch vụ AI bên ngoài (Cloudflare Workers AI, Groq, OSRM): Backend đặt thời gian chờ và trả thông báo lỗi rõ ràng; các chức năng không phụ thuộc dịch vụ này như đăng nhập, xem và lưu lịch trình vẫn hoạt động.

#### 2.3 Kế hoạch dự án

Dự án áp dụng mô hình Agile Scrum trong 8 tuần (4 Sprint):

- **Sprint 1 (Nền tảng, tuần 1–2):** dọn mã nguồn, cập nhật tài liệu, dựng VPC và RDS bằng Terraform.
- **Sprint 2 (Phần lõi Backend, tuần 3–4):** triển khai Backend và AI Service, nạp dữ liệu, cấu hình Secrets Manager.
- **Sprint 3 (Tích hợp, tuần 5–6):** triển khai giao diện qua S3 + CloudFront, WAF, hoàn thiện CI/CD.
- **Sprint 4 (Ổn định, tuần 7–8):** kiểm thử chấp nhận (UAT), tối ưu hiệu năng, bàn giao và thử hủy tài nguyên.

#### 2.4 Các vấn đề về bảo mật

- **Quản lý truy cập:** người dùng xác thực bằng cookie HttpOnly và token làm mới xoay vòng; dịch vụ dùng vai trò IAM theo nguyên tắc quyền tối thiểu; GitHub Actions dùng OIDC thay cho khóa dài hạn; Backend gọi AI Service kèm header X-Internal-Token.
- **Cách ly mạng:** EC2 không có IP công khai và không mở SSH (quản trị qua Systems Manager); Security Group chỉ cho phép ALB → Backend (cổng 8080; AI Service cổng 8000 không công khai, chỉ Backend gọi nội bộ), ứng dụng → RDS (cổng 5432); subnet CSDL không có route ra Internet.
- **Bảo vệ dữ liệu:** mã hóa khi truyền tải bằng HTTPS (ACM) trên mọi chặng công khai, và TLS tới RDS (chi tiết theo từng chặng ở mục 2.1); S3 chặn truy cập công khai; bí mật không để trong mã nguồn.
- **Giám sát bảo mật:** CloudWatch ghi nhật ký và số liệu, CloudTrail ghi nhật ký kiểm toán, cảnh báo gửi email qua SNS, AWS Budgets cảnh báo chi phí; WAF giới hạn tốc độ và chặn yêu cầu độc hại.

### 3. Hoạt động và sản phẩm cần giao

#### 3.1 Các hoạt động và kết quả cần đạt được

| Giai đoạn | Thời gian | Hoạt động chính | Sản phẩm | Ước tính (ngày công) |
| :- | :- | :- | :- | :- |
| Phân tích và nền tảng | Tuần 1–2 | Đánh giá ứng dụng hiện tại, hoàn thiện tài liệu, thiết kế kiến trúc AWS; thiết lập tài khoản, IAM, ngân sách; dựng VPC, subnet và RDS bằng Terraform. | Tài liệu kiến trúc, mạng và cơ sở dữ liệu bảo mật chạy được. | 14 |
| Triển khai backend và AI | Tuần 3–4 | Đóng gói container, đẩy lên ECR, khởi tạo hai EC2 riêng tư, nạp dữ liệu 853 địa điểm vào RDS, cấu hình Secrets Manager, kiểm thử kết nối nội bộ giữa Backend và AI Service. | Backend và AI Service hoạt động trên AWS. | 18 |
| Triển khai giao diện và CI/CD | Tuần 5–6 | Đẩy giao diện lên S3, đăng ký tên miền cho origin API (Route 53), cấu hình CloudFront, WAF, chứng chỉ ACM cho CloudFront và ALB; xây dựng pipeline GitHub Actions có bước phê duyệt thủ công. | Đường dẫn production, pipeline CI/CD. | 16 |
| Kiểm thử và bàn giao | Tuần 7–8 | UAT, kiểm tra bảo mật, kiểm thử tải, cài đặt cảnh báo ngân sách, viết runbook, thử quy trình hủy tài nguyên, đào tạo vận hành. | Báo cáo UAT, báo cáo bảo mật, sổ tay vận hành, biên bản nghiệm thu. | 18 |
| **Tổng** | 8 tuần |  |  | **66** |

#### 3.2 Ngoài phạm vi

- Chính sách tự động mở rộng cho EC2, hai NAT Gateway và RDS Multi-AZ như sơ đồ mục tiêu (bản demo giữ cố định 2 EC2, một NAT Gateway và RDS một AZ).
- Mở rộng tự động cho tầng cơ sở dữ liệu (hiện dùng RDS cơ bản, một AZ).
- Tối ưu độ trễ sâu cho các khu vực ngoài Singapore và Việt Nam.
- Các tiêu chuẩn tuân thủ bảo mật nâng cao như PCI-DSS (không xử lý thanh toán).
- Phát triển tính năng mới, ứng dụng di động gốc, mở rộng dữ liệu ra ngoài TP. Hồ Chí Minh hoặc huấn luyện lại mô hình AI.

#### 3.3 Lộ trình lên production

Để nâng cấp từ bản MVP hiện tại lên hệ thống production quy mô lớn, cần:

- **Chiến lược môi trường:** tách Dev/Staging/Prod trên các tài khoản AWS khác nhau (multi-account).
- **Mở rộng cơ sở dữ liệu:** chuyển RDS sang Multi-AZ kèm read replica, hoặc Amazon Aurora khi lưu lượng tăng.
- **Độ sẵn sàng cao:** hai NAT Gateway (mỗi AZ một cái), bật chính sách mở rộng tự động cho Auto Scaling Group (Backend và AI Service) trên cả hai AZ, kiểm tra sức khỏe theo AZ, chuyển kết nối ALB → EC2 sang HTTPS.
- **Giám sát nâng cao:** tích hợp AWS X-Ray để truy vết yêu cầu và tìm nút thắt hiệu năng; bảng điều khiển CloudWatch.
- **Bảo mật nâng cao:** bổ sung quy tắc WAF chống DDoS và bot; dùng Amazon Inspector quét lỗ hổng định kỳ; gắn tên miền riêng cho giao diện (ví dụ `app.<tên miền>`) kèm chứng chỉ ACM tại us-east-1.

### 4. Dự kiến chi phí AWS

Chi phí ước tính dưới đây dựa trên vùng Asia Pacific (Singapore), tổng cộng khoảng 133,21 USD (khoảng 3,33 triệu VND) cho cả 8 tuần. Bảng đầu là chi phí chuẩn khi chạy liên tục 30 ngày (131,17 USD); bảng thứ hai quy đổi theo thời gian tồn tại thực tế của tài nguyên.

| Nhóm | Dịch vụ | Cấu hình ước tính | Chi phí chuẩn 30 ngày (USD) |
| :- | :- | :- | :- |
| Mạng | NAT Gateway | 1 cái dùng chung + dữ liệu ra | ~43,37 |
| Mạng | Application Load Balancer | 2 AZ + 1 LCU | ~24,24 |
| Mạng | IPv4 công khai | 1 cho NAT + 2 cho ALB | ~10,95 |
| Mạng | Route 53 + truyền dữ liệu | 1 private hosted zone, lưu lượng nhỏ | ~1,90 |
| Tính toán | EC2 | 2 × t3.micro (mỗi máy chạy Backend và AI Service) | ~19,28 |
| Tính toán | EBS + ECR | 2 × 20 GB gp3; 2 kho image | ~4,34 |
| Cơ sở dữ liệu | RDS PostgreSQL | db.t3.micro, 20 GB, 1 AZ | ~18,09 |
| Lưu trữ | S3 | SPA khoảng 15 MB | ~0,05 |
| Phân phối | CloudFront | Free Tier 1 TB | ~0,00 |
| Bảo mật | WAF v2 | 1 Web ACL + managed rules | ~6,60 |
| Vận hành | Secrets Manager | 2 bí mật | ~0,85 |
| Vận hành | CloudWatch | nhật ký 14 ngày + 2 cảnh báo | ~1,50 |
| **Tổng** |  |  | **~131,17 / 30 ngày** |

**Chi phí theo thời gian tồn tại thực tế (8 tuần)**

| **Giai đoạn** | **Cách vận hành** | **Chi phí (USD)** |
| :- | :- | :- |
| Tuần 1–5: RDS | Giữ liên tục suốt dự án, không hủy để không mất dữ liệu (18,09 × 35 / 30) | ~21,11 |
| Tuần 1–5: NAT Gateway, ALB, EC2, WAF và các dịch vụ tính theo giờ | Dựng và hủy bằng Terraform theo buổi làm việc, khoảng 75 giờ chạy (đơn giá bình quân 0,157 USD/giờ); thời gian dựng lại nằm trong ngày công ở mục 3.1 | ~11,78 |
| Tuần 1–5: tài nguyên tồn tại sẵn | S3, ECR, Secrets Manager, nhật ký CloudWatch, snapshot sao lưu | ~3,00 |
| Tuần 6–8: demo và nghiệm thu | Chạy liên tục 21 ngày (131,17 × 21 / 30) | ~91,82 |
| Tên miền và giám sát | 1 tên miền, 1 public hosted zone, health check Route 53 | ~5,50 |
| Tổng |  | ~133,21 |

Nếu để toàn bộ hạ tầng chạy liên tục từ tuần 3, chi phí vượt 170 USD credits, vì vậy nhóm dựng và hủy theo buổi ở năm tuần đầu; riêng RDS giữ liên tục vì xóa và dựng lại sẽ mất dữ liệu và tốn thời gian khôi phục. Chưa tính phần vượt hạn mức miễn phí của các dịch vụ ngoài AWS (Cloudflare Workers AI, Groq). Chi phí thực tế sẽ được đối chiếu hàng tuần với Cost Explorer để điều chỉnh kế hoạch.

**Ngưỡng kiểm soát:** ngân sách mục tiêu 130 USD, biên cho phép +10 USD, quỹ dự phòng 30 USD trên hạn mức credits khoảng 170 USD, hủy hạ tầng khẩn cấp tại 150 USD.

### 5. Nhóm thực hiện

| Họ tên | Mã số sinh viên | Email |
| :- | :- | :- |
| Trần Thành Phú | SE190117 | thanhphutv0@gmail.com |
| Lê Nhật Trường | SE190970 | lenhattruongbt71@gmail.com |
| Hoàng Trọng Đàn | [MSSV] | [email] |
| Dương Ngọc Hân | SE190041 | dngochan89@gmail.com |
| Võ Kim Đắc | SE196413 | vokindac@gmail.com |

### 6. Nguồn lực và chi phí nhân sự dự kiến

**Số giờ theo giai đoạn dự án** (1 ngày công = 8 giờ; tổng 66 ngày công = 528 giờ)

| Giai đoạn | Trưởng nhóm, hạ tầng | Backend và AI | Frontend | Kiểm thử và tài liệu | Tổng giờ |
| :- | :- | :- | :- | :- | :- |
| Nền tảng | 48 | 24 | 16 | 24 | 112 |
| Triển khai backend và AI | 48 | 64 | 8 | 24 | 144 |
| Triển khai frontend và CI/CD | 32 | 16 | 64 | 16 | 128 |
| Kiểm thử và bàn giao | 32 | 24 | 24 | 64 | 144 |
| **Tổng giờ** | **160** | **128** | **112** | **128** | **528** |

**Phân bổ chi phí**

| Bên | Đóng góp (USD) | Tỷ lệ trên tổng |
| :- | :- | :- |
| Chương trình thực tập | $0 (thực tập phi lợi nhuận) | 0% |
| Nhà trường | Lao động sinh viên (tín chỉ học thuật) | 0% |
| Hạ tầng AWS | ~$133,21 (credits, 8 tuần) | 100% |
| **Tổng chi phí dự án** | **~$133,21** | **100%** |

*Ghi chú về hiệu quả chi phí: chi phí nhân sự được hỗ trợ trong khuôn khổ chương trình thực tập. Khoản ~133,21 USD là chi phí hạ tầng AWS (credits) tính theo thời gian tồn tại thực tế của tài nguyên trong 8 tuần (bảng ở mục 4). Hạ tầng được hủy ngay sau nghiệm thu nên phần chi này không tăng thêm.*

### 7. Chấp nhận

Trong mục này, **Nhà cung cấp** là nhóm thực hiện dự án và **Khách hàng** là mentor và giảng viên đánh giá dự án.

#### 7.1 Nộp sản phẩm bàn giao

Sau khi hoàn thành giai đoạn cuối ("Kiểm thử và bàn giao"), Nhà cung cấp gửi các sản phẩm hữu hình liên quan (mã nguồn, Terraform, tài liệu kiến trúc AWS, thông tin quản trị và sổ tay vận hành) cho Khách hàng. Việc gửi này kèm theo một Biểu mẫu Chấp nhận (hoặc một Email Chấp nhận chính thức).

#### 7.2 Thời gian chấp nhận và xem xét

Sau khi nộp, Khách hàng xem xét, đánh giá và thực hiện Kiểm thử Chấp nhận Người dùng (UAT) trong vòng năm (5) ngày làm việc ("Thời gian Chấp nhận"). Việc xem xét xác định mỗi sản phẩm có đáp ứng Tiêu chí Thành công (mục 1.2) và tuân thủ Kiến trúc AWS (mục 2.1) về mọi mặt quan trọng hay không.

Kịch bản UAT lấy từ 7 luồng demo ở mục 1.1: (1) mở trang chủ; (2) lập kế hoạch từ quận xuất phát tới điểm đến; (3) xem lộ trình và điểm dừng dọc đường; (4) kéo thả đổi thứ tự; (5) AI phân tích và áp dụng đề xuất; (6) lưu lịch trình và xem lại trong Hồ sơ; (7) dùng Góc tình yêu. Mỗi kịch bản phải chạy hết trên bản AWS mà không lỗi.

#### 7.3 Xác nhận chấp nhận

Nếu sản phẩm đáp ứng tiêu chí, Khách hàng xác nhận chấp nhận bằng văn bản cho Nhà cung cấp qua Biểu mẫu Chấp nhận trước khi kết thúc Thời gian Chấp nhận. Chữ ký (hoặc xác nhận bằng văn bản) này đánh dấu sự kết thúc chính thức của dự án.

#### 7.4 Từ chối và khắc phục

Với sản phẩm không được chấp nhận do không phù hợp (ví dụ: lỗi nghiêm trọng, lỗ hổng bảo mật hoặc thiếu tính năng so với phạm vi công việc), Khách hàng nêu rõ lý do từ chối trên Phiếu Chấp nhận ("Thông báo Từ chối") trong Thời gian Chấp nhận. Sau khi nhận Thông báo Từ chối, Nhà cung cấp nhanh chóng khắc phục lỗi trong phạm vi cần thiết, gửi lại sản phẩm đã sửa, và quy trình chấp nhận được lặp lại.

#### 7.5 Phạm vi đánh giá lại

Khách hàng chỉ xem xét các sản phẩm được gửi lại để xác định Nhà cung cấp đã khắc phục các lỗi nêu trong Thông báo Từ chối hay chưa, và tác động của các sửa chữa này đến các phần khác của hệ thống.

#### 7.6 Chấp nhận mặc định

Nếu Khách hàng không gửi Thông báo Từ chối hoặc Biểu mẫu Chấp nhận đã ký trước khi kết thúc Thời gian Chấp nhận, các sản phẩm tương ứng và toàn bộ dự án được coi là đã được chấp nhận.

