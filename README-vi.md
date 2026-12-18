# The System Design Primer — Bản học & Việt hóa từng phần (Tiếng Việt)

> **Quy ước Việt hóa (Hybrid):**
> - **Học tới đâu dịch tới đó:** Không dịch toàn bộ repo một lúc để tránh quá tải. Nội dung được cập nhật cuốn chiếu theo từng giai đoạn học.
> - **Giữ nguyên thuật ngữ gốc tiếng Anh:** Các khái niệm cốt lõi (*Performance, Scalability, Latency, Throughput, Availability, Consistency, Partition Tolerance, CAP Theorem, CP, AP, Eventual Consistency, Atomic Reads/Writes, Timeout, Trade-off, Load Balancer, CDN, DNS, Sharding, Replication, Caching, Message Queue, Microservices, Monolith, ADR...*) được giữ nguyên tiếng Anh để đồng bộ với tài liệu quốc tế và phỏng vấn thực tế.
> - **Chỉ dịch phần giải thích, ví dụ và bảng so sánh sang tiếng Việt.**
>
> **Tài liệu tham chiếu:**
> - Bản gốc tiếng Anh: [README.md](./README.md)
> - Bản đồ kỹ năng Solutions Architect: [roadmap.sh/software-architect](https://roadmap.sh/software-architect)

---

## Tiến độ học & Việt hóa (Study Progress)

### Giai đoạn 1 (Tuần 1) — Nền tảng & Tư duy Trade-offs
- [x] [Performance vs. Scalability](#performance-vs-scalability)
- [x] [Latency vs. Throughput](#latency-vs-throughput)
- [x] [Availability vs. Consistency (CAP Theorem)](#availability-vs-consistency)

### Giai đoạn 2 (Tuần 2–4) — 6 mảnh ghép cốt lõi *(Sẽ dịch khi học tới)*
- [ ] DNS & CDN
- [ ] Load Balancer & Reverse Proxy
- [ ] Databases (RDBMS vs. NoSQL, Replication, Sharding)
- [ ] Caching
- [ ] Asynchronism (Message Queue, Task Queue, Backpressure)
- [ ] Communication (REST, gRPC, GraphQL, WebSockets)

### Giai đoạn 3 (Tuần 5–6) — Thực hành thiết kế hệ thống *(Sẽ dịch khi học tới)*
- [ ] Design Pastebin.com (or Bit.ly)
- [ ] Design Twitter Timeline & Search
- [ ] Design a Web Crawler

### Giai đoạn 4 (Tuần 7–8) — Mở rộng cho Solutions Architect *(Sẽ dịch khi học tới)*
- [ ] Consistency & Availability Patterns
- [ ] Architecture Styles, Security & ADR (theo `roadmap.sh/software-architect`)

---

## Performance vs. Scalability

Một dịch vụ được gọi là **scalable** nếu khi bổ sung thêm tài nguyên (*resources*), **performance** của nó tăng lên một cách tương xứng. Thông thường, tăng **performance** nghĩa là xử lý được nhiều đơn vị công việc (*units of work*) hơn, nhưng cũng có thể là xử lý được các đơn vị công việc có kích thước lớn hơn, chẳng hạn như khi *datasets* phình to.<sup><a href="http://www.allthingsdistributed.com/2006/03/a_word_on_scalability.html">1</a></sup>

Một cách nhìn khác về **performance** và **scalability**:

* Nếu bạn gặp vấn đề về **performance**, hệ thống của bạn chạy **chậm ngay cả với một người dùng duy nhất** (*single user*).
* Nếu bạn gặp vấn đề về **scalability**, hệ thống của bạn chạy **nhanh với một người dùng**, nhưng **chậm đi rõ rệt khi chịu tải nặng** (*under heavy load*).

### Bảng so sánh nhanh: Performance vs. Scalability

| Tiêu chí | Performance | Scalability |
| :--- | :--- | :--- |
| **Triệu chứng** | Chậm ngay cả khi chỉ có 1 user thao tác | 1 user chạy rất mượt, nhưng nhiều user cùng lúc thì nghẽn / timeout |
| **Nguyên nhân thường gặp** | Code thuật toán kém, thiếu index DB, N+1 query, chưa tối ưu bộ nhớ/CPU | Kiến trúc chưa tách tầng, DB đơn điểm nghẽn, không có Load Balancer hoặc Caching |
| **Hướng xử lý điển hình** | Tối ưu code, tối ưu SQL query & index, profiling | Scale up (tăng cấu hình) hoặc Scale out (thêm server), thêm Caching, Load Balancing, Sharding |

### Source(s) and further reading

* [A word on scalability](http://www.allthingsdistributed.com/2006/03/a_word_on_scalability.html)
* [Scalability, availability, stability, patterns](http://www.slideshare.net/jboner/scalability-availability-stability-patterns/)

---

## Latency vs. Throughput

* **Latency** là khoảng thời gian cần thiết để thực hiện một hành động hoặc tạo ra một kết quả.
* **Throughput** là số lượng hành động hoặc kết quả được xử lý trên một đơn vị thời gian (ví dụ: *requests/second*, *transactions/second*).

Nguyên tắc chung: Bạn nên hướng tới mục tiêu đạt **maximal throughput** (thông lượng tối đa) trong ngưỡng **acceptable latency** (độ trễ chấp nhận được).

### Bảng so sánh nhanh: Latency vs. Throughput

| Tiêu chí | Latency | Throughput |
| :--- | :--- | :--- |
| **Định nghĩa** | Thời gian xử lý xong 1 tác vụ (tốc độ phản hồi) | Tổng số tác vụ xử lý được trong 1 giây/phút (công suất) |
| **Đơn vị đo phổ biến** | `ms` (milliseconds), `s` (seconds) | `RPS` (requests/sec), `TPS` (transactions/sec), `MB/s` |
| **Ví dụ thực tế** | 1 API call trả kết quả sau `120 ms` → *Latency* = 120 ms | Hệ thống chịu được `5.000 API calls/giây` → *Throughput* = 5.000 RPS |
| **Trade-off thường gặp** | Gom batch xử lý giúp tăng *throughput* nhưng có thể làm tăng *latency* của từng item | Giảm *latency* quá mức bằng xử lý đồng bộ nặng có thể làm giảm *throughput* tổng thể |

### Source(s) and further reading

* [Understanding latency vs throughput](https://community.cadence.com/cadence_blogs_8/b/fv/posts/understanding-latency-vs-throughput)

---

## Availability vs. Consistency

### CAP Theorem

<p align="center">
  <img src="images/bgLMI2u.png">
  <br/>
  <i><a href="https://robertgreiner.com/cap-theorem-revisited">Source: CAP theorem revisited</a></i>
</p>

Trong một hệ thống phân tán (*distributed computer system*), bạn chỉ có thể đảm bảo tối đa **2 trong 3** tính chất sau:

* **Consistency** — Mọi thao tác đọc (*read*) đều nhận được dữ liệu mới nhất vừa ghi (*most recent write*) hoặc trả về lỗi.
* **Availability** — Mọi *request* đều nhận được phản hồi (*response*), nhưng không có sự đảm bảo rằng phản hồi đó chứa phiên bản dữ liệu mới nhất.
* **Partition Tolerance** — Hệ thống vẫn tiếp tục hoạt động bất chấp việc xảy ra chia cắt mạng (*arbitrary partitioning*) do lỗi kết nối giữa các *node*.

*Vì mạng máy tính không bao giờ đáng tin cậy 100%, bạn bắt buộc phải hỗ trợ **Partition Tolerance**. Do đó trên thực tế, bạn phải thực hiện sự đánh đổi (**software trade-off**) giữa **Consistency** và **Availability**.*

#### CP — Consistency and Partition Tolerance

Việc chờ phản hồi từ *node* đang bị chia cắt mạng có thể dẫn đến lỗi *timeout*. **CP** là lựa chọn phù hợp nếu nghiệp vụ của bạn yêu cầu các thao tác đọc và ghi mang tính nguyên tử (*atomic reads and writes*).

#### AP — Availability and Partition Tolerance

Phản hồi sẽ trả về phiên bản dữ liệu sẵn có nhất trên bất kỳ *node* nào đang truy cập được, dù đó có thể chưa phải phiên bản mới nhất. Các thao tác ghi (*writes*) có thể mất một khoảng thời gian để đồng bộ lan truyền (*propagate*) sau khi sự cố chia cắt mạng được khắc phục.

**AP** là lựa chọn phù hợp nếu nghiệp vụ cho phép [eventual consistency](./README.md#eventual-consistency) hoặc khi hệ thống cần tiếp tục hoạt động bình thường bất chấp lỗi từ bên ngoài.

### Bảng so sánh nhanh: CP vs. AP

| Tiêu chí | CP (Consistency + Partition Tolerance) | AP (Availability + Partition Tolerance) |
| :--- | :--- | :--- |
| **Ưu tiên khi đứt mạng** | Giữ dữ liệu chính xác tuyệt đối, thà báo lỗi/timeout còn hơn trả dữ liệu cũ | Luôn trả về kết quả cho user, chấp nhận dữ liệu có thể bị trễ/chưa đồng bộ |
| **Rủi ro đánh đổi** | Có thể bị gián đoạn dịch vụ (*downtime* / *timeout*) khi mất kết nối giữa các *node* | User có thể đọc thấy dữ liệu cũ (*stale data*) trong thời gian ngắn trước khi *eventual consistency* hoàn tất |
| **Ví dụ thực tế** | Hệ thống giao dịch ngân hàng, trừ tồn kho/đặt vé máy bay (không thể bán trùng) | Bảng tin mạng xã hội (*News Feed*), lượt like/view, giỏ hàng & danh mục sản phẩm |

### Source(s) and further reading

* [CAP theorem revisited](https://robertgreiner.com/cap-theorem-revisited/)
* [A plain english introduction to CAP theorem](http://ksat.me/a-plain-english-introduction-to-cap-theorem)
* [CAP FAQ](https://github.com/henryr/cap-faq)
* [The CAP theorem](https://www.youtube.com/watch?v=k-Yaq8AHlFA)

---

## Bản quyền & Ghi nhận nguồn (Credits & License)

* Tài liệu gốc được biên soạn bởi **Donne Martin** tại [donnemartin/system-design-primer](https://github.com/donnemartin/system-design-primer).
* Nội dung tài liệu tuân thủ giấy phép gốc **Creative Commons Attribution 4.0 International License (CC BY 4.0)**.
