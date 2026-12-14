# Bộ Câu Hỏi Vấn Đáp Theo Barem Điểm Chấm Bài

> **Mục tiêu tài liệu:** Hệ thống hóa bộ câu hỏi ôn tập vấn đáp bám sát từng mục trong bảng chấm điểm của môn học. Mỗi câu hỏi đều gắn trực tiếp với lớp, phương thức và thiết kế thực tế trong dự án **Online Auction System (Nhóm 1)**.
>
> **Cấu trúc theo Barem điểm (phần hiển thị 9.5 điểm):**
> - **Tiêu chí 1:** Thiết kế lớp và cây kế thừa (**2.5 điểm**) — *Đã hoàn thiện bên dưới*
> - **Tiêu chí 2:** Chức năng chính (**3.0 điểm**) — *Sẽ bổ sung tiếp*
> - **Tiêu chí 3:** Kỹ thuật quan trọng & concurrency (**1.5 điểm**) — *Sẽ bổ sung tiếp*
> - **Tiêu chí 4:** Tích hợp, kiến trúc & chất lượng mã (**2.5 điểm**) — *Sẽ bổ sung tiếp*

---

## Tiêu chí 1: Thiết kế lớp và cây kế thừa (2.5 điểm)

### Sơ đồ tổng quan cây kế thừa và quan hệ lớp miền nghiệp vụ

```text
Entity (abstract: id, createdAt)
 ├── User (abstract: username, passwordHash, salt, email, role, displayProfile())
 │    ├── Bidder (balance, getBalance(), setBalance(), displayProfile())
 │    ├── Seller (displayProfile())
 │    └── Admin  (displayProfile())
 ├── Item (abstract: title, description, startingPrice, type, getSpecificDetails())
 │    ├── Electronics (brand, warrantyMonths)
 │    ├── Art         (artist, creationYear)
 │    └── Vehicle     (model, mileage)
 ├── Auction (item, seller, bidIncrement, startTime, endTime, status, currentHighestBid, currentWinner, bidHistory, lock, observers)
 └── Bid (bidder, auctionId, amount, isValid())

Enum & Policy & Manager:
 ├── Role (BIDDER, SELLER, ADMIN)
 ├── ItemType (ELECTRONICS, ART, VEHICLE)
 ├── AuctionStatus (OPEN, RUNNING, FINISHED, PAID, CANCELED)
 ├── AntiSnipingPolicy (thresholdSeconds, extensionSeconds, maxExtensions)
 └── AuctionManager (Singleton quản lý Map<String, Auction>)
```

---

### Mục 1.1: Xác định và triển khai các lớp chính (0.5 điểm — Bắt buộc)

> *Tiêu chí barem: Xác định và triển khai các lớp chính (`User`, `Bidder`/`Seller`/`Admin`, `Item`, `Auction`, `BidTransaction`,...)*

#### Câu 1: Hệ thống của nhóm gồm những lớp thực thể chính nào, vai trò và mối quan hệ giữa chúng ra sao?
- **Trả lời chi tiết:**
  - Nhóm đặt toàn bộ lớp miền nghiệp vụ trong `auction-server/src/main/java/com/auction/server/domain/model/`, kế thừa từ lớp gốc trừu tượng `Entity` (cung cấp `id` dạng UUID và `createdAt`):
    1. **Nhóm người dùng (`domain.model.user`):**
       - `User` (`abstract`): lưu thông tin chung (`username`, `passwordHash`, `salt`, `email`, `Role`) và hợp đồng trừu tượng `displayProfile()`.
       - `Bidder`: đại diện người mua, bổ sung ví tiền `balance` (cùng `getBalance()`, `setBalance()` chặn số dư âm) và ghi đè `displayProfile()`.
       - `Seller`: đại diện người bán (`Role.SELLER`, dùng để phân biệt quyền tạo/sửa/xóa/hủy phiên trong `AuctionService`) và ghi đè `displayProfile()`.
       - `Admin`: đại diện quản trị viên (`Role.ADMIN`, dùng để phân quyền giám sát/hủy phiên và xem danh sách người dùng) và ghi đè `displayProfile()`.
    2. **Nhóm sản phẩm (`domain.model.item`):**
       - `Item` (`abstract`): chứa `title`, `description`, `startingPrice`, `ItemType` và phương thức trừu tượng `getSpecificDetails()`.
       - 3 lớp con chuyên biệt: `Electronics` (`brand`, `warrantyMonths`), `Art` (`artist`, `creationYear`), `Vehicle` (`model`, `mileage`).
    3. **Nhóm đấu giá (`domain.model.auction`):**
       - `Auction`: thực thể trung tâm kết nối `Item`, `Seller`, `Bidder` (`currentWinner`), lưu `bidIncrement`, `startTime`, `endTime`, `AuctionStatus`, `currentHighestBid`, danh sách `bidHistory`, khóa `ReentrantLock(true)` và danh sách `AuctionObserver`.
       - `Bid` *(tương ứng với `BidTransaction` trong đề bài)*: thực thể bất biến đại diện cho một lượt đặt giá hợp lệ, lưu `bidder`, `auctionId`, `amount`, thừa kế `id` và `createdAt` từ `Entity`, cùng hàm `isValid(currentHighestBid, bidIncrement)`.
       - `AuctionManager`: quản lý tập trung các `Auction` đang giữ trong bộ nhớ (`ConcurrentHashMap<String, Auction>`).
       - `AntiSnipingPolicy`: đóng gói cấu hình và quy tắc gia hạn khi có lượt đặt giá sát giờ kết thúc.
