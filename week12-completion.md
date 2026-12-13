# 📋 KẾ HOẠCH HOÀN THIỆN TOÀN DIỆN THEO ĐỀ BÀI PDF (CHỐT 4 PHẦN THIẾU & GATE 3.5)
## Dự Án: Hệ Thống Đấu Giá Trực Tuyến (Online Auction System) — Nhóm 1

> **Môn học:** Lập trình nâng cao (`2627I_UET.CS2043_6`)  
> **Điểm xuất phát thực tế:** Nhánh `feature/w11-hung/ui-polish-resilience` (`4e0cc8f`) đã có đủ luồng cốt lõi từ `w10` + `w11` (Sang, Tuấn, Quân, Hùng) gồm Anti-Sniping, `UserProfileView`, `startDelayMinutes`, `CANCEL_AUCTION` và bộ test nền tảng. **Việc đầu tiên là merge `feature/w11-hung/ui-polish-resilience` vào `dev`** (vì `dev` hiện ở `184e96a`) rồi mới chạy Bước 0.  
> **Mục tiêu kế hoạch này:** Lấp trọn **4 khoảng trống chức năng ở Mục 3.1 PDF** (`3.1.1 Admin`, `3.1.2 CRUD Sửa/Xóa SP`, `3.1.4 PAID & xem lại phiên đã đóng`, `3.1.5 báo rớt mạng thụ động`) kèm **tách rõ màn hình ở Mục 3.1.6** và **chốt cổng Checkstyle/JaCoCo ở Mục 3.5** — đồng thời thiết kế cơ chế **làm song song 100%, không ai phải chờ ai**.
> *(Lưu ý phân biệt với `plan/week45.md`: trạng thái `PAID` ở đây thực hiện theo hướng Winner bấm xác nhận thanh toán khi `FINISHED` để chốt chu trình trong PDF, **không** mở lại việc thêm `balance` cho `Seller`.)*

---

## 🛡️ PHẦN 1 — CHIẾN LƯỢC CHỐNG PHỤ THUỘC (ZERO-BLOCKING ARCHITECTURE)

Để 5 thành viên có thể tách 5 nhánh và code/test song song ngay từ đầu mà **không bị lỗi đỏ IDE**, **không ai phải ngồi chờ code của người khác**, và **không đụng Git conflict khi merge**, cả nhóm áp dụng đúng 3 quy tắc sau:

### 1.1. Quy tắc 1 — "Bước 0" Chốt Hợp Đồng & Đẩy Stub Khung Lên `dev` Trước Khi Tách Nhánh
Trước khi 5 người checkout nhánh cá nhân, **Nhóm trưởng (Sang)** chốt 1 commit nền lên `dev` (ngay sau khi đã merge `feature/w11-hung/ui-polish-resilience` vào `dev`):
1. **`ActionType.java` & `ActionTypeTest.java`:** Thêm sẵn 4 action mới (`GET_ALL_USERS`, `UPDATE_AUCTION`, `DELETE_AUCTION`, `CONFIRM_PAYMENT`).
2. **Khai báo đầy đủ 5 chữ ký dạng `default` method trong Interface DAO:** `ItemDAO` (`update`, `deleteById`) và `AuctionDAO` (`findAllAuctions`, `deleteAuction`, `updateAuction`) đúng theo Contract 2 (mặc định ném `UnsupportedOperationException` để 6 lớp cài đặt hiện có như `*DAOMySQLImpl`, `Stub*DAO`, `InMemory*DAO` vẫn biên dịch xanh trên `dev` mà Sang không phải chạm vào file của Minh và Quân).
3. **Khai báo stub chữ ký trong `AuctionService.java`, `AuctionClient.java` & khung `ItemDetailController.java` + `ItemDetailView.fxml`:** Gồm `getAllAuctions`, `updateAuctionItem`, `deleteAuction`, `confirmPayment` (bên `AuctionService`), đủ 7 method (`getAuctions(boolean)`, `getAllUsers()`, `updateAuction(Map)`, `deleteAuction(String)`, `confirmPayment(String)`, `addDisconnectListener(Consumer<String>)`, `removeDisconnectListener(Consumer<String>)` bên `AuctionClient`), và khung rỗng `ItemDetailController` (`initData(String auctionId)`) + `ItemDetailView.fxml` để Hùng và cả 5 người **import, gọi hàm và biên dịch ngay lập tức** mà không ai phải đợi ai!
4. **Quy chuẩn Checkstyle & Coverage chung khi code `w12`:** Mặc dù `pom.xml` hiện vẫn giữ `<failsOnError>false</failsOnError>` tới Đợt cuối, cả 5 thành viên **bắt buộc** tự chạy `mvn checkstyle:check -Dcheckstyle.configLocation=config/checkstyle.xml` cho các file mới/sửa của mình trước khi mở PR để tránh dồn lỗi sang Minh; đồng thời giữ code trong 3 Controller JavaFX mới (`ItemDetailController`, `AdminDashboardController`, `SellerDashboardController`) thật gọn (tách logic xử lý dữ liệu ra Helper có JUnit test) để cổng JaCoCo $\ge 60\%$ ở Đợt cuối đạt dễ dàng.

