# Ôn Tập Vấn Đáp – Phần 1: Kiến Trúc Tổng Thể, OOP, Design Patterns & Mạng Socket

> **Mục tiêu Phần 1 (Thứ 3):** Hiểu trọn vẹn bức tranh toàn hệ thống, tự tin giải thích luồng chạy từ Frontend → Network → Backend → Database → Realtime Broadcast, đồng thời trả lời chắc chắn các câu hỏi về OOP, Design Patterns và giao tiếp Socket (~3.5–4.0 điểm trong thang điểm).
>
> **Cách học mỗi câu:** Đọc phần **Trả lời chi tiết**, sau đó tự nhẩm lại phần **Tóm tắt nói miệng (30–45 giây)** và luyện đối phó với phần **Giảng viên hỏi xoáy thêm**.

---

## 1. Bức tranh kiến trúc tổng thể

Hệ thống **Đấu giá trực tuyến** được xây dựng theo mô hình **Client–Server phân tầng**, giao tiếp qua **TCP Socket** với định dạng gói tin **JSON** (thư viện Gson), tổ chức thành dự án đa module Maven trong `pom.xml`:

- **`auction-server`:** Chứa toàn bộ nghiệp vụ lõi, xử lý đồng thời, lịch đóng phiên, bảo mật, kết nối MySQL và Socket Server đa luồng.
  - Khởi chạy tại `ServerApp.main()`:
    1. Lấy kết nối DB qua `DatabaseConnection.getInstance()` (implement `ConnectionProvider`).
    2. Khởi tạo các DAO: `UserDAOMySQLImpl`, `ItemDAOMySQLImpl`, `AuctionDAOMySQLImpl`.
    3. Khởi tạo tầng Service: `UserService` và `AuctionService` (gắn `ServerAuctionObserver`).
    4. Gọi `auctionService.getActiveAuctions()` để **nạp lại các phiên đang hoạt động từ MySQL lên RAM (`AuctionManager`)** khi server khởi động lại.
    5. Khởi chạy `AuctionExpirationScheduler` (quét kích hoạt/đóng phiên mỗi 1 giây) và mở cổng TCP `8888` qua `AuctionServer`.
    6. Đăng ký `Runtime.getRuntime().addShutdownHook(...)` để dừng scheduler và server sạch sẽ khi tắt tiến trình.
- **`auction-client`:** Ứng dụng JavaFX theo mô hình **MVC** + lớp `*Helper` tách logic thuần khỏi JavaFX Toolkit để dễ viết Unit Test.
  - Khởi chạy tại `ClientApp.start(Stage)`: cấu hình cửa sổ, gán `primaryStage.setOnCloseRequest(...)` gọi `AuctionClient.getInstance().disconnect()`, gán `primaryStage` cho `SceneManager.getInstance()`, và chuyển cảnh đầu tiên tới `/fxml/LoginView.fxml`.

### Sơ đồ phân tầng trách nhiệm
```text
[Client - JavaFX MVC]
  FXML Views  <--->  *Controller (UI Events, javafx.concurrent.Task, Platform.runLater)
                          |
                     *Helper (Logic thuần: parse JSON -> record DTO, validate, format)
                          |
                     AuctionClient (Singleton, TCP Socket, listenLoop, responseQueue, pushListeners)
                          |  JSON over TCP Socket (1 dòng = 1 gói tin, kết thúc bằng \n)
                          v
[Server - Layered Architecture]
  AuctionServer (ThreadPoolExecutor: core=10, max=100, SynchronousQueue)
      |--> ClientHandler (1 Runnable/client, đọc JSON -> switch ActionType -> synchronized sendMessage)
      |--> ClientManager (Singleton, quản lý activeClients & auctionRooms)
      |--> Service Layer (UserService, AuctionService, AuctionExpirationScheduler)
      |--> Domain Model (Entity, User, Item, Auction, Bid, AntiSnipingPolicy)
      |--> Observer (ServerAuctionObserver -> ClientManager.broadcastToRoom)
      |--> DAO / Database (UserDAO, ItemDAO, AuctionDAO -> JDBC / MySQL)
```

---

## 2. Luồng chạy chuẩn End-to-End (Câu hỏi kinh điển mở đầu vấn đáp)

### Kịch bản: Một `Bidder` bấm nút **Đặt giá** trong phòng đấu giá

```mermaid
sequenceDiagram
    participant UI as "BiddingRoomController (JavaFX)"
    participant NetC as "AuctionClient (Client Socket)"
    participant CH as "ClientHandler (Server Thread)"
    participant Svc as "AuctionService"
    participant Dom as "Auction (Domain + Lock)"
    participant DAO as "AuctionDAO / UserDAO (MySQL)"
    participant Obs as "ServerAuctionObserver & ClientManager"
    participant Others as "Các Client khác trong phòng"

    UI->>NetC: "placeBid(auctionId, amount) trong javafx.concurrent.Task"
    NetC->>CH: "Gửi Request(PLACE_BID, data) dạng 1 dòng JSON"
    CH->>Svc: "processBid(auctionId, bidderId, amount)"
    Svc->>Dom: "placeBid(bidder, amount) [ReentrantLock]"
    Dom-->>Dom: "Validate trạng thái, thời gian, bước giá, số dư"
    Dom-->>Svc: "Cập nhật currentHighestBid, currentWinner, nhả lock"
    Dom->>Obs: "notifyNewBid(bid) -> onNewBidPlaced()"
    Svc->>DAO: "Cập nhật ví (trừ người mới, hoàn người cũ) + recordBid()"
    Svc->>Dom: "applyAntiSnipingIfNeeded() -> extendEndTime(60s) nếu sát giờ"
    CH-->>NetC: "Response.ok(data) trả lời riêng cho người đặt"
    Obs->>Others: "broadcastToRoom(Response.push(BID_UPDATE / AUCTION_STATUS_CHANGED))"
    Others-->>Others: "listenLoop() -> Platform.runLater() cập nhật UI"
```

---

## 3. Bộ câu hỏi Vấn đáp & Câu trả lời chi tiết – Phần 1

### A. Kiến trúc tổng thể & Tổ chức Module