- **Tóm tắt nói miệng (30 giây):**
  > *"Hệ thống chia thực thể lõi thành 3 nhánh kế thừa chung từ `Entity` (`id`, `createdAt`): nhánh `User` gồm `Bidder`, `Seller`, `Admin`; nhánh `Item` gồm `Electronics`, `Art`, `Vehicle`; và nhánh đấu giá gồm `Auction` (quản lý vòng đời phiên, khóa đồng thời, observer) cùng `Bid` (lưu từng giao dịch đặt giá, tương ứng `BidTransaction`), được điều phối tập trung qua `AuctionManager`."*
- **Giảng viên hỏi xoáy thêm:**
  - *Hỏi: Barem ghi `BidTransaction`, sao trong code nhóm lại đặt tên là `Bid`?*
    - **Đáp:** Trong thiết kế miền của nhóm, lớp `Bid` (kế thừa `Entity` nên có sẵn mã giao dịch `id` UUID và thời điểm `createdAt`) chính là bản ghi giao dịch đặt giá: giữ tham chiếu `Bidder`, `auctionId`, `amount`, hàm kiểm tra hợp lệ `isValid(...)`, và được ánh xạ trực tiếp xuống bảng `bids` trong MySQL qua `BidRecord` và `AuctionDAOMySQLImpl.recordBid(Bid)`.

---

#### Câu 2: Tại sao `Entity` phải giữ `id` và `createdAt` dạng `private final`, đồng thời cung cấp tới 2 constructor?
- **Trả lời chi tiết:**
  - Trong `Entity.java`:
    - `id` và `createdAt` được khai báo `private final` vì định danh và thời điểm khởi tạo của một bản ghi (người dùng, sản phẩm, phiên đấu giá, lượt bid) là **bất biến suốt vòng đời** — không bao giờ được đổi ID sau khi tạo.
    - **Constructor 1 (`Entity()`):** Dùng khi **tạo thực thể mới hoàn toàn** trong nghiệp vụ — tự sinh `UUID.randomUUID().toString()` và `LocalDateTime.now()`.
    - **Constructor 2 (`Entity(String id, LocalDateTime createdAt)`):** Dùng khi **nạp/khôi phục thực thể từ MySQL** (trong `UserDAOMySQLImpl`, `ItemDAOMySQLImpl`, `AuctionService.hydrateAuction(...)`) để giữ nguyên `id` và `createdAt` đã lưu trong CSDL (nếu `id` hoặc `createdAt` truyền vào bị null/rỗng thì mới tự sinh dự phòng).
- **Tóm tắt nói miệng (30 giây):**
  > *"`id` và `createdAt` là `private final` để đảm bảo tính bất biến. `Entity` có 2 constructor để tách rõ hai ngữ cảnh: tạo mới trên RAM (tự sinh UUID và thời gian hiện tại) và dựng lại đối tượng từ dữ liệu đã lưu trong MySQL (giữ nguyên ID và timestamp cũ)."*

---

#### Câu 3: Trong `Bid.java`, tại sao lại gọi là "thực thể bất biến" và hàm `isValid` kiểm tra điều kiện gì?
- **Trả lời chi tiết:**
  - Trong `Bid.java`, toàn bộ các trường (`bidder`, `auctionId`, `amount` cùng `id`, `createdAt` từ `Entity`) đều là `final` và **không có bất kỳ hàm setter nào**. Một lượt đặt giá đã phát sinh trong lịch sử đấu giá thì không thể bị sửa số tiền hay đổi người đặt.
  - Constructor kiểm tra chặt đầu vào (`bidder != null`, `auctionId` không rỗng, `Double.isFinite(amount) && amount > 0`) để không tồn tại đối tượng `Bid` rác.
  - Hàm `isValid(double currentHighestBid, double bidIncrement)` kiểm tra `this.amount >= currentHighestBid + bidIncrement` cho các lượt đặt giá kế tiếp (còn lượt đầu tiên trong `Auction.placeBid` kiểm tra `amount >= item.getStartingPrice()`).