> [!IMPORTANT]
> **Nếu chưa kịp làm Bước 0 trên `dev`:**
> - **Backend (Minh, Quân, Sang):** Minh chỉ sửa `*DAO*`; Quân viết logic trên nhánh của Quân dựa theo đúng chữ ký Contract ở Phần 2 (dùng mock/stub `ItemDAO`/`AuctionDAO` trong test); Sang viết `ClientHandler` dựa theo chữ ký `AuctionService` đã chốt.
> - **Frontend (Hùng, Tuấn, Quân, Sang):** Quân tạo riêng `ItemDetailView`/`ItemDetailController` + `ItemDetailHelper` (chỉ gọi `getAuctionDetail`/`subscribeAuction` vốn đã có sẵn trong `AuctionClient`); Tuấn chỉ giữ `BiddingRoom*` (không đụng `AuctionClient.java` trừ gọi `AuctionClient.getInstance()` theo chữ ký Bước 0); Sang làm `AdminDashboard*`; Hùng sở hữu toàn bộ sửa đổi trong `AuctionClient.java`.

### 1.2. Quy tắc 2 — Ma trận Sở hữu File Tuyệt đối (File Ownership Matrix)
Mỗi thành viên **CHỈ ĐƯỢC SỬA** các file trong cột của mình (ngoại trừ commit Bước 0 của Sang):

| Thành viên | Tập file sở hữu độc quyền (Không ai khác được sửa vào) | Cách test độc lập không cần chờ đồng đội |
| :--- | :--- | :--- |
| **Hoàng Thế Công Minh** | • `ItemDAO.java`, `ItemDAOMySQLImpl.java`<br>• `AuctionDAO.java`, `AuctionDAOMySQLImpl.java`<br>• `ItemDAOTest.java`, `AuctionDAOTest.java`<br>• `pom.xml` *(chốt ở đợt cuối)*, các file domain còn sót Checkstyle (`User`, `Bidder`, `Seller`, `Admin`, `Item*`) | Test trực tiếp bằng H2 `TestDatabase.inMemory()`, không cần `AuctionService` hay `Server`. |
| **Trần Mạnh Quân** | • `Auction.java`, `AuctionManager.java`, `AuctionService.java`<br>• `AuctionServiceTest.java`, `AuctionEdgeCasesTest.java`<br>• `ItemDetailView.fxml`, `ItemDetailController.java`<br>• `ItemDetailHelper.java`, `ItemDetailHelperTest.java` | Backend dùng In-Memory DAO có sẵn trong `AuctionServiceTest`; phần `ItemDetailView` dùng `getAuctionDetail`/`subscribeAuction` đã có sẵn (tách logic sang `ItemDetailHelper` test JUnit 5 thuần, làm song song trên nhánh riêng). |
| **Lê Đức Thiện Sang** | • `ActionType.java`, `ActionTypeTest.java`<br>• `ClientHandler.java`, `FullSystemE2ETest.java`<br>• `AdminDashboardView.fxml`, `AdminDashboardController.java`<br>• `.github/workflows/maven-ci.yml` | Test `ClientHandler` với `AuctionService` + `TestDatabase.inMemory()` qua TCP Socket cục bộ; phần `AdminDashboard` dùng sẵn signature `AuctionClient` từ Bước 0 (hoặc nhánh `feature/w12-sang/admin-dashboard` song song Frontend). |
| **Đỗ Mạnh Hùng** | • `AuctionClient.java`, `AuctionClientTest.java`<br>• `AuctionListView.fxml`, `AuctionListController.java`<br>• `CreateAuctionView.fxml`, `CreateAuctionController.java`<br>• `SellerDashboardView.fxml`, `SellerDashboardController.java` | Test `AuctionClient` bằng `ServerSocket` giả lập trả JSON mẫu theo Contract Phần 2 (không cần `ServerApp` thật). |
| **Lê Anh Tuấn** | • `BiddingRoomView.fxml`, `BiddingRoomController.java`<br>• `BiddingRoomHelper.java`, `BiddingRoomHelperTest.java` | Tách logic trạng thái `PAID` / điều kiện hiển thị sang `BiddingRoomHelper.java` và viết JUnit 5 test thuần (không cần Server hay JavaFX Toolkit). |

### 1.3. Quy tắc 3 — Không Đổi Hành Vi Mặc Định Của API Cũ
- Lệnh `GET_AUCTIONS` với payload rỗng `{}` **vẫn mặc định `includeClosed = false`** (chỉ trả `OPEN` và `RUNNING`) để toàn bộ test cũ (`FullSystemE2ETest`, `AuctionListControllerTest`...) không bị gãy. Chỉ khi gửi `{"includeClosed": true}` mới trả thêm `FINISHED`, `PAID`, `CANCELED`.

