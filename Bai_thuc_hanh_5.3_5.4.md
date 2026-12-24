# Bài thực hành chương 5 — Phần 5.3 và 5.4

## 5.3. Quản lý yêu cầu bằng GitHub

### 5.3.1. Mục tiêu và phạm vi
Kho mã nguồn: https://github.com/dtc245200607-alt/tms-requirements

Quy ước mã: NEED là nhu cầu nghiệp vụ; FEAT là yêu cầu chức năng; UC là trường hợp sử dụng; SUPL là yêu cầu phi chức năng. Mỗi yêu cầu cần có ID duy nhất, mô tả kiểm chứng được, ưu tiên, trạng thái, mốc phát hành và liên kết cha/con. Quan hệ truy vết: NEED → FEAT → UC; SUPL liên kết đến FEAT/UC chịu ràng buộc.

### 5.3.2. Issue templates
Repository dùng chooser config.yml và các mẫu NEED, FEAT, UC, SUPL trong .github/ISSUE_TEMPLATE. Mẫu NEED thu ID, stakeholder/nguồn, mô tả, tiêu chí nghiệm thu và MoSCoW. FEAT thu ID, NEED liên quan, mô tả chức năng, đầu vào/đầu ra, tiêu chí nghiệm thu và MoSCoW. UC thu actor, tiền điều kiện, luồng chính, luồng thay thế/ngoại lệ, hậu điều kiện và FEAT liên quan. SUPL thu ID, loại FURPS+, yêu cầu, ngưỡng đo, cách kiểm thử, liên kết FEAT/UC và MoSCoW.

Mẫu SUPL YAML:

    name: "SUPL - Yêu cầu phi chức năng"
    description: "Tạo yêu cầu phi chức năng theo FURPS+"
    title: "[SUPL] "
    labels: ["type:SUPL"]
    body:
      - type: input
        id: supl_id
        attributes:
          label: SUPL ID
          placeholder: SUPL-P-01
        validations:
          required: true
      - type: dropdown
        id: furps
        attributes:
          label: FURPS+ Type
          options: [Functionality, Usability, Reliability, Performance, Supportability, Constraint]
        validations:
          required: true
      - type: textarea
        id: requirement
        attributes:
          label: Mô tả yêu cầu
          placeholder: Hệ thống phải...
        validations:
          required: true
      - type: input
        id: measurement
        attributes:
          label: Tiêu chí đo lường
          placeholder: 95% yêu cầu phản hồi dưới 2 giây
        validations:
          required: true
      - type: textarea
        id: verification
        attributes:
          label: Cách kiểm chứng
        validations:
          required: true
      - type: input
        id: linked_items
        attributes:
          label: FEAT/UC liên quan
        validations:
          required: true
      - type: dropdown
        id: priority
        attributes:
          label: MoSCoW Priority
          options: [Must have, Should have, Could have, Won’t have]
        validations:
          required: true

### 5.3.3. Labels
- Loại: type:NEED, type:FEAT, type:UC, type:SUPL.
- Ưu tiên: priority:must, priority:should, priority:could, priority:wont.
- Trạng thái: status:triage, status:approved, status:blocked, status:verified.
- Giai đoạn: phase:1, phase:2.
- FURPS+: furps:functionality, furps:usability, furps:reliability, furps:performance, furps:supportability, furps:constraint.
Chỉ gắn nhãn phù hợp; trạng thái công việc chính lấy từ Project Status.

### 5.3.4. Milestones và Kanban
Milestone Phase 1 — Core requirements dành cho yêu cầu cốt lõi; Phase 2 — Extended requirements dành cho yêu cầu bổ sung sau khi đối chiếu tài liệu gốc. Project Kanban gồm Backlog → Triage → Approved → In Progress → Review → Done. Issue mới vào Backlog; chỉ Approved khi đủ ID, mô tả, tiêu chí nghiệm thu, ưu tiên và liên kết; khi hoàn tất triển khai chuyển Review; chỉ Done khi tiêu chí nghiệm thu đạt. Issue bị chặn cần status:blocked và ghi nguyên nhân. Lọc bảng bằng loại, ưu tiên, milestone.

### 5.3.5. Bảng truy vết minh họa
Các mô tả sau là ví dụ khởi tạo từ ID minh họa, cần đối chiếu tài liệu yêu cầu gốc trước khi coi là baseline.

| ID | Tiêu đề | Liên kết | Ưu tiên | Tiêu chí nghiệm thu tóm tắt |
|---|---|---|---|---|
| NEED-01 | Quản lý hồ sơ khách hàng | FEAT-01 | Must | Tạo, sửa, tra cứu hồ sơ; lưu lịch sử thay đổi |
| NEED-02 | Đăng ký sử dụng dịch vụ | FEAT-02 | Must | Đăng ký hợp lệ và nhận xác nhận |
| NEED-03 | Theo dõi hoạt động | FEAT-02 | Should | Tra cứu nhật ký theo thời gian |
| FEAT-01 | Tạo/cập nhật hồ sơ khách hàng | NEED-01, UC-DK-01 | Must | Lưu dữ liệu hợp lệ; báo lỗi rõ |
| FEAT-02 | Quản lý đăng ký dịch vụ | NEED-02, NEED-03 | Must | Lưu đăng ký và trạng thái |
| UC-DK-01 | Đăng ký khách hàng | FEAT-01 | Must | Mô tả và kiểm thử luồng chính, ngoại lệ |
| SUPL-P-01 | Hiệu năng tra cứu | FEAT-01, UC-DK-01 | Should | 95% truy vấn ≤ 2 giây ở 100 người dùng đồng thời |