- **Giảng viên hỏi xoáy thêm:**
  - *Hỏi: Nếu `Bidder` bên trong `Bid` bị thay đổi `balance` sau này thì `Bid` có còn bất biến hoàn toàn không?*
    - **Đáp:** Giá trị giao dịch của `Bid` (`id`, `auctionId`, `amount`, `createdAt`, tham chiếu tới `Bidder`) là bất biến. Tuy nhiên `Bidder` là một thực thể có trạng thái ví thay đổi theo thời gian, nên trường `balance` của `Bidder` sẽ phản ánh số dư hiện tại của người dùng đó chứ không phải số dư tại thời điểm đặt giá; nếu cần lưu vết số dư trước/sau giao dịch thì có thể mở rộng thêm trường `balanceSnapshot` ở `Bid`.

---

#### Câu 4: Tại sao `Seller` và `Admin` trong Domain Model chỉ giữ trạng thái định danh và `displayProfile()`, còn các thao tác tạo/hủy phiên, đặt giá lại đặt ở `AuctionService` và `Auction`?
- **Trả lời chi tiết:**
  - Kiến trúc của nhóm tách rạch ròi giữa **Domain Entity** (lưu dữ liệu hợp lệ của thực thể, bất biến nghiệp vụ và phân loại vai trò) với **Service Layer** (`AuctionService`, `UserService`):
    1. **Một thao tác nghiệp vụ liên quan tới nhiều thực thể & hạ tầng:** Ví dụ khi đặt giá (`AuctionService.processBid`) hoặc hủy phiên (`AuctionService.cancelAuction`), hệ thống phải đồng thời nạp phiên từ CSDL (`getAuctionOrLoad`), lấy khóa `ReentrantLock` theo phiên và theo user, trừ/hoàn tiền ví `Bidder`, lưu xuống MySQL qua `AuctionDAO`/`UserDAO` và phát sóng realtime qua `AuctionObserver`.
    2. **Tránh phụ thuộc ngược từ Domain vào DAO/DB:** Nếu đưa các hàm `createAuction`, `cancelAuction`, `manageUser` trực tiếp vào `Seller`/`Admin`, hoặc chúng phải gọi DAO (làm Domain Model phụ thuộc tầng lưu trữ), hoặc chỉ đổi được dữ liệu trên RAM mà không đồng bộ DB/ví tiền.
  - Vì vậy, nhóm đặt hành vi điều phối ở `AuctionService`, đặt hành vi cốt lõi của phiên đấu giá ở `Auction` (`placeBid`, `determineWinner`, `extendEndTime`, `confirmPayment`), còn `Bidder`, `Seller`, `Admin` giữ phần thuộc tính đặc thù (`balance` ở `Bidder`), đa hình `displayProfile()` và phân loại kiểu an toàn khi kiểm tra quyền (`user instanceof Seller`, `user instanceof Bidder`, `Role.ADMIN`). Nhờ dọn gọn các phương thức dư không dùng ở runtime, cả 3 lớp con đều không còn code chết (đạt 100% line coverage trên JaCoCo).

---

### Mục 1.2: Áp dụng đúng các nguyên tắc OOP (1.0 điểm — Bắt buộc)

> *Tiêu chí barem: Áp dụng đúng các nguyên tắc OOP (`Encapsulation`, `Inheritance`, `Polymorphism`, `Abstraction`)*