---

## 🤝 PHẦN 2 — GIAO KÈO HỢP ĐỒNG KỸ THUẬT (TECHNICAL CONTRACTS)

### 2.1. Contract 1 — Giao thức JSON Socket (4 `ActionType` mới + 1 mở rộng)

Tổng số `ActionType` sau khi mở rộng là **18 actions** (14 cũ + 4 mới):

#### A. Mở rộng `GET_AUCTIONS` (xem lại phiên đã đóng / đã hủy — Mục 3.1.4)
- **Request mặc định (chỉ phiên đang mở):** `{"action":"GET_AUCTIONS","data":{}}`
- **Request xem tất cả (gồm `FINISHED`, `PAID`, `CANCELED`):**
  ```json
  {"action":"GET_AUCTIONS","data":{"includeClosed":true}}
  ```
- **Response:** Danh sách object giữ nguyên format `toAuctionMap(auction, false)` hiện tại (đã có `status`, `currentHighestBid`, `currentWinner`, `totalBids`, `startTime`, `endTime`, `item`).

#### B. `GET_ALL_USERS` (Quản lý người dùng cho `ADMIN` — Mục 3.1.1)
- **Request:** `{"action":"GET_ALL_USERS","data":{}}`
- **Quyền:** Chỉ cho phép khi `currentUser != null && currentUser.getRole() == Role.ADMIN`; nếu không trả `Response.error("Chỉ quản trị viên (ADMIN) mới có quyền xem danh sách người dùng!")`.
- **Response `OK`:** Danh sách `toUserMap(user)` (gồm `id`, `username`, `email`, `role`, `balance`).

#### C. `UPDATE_AUCTION` (Sửa thông tin sản phẩm & phiên — Mục 3.1.2)
- **Request:**
  ```json
  {
    "action": "UPDATE_AUCTION",
    "data": {
      "auctionId": "uuid",
      "title": "Tên mới",
      "description": "Mô tả mới",
      "startingPrice": 15000000.0,
      "bidIncrement": 500000.0,
      "startTime": "2026-12-14T20:00:00",
      "endTime": "2026-12-14T21:00:00",
      "brand": "Apple",
      "warrantyMonths": 12
    }
  }
  ```
- **Quy tắc nghiệp vụ bắt buộc:**
  - Chỉ **Seller chủ phiên** hoặc **Admin** mới được sửa.
  - **Không cho phép đổi `ItemType`** khi sửa (`AuctionService.updateAuctionItem` tự giữ nguyên `existingAuction.getItem().getType()`; nếu Client gửi `type` khác loại gốc thì báo lỗi).
  - Chỉ cho sửa khi phiên đang ở trạng thái `OPEN` hoặc `RUNNING` **VÀ `bidHistory.isEmpty()`** (chưa có ai đặt giá). Nếu đã có lượt bid $\rightarrow$ ném `AuctionException("Không thể sửa phiên đấu giá đã có người đặt giá!")`.
  - Khi sửa `startingPrice` (lúc chưa có bid), phải cập nhật **đồng thời** `items.starting_price` **và** `auctions.current_highest_bid` trong DB qua 1 transaction để không bị lệch giá sàn.
- **Response `OK`:** `toAuctionMap(updatedAuction, false)`.

#### D. `DELETE_AUCTION` (Xóa phiên & sản phẩm chưa đấu giá — Mục 3.1.2)
- **Request:** `{"action":"DELETE_AUCTION","data":{"auctionId":"uuid"}}`
- **Quy tắc nghiệp vụ bắt buộc:**
  - Chỉ **Seller chủ phiên** hoặc **Admin** mới được xóa.
  - Chỉ cho phép xóa khi: `bidHistory.isEmpty() && status != AuctionStatus.RUNNING && status != AuctionStatus.PAID` *(không cho xóa phiên đang chạy hoặc phiên đã có lượt bid/giao dịch lịch sử; trường hợp đang chạy chỉ dùng `CANCEL_AUCTION`)*.
  - Xóa khỏi `AuctionManager` (bộ nhớ) và xóa DB (`auctions` + `items`).
- **Response `OK`:** `{"status":"OK","message":"Success","data":"Xóa phiên đấu giá thành công!"}`.