#### Câu 1: Em hãy mô tả tổng quan kiến trúc hệ thống và luồng đi của dữ liệu khi một người mua đặt giá (Place Bid)?
- **Trả lời chi tiết:**
  1. **Tại Client (JavaFX MVC):** Khi người dùng bấm đặt giá trên `BiddingRoomView.fxml`, `BiddingRoomController` kiểm tra sơ bộ định dạng nhập (qua `BiddingRoomHelper`), sau đó bọc lời gọi mạng `AuctionClient.getInstance().placeBid(auctionId, amount)` vào một `javafx.concurrent.Task` chạy trên luồng nền để không làm đơ giao diện JavaFX Application Thread.
  2. **Đóng gói & Gửi qua TCP Socket:** `AuctionClient.placeBid(...)` tạo đối tượng `Request(ActionType.PLACE_BID, payload)` chứa `auctionId`, `bidderUsername`, `amount`. Hàm `sendAndWait(request)` (được `synchronized`) dùng `MessageSerializer.serialize(request)` chuyển `Request` thành một chuỗi JSON trên 1 dòng và ghi ra socket qua `PrintWriter.println(...)`, rồi chờ phản hồi từ `responseQueue.poll(10, TimeUnit.SECONDS)`.
  3. **Tiếp nhận tại Server (`AuctionServer` & `ClientHandler`):** `AuctionServer` chấp nhận kết nối và giao cho một worker thread trong `ThreadPoolExecutor` chạy `ClientHandler.run()`. `ClientHandler` đọc dòng JSON bằng `BufferedReader.readLine()`, giải mã thành `Request` qua `MessageSerializer.deserializeRequest(...)`, thấy `ActionType.PLACE_BID` nên gọi `handlePlaceBid(request)` → chuyển tiếp xuống `AuctionService.processBid(auctionId, bidderId, amount)`.
  4. **Xử lý nghiệp vụ & Đồng thời (`AuctionService` + `Auction`):**
     - `AuctionService.processBid` lấy khóa riêng theo `auctionId` (`auctionLocks`) và khóa theo `bidderId` (`userLocks`) để bảo vệ quá trình kiểm tra và trừ/hoàn tiền ví ký quỹ (*escrow*).
     - Gọi `auction.placeBid(bidder, amount)`. Bên trong `Auction`, `ReentrantLock(true)` kiểm tra hàng loạt điều kiện: phiên còn `OPEN`/`RUNNING`, nằm trong `startTime..endTime`, người đặt không phải `seller`, số dư ví đủ, mức giá đạt tối thiểu (`>= startingPrice` ở lượt đầu hoặc `>= currentHighestBid + bidIncrement`). Hợp lệ thì thêm `Bid` vào `bidHistory`, cập nhật `currentHighestBid` và `currentWinner`.
  5. **Lưu trữ Database & Anti-Sniping (`AuctionService` + DAO):** `AuctionService` cập nhật số dư mới của người đặt (`userDAO.updateBalance(...)`), hoàn tiền lại cho người dẫn đầu cũ nếu có (`refundUser(...)`), lưu lượt bid mới xuống MySQL (`auctionDAO.recordBid(latestBid)`), rồi mới gọi `applyAntiSnipingIfNeeded(...)` — nếu bid nằm trong ngưỡng 30 giây cuối thì gọi `auction.extendEndTime(60)` (phát sóng `AUCTION_STATUS_CHANGED` kèm `endTime` mới) và cập nhật `auctionDAO.updateEndTime(...)`.
  6. **Trả lời 1-1 & Broadcast Realtime (Observer):**
     - `ClientHandler` gửi `Response.ok(...)` riêng cho Client vừa đặt giá; `AuctionClient` nhận được qua `responseQueue` và trả về cho `Task` trong `BiddingRoomController` (nếu thành công thì chạy callback như xóa ô nhập `customBidField`, còn nếu thất bại thì hiện `Alert` cảnh báo).
     - Song song đó, ngay sau khi `Auction.placeBid(...)` nhả `ReentrantLock` trong `finally`, nó gọi `notifyNewBid(acceptedBid)` tới `ServerAuctionObserver`. `ServerAuctionObserver.onNewBidPlaced(...)` tạo gói `Response.push(ActionType.BID_UPDATE, data)` (chứa `auctionId`, `newHighestBid`, `leadingBidderUsername`, `bidTime`, `totalBids`) và gọi `ClientManager.getInstance().broadcastToRoom(auction.getId(), response)` gửi tới mọi `ClientHandler` đang tham gia phòng đó.
     - Tại các Client đang mở phòng, luồng nền `listenLoop()` trong `AuctionClient` nhận gói `BID_UPDATE`, nhận diện `response.isPushNotification() == true` nên gọi `Platform.runLater(...)` để `BiddingRoomController` cập nhật giá cao nhất, người dẫn đầu và thêm dòng mới vào `TableView` lịch sử giá ngay lập tức.

- **Tóm tắt nói miệng (30 giây):**
  > *"Hệ thống đi theo mô hình Client–Server phân tầng giao tiếp bằng JSON qua TCP Socket. Khi Bidder bấm đặt giá trên JavaFX, Controller chạy `Task` nền nhờ `AuctionClient` gửi `Request(PLACE_BID)` lên `ClientHandler`. Server chuyển xuống `AuctionService` và `Auction` để khóa đồng thời bằng `ReentrantLock`, validate giá, xử lý giữ/hoàn tiền ví và lưu xuống MySQL qua tầng DAO. Cuối cùng, `ClientHandler` trả `Response.ok` cho người đặt, còn `ServerAuctionObserver` thông qua `ClientManager` sẽ broadcast gói push `BID_UPDATE` tới mọi Client trong phòng để `Platform.runLater` cập nhật UI realtime."*

---