#### Câu 5: Trình bày cách nhóm áp dụng 4 nguyên tắc OOP bằng các ví dụ cụ thể trong mã nguồn?
- **Trả lời chi tiết:**
  1. **Encapsulation (Đóng gói):**
     - Mọi thuộc tính trạng thái trong `Entity`, `User`, `Bidder`, `Seller`, `Item`, `Auction`, `Bid` đều để `private`.
     - Validate đầu vào ngay trong setter/constructor: `User.setUsername` chặn null/rỗng, `User.setEmail` kiểm tra chứa `@`, `Bidder.setBalance` chặn số dư âm, `Item.setStartingPrice` chặn giá `<= 0`, `Art.validateCreationYear` chặn năm `<= 0` hoặc lớn hơn năm hiện tại.
     - Bảo vệ tập hợp nội bộ khỏi bị sửa lén từ bên ngoài: `Auction.getBidHistory()` sao chép sang `new ArrayList<>(bidHistory)` rồi bọc `Collections.unmodifiableList(...)` bên trong `ReentrantLock`.
  2. **Inheritance (Kế thừa):**
     - Cây `User`: `Entity` → `User` → `Bidder`, `Seller`, `Admin` (tái sử dụng `id`, `createdAt`, `username`, `passwordHash`, `salt`, `email`, `role`).
     - Cây `Item`: `Entity` → `Item` → `Electronics`, `Art`, `Vehicle` (tái sử dụng `title`, `description`, `startingPrice`, `type`, các hàm `validateTitle`, `validateStartingPrice`).
     - Cây ngoại lệ: `RuntimeException` → `AuctionException` → `AuctionClosedException`, `AuthenticationException`, `InvalidBidException`.
  3. **Abstraction (Trừu tượng hóa):**
     - Dùng `abstract class` cho các thực thể khái niệm chưa hoàn chỉnh: `Entity`, `User` (khai báo `public abstract void displayProfile();`), `Item` (khai báo `public abstract String getSpecificDetails();`).
     - Dùng `interface` để định nghĩa hợp đồng hành vi tách khỏi cài đặt cụ thể: `AuctionObserver`, `UserDAO`, `ItemDAO`, `AuctionDAO`, `ConnectionProvider`.
  4. **Polymorphism (Đa hình):**
     - **Runtime Polymorphism (Overriding):**
       - `Electronics`, `Art`, `Vehicle` ghi đè `getSpecificDetails()`. Trong `ClientHandler.toItemMap(Item item)`, server chỉ gọi `item.getSpecificDetails()` trên kiểu cha `Item`, JVM tự chọn đúng cài đặt của lớp con tương ứng.
       - `Bidder`, `Seller`, `Admin` ghi đè `displayProfile()`.
       - `UserDAOMySQLImpl` trả về `Optional<User>` nhưng thực thể bên trong được khởi tạo thành `Bidder`, `Seller` hoặc `Admin` tùy cột `role`; khi cần xử lý riêng ví tiền mới dùng pattern matching `if (user instanceof Bidder bidder)`.
       - `ConnectionProvider` có 2 cài đặt: `DatabaseConnection` (MySQL khi chạy thật) và `TestDatabase` (H2 in-memory khi chạy test).
     - **Compile-time Polymorphism (Overloading):**
       - Nạp chồng 2 constructor ở `Entity`, `User`, `Bidder`, `Seller`, `Admin`, `Item`, `Electronics`, `Art`, `Vehicle`, `Auction`, `Bid` (tạo mới vs khôi phục từ DB).
       - `SceneManager.switchScene(String)` và `SceneManager.switchScene(String, String)`.
       - `ClientHandler` có 3 constructor nạp chồng phục vụ test đơn vị và chạy server đầy đủ.
- **Tóm tắt nói miệng (45 giây):**
  > *"Nhóm áp dụng đầy đủ 4 nguyên lý OOP: Đóng gói bằng field `private`, validate trong constructor/setter và `unmodifiableList` cho `bidHistory`; Kế thừa theo 3 cây `Entity -> User -> Bidder/Seller/Admin`, `Entity -> Item -> Electronics/Art/Vehicle` và cây `AuctionException`; Trừu tượng bằng `abstract class` (`Entity`, `User`, `Item`) và `interface` (`AuctionObserver`, `*DAO`, `ConnectionProvider`); Đa hình cả lúc biên dịch (nạp chồng constructor tạo mới vs nạp từ DB) lẫn lúc chạy (override `getSpecificDetails()`, `displayProfile()`, và thay thế MySQL/H2 qua `ConnectionProvider`)."*

---

#### Câu 6: Khi nào nên dùng `abstract class` (`User`, `Item`, `Entity`) và khi nào nên dùng `interface` (`AuctionObserver`, `*DAO`, `ConnectionProvider`)?
- **Trả lời chi tiết:**
  - Dùng **`abstract class`** cho `Entity`, `User`, `Item` vì:
    1. Cần chia sẻ **trạng thái instance chung** (`id`, `createdAt`, `username`, `passwordHash`, `title`, `startingPrice`) — `interface` không giữ được instance field.
    2. Cần **constructor** để khởi tạo và chạy các hàm `validate...()` bắt buộc ngay lúc tạo đối tượng.
    3. Thể hiện quan hệ phân loại bản chất **"IS-A"** (`Electronics` là một `Item`, `Bidder` là một `User`).
  - Dùng **`interface`** cho `AuctionObserver`, `UserDAO`, `ItemDAO`, `AuctionDAO`, `ConnectionProvider` vì:
    1. Chỉ mô tả **hợp đồng hành vi / năng lực ("CAN-DO")** mà nhiều lớp không cùng cây kế thừa có thể triển khai (ví dụ `ServerAuctionObserver` vừa triển khai `AuctionObserver` mà không cần kế thừa thực thể miền nào).
    2. Phục vụ **Dependency Inversion**: `AuctionService` chỉ biết interface `AuctionDAO` và `AuctionObserver`, giúp dễ thay thế DAO giả/H2 hoặc Observer giả trong Unit Test.

---