#### E. `CONFIRM_PAYMENT` (Chốt chu trình `FINISHED -> PAID` — Mục 3.1.4)
- **Request:** `{"action":"CONFIRM_PAYMENT","data":{"auctionId":"uuid"}}`
- **Quy tắc nghiệp vụ bắt buộc:**
  - Phiên phải đang ở trạng thái `FINISHED` và có người thắng (`currentWinner != null`).
  - Người gọi phải là **chính người thắng (`currentWinner.getId()`)** (hoặc `ADMIN` xác nhận).
  - Vì tiền ký quỹ đã tạm giữ/trừ từ ví Bidder khi đặt giá, thao tác này chỉ xác nhận hoàn tất thanh toán phía Winner (**không** thêm ví cho `Seller`) $\rightarrow$ đổi trạng thái `FINISHED` $\rightarrow$ **`PAID`**, lưu DB qua `auctionDAO.updateStatus(auctionId, AuctionStatus.PAID)` và phát sóng `AUCTION_STATUS_CHANGED` với `newStatus = "PAID"`.
- **Response `OK`:** `toAuctionMap(paidAuction, false)`.

---

### 2.2. Contract 2 — Chữ ký Phương thức Backend & Client

1. **`ItemDAO.java` (Minh — Bước 0 khai báo `default`):**
   ```java
   default boolean update(Item item) {
       throw new UnsupportedOperationException("update chưa được cài đặt");
   }
   default boolean deleteById(String id) {
       throw new UnsupportedOperationException("deleteById chưa được cài đặt");
   }
   ```
2. **`AuctionDAO.java` (Minh — Bước 0 khai báo `default`):**
   ```java
   default List<AuctionRecord> findAllAuctions() {
       throw new UnsupportedOperationException("findAllAuctions chưa được cài đặt");
   }
   default boolean updateAuction(String auctionId, Item item, double bidIncrement,
           double currentHighestBid, LocalDateTime startTime, LocalDateTime endTime) {
       throw new UnsupportedOperationException("updateAuction chưa được cài đặt");
   }
   default boolean deleteAuction(String auctionId) {
       throw new UnsupportedOperationException("deleteAuction chưa được cài đặt");
   }
   ```
3. **`AuctionService.java` (Quân):**
   ```java
   public List<Auction> getAllAuctions()
   public Auction updateAuctionItem(String auctionId, String requesterId,
           Map<String, Object> itemParams, Double bidIncrement,
           LocalDateTime startTime, LocalDateTime endTime)
   public void deleteAuction(String auctionId, String requesterId)
   public Auction confirmPayment(String auctionId, String requesterId)
   ```
4. **`AuctionClient.java` (Hùng — ghép khung từ Bước 0):**
   ```java
   public Response getAuctions(boolean includeClosed) throws IOException
   public Response getAllUsers() throws IOException
   public Response updateAuction(Map<String, Object> auctionData) throws IOException
   public Response deleteAuction(String auctionId) throws IOException
   public Response confirmPayment(String auctionId) throws IOException
   public void addDisconnectListener(Consumer<String> listener)
   public void removeDisconnectListener(Consumer<String> listener)
   ```
5. **Đường dẫn FXML mới chuẩn (chốt chung cho `SceneManager`):**
   - `/fxml/SellerDashboardView.fxml` (`SellerDashboardController`) — do **Hùng** tạo.
   - `/fxml/AdminDashboardView.fxml` (`AdminDashboardController`) — do **Sang** tạo.
   - `/fxml/ItemDetailView.fxml` (`ItemDetailController`) — do **Quân** tạo.
   - Quy ước truyền dữ liệu trước khi mở `ItemDetailView` hoặc `CreateAuctionView` (chế độ Edit):
     - Dùng `SceneManager.getInstance().switchScene(...)` trả về Controller rồi gọi `controller.initData(auctionId)` (với `ItemDetailController`) hoặc `controller.initEditData(auctionId)` (với `CreateAuctionController`), kết hợp fallback `AuctionListController.getSelectedAuctionId()` nếu cần.

---

## 👥 PHẦN 3 — PHÂN CÔNG NHIỆM VỤ CHI TIẾT CHO 5 THÀNH VIÊN