Mẫu liên kết: Parent need NEED-01; Related feature FEAT-01; Related use case UC-DK-01; Related quality constraint SUPL-P-01.

### 5.3.6. Theo dõi GAP
GitHub Action chạy hằng tuần và thủ công, mở/cập nhật issue tổng hợp các issue thiếu ID liên kết hoặc tiêu chí. NEED phải có nguồn/stakeholder và acceptance criteria; FEAT liên kết NEED; UC liên kết FEAT; SUPL có FURPS+, phép đo và mục tiêu. Workflow chỉ báo thiếu để nhóm xử lý, không tự suy diễn quan hệ.

## 5.4. Quản lý yêu cầu bằng Jira

### 5.4.1. Project và loại issue
Project TMS Requirements Management, key TMS, dùng Kanban. Quy ước: Epic nhóm/mốc lớn; Story cho NEED/FEAT; Task cho UC hoặc kiểm chứng SUPL; Bug cho lỗi test; Sub-task cho bước nhỏ. Trường ghi trong mô tả: Requirement ID, Requirement Type, Parent/Related IDs, MoSCoW Priority, FURPS+ Type, Acceptance Criteria, Phase/Milestone. Nếu không thể thêm custom field, dùng Description và Labels.

### 5.4.2. Workflow
Backlog → Triage → Approved → In Progress → Review → Done; nhánh Blocked từ Triage/Approved/In Progress và quay lại trạng thái trước đó khi gỡ chặn. Triage → Approved khi nội dung đủ; In Progress → Review khi có bằng chứng test; Review → Done khi acceptance criteria đạt; chuyển Blocked phải ghi lý do và điều kiện gỡ chặn.

### 5.4.3. JQL truy vết/GAP
Phase 1:

    project = TMS AND labels = "phase:1" ORDER BY priority DESC, key ASC

GAP rà soát gần đúng:

    project = TMS
    AND labels in ("type:FEAT", "type:UC", "type:SUPL")
    AND description !~ "NEED-"
    AND description !~ "FEAT-"
    ORDER BY created ASC

JQL chuẩn không nhận diện hoàn hảo mọi ID trong Description; kiểm tra thủ công. Gắn trace:missing khi phát hiện thiếu liên kết:

    project = TMS AND labels = "trace:missing" ORDER BY created ASC

Issue bị chặn: project = TMS AND status = Blocked ORDER BY priority DESC

Issue quá hạn: project = TMS AND due < now() AND statusCategory != Done ORDER BY due ASC

### 5.4.4. Dashboard và subscription
Dashboard đề xuất TMS Requirements & GAP gồm Filter Results Phase 1; Pie Chart theo loại yêu cầu; thống kê Status × Priority; Filter Results trace:missing; danh sách Blocked và overdue. Lưu JQL thành filter, cấp quyền xem phù hợp và bật email subscription hằng tuần cho GAP nếu gói/quyền Jira hỗ trợ. Nếu không có subscription thì rà soát filter/dashboard trong buổi tuần.

### 5.4.5. Truy vết và báo cáo
Giữ ID gốc trong tiêu đề, ví dụ [NEED-01] Quản lý hồ sơ khách hàng. Dùng Parent/Issue links khi phù hợp và ghi mã liên quan trong Description. Rà soát hai chiều: NEED phải có FEAT; FEAT phải có UC hoặc ghi chưa đặc tả; UC truy về FEAT; SUPL nêu chức năng/use case bị ràng buộc và phép đo xác minh.

## Trạng thái triển khai trực tiếp
- Jira: đã tạo TMS Requirements Management (key TMS), board sáu cột To Do, Triage, Approved, In Progress, Review, Done; To Do đóng vai trò Backlog. Đã tạo Epic TMS-1 và Story TMS-2 cho NEED-01, mô tả liên kết FEAT-01, UC-DK-01. Jira Priority mặc định đang là Medium.
- GitHub repo mẫu có chooser và các template NEED/FEAT/UC/SUPL; workflow GAP: https://github.com/dtc245200607-alt/tms-requirements/blob/main/.github/workflows/traceability-gap.yml
- GitHub đã tạo nhãn type:NEED, type:FEAT, type:UC, type:SUPL, priority:must; milestones Phase 1 — Core requirements và Phase 2 — Extended requirements; Project TMS Requirements Traceability với sáu cột Backlog, Triage, Approved, In progress, In review, Done. Project chưa có issue vì PDF chỉ nêu ID ví dụ, không có đủ nội dung yêu cầu để nhập mà không suy diễn.
- Jira đã lưu filter TMS — All Requirements (ID 10037). Dashboard Jira, filter GAP riêng và email subscription chưa cấu hình được trong giao diện hiện tại.
- Các dòng ngoài NEED-01 trong bảng là nội dung minh họa, chưa tạo thành issue trực tiếp. Cần đối chiếu danh mục yêu cầu gốc trước khi nhập.