#### Câu 7: Tại sao `User` không phải là một lớp cụ thể với trường `role` là đủ, mà phải tách thành 3 lớp con `Bidder`, `Seller`, `Admin`?
- **Trả lời chi tiết:**
  - Mỗi vai trò có **trạng thái và cách biểu diễn hồ sơ khác nhau**:
    - Chỉ `Bidder` có ví tiền (`balance`, kèm ràng buộc `balance >= 0` trong `setBalance`). Nếu để `balance` trên `User`, tài khoản `Admin` hay `Seller` sẽ mang trường số dư dư thừa không hợp lý về mặt miền nghiệp vụ.
    - Mỗi lớp con ghi đè `displayProfile()` theo định dạng riêng (`[BIDDER]` kèm `Balance`, `[SELLER]`, `[ADMIN]`).
  - Ngoài ra, tách thành 3 lớp con giúp trình biên dịch và tầng `AuctionService` kiểm tra kiểu an toàn (`if (user instanceof Seller seller)`, `if (user instanceof Bidder bidder)`) khi tạo phiên hoặc đặt giá, và `UserDAOMySQLImpl` ánh xạ trực tiếp bản ghi DB thành đúng thực thể vai trò tương ứng.
- **Giảng viên hỏi xoáy thêm:**
  - *Hỏi: Nếu một tài khoản vừa muốn mua vừa muốn bán (như eBay/Shopee) thì cây kế thừa hiện tại gặp hạn chế gì?*
    - **Đáp:** Trong phạm vi đồ án quy định 1 user mang 1 `Role` cố định (`BIDDER`, `SELLER` hoặc `ADMIN`), mô hình kế thừa đơn rất gọn và rõ OOP. Nếu mở rộng cho phép 1 tài khoản vừa mua vừa bán, kế thừa cứng `Bidder`/`Seller extends User` sẽ khó gộp 2 vai trò; khi đó nên chuyển sang **Composition over Inheritance** (một `User` sở hữu `Set<Role>` và gắn thêm module `Wallet` cho tính năng mua + `SellerProfile` cho tính năng bán).

---

#### Câu 8: Trong `Auction` và `User`, có chỗ nào vi phạm tính đóng gói không? Nhóm xử lý dữ liệu nhạy cảm hoặc dữ liệu lồng nhau thế nào?
- **Trả lời chi tiết:**
  - **Bảo vệ danh sách:** `Auction.getBidHistory()` không trả tham chiếu trực tiếp tới `bidHistory`, mà khóa `lock.lock()` rồi copy thành `Collections.unmodifiableList(new ArrayList<>(bidHistory))`. Nhờ vậy bên ngoài không thể `.add()` hay `.clear()` phá hỏng dữ liệu, đồng thời tránh `ConcurrentModificationException` khi duyệt danh sách lúc luồng khác đang ghi.
  - **Bảo vệ dữ liệu nhạy cảm (`passwordHash`, `salt`):** Dù `User` có `getPasswordHash()` và `getSalt()` phục vụ `UserService` và `UserDAOMySQLImpl`, khi trả dữ liệu qua mạng ở `ClientHandler.toUserMap(User)` nhóm **tuyệt đối không đưa `passwordHash` và `salt` vào JSON**, chỉ gửi `id`, `username`, `email`, `role`, `balance`.
  - **Điểm có thể siết chặt thêm (trả lời ghi điểm nếu được hỏi):** `User` hiện vẫn có `public void setRole(Role)` và `public void setPasswordHash(String)` (do `UserService.register` cần ghi đè `passwordHash` từ mật khẩu thô sang mã băm và gán `salt`). Để chặt chẽ hơn nữa, có thể chuyển `UserService` dùng một hàm chuyên biệt như `applyHashedPassword(String salt, String hash)` hoặc truyền mật khẩu đã băm ngay từ đầu để tránh trường `passwordHash` tạm thời giữ mật khẩu thô lúc đăng ký.

---

### Mục 1.3: Áp dụng Design Pattern phù hợp (1.0 điểm — Bắt buộc)

> *Tiêu chí barem: Áp dụng design pattern phù hợp*