### 👤 1. HOÀNG THẾ CÔNG MINH — DAO Mở Rộng, Checkstyle Gate & JaCoCo QA
* **Nhánh làm việc:** `feature/w12-minh/dao-crud-and-qa-gate`
* **Công việc cụ thể (không phụ thuộc ai để code DAO & test):**
  1. **Mở rộng `ItemDAO` & `ItemDAOMySQLImpl`:**
     - Hiện thực `update(Item item)` (`UPDATE items SET title=?, description=?, starting_price=?, brand=?, warranty_months=?, artist=?, creation_year=?, model=?, mileage=? WHERE id=?`).
     - Hiện thực `deleteById(String id)` (`DELETE FROM items WHERE id=?`).
  2. **Mở rộng `AuctionDAO` & `AuctionDAOMySQLImpl`:**
     - Hiện thực `findAllAuctions()` (`SELECT ... FROM auctions ORDER BY created_at DESC`).
     - Hiện thực `updateAuction(...)` trong 1 transaction: cập nhật bảng `items` (theo `ItemDAO`/`ItemDAOMySQLImpl`) và cập nhật `bid_increment`, `current_highest_bid`, `start_time`, `end_time` của bảng `auctions` (`WHERE id = ? AND status IN ('OPEN', 'RUNNING')`).
     - Hiện thực `deleteAuction(String auctionId)` (xóa trong transaction: đọc `item_id`, xóa `auctions WHERE id = ?` và xóa `items WHERE id = ?`).
  3. **Viết Unit Test DAO trên H2:** Bổ sung ca test cho `update`, `deleteById`, `findAllAuctions`, `updateAuction`, `deleteAuction` trong `ItemDAOTest.java` và `AuctionDAOTest.java`.
  4. **Chốt cuối sau khi cả nhóm merge (Đợt cuối):**
     - Dọn nốt Checkstyle các file domain dùng chung của `auction-server` (`User`, `Bidder`, `Seller`, `Admin`, `Item*`) nếu còn lỗi.
     - Cập nhật `pom.xml`: trỏ `maven-checkstyle-plugin` sang `config/checkstyle.xml`, bật `<failsOnError>true</failsOnError>`, sửa `jacoco-maven-plugin` (`<rules>` ra ngoài hoặc `report-aggregate` / loại trừ lớp JavaFX thuần nếu cần) và chạy kiểm chứng trên MySQL Server thật + `mvn clean verify checkstyle:check` xanh 100%.

---

### 👤 2. TRẦN MẠNH QUÂN — Nghiệp Vụ `AuctionService` & Màn `ItemDetailView`
* **Nhánh làm việc:** `feature/w12-quan/service-crud-and-paid` *(Backend)* và tách riêng `feature/w12-quan/item-detail-view` *(Frontend song song — chuyển bớt từ Tuấn sang; **không gộp chung code Backend và Frontend vào 1 nhánh/PR** để merge độc lập từng đợt)*.
* **Công việc cụ thể:**
  1. **Trong `AuctionManager.java` & `Auction.java` (Backend — dùng Fake/Stub DAO test độc lập với Minh):**
     - Thêm `AuctionManager.removeAuction(String auctionId)` và `AuctionManager.getAllAuctions()`.
     - Bổ sung hàm `updateDetails(Item, double, LocalDateTime, LocalDateTime)` trên `Auction` (bỏ `final` ở `item`, `bidIncrement`, `startTime` trong `Auction.java`) để cập nhật trực tiếp dưới `lock` khi `bidHistory.isEmpty()` — không tạo instance `Auction` mới để giữ nguyên entry trong `AuctionManager` và giữ nguyên danh sách `observers` push realtime.
     - Trong `Auction.confirmPayment()`: kiểm tra `status == FINISHED` và `currentWinner != null`, chuyển `this.status = AuctionStatus.PAID` và gọi `notifyStatusChanged(AuctionStatus.PAID)` sau khi nhả khóa.
  2. **Trong `AuctionService.java` (Backend):**
     - `getAllAuctions()`: nạp cả phiên đã đóng/hủy từ `auctionDAO.findAllAuctions()` qua `hydrateAuction` (chú ý không ghi đè phiên đang chạy trong `AuctionManager`), trả danh sách sắp theo thời gian mới nhất.
     - `updateAuctionItem(...)`: kiểm tra quyền chủ phiên/`ADMIN`, giữ nguyên `ItemType` gốc của phiên (không cho đổi loại; nếu `itemParams` có `"type"` khác loại gốc thì báo lỗi, bỏ trống thì giữ loại gốc), kiểm tra chưa có lượt bid (`bidHistory.isEmpty()`), validate `bidIncrement > 0`, `endTime.isAfter(startTime)`. **Bắt buộc giữ nguyên `existingItem.getId()` và `existingItem.getCreatedAt()`** (không gọi `ItemFactory.createItem(...)` vì sẽ sinh UUID mới làm `UPDATE items ... WHERE id=?` sai ID), cập nhật trong bộ nhớ và gọi `auctionDAO.updateAuction(...)` để đồng bộ cả `items` lẫn `auctions` trong DB.
     - `deleteAuction(...)`: kiểm tra quyền chủ phiên/`ADMIN`, chặn xóa nếu phiên đang `RUNNING` hoặc `!bidHistory.isEmpty()`, gọi `auctionDAO.deleteAuction(...)` và `auctionManager.removeAuction(...)`.
     - `confirmPayment(...)`: kiểm tra đúng `currentWinner` (hoặc `ADMIN`), chuyển `FINISHED` $\rightarrow$ `PAID`, lưu `auctionDAO.updateStatus(auctionId, AuctionStatus.PAID)`.
  3. **Xây dựng màn hình Chi tiết Sản phẩm riêng (`ItemDetailView.fxml`, `ItemDetailController.java`, `ItemDetailHelper.java` — Mục 3.1.6):**
     - Giao diện đồng bộ `theme.css` (Ocean Blue), nhận `auctionId` qua `initData(String)` (fallback `AuctionListController.getSelectedAuctionId()`), gọi `AuctionClient.getInstance().getAuctionDetail(...)` (đã có sẵn).
     - Hiển thị đầy đủ: tên sản phẩm, loại (`ELECTRONICS`/`ART`/`VEHICLE`), thông số kỹ thuật (`specificDetails`), mô tả chi tiết (`description`), người bán, giá khởi điểm, giá hiện tại, bước giá, người dẫn đầu, số lượt bid, giờ bắt đầu, giờ kết thúc, trạng thái.
     - Nút **"Vào phòng đấu giá"** (gọi `subscribeAuction`, rồi chuyển sang `/fxml/BiddingRoomView.fxml` và **hứng Controller từ `SceneManager.switchScene(...)` để gọi thẳng `controller.initData(this.currentAuctionId)`**, tránh phụ thuộc fallback `AuctionListController.getSelectedAuctionId()` khi đi từ `SellerDashboard`) và nút **"← Quay lại Sảnh"**.
  4. **Kiểm thử & Checkstyle:**
     - Backend: viết Unit Test đầy đủ trong `AuctionServiceTest.java` / `AuctionEdgeCasesTest.java` (test sửa thành công, sửa khi đã có bid bị ném lỗi, xóa sai quyền bị chặn, `confirmPayment` thành công & lỗi nếu không phải winner).
     - Frontend: tạo `ItemDetailHelperTest.java` (JUnit 5 thuần format chi tiết sản phẩm & parse dữ liệu), giữ 0 lỗi Checkstyle theo `config/checkstyle.xml`.