#### Câu 2: Tại sao `auction-client` lại phụ thuộc vào `auction-server` trong `pom.xml`, và điều này có ưu/nhược điểm gì?
- **Trả lời chi tiết:**
  - **Hiện trạng & lý do thiết kế:** Trong [pom.xml](file:///e:/Dai-hoc/HK3/Lap-trinh-nang-cao/Bai-tap-lon/Lap-trinh-nang-cao-BTL-nhom-1/pom.xml) và `auction-client/pom.xml`, `auction-client` khai báo dependency tới `auction-server` để dùng chung trực tiếp các lớp giao thức truyền tin (`ActionType`, `Request`, `Response`, `ResponseStatus`, `MessageSerializer`) và hai lớp model cơ bản dùng để hiển thị/đổ dữ liệu bảng (`Bid`, `Bidder`). Điều này giúp hai phía luôn **đồng bộ 100% tên enum `ActionType` và cấu trúc `Request`/`Response`**, tránh copy-paste code sang 2 nơi (vi phạm nguyên lý DRY).
  - **Nhược điểm khi triển khai thực tế (Production):** Nếu đóng gói `auction-client` thành file JAR phát hành cho người dùng cuối, nó bị kéo theo cả mã nguồn tầng Server (`AuctionService`, `AuctionDAOMySQLImpl`, `DatabaseConnection`, `mysql-connector-j`), vừa làm nặng bộ cài, vừa lộ cấu trúc xử lý phía Server.
  - **Hướng cải tiến chuẩn công nghiệp:** Tách hệ thống thành **3 module**: `auction-common` (chỉ chứa `ActionType`, `Request`, `Response`, `MessageSerializer`, DTO và Exception dùng chung), `auction-server` (chứa Domain, Service, DAO, Socket Server) và `auction-client` (chỉ chứa JavaFX + Socket Client), cả hai cùng phụ thuộc vào `auction-common`.

---

#### Câu 3: Tại sao Client không kết nối thẳng tới MySQL bằng JDBC cho đơn giản mà phải đi qua Socket Server?
- **Trả lời chi tiết (4 lý do kỹ thuật):**
  1. **An toàn dữ liệu & Bảo mật (Rule bắt buộc trong `GUIDE.md`):** Nếu Client kết nối thẳng MySQL, file cấu hình chứa username/password DB (`db.properties`) phải nằm trên máy người dùng; người dùng có thể giải dịch ngược file JAR để lấy quyền truy cập trực tiếp, tự sửa số dư `balance` trong ví hoặc thay đổi giá thắng cuộc.
  2. **Kiểm soát phân quyền & Validate nghiệp vụ tập trung:** Server là nguồn chân lý duy nhất (*single source of truth*). Dù Client bị sửa đổi hay có người dùng công cụ bên ngoài gửi JSON giả mạo lên cổng `8888`, `ClientHandler` và `AuctionService` vẫn kiểm tra lại vai trò (`SELLER`/`BIDDER`/`ADMIN`), trạng thái phiên và số dư ví.
  3. **Xử lý đấu giá đồng thời (Concurrency):** Nhiều người dùng trên các máy khác nhau cùng đặt giá tại cùng một mili-giây cần đi qua cùng một bộ khóa trong bộ nhớ (`Auction.lock`, `AuctionService.auctionLocks`) trên Server để đảm bảo tính tuần tự FIFO, tránh *lost update* và *race condition*.
  4. **Cơ chế đẩy thông báo thời gian thực (Realtime Push):** MySQL là hệ quản trị CSDL thụ động, không tự chủ động gửi thông báo tới Client khi bảng `bids` có dòng mới. Nếu nối thẳng DB, Client buộc phải dùng **Polling** (cứ 1 giây lại `SELECT` một lần) gây lãng phí băng thông và quá tải DB. Có Server giữ kết nối TCP Socket lâu dài giúp dùng Observer Pattern đẩy `BID_UPDATE` tức thì chỉ khi có sự kiện xảy ra.

---

#### Câu 4: Phía Client tại sao lại tách thêm các lớp `*Helper` (như `BiddingRoomHelper`, `SellerDashboardHelper`) khỏi `*Controller`?
- **Trả lời chi tiết:**
  - Trong JavaFX, `*Controller` gắn chặt với các thành phần UI (`@FXML Label`, `TableView`, `Timeline`, `Alert`) thuộc JavaFX Toolkit. Nếu nhồi hết logic phân giải JSON từ `Response`, kiểm tra tính hợp lệ của form, tính toán chuỗi đếm ngược hay định dạng tiền VNĐ vào Controller thì Controller sẽ phình to ("God Controller") và vi phạm nguyên lý **Single Responsibility Principle (SRP)**.
  - Khi tách ra các lớp `public final class *Helper` (ví dụ `BiddingRoomHelper` chứa các `record` DTO như `AuctionDetailData`, `BidUpdateData`, `StatusChangeData` và các hàm static thuần `parseAuctionDetail(...)`, `isBiddingAllowedForRole(...)`):
    1. **Controller gọn nhẹ đúng chuẩn MVC:** Controller chỉ làm nhiệm vụ điều phối sự kiện UI, chạy `Task` gọi `AuctionClient` và bind kết quả từ `*Helper` lên giao diện.
    2. **Dễ viết Unit Test thuần JUnit 5:** Toàn bộ các lớp `*HelperTest` (`BiddingRoomHelperTest`, `AdminDashboardHelperTest`, `SellerDashboardHelperTest`, `UserProfileHelperTest`, `ItemDetailHelperTest`) chạy được trực tiếp bằng JUnit mà **không cần khởi động JavaFX Application Thread hay `xvfb`**, giúp test chạy cực nhanh và giúp module `auction-client` đạt ngưỡng JaCoCo tối thiểu 0.60 (60%) mà không cần dùng TestFX.

---

### B. Thiết kế Hướng đối tượng (OOP – 1.5 điểm)

#### Câu 5: Em hãy phân tích cụ thể 4 nguyên lý OOP trong mã nguồn của nhóm?
- **Trả lời chi tiết:**
  1. **Trừu tượng (Abstraction):**
     - `Entity` (`abstract class`) trừu tượng hóa mọi thực thể có định danh duy nhất (`id` dạng UUID) và thời điểm tạo (`createdAt`).
     - `Item` (`abstract class` kế thừa `Entity`) định nghĩa các thuộc tính chung của sản phẩm (`title`, `description`, `startingPrice`, `type`) và khai báo phương thức trừu tượng `public abstract String getSpecificDetails();` bắt buộc mọi loại sản phẩm con phải tự định nghĩa thông số riêng.
     - `User` (`abstract class` kế thừa `Entity`) trừu tượng hóa tài khoản hệ thống (`username`, `passwordHash`, `salt`, `email`, `role`) với phương thức trừu tượng `public abstract void displayProfile();`.
     - Tầng hành vi & lưu trữ dùng `interface`: `AuctionObserver` (tách thông báo sự kiện), `AuctionDAO` / `ItemDAO` / `UserDAO` (tách hợp đồng truy xuất dữ liệu khỏi MySQL), `ConnectionProvider` (tách việc cấp `Connection` để test dễ thay thế MySQL bằng H2).
  2. **Kế thừa (Inheritance):**
     - Cây sản phẩm: `Entity` → `Item` → `Electronics` (thêm `brand`, `warrantyMonths`), `Art` (thêm `artist`, `creationYear`), `Vehicle` (thêm `model`, `mileage`).
     - Cây người dùng: `Entity` → `User` → `Bidder` (thêm `balance`, `maxAutoBid`), `Seller` (quản lý danh sách sản phẩm đăng bán), `Admin` (quản trị hệ thống).
     - Cây ngoại lệ: `RuntimeException` → `AuctionException` → `InvalidBidException`, `AuctionClosedException`, `AuthenticationException`.
  3. **Đóng gói (Encapsulation):**
     - Tất cả các field trạng thái trong `Entity`, `Item`, `User`, `Auction`, `Bid` đều khai báo `private`.
     - Việc thay đổi dữ liệu bắt buộc đi qua constructor hoặc setter có kiểm tra tính hợp lệ: ví dụ `Item.setStartingPrice(...)` gọi `validateStartingPrice(...)` chặn giá `<= 0`; `User.setEmail(...)` bắt buộc chứa `@`; `Bidder.setBalance(...)` chặn số dư âm; `Auction.placeBid(...)` kiểm soát chặt chẽ mọi thay đổi lên `bidHistory`, `currentHighestBid`, `currentWinner` bên trong `ReentrantLock`.
  4. **Đa hình (Polymorphism):**
     - **Runtime Polymorphism (Override):**
       - `Electronics`, `Art`, `Vehicle` ghi đè `getSpecificDetails()`. Trong `ClientHandler.toItemMap(Item item)`, chỉ cần gọi `item.getSpecificDetails()` trên biến kiểu cha `Item`, JVM tự động gọi đúng cài đặt của từng lớp con tương ứng.
       - `Bidder`, `Seller`, `Admin` ghi đè `displayProfile()`.
       - `UserDAOMySQLImpl` trả về kiểu tổng quát `User` (hoặc `Optional<User>`), nhưng thực chất bên trong là đối tượng `Bidder`, `Seller` hoặc `Admin` tùy cột `role` trong DB; ở `AuctionService` có thể dùng `if (user instanceof Bidder bidder)` để xử lý đặc thù ví tiền.
     - **Compile-time Polymorphism (Overload):**
       - Constructor 2 dạng của `Entity`, `Item`, `Auction`, `User`: dạng 1 tạo thực thể mới (tự sinh UUID và `LocalDateTime.now()`), dạng 2 dựng lại thực thể đã tồn tại từ DB (nhận sẵn `id` và `createdAt`).
       - `SceneManager.switchScene(String fxmlPath)` và `SceneManager.switchScene(String fxmlPath, String title)`.
       - `ClientHandler` có 3 constructor phục vụ khởi tạo đầy đủ hoặc khởi tạo rút gọn khi test Echo/User riêng lẻ.

---

#### Câu 6: Tại sao `Item` và `User` là `abstract class` mà không dùng `interface`? Và tại sao validate dữ liệu ở Domain Model dù JavaFX đã kiểm tra?
- **Trả lời chi tiết:**
  - **Vì sao chọn `abstract class` thay vì `interface`:**
    1. `Item` và `User` cần chứa **trạng thái instance** (`private String title`, `private double startingPrice`, `private String username`, `private String passwordHash`, `private String salt`, `private Role role`) và kế thừa trực tiếp `id`, `createdAt` từ `Entity`. `interface` trong Java chỉ cho phép hằng số `public static final`, không lưu được trạng thái của từng đối tượng.
    2. `Item` và `User` có **constructor** để khởi tạo và **validate bắt buộc ngay lúc tạo đối tượng** (gọi `validateTitle`, `setUsername`, `setEmail`), đảm bảo không bao giờ tạo ra sản phẩm hay tài khoản lỗi. `interface` không có constructor.
    3. Mối quan hệ giữa `Electronics` với `Item` hay `Bidder` với `User` là quan hệ **"IS-A" phân loại thực thể** điển hình, trong khi `interface` phù hợp cho hợp đồng hành vi (*capability/contract*) như `AuctionObserver` hay `AuctionDAO`.
  - **Vì sao validate cả ở Domain Model lẫn UI:**
    - UI (`CreateAuctionController`, `RegisterController`) chỉ kiểm tra để phản hồi nhanh cho người dùng trên giao diện (UX).
    - Dữ liệu thực tế gửi qua Socket JSON có thể bị chỉnh sửa bằng công cụ bên ngoài, hoặc có nhiều luồng gọi trực tiếp vào tầng Service/Model (như `AuctionExpirationScheduler`, Unit Test). Vì vậy, Domain Model phải tự bảo vệ **tính bất biến (invariant)** của chính nó để hệ thống không bao giờ rơi vào trạng thái dữ liệu rác.

---

### C. Design Patterns (1.0 điểm)

#### Câu 7: Giải thích chi tiết cách nhóm áp dụng Singleton Pattern, các biến thể trong code và nhược điểm khi viết test?
- **Trả lời chi tiết:**
  - **Nơi áp dụng:**
    - `AuctionManager` (quản lý danh sách `ConcurrentHashMap<String, Auction>` trên RAM của Server).
    - `ClientManager` (quản lý `activeClients` và `auctionRooms` trên Socket Server).
    - `DatabaseConnection` (quản lý cấu hình kết nối MySQL).
    - `AuctionClient` (giữ kết nối Socket TCP duy nhất và `backgroundListener` ở phía Client).
    - `SceneManager` (giữ `primaryStage` duy nhất để chuyển các màn hình JavaFX).
  - **So sánh 2 cách cài đặt trong codebase:**
    - *Cách 1 — Synchronized Method (`AuctionManager.getInstance()`, `AuctionClient.getInstance()`):* Khai báo `public static synchronized ... getInstance()`. Ưu điểm là ngắn gọn, an toàn luồng tuyệt đối; nhược điểm là **mỗi lần gọi `getInstance()` đều phải lấy khóa monitor**, kể cả khi đối tượng đã được tạo từ lâu.
    - *Cách 2 — Double-Checked Locking (`ClientManager.getInstance()`, `SceneManager.getInstance()`):* Khai báo `private static volatile ... instance;` và chỉ `synchronized (Class.class)` khi `instance == null` ở lần đầu tiên, sau đó kiểm tra lại `if (instance == null)` bên trong khối đồng bộ. Ưu điểm là các lần truy cập sau không tốn chi phí khóa.
  - **Hỏi xoáy — Tại sao `volatile` là bắt buộc trong Double-Checked Locking?**
    - Khi thực hiện `instance = new ClientManager();`, JVM chia thành 3 bước: cấp phát vùng nhớ → chạy constructor → gán tham chiếu vào `instance`. Nếu không có `volatile`, CPU/JIT có thể đảo thứ tự (*instruction reordering*), gán tham chiếu trước khi constructor chạy xong, làm luồng khác thấy `instance != null` và dùng phải đối tượng chưa khởi tạo đủ trường dữ liệu. `volatile` thiết lập quan hệ *happens-before*, cấm đảo thứ tự đọc/ghi đó.
  - **Hỏi xoáy — Nhược điểm của Singleton khi viết test và cách nhóm xử lý?**
    - Singleton tạo **trạng thái toàn cục (global state)** tồn tại xuyên suốt cả quá trình chạy test. Trong `FullSystemE2ETest`, `AntiSnipingTest`, `AuctionServiceTest`, nếu test 1 tạo ra một phiên đấu giá trong `AuctionManager` mà không xóa, test 2 chạy sau sẽ bị lẫn dữ liệu. Nhóm đã khắc phục bằng hàm `resetAuctionManager()` dùng **Java Reflection** đặt lại trường `instance = null` trong `@BeforeEach` / `@AfterEach` (hoặc với DAO/DB thì inject qua interface `ConnectionProvider` để dùng H2 mới cho mỗi test thay vì gọi cứng `DatabaseConnection.getInstance()`).

---

#### Câu 8: Giải thích Factory Method Pattern (`ItemFactory`) và đánh giá theo nguyên lý SOLID?
- **Trả lời chi tiết:**
  - **Cơ chế hoạt động:** Trong `ItemFactory.java`, constructor để `private` để ngăn khởi tạo thừa, phương thức `createItem(ItemType type, Map<String, Object> params)` kiểm tra các tham số chung (`title`, `startingPrice`), rồi dùng `switch (type)` để kiểm tra các tham số riêng và khởi tạo đúng lớp con:
    - `ELECTRONICS` → kiểm tra `brand`, `warrantyMonths` → `new Electronics(...)`.
    - `ART` → kiểm tra `artist`, `creationYear` → `new Art(...)`.
    - `VEHICLE` → kiểm tra `model`, `mileage` → `new Vehicle(...)`.
  - **Vai trò trong kiến trúc:** Khi `ClientHandler` nhận request `CREATE_AUCTION` dạng JSON, nó chỉ gom các trường thành `Map<String, Object>` và chuyển cho `AuctionService.createAuction(...)` gọi `ItemFactory.createItem(...)`. Nhờ vậy, `AuctionService` không phụ thuộc vào constructor cụ thể của `Electronics`, `Art` hay `Vehicle` (**Dependency Inversion / Loose Coupling**).
  - **Đánh giá theo Open/Closed Principle (OCP) & hướng mở rộng:**
    - Nếu thêm một loại sản phẩm mới (ví dụ `BOOK`), ta phải thêm giá trị vào `enum ItemType` và thêm một `case BOOK:` trong `ItemFactory.createItem(...)`. Dù chưa hoàn toàn "đóng" đối với file `ItemFactory`, toàn bộ phần `AuctionService`, `AuctionManager`, `Auction` không phải sửa một dòng nào vì chúng chỉ làm việc với lớp cha `Item`. Nếu muốn đạt OCP tuyệt đối khi hệ thống có hàng chục loại sản phẩm, ta có thể thay `switch` bằng bảng đăng ký `Map<ItemType, Function<Map<String, Object>, Item>>`.

---

#### Câu 9: Giải thích Observer Pattern và lý do phải nhả `ReentrantLock` trước khi gọi `notifyNewBid`?
- **Trả lời chi tiết:**
  - **Cấu trúc Observer trong dự án:**
    - **Subject:** `Auction` giữ danh sách `private final List<AuctionObserver> observers = new CopyOnWriteArrayList<>();` cùng các hàm `attachObserver`, `detachObserver`, `notifyNewBid`, `notifyStatusChanged`.
    - **Observer Interface:** `AuctionObserver` khai báo 2 callback: `onNewBidPlaced(Auction, Bid)` và `onAuctionStatusChanged(Auction, AuctionStatus)`.
    - **Concrete Observer:** `ServerAuctionObserver` chuyển đổi sự kiện miền (`Auction`, `Bid`, `AuctionStatus`) thành gói tin mạng `Response.push(ActionType.BID_UPDATE, data)` hoặc `AUCTION_STATUS_CHANGED`, rồi gọi `ClientManager.getInstance().broadcastToRoom(auction.getId(), response)`.
  - **Lợi ích thiết kế:** Tách hoàn toàn nghiệp vụ đấu giá khỏi Socket. `Auction` không import bất kỳ class mạng nào (`Socket`, `ClientManager`, `Response`), nên test `AuctionTest`, `AuctionObserverTest`, `AuctionConcurrencyTest` chạy độc lập hoàn toàn không cần mở mạng.
  - **Tại sao phải `lock.unlock()` trong `finally` rồi mới gọi `notifyNewBid(acceptedBid)`?**
    - Việc gửi thông báo qua `ServerAuctionObserver` thực hiện **Network I/O** (`ClientManager.broadcastToRoom` lặp qua hàng chục Client và gọi `sendMessage`). I/O mạng có thể chậm nếu một Client bị nghẽn mạng.
    - Nếu gọi `notifyNewBid` khi vẫn giữ `lock` của `Auction`, các Bidder khác đang chờ đặt giá sẽ bị **chặn đứng theo thời gian truyền mạng**; tệ hơn, nếu một Observer nào đó đọc lại trạng thái của `Auction` hoặc tương tác chéo với khóa khác (như `ClientHandler.sendMessage` cũng `synchronized`), có thể gây **tắc nghẽn hoặc Deadlock**. Nhả khóa trước khi notify giúp thời gian giữ khóa ngắn nhất có thể và an toàn tuyệt đối.

---

### D. Mạng TCP Socket, JSON & Realtime (0.5 điểm)

#### Câu 10: Phân tích cơ chế truyền gói tin 1 dòng JSON (`readLine()` / `println()`) và cách `MessageSerializer` xử lý `LocalDateTime`?
- **Trả lời chi tiết:**
  - **Tại sao chọn JSON qua TCP Socket thay vì Java Serialization hay UDP:**
    - TCP đảm bảo kết nối tin cậy, các gói tin đặt giá đến đúng thứ tự và không bị mất mát giữa đường như UDP.
    - So với `ObjectInputStream`/`ObjectOutputStream`, JSON (`Gson`) không bị khóa chặt vào phiên bản class/`serialVersionUID`, không dính lỗ hổng bảo mật deserialization của Java, log gói tin đọc được ngay bằng mắt thường khi debug, và dễ truyền payload động `Map<String, Object>`.
  - **Cách hoạt động của `MessageSerializer`:**
    - Dùng `GsonBuilder` cấu hình `.serializeNulls()` (giữ lại key có giá trị `null` như `currentWinner` khi chưa có người bid để Client đọc JSON không bị thiếu trường) và đăng ký `LocalDateTimeAdapter` tùy biến (`TypeAdapter<LocalDateTime>`) chuyển `LocalDateTime` thành chuỗi ISO-8601 (`value.toString()` / `LocalDateTime.parse(...)`), tránh lỗi truy cập reflection bị chặn trên Java 21 module system.
  - **Tại sao `BufferedReader.readLine()` không bị cắt nhầm nếu `description` có xuống dòng?**
    - `Gson` mặc định xuất JSON dạng một dòng duy nhất (*compact JSON*); mọi ký tự xuống dòng thật bên trong giá trị chuỗi (ví dụ mô tả sản phẩm) được Gson mã hóa thành chuỗi escape `\n` (gồm 2 ký tự `\` và `n`), nên mỗi gói tin luôn kết thúc bằng đúng 1 ký tự xuống dòng thật do `out.println(json)` thêm vào.

---

#### Câu 11: Trên cùng 1 kết nối TCP Socket, `AuctionClient` xử lý thế nào để gói Broadcast (`BID_UPDATE`) không lọt nhầm vào lệnh chờ phản hồi (`PLACE_BID`), và `AuctionServer` quản lý kết nối ra sao?
- **Trả lời chi tiết:**
  - **Phía Client (`AuctionClient`):**
    1. Khi gọi `connect()`, `AuctionClient` khởi chạy 1 luồng nền daemon tên `"client-background-listener"` chạy `listenLoop()`. Luồng này là **nơi duy nhất** gọi `in.readLine()` trên Socket.
    2. Mỗi dòng JSON nhận được giải mã thành `Response` và phân nhánh ngay lập tức dựa vào `response.isPushNotification()` (`action == BID_UPDATE || action == AUCTION_STATUS_CHANGED`):
       - **Nhánh Server Push:** Gửi qua `Platform.runLater(() -> listener.accept(response))` cho tất cả `pushListeners` (`CopyOnWriteArrayList`) để cập nhật giao diện an toàn trên JavaFX Thread.
       - **Nhánh Request–Response 1-1:** Đẩy vào `BlockingQueue<Response> responseQueue = new LinkedBlockingQueue<>()`.
    3. Trong khi đó, mọi API gửi lệnh (`login`, `getActiveAuctions`, `placeBid`, `subscribeAuction`...) đều đi qua `private synchronized Response sendAndWait(Request request)`: gọi `responseQueue.clear()` trước khi gửi để tránh đọc nhầm phản hồi dư của lệnh timeout trước đó, ghi JSON ra `out.println(json)` rồi chờ phản hồi bằng `responseQueue.poll(10, TimeUnit.SECONDS)`. Nhờ luồng `listenLoop()` đã lọc sạch gói Push sang `pushListeners`, `responseQueue` **chỉ bao giờ chứa phản hồi 1-1** của lệnh vừa gửi.
    4. Ngoài `pushListeners`, `AuctionClient` còn có `disconnectListeners` và cờ `manualDisconnect`: nếu Socket mất kết nối bất thường (không phải do người dùng chủ động `disconnect()`), `listenLoop()` sẽ báo về UI (`BiddingRoomController.handleDisconnect`) để dừng đồng hồ đếm ngược, khóa nút đặt giá và thông báo cho người dùng.
  - **Phía Server (`AuctionServer` & `ClientHandler` & `ClientManager`):**
    - `AuctionServer` dùng `ThreadPoolExecutor(10, 100, 60L, TimeUnit.SECONDS, new SynchronousQueue<>())`. Lý do dùng `SynchronousQueue` thay vì `LinkedBlockingQueue` (như `Executors.newFixedThreadPool`) là vì mỗi `ClientHandler` giữ kết nối dài suốt thời gian người dùng mở app; nếu dùng hàng đợi, Client thứ 11 sẽ bị chờ vô thời hạn. `SynchronousQueue` ép tạo thread mới ngay (tối đa 100 kết nối đồng thời), vượt ngưỡng sẽ ném `RejectedExecutionException` để Server chủ động đóng kết nối từ chối tải quá mức.
    - Trên `ClientHandler`, hàm `sendMessage(Response res)` được khai báo `synchronized` để tránh tình trạng 2 luồng cùng ghi JSON vào cùng 1 socket `out` cùng lúc (ví dụ luồng `ClientHandler` của Client B đang trả lời một request của B trong khi luồng của Client A hoặc `AuctionExpirationScheduler` đồng thời gọi `broadcastToRoom` đẩy `BID_UPDATE`/`AUCTION_STATUS_CHANGED` tới B), tránh làm 2 chuỗi JSON bị trộn lẫn vào nhau trên đường truyền.
    - Khi Client ngắt kết nối đột ngột (`readLine()` trả về `null` hoặc ném `IOException`), khối `finally` của `ClientHandler.run()` gọi `close()` → `ClientManager.getInstance().unregisterClient(this)` để xóa `ClientHandler` khỏi `activeClients` và khỏi toàn bộ phòng trong `auctionRooms`, tránh rò rỉ bộ nhớ và tránh lỗi khi broadcast lần sau.

---

#### Câu 12: Tại sao `Auction.getBidHistory()` phải sao chép thành `Collections.unmodifiableList(new ArrayList<>(bidHistory))` bên trong `lock.lock()`?
- **Trả lời chi tiết:**
  - Đây là kỹ thuật **Defensive Copying (Sao chép phòng thủ)** kết hợp **Thread-safety** để bảo vệ tính đóng gói (*Encapsulation*):
    1. **Tránh bên ngoài tự sửa dữ liệu nội bộ:** Nếu hàm chỉ `return bidHistory;`, bất kỳ lớp nào bên ngoài (như `AuctionService`, `ClientHandler` hay Test) cũng có thể gọi `auction.getBidHistory().add(...)` hoặc `.clear()`, làm phá vỡ hoàn toàn logic kiểm tra giá và khóa của `Auction`.
    2. **Tránh `ConcurrentModificationException` khi đa luồng:** Nếu chỉ trả về `Collections.unmodifiableList(bidHistory)` mà **không tạo `new ArrayList<>(bidHistory)`**, wrapper unmodifiable chỉ là một "view" trỏ thẳng vào danh sách gốc. Khi luồng `ClientHandler` đang duyệt `for (Bid bid : history)` để dựng JSON trong `toAuctionMap`, mà đồng thời luồng khác gọi `placeBid` thêm phần tử vào `bidHistory`, vòng lặp sẽ bị văng `ConcurrentModificationException`.
    3. **Khóa `lock.lock()` khi copy:** Đảm bảo tại thời điểm copy danh sách sang `ArrayList` mới, không có luồng nào đang sửa dở `bidHistory`.

---

#### Câu 13: Tại sao ngay cả các hàm getter trong `Auction.java` như `getCurrentHighestBid()`, `getStatus()`, `getEndTime()`, `getItem()` đều phải gọi `lock.lock()`?
- **Trả lời chi tiết:**
  - Nhiều bạn lầm tưởng "chỉ ghi mới cần khóa, đọc thì không cần". Trong lập trình đa luồng Java (Java Memory Model), việc đọc dữ liệu đang được ghi bởi luồng khác mà không có đồng bộ có thể gặp 2 lỗi:
    1. **Mất tính khả kiến bộ nhớ (Memory Visibility / Stale Read):** Luồng A vừa cập nhật `currentHighestBid` và `endTime` trong CPU cache, nếu luồng B đọc trực tiếp biến thường không khóa và không `volatile`, luồng B có thể nhìn thấy giá trị cũ. Dùng cùng một `ReentrantLock` cho cả đọc và ghi tạo ra quan hệ **happens-before** (mọi thay đổi trước `unlock()` của luồng A chắc chắn được nhìn thấy sau `lock()` của luồng B).
    2. **Đọc dữ liệu bị xé lẻ (Torn / Inconsistent State):** Ví dụ trong `updateDetails(...)` hoặc `placeBid(...)`, một phiên thay đổi đồng thời `item`, `bidIncrement`, `startTime`, `endTime` hoặc `currentHighestBid` + `currentWinner`. Khóa ở getter đảm bảo luồng đọc không bao giờ đọc trúng trạng thái nửa vời giữa chừng khi luồng ghi chưa xong.

---

#### Câu 14: Tại sao khi gửi JSON qua mạng, `ClientHandler` lại chuyển `Auction`/`User`/`Item` sang `Map<String, Object>` (`toAuctionMap`, `toUserMap`, `toItemMap`) thay vì đưa thẳng đối tượng Domain vào `MessageSerializer.serialize(auction)`?
- **Trả lời chi tiết (4 lý do thiết kế quan trọng):**
  1. **Bảo mật thông tin nhạy cảm:** Đối tượng `User` trên Server chứa `passwordHash` và `salt`. Nếu serialize thẳng `User`, toàn bộ chuỗi băm và salt sẽ bị đẩy qua mạng về máy Client. Hàm `toUserMap(User)` chỉ trích xuất `id`, `username`, `email`, `role` và `balance` (nếu là `Bidder`).
  2. **Tránh serialize nhầm các trường kỹ thuật không thể/không nên truyền:** `Auction` chứa `ReentrantLock lock`, `List<AuctionObserver> observers` (trong đó `ServerAuctionObserver` không phải dữ liệu để gửi mạng) và có thể gây lỗi serialize hoặc dư thừa payload khổng lồ.
  3. **Tối ưu kích thước gói tin theo ngữ cảnh:** Trong `ClientHandler`:
     - Khi Client gọi `GET_AUCTIONS` (lấy danh sách ở sảnh), Server gọi `toAuctionMap(auction, false)` (`includeHistory = false`) — chỉ gửi `totalBids` mà không gửi toàn bộ lịch sử hàng trăm lượt bid cho cả chục phiên.
     - Khi Client vào phòng gọi `GET_AUCTION_DETAIL`, Server mới gọi `toAuctionMap(auction, true)` (`includeHistory = true`) để kèm đầy đủ `bidHistory`.
  4. **Làm phẳng dữ liệu đa hình cho Frontend dễ đọc:** `toItemMap(Item)` vừa gọi `item.getSpecificDetails()`, vừa kiểm tra `Electronics` / `Art` / `Vehicle` để đưa các trường đặc thù (`brand`, `warrantyMonths`, `artist`, `creationYear`, `model`, `mileage`) ra JSON một cách đồng nhất.

---

#### Câu 15: Cơ chế xác thực & phân quyền trên Socket được thiết kế như thế nào? Nếu có người tự gửi JSON `CREATE_AUCTION` hay `GET_ALL_USERS` thẳng lên cổng `8888` bằng tài khoản `BIDDER` thì sao?
- **Trả lời chi tiết:**
  - **Quản lý phiên (Session) trên Server:** Mỗi kết nối TCP tương ứng với 1 instance `ClientHandler` riêng biệt giữ biến `private User currentUser;`.
    - Khi đăng nhập thành công ở `handleLogin`, `ClientHandler` gán `this.currentUser = user;` và đăng ký vào `ClientManager.getInstance().registerClient(user.getId(), this)`.
    - Khi đăng xuất ở `handleLogout` hoặc đóng kết nối ở `close()`, `this.currentUser` được đặt về `null` và gỡ khỏi `ClientManager`.
  - **Kiểm tra quyền nhiều lớp (Defense in Depth):**
    1. **Lớp 1 — Giao diện Client (`AuctionListController`):** Chỉ là tiện ích UX ẩn nút tạo phiên (`btnCreateAuction`) với `BIDDER` và chỉ hiện nút Dashboard tương ứng cho `SELLER` (`btnSellerDashboard`) hoặc `ADMIN` (`btnAdminDashboard`).
    2. **Lớp 2 — `ClientHandler`:** Ở những hành động nhạy cảm như `GET_ALL_USERS`, `handleGetAllUsers()` kiểm tra trực tiếp `if (currentUser == null || currentUser.getRole() != Role.ADMIN)` trên trạng thái session của Server; các thao tác sửa/xóa/thanh toán (`UPDATE_AUCTION`, `DELETE_AUCTION`, `CONFIRM_PAYMENT`) dùng `resolveSessionRequesterId(request)` ưu tiên lấy `currentUser.getId()` trên Server chứ không tin mù quáng dữ liệu Client gửi lên.
    3. **Lớp 3 — Tầng `AuctionService`:** Kiểm tra lại vai trò và quyền sở hữu trước khi thực thi (ví dụ `createAuction` kiểm tra `user instanceof Seller`; `placeBid` kiểm tra `user instanceof Bidder`; sửa/xóa/hủy kiểm tra đúng chủ sở hữu hoặc quyền Admin). Nhờ vậy, kể cả kẻ tấn công giả mạo gói tin JSON bỏ qua JavaFX thì Server vẫn trả về `Response.error(...)`.

---

#### Câu 16: Tại sao lại có `SUBSCRIBE_AUCTION` và `UNSUBSCRIBE_AUCTION` thay vì cứ có bid mới là Server `broadcastToAll(...)` cho mọi Client đang online?
- **Trả lời chi tiết:**
  - **Cấu trúc quản lý phòng trong `ClientManager`:** Server duy trì `Map<String, Set<ClientHandler>> auctionRooms = new ConcurrentHashMap<>();`, trong đó mỗi `auctionId` gắn với một tập `Set<ClientHandler>` tạo bởi `ConcurrentHashMap.newKeySet()`.
  - **Lý do thiết kế theo phòng (Publish–Subscribe / Room-based Broadcast):**
    1. **Tiết kiệm băng thông & CPU:** Nếu có 100 người dùng đang online ở sảnh hoặc ở các phòng khác nhau, khi phòng A có 1 lượt bid mới thì chỉ những người đang thực sự mở phòng A mới cần nhận gói `BID_UPDATE`, tránh gửi thừa hàng trăm gói tin vô ích.
    2. **Tránh xung đột/nhiễu dữ liệu trên UI:** Khi người dùng từ sảnh (`AuctionListController`) hoặc chi tiết (`ItemDetailController`) bấm vào phòng, Client gọi `subscribeAuction(auctionId)` trước khi mở `BiddingRoomView`; còn khi thoát phòng qua `BiddingRoomController.leaveRoom()`, Client gọi `unsubscribeAuction(auctionIdToLeave)`. Nhờ có `leaveAuctionRoom` trên Server, Client không còn nhận nhầm gói `BID_UPDATE` của phòng cũ khi chuyển sang phòng khác.
    3. **Dọn dẹp tự động:** Nếu Client rớt mạng đột ngột mà chưa kịp gửi `UNSUBSCRIBE_AUCTION`, `ClientHandler.close()` gọi `ClientManager.unregisterClient(this)` tự động duyệt qua `auctionRooms` và rút `ClientHandler` đó ra khỏi mọi phòng.

---

#### Câu 17: Vòng đời trạng thái phiên đấu giá (`AuctionStatus`) được chuyển đổi qua những đâu trong kiến trúc hệ thống?
- **Trả lời chi tiết:**
  - Hệ thống hiện thực đúng chu trình trạng thái trong [GUIDE.md](file:///e:/Dai-hoc/HK3/Lap-trinh-nang-cao/Bai-tap-lon/Lap-trinh-nang-cao-BTL-nhom-1/GUIDE.md):
    $$\text{OPEN} \longrightarrow \text{RUNNING} \longrightarrow \text{FINISHED} \longrightarrow \text{PAID} \quad (\text{hoặc } \text{CANCELED})$$
  - **Nơi kích hoạt từng bước chuyển:**
    1. **Khởi tạo (`OPEN` hoặc `RUNNING`):** Trong `AuctionService.createAuction(...)`, mặc định `Auction` tạo ra ở `OPEN`; nếu thời điểm hiện tại đã tới `startTime` (`!LocalDateTime.now().isBefore(startTime)`), hệ thống chuyển ngay sang `RUNNING`.
    2. **`OPEN` → `RUNNING` (tự động):** Luồng nền `AuctionExpirationScheduler` quét mỗi 1 giây; khi thấy phiên `OPEN` đã đến `startTime` và chưa quá `endTime`, nó gọi `auctionService.activateAuctionIfReady(id)`.
    3. **`OPEN`/`RUNNING` → `FINISHED` (tự động):** Khi `!now.isBefore(endTime)` (đã hết giờ, kể cả sau khi đã gia hạn Anti-Sniping), `AuctionExpirationScheduler` gọi `auctionService.closeExpiredAuction(id)` → bên trong gọi `Auction.determineWinner()` để chốt người thắng và chuyển sang `FINISHED`.
    4. **`FINISHED` → `PAID`:** Người thắng cuộc xác nhận thanh toán qua lệnh `CONFIRM_PAYMENT` → `AuctionService.confirmPayment(...)` → `Auction.confirmPayment()`.
    5. **`OPEN`/`RUNNING` → `CANCELED`:** Seller chủ sở hữu hoặc Admin hủy phiên (khi hợp lệ) → chuyển `CANCELED` và hoàn tiền ký quỹ nếu cần.
  - Mỗi lần chuyển trạng thái thành công, `Auction` nhả khóa và gọi `notifyStatusChanged(...)` → `ServerAuctionObserver` broadcast gói `AUCTION_STATUS_CHANGED` về Client để giao diện cập nhật trạng thái và khóa/mở nút đặt giá hoặc nút xác nhận thanh toán.

---

#### Câu 18: Vì sao `Auction.observers` dùng `CopyOnWriteArrayList`, còn `ClientManager` lại dùng `ConcurrentHashMap` và `ConcurrentHashMap.newKeySet()`?
- **Trả lời chi tiết:**
  - **`CopyOnWriteArrayList` cho `observers` trong `Auction`:** Danh sách `observers` của một phiên đấu giá có đặc điểm **ghi cực ít (thường chỉ `attachObserver` 1 lần khi tạo/nạp phiên), nhưng đọc rất nhiều (mỗi lần có bid mới hoặc đổi trạng thái)**. `CopyOnWriteArrayList` cho phép duyệt vòng lặp `for (AuctionObserver observer : observers)` **không cần khóa và không bao giờ ném `ConcurrentModificationException`**, đánh đổi bằng việc tạo mảng copy mới khi có thao tác thêm/xóa — cực kỳ tối ưu cho mẫu Observer.
  - **`ConcurrentHashMap` & `ConcurrentHashMap.newKeySet()` trong `ClientManager`:** Ngược lại, các phòng đấu giá (`auctionRooms`) và danh sách Client online (`activeClients`) có nhiều Client liên tục `register`, `unregister`, `joinAuctionRoom`, `leaveAuctionRoom` đồng thời với việc `broadcastToRoom`. `ConcurrentHashMap` dùng cơ chế khóa phân mảnh (CAS + khóa từng bucket) cho hiệu năng cao ở cả thao tác đọc và ghi song song, an toàn khi duyệt phần tử trong lúc có Client khác vừa ngắt kết nối.

---

#### Câu 19: Trong `ClientHandler`, tại sao các hàm như `buildItemParams`, `handleCreateAuction`, `toAuctionMap` lại hỗ trợ nhiều tên key dự phòng (ví dụ `type`/`itemType`, `bidIncrement`/`step`, `durationHours`/`durationMinutes`)?
- **Trả lời chi tiết:**
  - Trong dự án làm việc nhóm, các thành viên phát triển song song Frontend (`CreateAuctionController`, `BiddingRoomController`), Backend (`ClientHandler`) và các bộ Test (`FullSystemE2ETest`, `AuctionClientTest`).
  - Việc chuẩn hóa đọc linh hoạt một số alias phổ biến ở tầng Adapter/Protocol (`ClientHandler.handleCreateAuction` và `buildItemParams` xử lý cả tham số phẳng lẫn `specificParams` lồng nhau, hỗ trợ cả `endTime` tường minh lẫn `durationHours`/`durationMinutes`) giúp:
    1. **Tăng tính tương thích ngược (Backward Compatibility):** Không làm gãy code cũ hoặc test cũ khi một màn hình gửi `durationHours` còn kịch bản test khác gửi `endTime` cụ thể.
    2. **Giảm lỗi ghép nối Client–Server:** Giao thức JSON linh hoạt hơn nhưng vẫn hội tụ về cùng một dữ liệu chuẩn (`Map<String, Object> itemParams`, `LocalDateTime startTime`, `LocalDateTime endTime`) trước khi đưa vào `AuctionService` và `ItemFactory`.

---

#### Câu 20: Hệ thống `ServerApp` và `ClientApp` dọn dẹp tài nguyên khi tắt ứng dụng như thế nào?
- **Trả lời chi tiết:**
  - **Phía Server (`ServerApp` & `AuctionServer`):**
    - `ServerApp` đăng ký `Runtime.getRuntime().addShutdownHook(...)` gọi `scheduler.stop()` và `server.stop()` (ngoài ra `try ... finally` trong `main` cũng gọi `scheduler.stop()`).
    - `AuctionServer.stop()` đặt `running = false`, đóng `ServerSocket` để thoát khỏi lời gọi blocking `serverSocket.accept()`, sau đó gọi `shutdownPool()` thực hiện `clientPool.shutdown()`, chờ tối đa 2 giây bằng `awaitTermination(2, TimeUnit.SECONDS)` rồi mới `shutdownNow()`.
  - **Phía Client (`ClientApp`, `AuctionClient`, `BiddingRoomController`):**
    - `ClientApp.start()` gắn `primaryStage.setOnCloseRequest(event -> AuctionClient.getInstance().disconnect())` để đóng socket ngay khi người dùng bấm nút `X` trên cửa sổ, không để sót kết nối ma trên Server.
    - Khi đăng xuất (`AuctionClient.logout()`), Client đặt `manualDisconnect = true`, gửi `LOGOUT`, gọi `clearSessionState()` xóa sạch `currentUserId`, `currentUsername`, `currentRole`, `initialBalance`, `pushListeners`, `disconnectListeners`, `responseQueue`, rồi mới gọi `disconnect()`. Trong `disconnect()`, Client đóng `socket` **trước** để ngắt lời gọi `in.readLine()` đang block ở luồng nền, rồi mới đóng `out` và `in`.
    - Khi rời phòng đấu giá (`BiddingRoomController.leaveRoom()`), Controller dừng `Timeline countdownTimeline`, dừng `priceFlashTransition`, hủy đăng ký `pushListener`/`disconnectListener` và gửi `UNSUBSCRIBE_AUCTION` để tránh rò rỉ bộ nhớ và timer chạy ngầm.

---

#### Câu 21 (Câu hỏi mở rộng kiến trúc): Nếu hệ thống cần phục vụ 5.000 Client kết nối đồng thời cùng lúc, mô hình `ThreadPoolExecutor` (`MAX_POOL_SIZE = 100`) hiện tại có nhược điểm gì và em đề xuất hướng nâng cấp nào?
- **Trả lời chi tiết:**
  - **Điểm nghẽn hiện tại:** `AuctionServer` đang dùng mô hình **1 kết nối TCP = 1 OS Thread (blocking I/O)** với `BufferedReader.readLine()`. Nếu nâng `MAX_POOL_SIZE` lên 5.000 thread truyền thống, chỉ riêng bộ nhớ stack (~1MB/thread) đã ngốn vài GB RAM và CPU tốn chi phí *context switching* rất lớn dù phần lớn các Client chỉ ngồi xem không gửi lệnh gì.
  - **2 hướng nâng cấp kiến trúc trên Java 21:**
    1. **Dùng Virtual Threads của Java 21 (`Executors.newVirtualThreadPerTaskExecutor()`):** Dự án đang dùng **Java 21**, nên có thể giữ nguyên code đọc/ghi blocking đơn giản trong `ClientHandler` nhưng chạy mỗi `ClientHandler` trên một *Virtual Thread* nhẹ nhàng (tốn vài KB thay vì 1MB OS thread), có thể phục vụ hàng chục nghìn kết nối đồng thời.
    2. **Dùng Non-blocking I/O / Event-driven (Java NIO `Selector` hoặc framework `Netty`):** Chỉ cần một vài luồng Event Loop xử lý hàng nghìn Socket cùng lúc dựa trên sự kiện sẵn sàng đọc/ghi, hoặc tách dịch vụ thông báo đẩy sang WebSocket / Message Broker nếu mở rộng thành nhiều node Server (scale-out).

---

## 4. Checklist tự kiểm tra trước khi sang Phần 2 (Thứ 4)

Hãy tự che phần gợi ý trả lời và nói thành tiếng các ý sau:
- [ ] Kể trôi chảy luồng `PLACE_BID` từ `BiddingRoomController` → `AuctionClient` → `ClientHandler` → `AuctionService` → `Auction` → `DAO` → `ServerAuctionObserver` → `ClientManager` → `Platform.runLater`.
- [ ] Giải thích được tại sao `auction-client` phụ thuộc `auction-server`, vì sao Client không nối thẳng MySQL, và vì sao tách `*Helper` khỏi `*Controller`.
- [ ] Lấy được ví dụ code cụ thể cho đủ 4 tính chất OOP (kể cả Runtime & Compile-time Polymorphism) và giải thích vì sao `Item`/`User` dùng `abstract class`.
- [ ] So sánh được 2 kiểu Singleton trong repo (`synchronized` method vs Double-Checked Locking với `volatile`) và giải thích vì sao test phải dùng Reflection reset `AuctionManager`.
- [ ] Giải thích được vì sao `Auction.placeBid` phải `lock.unlock()` **trước** khi gọi `notifyNewBid(...)`, vì sao `getBidHistory()` phải defensive copy, và vì sao getter trong `Auction` cũng cần `lock.lock()`.
- [ ] Giải thích được cách `ClientHandler` chuyển đổi sang `Map` DTO thay vì serialize thẳng `Auction`/`User`, và cách kiểm tra quyền nhiều lớp (UI → `ClientHandler` → `Service`).
- [ ] Giải thích được cách `AuctionClient.listenLoop()` tách `responseQueue` khỏi `pushListeners`, vì sao dùng `SUBSCRIBE_AUCTION`/`UNSUBSCRIBE_AUCTION`, vì sao `AuctionServer` dùng `SynchronousQueue`, và hướng nâng cấp lên Virtual Threads (Java 21) / NIO nếu lên 5.000 Client.