#### Câu 9: Nhóm đã áp dụng những Design Pattern nào? Mỗi pattern giải quyết vấn đề gì trong bài toán đấu giá?
- **Trả lời chi tiết:**
  Nhóm áp dụng **4 Design Pattern chính** đúng trọng tâm bài toán (kèm mẫu MVC ở tầng ứng dụng và Strategy/Policy object `AntiSnipingPolicy`):
  1. **Singleton Pattern:**
     - Áp dụng ở `AuctionManager`, `DatabaseConnection`, `ClientManager`, `AuctionClient`, `SceneManager`.
     - **Vấn đề giải quyết:** Đảm bảo toàn bộ hệ thống chỉ có **1 nguồn quản lý phiên trên RAM** (`AuctionManager`), **1 trình quản lý kết nối/phòng socket** (`ClientManager`), **1 cấu hình DB** (`DatabaseConnection`), và phía Client chỉ giữ **1 kết nối Socket + 1 Stage** (`AuctionClient`, `SceneManager`).
  2. **Simple Factory Pattern (`ItemFactory`):**
     - Áp dụng ở `ItemFactory.createItem(ItemType type, Map<String, Object> params)`.
     - **Vấn đề giải quyết:** Tách logic kiểm tra tham số đặc thù và khởi tạo `Electronics`, `Art`, `Vehicle` khỏi `AuctionService`. Khi Client gửi JSON `CREATE_AUCTION`, `AuctionService` không cần `new` trực tiếp từng lớp con.
  3. **Observer Pattern (`AuctionObserver` & `ServerAuctionObserver`):**
     - Subject là `Auction` (quản lý danh sách `CopyOnWriteArrayList<AuctionObserver>`), Observer interface là `AuctionObserver` (`onNewBidPlaced`, `onAuctionStatusChanged`), Concrete Observer là `ServerAuctionObserver`.
     - **Vấn đề giải quyết:** Tách nghiệp vụ đấu giá khỏi Socket. `Auction` không biết gì về `Socket` hay `ClientManager`, nhưng hễ có bid mới hoặc đổi trạng thái là `ServerAuctionObserver` tự động broadcast tới mọi Client trong phòng.
  4. **DAO Pattern (`UserDAO`, `ItemDAO`, `AuctionDAO`):**
     - Tách biệt interface hợp đồng dữ liệu khỏi cài đặt JDBC MySQL (`UserDAOMySQLImpl`, `ItemDAOMySQLImpl`, `AuctionDAOMySQLImpl`).
     - **Vấn đề giải quyết:** Tầng `Service` không chứa bất kỳ câu lệnh SQL nào; khi chạy Unit Test có thể thay bằng `InMemoryUserDAO` hoặc H2 in-memory thông qua `ConnectionProvider` mà không cần sửa code nghiệp vụ.
- **Tóm tắt nói miệng (30 giây):**
  > *"Nhóm dùng 4 pattern chính: Singleton (`AuctionManager`, `ClientManager`, `DatabaseConnection`, `AuctionClient`, `SceneManager`) để thống nhất trạng thái dùng chung; Factory (`ItemFactory`) để tách việc khởi tạo 3 loại sản phẩm khỏi `AuctionService`; Observer (`AuctionObserver` -> `ServerAuctionObserver`) để tách nghiệp vụ đấu giá khỏi broadcast Socket realtime; và DAO (`*DAO` + `*DAOMySQLImpl`) để tách nghiệp vụ khỏi JDBC/MySQL."*

---

#### Câu 10: Phân tích ưu, nhược điểm của các cách cài đặt Singleton trong dự án (`synchronized` method vs Double-Checked Locking)?
- **Trả lời chi tiết:**
  - **Cách 1 — `synchronized` trên method (`AuctionManager.getInstance()`, `DatabaseConnection.getInstance()`, `AuctionClient.getInstance()`):**
    - Ưu điểm: Đơn giản, an toàn đa luồng tuyệt đối, không sợ lỗi khởi tạo dở dang.
    - Nhược điểm: Mọi lời gọi `getInstance()` về sau đều phải lấy monitor lock dù `instance` đã được tạo rồi.
  - **Cách 2 — Double-Checked Locking (`ClientManager.getInstance()`, `SceneManager.getInstance()`):**
    - Khai báo `private static volatile ClientManager instance;`, kiểm tra `if (instance == null)` bên ngoài, rồi mới `synchronized (ClientManager.class)` và kiểm tra `if (instance == null)` lần 2 bên trong.
    - Ưu điểm: Sau lần khởi tạo đầu tiên, các luồng gọi `getInstance()` không phải chờ khóa nữa (rất hợp cho `ClientManager` được gọi liên tục khi broadcast/register).