---

### 👤 3. LÊ ĐỨC THIỆN SANG — Protocol `ActionType`, `ClientHandler`, `AdminDashboard` & CI Gate
* **Nhánh làm việc:** `feature/w12-sang/protocol-dispatch-and-ci` *(Backend)* và tách riêng `feature/w12-sang/admin-dashboard` *(Frontend song song ngay sau Bước 0; **không gộp chung Backend và Frontend vào 1 nhánh/PR** để merge độc lập từng đợt)*.
* **Công việc cụ thể:**
  1. **Thực hiện Bước 0 (trước khi cả nhóm tách nhánh):** Mở rộng `ActionType.java` (18 actions), cập nhật `ActionTypeTest.java`, khai báo signature interface ở `ItemDAO`/`AuctionDAO`/`AuctionService`/`AuctionClient` và merge lên `dev`.
  2. **Trong `ClientHandler.java`:**
     - Cập nhật `handleGetAuctions(Request)` đọc tham số tùy chọn `includeClosed`: `false` gọi `auctionService.getActiveAuctions()`, `true` gọi `auctionService.getAllAuctions()`.
     - Thêm `handleGetAllUsers()`: kiểm tra chặt `currentUser != null && currentUser.getRole() == Role.ADMIN` trên phiên socket (không tin `userId`/`role` client gửi lên vì `resolveUserId` ưu tiên `explicitId`), gọi `userService.getAllUsers()`, map qua `toUserMap(...)` trả về Client.
     - Thêm `handleUpdateAuction(Request)` (chuyển cả `"type"` nếu request có gửi vào `itemParams` để `AuctionService` kiểm tra chống đổi `ItemType`), `handleDeleteAuction(Request)`, `handleConfirmPayment(Request)` ủy quyền cho `AuctionService` (**ưu tiên lấy `currentUser.getId()`** làm `requesterId` để tránh giả mạo danh tính, fallback theo `username` chỉ khi test độc lập không login).
  3. **Xây dựng `AdminDashboardView.fxml` + `AdminDashboardController.java` (Mục 3.1.1 — chuyển bớt từ Hùng sang):**
     - Giao diện đồng bộ `theme.css`, có nút **"← Quay lại Sảnh"** (`/fxml/AuctionListView.fxml`) và giữ 0 lỗi Checkstyle.
     - Tab/Bảng 1: **Quản lý Người dùng** (`AuctionClient.getInstance().getAllUsers()` — xem `id`, `username`, `email`, `role`, `balance` khớp `toUserMap`).
     - Tab/Bảng 2: **Giám sát & Kiểm duyệt Phiên** (`getAuctions(true)` — xem toàn bộ phiên, nút **Hủy phiên** qua `cancelAuction` / **Xóa phiên** qua `deleteAuction`).
  4. **Kiểm thử & CI:**
     - Bổ sung kịch bản test vào `FullSystemE2ETest.java` cho luồng `GET_ALL_USERS`, `UPDATE_AUCTION`, `DELETE_AUCTION`, `GET_AUCTIONS(includeClosed=true)` và `CONFIRM_PAYMENT` (`FINISHED -> PAID`).
     - Phối hợp Minh cập nhật `.github/workflows/maven-ci.yml` chạy `xvfb-run -a mvn clean verify checkstyle:check --batch-mode`.

---

### 👤 4. ĐỖ MẠNH HÙNG — `AuctionClient` Disconnect, `SellerDashboard` & Lọc Sảnh
* **Nhánh làm việc:** `feature/w12-hung/dashboards-and-resilience`
* **Công việc cụ thể (có thể code/test độc lập với giả lập `ServerSocket`):**
  1. **Nâng cấp `AuctionClient.java` (Mục 3.1.5):**
     - Thêm `disconnectListeners` (`CopyOnWriteArrayList<Consumer<String>>`), phân biệt `manualDisconnect` (`volatile boolean` set `true` trong `logout()`/`disconnect()`) với đứt mạng bất thường trong `listenLoop()`. Khi `listenLoop()` kết thúc bất thường (`!manualDisconnect`), bắn thông báo qua `Platform.runLater(...)` tới các listener đang đăng ký.
     - Thêm 5 API: `getAuctions(boolean includeClosed)` (giữ `getActiveAuctions()` gọi `getAuctions(false)`), `getAllUsers()`, `updateAuction(...)`, `deleteAuction(...)`, `confirmPayment(...)`.
     - Viết Unit Test trong `AuctionClientTest.java` dùng `ServerSocket` giả lập cho các API mới và test bắn `disconnectListener` khi Server đóng Socket đột ngột.
  2. **Nâng cấp `AuctionListView` & `AuctionListController` (Mục 3.1.4 & 3.1.5):**
     - Thêm `ComboBox` / `CheckBox` lọc danh sách: `"Phiên đang mở (OPEN / RUNNING)"` vs `"Tất cả phiên (gồm FINISHED, PAID, CANCELED)"` $\rightarrow$ gọi `getAuctions(includeClosed)`. Tô màu rõ `FINISHED`, `PAID`, `CANCELED`.
     - Thêm nút **"Xem chi tiết"** gọi `SceneManager.getInstance().switchScene("/fxml/ItemDetailView.fxml", ...)` (tên file do Quân làm), **hứng Controller trả về và gọi thẳng `controller.initData(selectedAuctionId)`** theo đúng quy ước mục 2.2.5.
     - Thêm nút **"Quản lý SP (Seller)"** (chỉ hiện với `SELLER`) mở `/fxml/SellerDashboardView.fxml`, và nút **"Quản trị (Admin)"** (chỉ hiện với `ADMIN`) mở `/fxml/AdminDashboardView.fxml` (tên file do Sang làm).
     - Khi auto-refresh gặp lỗi (`setOnFailed` kể cả `silent=true`) hoặc nhận `disconnectListener`: đổi `lblStatus` sang màu đỏ `"Mất kết nối tới máy chủ! Bấm Làm mới để kết nối lại."`.
  3. **Xây dựng `SellerDashboardView.fxml` + `SellerDashboardController.java` (Mục 3.1.2 & 3.1.6):**
     - Lọc hiển thị danh sách phiên của chính `currentUser` (dùng `sellerUsername` hoặc `seller.id` trong JSON `toAuctionMap`, **không** dùng key `sellerId` cấp ngoài; gồm cả phiên đã đóng/hủy).
     - Có 4 nút thao tác rõ ràng: **Tạo mới** (`CreateAuctionView`), **Sửa sản phẩm** (mở `CreateAuctionView` qua `initEditData(auctionId)`: nạp dữ liệu cũ, quy đổi ngược `startTime`/`endTime` sang `txtStartDelayMinutes` và `txtDurationMinutes` của form hiện tại, khóa `ComboBox` loại sản phẩm để không đổi `ItemType`, và thêm `returnFxmlPath` để khi Lưu/Hủy ở Edit mode quay về đúng `/fxml/SellerDashboardView.fxml` thay vì cứng `/fxml/AuctionListView.fxml`), **Hủy phiên** (`CANCEL_AUCTION`), **Xóa phiên/SP** (`DELETE_AUCTION`).

---