- **Giảng viên hỏi xoáy thêm:**
  - *Hỏi 1: Nếu bỏ từ khóa `volatile` ở `ClientManager.instance` thì có lỗi gì?*
    - **Đáp:** Lệnh `instance = new ClientManager();` không nguyên tử mà gồm 3 bước: cấp phát bộ nhớ → gọi constructor → gán tham chiếu vào `instance`. Không có `volatile`, JVM/CPU có thể đảo thứ tự (*instruction reordering*), gán tham chiếu trước khi khởi tạo xong đối tượng, làm luồng khác đọc thấy `instance != null` và dùng phải đối tượng chưa khởi tạo xong (`auctionRooms` hoặc `activeClients` chưa sẵn sàng). `volatile` tạo quan hệ *happens-before*, chặn việc đảo thứ tự đó.
  - *Hỏi 2: Singleton gây khó khăn gì khi viết JUnit Test và nhóm giải quyết ra sao?*
    - **Đáp:** Singleton tạo trạng thái toàn cục giữ lại giữa các test case. Ví dụ test trước tạo `Auction` trong `AuctionManager` thì test sau có thể đọc nhầm. Nhóm khắc phục theo 2 hướng:
      1. Với `DatabaseConnection`: không gọi cứng `getInstance()` trong `Service`/`DAO`, mà truyền interface `ConnectionProvider` qua constructor để test truyền `TestDatabase.inMemory()` (H2 độc lập cho mỗi test).
      2. Với `AuctionManager`: trong các test như `FullSystemE2ETest`, `MultiClientBiddingConcurrencyTest`, `AntiSnipingTest`, `AuctionServiceTest`, nhóm dùng Java Reflection đặt lại `instance = null` trong `@BeforeEach` (và `@AfterEach` ở các test tích hợp Socket).

---

#### Câu 11: Giải thích cách triển khai `ItemFactory` và so sánh với chuẩn GoF (Simple Factory vs Factory Method vs Abstract Factory)?
- **Trả lời chi tiết:**
  - Về mặt phân loại chính xác: `ItemFactory` với constructor `private` và phương thức tĩnh `public static Item createItem(ItemType type, Map<String, Object> params)` thực chất là **Simple Factory (Static Factory)** — biến thể phổ biến nhất của nhóm Factory trong thực tế Java.
  - Bên trong `createItem(...)`:
    1. Kiểm tra `type != null`, `params != null`, gọi `validateCommonParams(params)` kiểm tra `title` và `startingPrice`.
    2. Dùng `switch (type)` để kiểm tra các tham số đặc thù từng loại và trả về thể hiện cụ thể dưới kiểu trừu tượng `Item` (`Electronics`, `Art`, `Vehicle`).
  - **Vì sao chọn Simple Factory thay vì Abstract Factory?**
    - Hiện hệ thống chỉ tạo một họ sản phẩm duy nhất (`Item` gồm 3 biến thể), không có nhiều họ sản phẩm đi cặp với nhau (như bộ UI Windows/Mac). Dùng `ItemFactory.createItem(...)` vừa gọn, vừa đủ che giấu chi tiết khởi tạo khỏi `AuctionService`.
- **Giảng viên hỏi xoáy thêm:**
  - *Hỏi: Khi thêm loại sản phẩm mới (ví dụ `BOOK`), code phải sửa ở đâu? Có vi phạm Open/Closed Principle (OCP) không?*
    - **Đáp:** Sẽ cần thêm `BOOK` vào `enum ItemType`, tạo lớp `Book extends Item`, thêm `case BOOK:` trong `ItemFactory`, bổ sung nhánh ánh xạ ở `AuctionService.buildUpdatedItem(...)` và `ClientHandler.toItemMap(...)` (cùng cột/mapping ở `ItemDAOMySQLImpl` & giao diện tạo/sửa sản phẩm). Tuy nhiên toàn bộ `Auction` và `AuctionManager` không phải sửa bất kỳ dòng nào vì chỉ làm việc qua `Item`. Nếu muốn `ItemFactory` tuân thủ OCP chặt hơn khi số loại sản phẩm tăng nhiều, có thể thay `switch` bằng `Map<ItemType, Function<Map<String, Object>, Item>>` để đăng ký creator mới mà không sửa thân hàm `createItem`.

---

#### Câu 12: Observer Pattern trong `Auction` hoạt động như thế nào? Tại sao `Auction` dùng `CopyOnWriteArrayList<AuctionObserver>` và phải nhả khóa trước khi `notify`?
- **Trả lời chi tiết:**
  - **Vai trò 3 thành phần:**
    - **Subject (`Auction`):** giữ `private final List<AuctionObserver> observers = new CopyOnWriteArrayList<>();`, cung cấp `attachObserver`, `detachObserver`, `notifyNewBid`, `notifyStatusChanged`.
    - **Observer (`AuctionObserver`):** interface khai báo `onNewBidPlaced(Auction, Bid)` và `onAuctionStatusChanged(Auction, AuctionStatus)`.
    - **Concrete Observer (`ServerAuctionObserver`):** được gắn vào mỗi phiên khi `AuctionService` tạo mới (`createAuction`) hoặc nạp từ DB (`getAuctionOrLoad`, `registerIfAbsentFromRecord`), có nhiệm vụ chuyển sự kiện thành JSON push (`BID_UPDATE`, `AUCTION_STATUS_CHANGED`) rồi gọi `ClientManager.getInstance().broadcastToRoom(...)`.
  - **Hai điểm kỹ thuật quan trọng:**
    1. **Vì sao dùng `CopyOnWriteArrayList`?** Danh sách `observers` ít khi thêm/xóa nhưng được duyệt đọc ở mỗi lượt đặt giá hoặc đổi trạng thái; `CopyOnWriteArrayList` cho phép duyệt vòng lặp không cần khóa và không bao giờ ném `ConcurrentModificationException`.
    2. **Vì sao phải `lock.unlock()` trong `finally` rồi mới gọi `notifyNewBid(acceptedBid)`?** Vì `ServerAuctionObserver` thực hiện gửi dữ liệu qua Socket (Network I/O có thể chậm và đụng khóa `synchronized` trên `ClientHandler.sendMessage`). Nếu giữ `Auction.lock` trong lúc gửi mạng, các luồng đặt giá khác bị tắc theo, thậm chí có nguy cơ deadlock nếu observer gọi ngược lại một phương thức cần khóa khác.