### 👤 5. LÊ ANH TUẤN — Báo Mất Mạng & Thanh Toán `PAID` Trên `BiddingRoom`
* **Nhánh làm việc:** `feature/w12-tuan/bidding-room-resilience-and-paid`
* **Công việc cụ thể (code độc lập bằng helper thuần & chữ ký từ Bước 0):**
  1. **Nâng cấp `BiddingRoomView.fxml` & `BiddingRoomController.java` (Mục 3.1.4 & 3.1.5):**
     - **Báo mất kết nối thụ động (`3.1.5`):** Đăng ký `disconnectListener` với `AuctionClient` trong `initData()` và gỡ trong `leaveRoom()`. Khi mất kết nối đột ngột lúc đang ở trong phòng: gọi `stopTimer()`, khóa bàn điều khiển đặt giá, hiện `Alert(ERROR, "Mất kết nối tới máy chủ", ...)` rõ ràng.
     - **Luồng xác nhận thanh toán `PAID` (`3.1.4`):**
       - Thêm nút **"✓ Xác nhận thanh toán"** (`confirmPaymentBtn`, mặc định ẩn `visible=false, managed=false`).
       - Chỉ bật hiển thị khi `status == FINISHED` **và** `currentUsername` trùng với `winnerUsername` (tài khoản là người thắng cuộc). Lưu ý tách `confirmPaymentBtn` khỏi `disableBiddingControls()` để khi phiên `FINISHED` khóa nút đặt giá thì nút xác nhận thanh toán của winner không bị vô hiệu hóa theo.
       - Khi bấm nút: gọi `AuctionClient.getInstance().confirmPayment(currentAuctionId)` trên `Task`; nếu Server trả `ERROR` thì bật `Alert(WARNING)` báo lỗi. Nếu trả `OK` thì cập nhật UI sang `PAID` và ẩn `confirmPaymentBtn` — **chỉ hiển thị duy nhất 1 `Alert(INFORMATION, "Thanh toán thành công", ...)`** (dùng cờ kiểm tra trạng thái hiện tại để không bật trùng lần 2 khi gói broadcast `AUCTION_STATUS_CHANGED("PAID")` từ Server đẩy về chính phòng đang mở).
       - Trong `onAuctionStatusUpdated`: xử lý riêng trường hợp nhận broadcast `newStatus == "PAID"` (cập nhật nhãn `PAID`, ẩn `confirmPaymentBtn`, chỉ bật thông báo nếu UI chưa ở trạng thái `PAID` chứ không lặp lại popup vừa kết thúc phiên).
  2. **Helper & Unit Test Client:**
     - Mở rộng `BiddingRoomHelper.java` + `BiddingRoomHelperTest.java` (**cập nhật `isTerminalStatus(status)` nhận thêm `"PAID"` ngoài `"FINISHED"`/`"CANCELED"`**, test parse `PAID`, điều kiện hiện nút thanh toán `canConfirmPayment(status, winnerUsername, currentUsername)`), đảm bảo 0 lỗi Checkstyle theo `config/checkstyle.xml`.

---

## 🔄 PHẦN 4 — THỨ TỰ MERGE & CHECKLIST NGHIỆM THU CUỐI

### 4.1. Thứ tự merge an toàn (tránh 100% conflict)
```text
[Bước 0: Sang] Hợp đồng + Stub khung lên `dev`
       │
       ├──► [Song song Backend]  Minh (DAO) ──► Quân (Service) ──► Sang (ClientHandler + E2E)
       │
       └──► [Song song Frontend]
                ├── Hùng (AuctionClient + SellerDashboard + Sảnh)
                ├── Tuấn (BiddingRoom)
                ├── Quân (ItemDetail)
                └── Sang (AdminDashboard)
                                        │
                                        ▼
                            [Chốt cuối: Minh + Sang]
                Kiểm chứng MySQL thật + Bật Checkstyle Gate (`failsOnError=true`)
                     + JaCoCo >= 60% + CI xanh (`verify checkstyle:check`)
```

### 4.2. Checklist đối chiếu lại 4 phần thiếu từ PDF sau khi xong
- [ ] **3.1.1 (`Admin`):** Đăng nhập bằng `admin` mở được `AdminDashboardView`, xem đủ danh sách `users` và hủy/xóa phiên.
- [ ] **3.1.2 (`CRUD SP`):** Đăng nhập `seller_hung` mở được `SellerDashboardView` để **Thêm**, **Sửa** (khi chưa có bid), **Hủy** và **Xóa** (khi chưa có bid / đã hủy chưa có bid).
- [ ] **3.1.4 (`FINISHED -> PAID` & Xem lại phiên):** Trên `AuctionListView` lọc xem được `FINISHED`, `PAID`, `CANCELED`; người thắng cuộc bấm **Xác nhận thanh toán** chuyển phiên từ `FINISHED` sang `PAID` và lưu DB.
- [ ] **3.1.5 (Mất kết nối thụ động):** Tắt `ServerApp` đột ngột lúc Client đang mở `BiddingRoomView` hoặc `AuctionListView` $\rightarrow$ giao diện tự báo lỗi mất kết nối, không đứng im hay văng app.
- [ ] **3.1.6 (4 màn hình chính):** Rõ ràng 4 màn: `AuctionListView` (Danh sách), `ItemDetailView` (Chi tiết SP), `BiddingRoomView` (Đấu giá realtime), `SellerDashboardView` (Quản lý SP của Seller) + `AdminDashboardView`.
- [ ] **3.5 (CI & Quality Gate):** `mvn clean verify checkstyle:check` xanh 100% trên máy local và GitHub Actions (`config/checkstyle.xml`, `<failsOnError>true</failsOnError>`, JaCoCo $\ge 60\%$).