---

#### Câu 13: Ngoài 4 pattern trên, dự án có dùng mẫu thiết kế nào khác cho nghiệp vụ không? (Gợi ý: `AntiSnipingPolicy`)
- **Trả lời chi tiết:**
  - Trong `AuctionService`, quy tắc gia hạn giây cuối được đóng gói thành đối tượng `AntiSnipingPolicy` truyền qua constructor `AuctionService(..., AntiSnipingPolicy antiSnipingPolicy)` thay vì viết cứng hằng số `30` giây / `60` giây vào `if/else` trong `processBid`.
  - Cách làm này mang tinh thần **Strategy / Policy Object**:
    - Dùng `AntiSnipingPolicy.defaultPolicy()` (trong 30 giây cuối gia hạn thêm 60 giây) khi chạy `ServerApp`.
    - Dùng `AntiSnipingPolicy.disabled()` hoặc `new AntiSnipingPolicy(thresholdSeconds, extensionSeconds, maxExtensions)` (cũng có factory tĩnh `AntiSnipingPolicy.of(...)`) khi kiểm thử các kịch bản khác nhau trong `AntiSnipingTest` mà không cần sửa code của `AuctionService`.

---

### Checklist tự kiểm tra Tiêu chí 1

- [ ] Kể tên đủ các lớp chính thuộc 3 nhánh kế thừa từ `Entity` (`User`, `Item`, `Auction`, `Bid`) và giải thích vì sao `Bid` tương ứng `BidTransaction`.
- [ ] Giải thích được lý do `Entity`/`User`/`Item`/`Auction`/`Bid` đều có 2 constructor (tạo mới vs khôi phục từ CSDL).
- [ ] Lấy được ví dụ code cụ thể cho đủ 4 tính chất OOP (Encapsulation, Inheritance, Abstraction, Polymorphism — cả Override và Overload).
- [ ] Giải thích được vì sao chọn `abstract class` cho `User`/`Item`, chọn `interface` cho `AuctionObserver`/`*DAO`/`ConnectionProvider`, và hướng mở rộng nếu 1 user vừa mua vừa bán.
- [ ] Trình bày được 4 Design Pattern (`Singleton`, `Factory`, `Observer`, `DAO`), phân biệt 2 cách viết `Singleton` trong repo (`synchronized` vs Double-Checked Locking với `volatile`) và giải thích vì sao `Auction` phải `unlock()` trước khi `notifyNewBid()`.

---

## Tiêu chí 2: Chức năng chính (3.0 điểm) *(Đang chờ bổ sung)*
- Mục 2.1: Quản lý người dùng, sản phẩm (1.0 điểm)
- Mục 2.2: Chức năng đấu giá (1.0 điểm)
- Mục 2.3: Xử lý lỗi & ngoại lệ (1.0 điểm)

## Tiêu chí 3: Kỹ thuật quan trọng & concurrency (1.5 điểm) *(Đang chờ bổ sung)*
- Mục 3.1: Xử lý đấu giá đồng thời an toàn — tránh lost update, rollback, race condition (1.0 điểm)
- Mục 3.2: Realtime update Observer/Socket — thông báo bid mới cho tất cả client (0.5 điểm)

## Tiêu chí 4: Tích hợp, kiến trúc & chất lượng mã (2.5 điểm) *(Đang chờ bổ sung)*
- Mục 4.1: Thiết kế kiến trúc Client–Server rõ ràng (0.5 điểm)
- Mục 4.2: Áp dụng MVC — JavaFX + FXML cho client, Controller-Model-DAO cho server (0.5 điểm)
- Mục 4.3: Sử dụng Maven/Gradle, coding convention tốt, mã nguồn sạch (0.5 điểm)
- Mục 4.4: Unit Test (JUnit) cho logic quan trọng (0.5 điểm)
- Mục 4.5: Thiết lập CI/CD cơ bản — GitHub Actions + test tự động (0.5 điểm)
