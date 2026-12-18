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

### Giai đoạn 2 (Tuần 2–4) — 6 mảnh ghép cốt lõi
- [x] [DNS & CDN](#domain-name-system-dns)
- [x] [Load Balancer & Reverse Proxy](#load-balancer)
- [x] [Databases (RDBMS vs. NoSQL, Replication, Sharding)](#database)
- [x] [Caching](#cache)
- [x] [Asynchronism (Message Queue, Task Queue, Back Pressure)](#asynchronism)
- [x] [Communication (HTTP, TCP, UDP, RPC, REST, GraphQL, WebSockets)](#communication)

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

---

## Domain Name System (DNS)

<p align="center">
  <img src="images/IOyLj4i.jpg">
  <br/>
  <i><a href="http://www.slideshare.net/srikrupa5/dns-security-presentation-issa">Source: DNS security presentation</a></i>
</p>

**Domain Name System (DNS)** có nhiệm vụ phân giải tên miền (như `www.example.com`) sang địa chỉ **IP**.

DNS có cấu trúc phân cấp, với một số ít *authoritative servers* nằm ở tầng cao nhất. Router hoặc ISP của bạn sẽ cung cấp thông tin về *DNS server(s)* cần liên hệ khi thực hiện tra cứu (*lookup*). Các DNS server ở tầng thấp hơn sẽ *cache* lại ánh xạ tên miền–IP, dẫn đến dữ liệu có thể bị cũ (*stale*) do độ trễ lan truyền (*DNS propagation delays*). Kết quả DNS cũng có thể được *cache* bởi trình duyệt hoặc hệ điều hành trong một khoảng thời gian nhất định, được quy định bởi **[Time to Live (TTL)](https://en.wikipedia.org/wiki/Time_to_live)**.

* **NS record (name server)** — Chỉ định các *DNS servers* quản lý *domain/subdomain* của bạn.
* **MX record (mail exchange)** — Chỉ định các *mail servers* chịu trách nhiệm nhận email.
* **A record (address)** — Trỏ một tên miền tới một địa chỉ *IP*.
* **CNAME (canonical)** — Trỏ một tên miền tới một tên miền/`CNAME` khác (ví dụ `example.com` trỏ tới `www.example.com`) hoặc tới một `A record`.

Các dịch vụ như [CloudFlare](https://www.cloudflare.com/dns/) và [Route 53](https://aws.amazon.com/route53/) cung cấp *managed DNS services*. Một số dịch vụ DNS có thể điều hướng lưu lượng (*route traffic*) theo nhiều phương pháp:

* [Weighted round robin](https://www.jscape.com/blog/load-balancing-algorithms)
  * Ngăn traffic đi vào các server đang bảo trì
  * Cân bằng tải giữa các *cluster* có kích thước khác nhau
  * Phục vụ *A/B testing*
* [Latency-based](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-latency.html) — Điều hướng user tới cụm server có độ trễ thấp nhất.
* [Geolocation-based](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-geo.html) — Điều hướng dựa trên vị trí địa lý của user.

### Disadvantage(s): DNS

* Việc truy cập *DNS server* làm phát sinh thêm một độ trễ nhỏ, dù đã được giảm thiểu nhờ cơ chế *caching* ở trên.
* Việc quản trị *DNS server* có thể phức tạp và thường do [chính phủ, ISP và các tập đoàn lớn](http://superuser.com/questions/472695/who-controls-the-dns-servers/472729) vận hành.
* Các dịch vụ DNS từng là mục tiêu của các cuộc tấn công [DDoS](http://dyn.com/blog/dyn-analysis-summary-of-friday-october-21-attack/), khiến người dùng không thể truy cập các website lớn nếu không biết địa chỉ IP trực tiếp.

### Source(s) and further reading

* [DNS architecture](https://technet.microsoft.com/en-us/library/dd197427(v=ws.10).aspx)
* [Wikipedia](https://en.wikipedia.org/wiki/Domain_Name_System)
* [DNS articles](https://support.dnsimple.com/categories/dns/)

---

## Content Delivery Network (CDN)

<p align="center">
  <img src="images/h9TAuGI.jpg">
  <br/>
  <i><a href="https://www.creative-artworks.eu/why-use-a-content-delivery-network-cdn/">Source: Why use a CDN</a></i>
</p>

**Content Delivery Network (CDN)** là một mạng lưới các *proxy servers* phân tán toàn cầu, phục vụ nội dung từ những vị trí địa lý gần người dùng nhất. Thông thường, các file tĩnh (*static files*) như HTML/CSS/JS, hình ảnh và video được phục vụ qua CDN, dù một số CDN như Amazon CloudFront có hỗ trợ cả nội dung động (*dynamic content*). Quá trình phân giải DNS của website sẽ cho *client* biết cần kết nối tới server CDN nào.

Phục vụ nội dung qua CDN giúp cải thiện đáng kể *performance* theo 2 cách:

* Người dùng nhận dữ liệu từ các *data centers* ở gần họ hơn (giảm *latency*).
* Hệ thống server gốc (*origin servers*) của bạn không phải gánh các *requests* mà CDN đã xử lý thay.

### Push CDNs

**Push CDNs** nhận nội dung mới bất cứ khi nào có thay đổi trên server của bạn. Bạn chịu toàn bộ trách nhiệm cung cấp nội dung, *upload* trực tiếp lên CDN và sửa lại các URL để trỏ tới CDN. Bạn tự cấu hình thời điểm nội dung hết hạn và khi nào cần cập nhật. Nội dung chỉ được *upload* khi có mới hoặc thay đổi, giúp tối thiểu hóa *traffic* nhưng tốn nhiều dung lượng lưu trữ (*storage*).

Các trang có lượng *traffic* nhỏ hoặc nội dung ít thay đổi phù hợp với **Push CDNs** vì nội dung chỉ cần đưa lên CDN một lần thay vì bị kéo lại định kỳ.

### Pull CDNs

**Pull CDNs** sẽ tự kéo (*pull*) nội dung mới từ server gốc của bạn khi có người dùng đầu tiên *request* nội dung đó. Bạn vẫn giữ nội dung trên server của mình và trỏ URL qua CDN. Điều này khiến *request* đầu tiên bị chậm hơn một chút cho đến khi nội dung được *cache* trên CDN.

Giá trị **[Time-to-Live (TTL)](https://en.wikipedia.org/wiki/Time_to_live)** quyết định nội dung được *cache* trong bao lâu. **Pull CDNs** giúp tối thiểu hóa *storage* trên CDN, nhưng có thể tạo ra *traffic* dư thừa nếu file hết hạn và bị kéo lại dù thực tế nội dung chưa hề thay đổi.

Các trang có lượng *traffic* lớn rất phù hợp với **Pull CDNs**, vì *traffic* được dàn trải đều hơn và chỉ những nội dung mới được truy cập gần đây mới nằm lại trên CDN.

### Bảng so sánh nhanh: Push CDN vs. Pull CDN

| Tiêu chí | Push CDN | Pull CDN |
| :--- | :--- | :--- |
| **Cách đưa dữ liệu lên CDN** | Server chủ động đẩy (*upload*) lên CDN khi có file mới/sửa | CDN tự động kéo (*pull*) từ origin server khi có *request* đầu tiên (*cache miss*) |
| **Dung lượng lưu trữ (Storage)** | Tốn nhiều *storage* trên CDN vì chứa toàn bộ dữ liệu đã đẩy | Tối ưu *storage*, chỉ lưu các file thực sự có người truy cập gần đây |
| **Phù hợp với** | Traffic nhỏ–trung bình, file ít thay đổi (tài liệu, bản build tĩnh cố định) | Traffic lớn, nhiều nội dung liên tục phát sinh (ảnh/video user upload, tin tức) |
| **Trade-off** | Tốn công đồng bộ & chi phí lưu trữ, nhưng không bị *cache miss* ở lần tải đầu | Triển khai đơn giản, nhưng user đầu tiên sẽ chậm hơn và dễ tốn *origin traffic* khi hết TTL |

### Disadvantage(s): CDN

* Chi phí CDN có thể khá lớn tùy thuộc vào lượng *traffic*, tuy nhiên cần cân nhắc với chi phí phát sinh thêm nếu không dùng CDN.
* Nội dung có thể bị cũ (*stale*) nếu được cập nhật trên origin nhưng *TTL* trên CDN chưa hết hạn.
* Dùng CDN yêu cầu phải đổi lại các URL của *static content* để trỏ sang tên miền CDN.

### Source(s) and further reading

* [Globally distributed content delivery](https://figshare.com/articles/Globally_distributed_content_delivery/6605972)
* [The differences between push and pull CDNs](https://www.geeksforgeeks.org/system-design/pull-cdn-vs-push-cdn/)
* [Wikipedia](https://en.wikipedia.org/wiki/Content_delivery_network)

---

## Load Balancer

<p align="center">
  <img src="images/h81n9iK.png">
  <br/>
  <i><a href="http://horicky.blogspot.com/2010/10/scalable-system-design-patterns.html">Source: Scalable system design patterns</a></i>
</p>

**Load Balancers** phân phối các *incoming client requests* tới các tài nguyên tính toán như *application servers* và *databases*, sau đó trả kết quả từ server về đúng *client*. Load balancer rất hiệu quả trong việc:

* Ngăn *requests* đi vào các server đang gặp sự cố (*unhealthy servers*, thông qua *health checks*).
* Ngăn tình trạng quá tải tài nguyên (*overloading resources*).
* Giúp loại bỏ điểm lỗi đơn (**Single Point of Failure — SPOF**).

Load balancer có thể triển khai bằng phần cứng (đắt tiền) hoặc phần mềm như **HAProxy**, **NGINX**.

Các lợi ích bổ sung gồm:

* **SSL termination** — Giải mã *incoming requests* và mã hóa *server responses* để các *backend servers* không phải gánh tác vụ nặng này, đồng thời không cần cài đặt chứng chỉ [X.509 certificates](https://en.wikipedia.org/wiki/X.509) trên từng server.
* **Session persistence** — Cấp *cookies* và điều hướng các *requests* của một *client* cụ thể về đúng một *instance* nếu ứng dụng web không lưu trạng thái *session* tập trung.

Để phòng ngừa lỗi, hệ thống thường triển khai nhiều *load balancers* theo mô hình *active-passive* hoặc *active-active*.

Load balancer có thể định tuyến *traffic* dựa trên nhiều tiêu chí (*metrics*):

* Random (ngẫu nhiên)
* Least loaded (ít tải nhất)
* Session/cookies
* [Round robin or weighted round robin](https://www.g33kinfo.com/info/round-robin-vs-weighted-round-robin-lb)
* [Layer 4](#layer-4-load-balancing)
* [Layer 7](#layer-7-load-balancing)

### Layer 4 Load Balancing

**Layer 4 load balancers** chỉ nhìn vào thông tin ở tầng giao vận (*transport layer*) để quyết định cách phân phối *requests*. Thông thường việc này dựa trên địa chỉ IP nguồn, IP đích và *port* trong *header*, chứ **không đọc nội dung bên trong gói tin**. Layer 4 load balancer chuyển tiếp các gói tin mạng tới *upstream server* bằng cơ chế [Network Address Translation (NAT)](https://web.archive.org/web/20240117134735/https://www.nginx.com/resources/glossary/layer-4-load-balancing/).

### Layer 7 Load Balancing

**Layer 7 load balancers** nhìn vào tầng ứng dụng (*application layer*) để quyết định điều hướng *requests*, bao gồm nội dung của *header*, *message*, URL và *cookies*. Layer 7 load balancer kết thúc kết nối mạng từ client (*terminate*), đọc nội dung thông điệp, đưa ra quyết định cân bằng tải rồi mới mở kết nối tới server được chọn. Ví dụ: điều hướng *video traffic* tới cụm server chuyên video, còn *billing traffic* nhạy cảm tới cụm server bảo mật cao.

Đổi lại sự linh hoạt, *Layer 4 load balancing* tốn ít thời gian và tài nguyên tính toán hơn *Layer 7*, dù mức chênh lệch hiệu năng trên phần cứng hiện đại thường khá nhỏ.

### Bảng so sánh nhanh: Layer 4 vs. Layer 7 Load Balancing

| Tiêu chí | Layer 4 Load Balancing | Layer 7 Load Balancing |
| :--- | :--- | :--- |
| **Tầng hoạt động** | Transport Layer (TCP/UDP, IP & Port) | Application Layer (HTTP/HTTPS, URL, Headers, Cookies) |
| **Khả năng kiểm tra gói tin** | Không đọc nội dung gói tin, chỉ chuyển tiếp packet (NAT) | Đọc được nội dung request để định tuyến thông minh theo ngữ cảnh |
| **Hiệu năng & Tài nguyên** | Rất nhanh, tiêu tốn ít CPU/RAM hơn | Tốn nhiều tài nguyên xử lý hơn do phải terminate SSL và parse HTTP |
| **Ví dụ sử dụng** | Cân bằng tải lưu lượng thuần TCP/UDP, game, hệ thống thông lượng cực lớn | Microservices routing (`/api/*`, `/images/*`), A/B testing, SSL termination |

### Horizontal Scaling

Load balancer hỗ trợ **Horizontal Scaling** (mở rộng theo chiều ngang — thêm nhiều máy chủ phổ thông), giúp tăng cả *performance* lẫn *availability*. *Scaling out* bằng các máy phổ thông (*commodity machines*) thường hiệu quả chi phí và cho *availability* cao hơn so với **Vertical Scaling** (nâng cấp phần cứng khủng trên 1 máy chủ đơn lẻ), đồng thời dễ tuyển nhân sự vận hành hơn.

#### Disadvantage(s): Horizontal Scaling

* *Scaling horizontally* làm tăng độ phức tạp và liên quan tới việc nhân bản (*cloning*) server:
  * Các server cần phải **stateless** (không chứa dữ liệu gắn với user như *sessions* hay ảnh đại diện trên ổ đĩa cục bộ).
  * *Sessions* nên lưu tập trung ở *database* (SQL, NoSQL) hoặc *persistent cache* (Redis, Memcached).
* Các hệ thống phía sau (*downstream servers*) như *caches* và *databases* phải xử lý nhiều kết nối đồng thời hơn khi *upstream servers* tăng số lượng.

### Disadvantage(s): Load Balancer

* Bản thân *load balancer* có thể trở thành nút thắt cổ chai (*performance bottleneck*) nếu thiếu tài nguyên hoặc cấu hình sai.
* Thêm *load balancer* để loại bỏ SPOF lại làm tăng độ phức tạp của kiến trúc.
* Một *load balancer* đơn lẻ chính là một SPOF mới; cấu hình nhiều *load balancers* lại càng tăng độ phức tạp vận hành.

### Source(s) and further reading

* [NGINX architecture](https://www.nginx.com/blog/inside-nginx-how-we-designed-for-performance-scale/)
* [HAProxy architecture guide](http://www.haproxy.org/download/1.2/doc/architecture.txt)
* [Scalability](https://web.archive.org/web/20220530193911/https://www.lecloud.net/post/7295452622/scalability-for-dummies-part-1-clones)
* [Wikipedia](https://en.wikipedia.org/wiki/Load_balancing_(computing))
* [Layer 4 load balancing](https://www.nginx.com/resources/glossary/layer-4-load-balancing/)
* [Layer 7 load balancing](https://www.nginx.com/resources/glossary/layer-7-load-balancing/)
* [ELB listener config](http://docs.aws.amazon.com/elasticloadbalancing/latest/classic/elb-listener-config.html)

---

## Reverse Proxy (Web Server)

<p align="center">
  <img src="images/n41Azff.png">
  <br/>
  <i><a href="https://upload.wikimedia.org/wikipedia/commons/6/67/Reverse_proxy_h2g2bob.svg">Source: Wikipedia</a></i>
</p>

**Reverse Proxy** là một *web server* đứng trước để tập trung các dịch vụ nội bộ và cung cấp một giao diện thống nhất ra bên ngoài (*public*). Các *requests* từ *client* được chuyển tiếp tới server nội bộ có khả năng xử lý, rồi *reverse proxy* nhận kết quả và trả về cho *client*.

Các lợi ích bổ sung gồm:

* **Increased security** — Che giấu thông tin của *backend servers*, chặn IP xấu (*blacklist IPs*), giới hạn số lượng kết nối mỗi *client* (rate limiting).
* **Increased scalability and flexibility** — *Clients* chỉ nhìn thấy IP của *reverse proxy*, giúp bạn dễ dàng thay đổi cấu hình hoặc mở rộng các server phía sau.
* **SSL termination** — Giải mã/mã hóa SSL tập trung tại proxy, giảm tải cho backend và không cần cài *X.509 certificates* lên từng server.
* **Compression** — Nén dữ liệu phản hồi (*gzip/brotli*) trước khi gửi về client.
* **Caching** — Trả thẳng kết quả đã *cache* cho các *requests* lặp lại.
* **Static content** — Phục vụ trực tiếp các file tĩnh (HTML/CSS/JS, ảnh, video...).

### Load Balancer vs. Reverse Proxy

* Triển khai **Load Balancer** hữu ích khi bạn có **nhiều servers** cùng đảm nhận một chức năng và cần chia tải đều giữa chúng.
* **Reverse Proxy** hữu ích **ngay cả khi bạn chỉ có 1 web/application server** (nhờ các tính năng bảo mật, nén, SSL termination, caching...).
* Các giải pháp phổ biến như **NGINX** và **HAProxy** có thể đảm nhận cả hai vai trò: *Layer 7 reverse proxy* lẫn *load balancing*.

### Bảng so sánh nhanh: Load Balancer vs. Reverse Proxy

| Tiêu chí | Load Balancer | Reverse Proxy |
| :--- | :--- | :--- |
| **Mục đích chính** | Phân phối tải đều qua nhiều server giống nhau, tránh quá tải & tăng HA | Làm cổng giao tiếp trung gian cho 1 hoặc nhiều dịch vụ nội bộ |
| **Khi chỉ có 1 server** | Chưa thực sự cần thiết | Vẫn rất hữu ích (bảo mật, SSL, nén, cache static content) |
| **Công cụ phổ biến** | AWS ELB/ALB, HAProxy, NGINX | NGINX, HAProxy, Envoy, Traefik, Cloudflare |

### Disadvantage(s): Reverse Proxy

* Đưa *reverse proxy* vào hệ thống làm tăng độ phức tạp.
* Một *reverse proxy* đơn lẻ là một *single point of failure*; cấu hình nhiều *reverse proxies* dự phòng (*failover*) làm tăng thêm độ phức tạp.

### Source(s) and further reading

* [Reverse proxy vs load balancer](https://www.nginx.com/resources/glossary/reverse-proxy-vs-load-balancer/)
* [NGINX architecture](https://www.nginx.com/blog/inside-nginx-how-we-designed-for-performance-scale/)
* [HAProxy architecture guide](http://www.haproxy.org/download/1.2/doc/architecture.txt)
* [Wikipedia](https://en.wikipedia.org/wiki/Reverse_proxy)

---

## Database

<p align="center">
  <img src="images/Xkm5CXz.png">
  <br/>
  <i><a href="https://www.youtube.com/watch?v=kKjm4ehYiMs">Source: Scaling up to your first 10 million users</a></i>
</p>

### Relational Database Management System (RDBMS)

Cơ sở dữ liệu quan hệ (**RDBMS**, ví dụ MySQL, PostgreSQL) tổ chức dữ liệu thành các bảng (*tables*) có liên kết với nhau.

**ACID** là bộ 4 tính chất đảm bảo an toàn cho các *transactions* trong RDBMS:

* **Atomicity** — Mỗi *transaction* là "tất cả hoặc không có gì" (*all or nothing*).
* **Consistency** — Mọi *transaction* luôn đưa database từ một trạng thái hợp lệ sang một trạng thái hợp lệ khác.
* **Isolation** — Thực thi nhiều *transactions* đồng thời cho kết quả giống hệt như khi thực thi tuần tự.
* **Durability** — Một khi *transaction* đã *committed*, dữ liệu sẽ được lưu bền vững ngay cả khi mất điện/sập hệ thống.

Các kỹ thuật chính để mở rộng (*scale*) RDBMS gồm: **Master-Slave Replication**, **Master-Master Replication**, **Federation**, **Sharding**, **Denormalization**, và **SQL Tuning**.

#### Master-Slave Replication

Node **Master** xử lý cả đọc và ghi (*reads and writes*), đồng thời sao chép dữ liệu ghi (*replicating writes*) sang một hoặc nhiều node **Slaves** (chỉ phục vụ đọc — *reads only*). Các *slaves* cũng có thể nhân bản tiếp cho các *slaves* khác theo dạng cây. Nếu *master* gặp sự cố, hệ thống vẫn tiếp tục hoạt động ở chế độ chỉ đọc (*read-only*) cho đến khi một *slave* được nâng cấp (*promoted*) lên làm *master* mới.

<p align="center">
  <img src="images/C9ioGtn.png">
  <br/>
  <i><a href="http://www.slideshare.net/jboner/scalability-availability-stability-patterns/">Source: Scalability, availability, stability, patterns</a></i>
</p>

##### Disadvantage(s): Master-Slave Replication

* Cần bổ sung logic để *promote* một *slave* lên thành *master* khi có sự cố.
* Xem thêm mục [Disadvantage(s): Replication](#disadvantages-replication) áp dụng cho cả hai mô hình.

#### Master-Master Replication

Cả hai node **Masters** đều phục vụ đọc và ghi, đồng thời phối hợp đồng bộ dữ liệu ghi với nhau. Nếu một *master* bị sập, hệ thống vẫn hoạt động bình thường cho cả đọc lẫn ghi.

<p align="center">
  <img src="images/krAHLGg.png">
  <br/>
  <i><a href="http://www.slideshare.net/jboner/scalability-availability-stability-patterns/">Source: Scalability, availability, stability, patterns</a></i>
</p>

##### Disadvantage(s): Master-Master Replication

* Cần có *load balancer* hoặc sửa logic ứng dụng để quyết định ghi vào *master* nào.
* Phần lớn hệ thống *master-master* phải chấp nhận nhất quán lỏng (vi phạm *ACID*) hoặc bị tăng *write latency* do phải đồng bộ qua lại.
* Xung đột dữ liệu (*conflict resolution*) trở nên phức tạp hơn khi tăng số lượng *write nodes* và khi độ trễ mạng tăng.

##### Disadvantage(s): Replication

* Có nguy cơ mất dữ liệu nếu *master* sập trước khi dữ liệu mới ghi kịp nhân bản sang các *nodes* khác.
* Lệnh ghi phải chạy lại trên *read replicas*. Nếu lượng ghi quá lớn, *read replicas* sẽ bị nghẽn việc phát lại lệnh ghi và giảm khả năng phục vụ đọc.
* Càng nhiều *read slaves* thì độ trễ nhân bản (*replication lag*) càng lớn.
* Một số hệ thống cho phép *master* ghi song song đa luồng nhưng *read replicas* chỉ ghi tuần tự đơn luồng.
* Tăng chi phí phần cứng và độ phức tạp vận hành.

#### Federation

<p align="center">
  <img src="images/U3qV33e.png">
  <br/>
  <i><a href="https://www.youtube.com/watch?v=kKjm4ehYiMs">Source: Scaling up to your first 10 million users</a></i>
</p>

**Federation** (hay *functional partitioning*) tách một database lớn thành nhiều database nhỏ theo **chức năng nghiệp vụ**. Ví dụ thay vì 1 database khổng lồ, bạn tách thành 3 database riêng: **forums**, **users**, và **products**. Nhờ đó giảm tải đọc/ghi lên từng DB, giảm *replication lag*, dữ liệu nằm gọn trong RAM nhiều hơn (tăng *cache hits*), và có thể ghi song song vào nhiều master giúp tăng *throughput*.

##### Disadvantage(s): Federation

* Không hiệu quả nếu schema có những bảng hoặc chức năng quá khổng lồ không thể tách nhỏ.
* Phải sửa code ứng dụng để biết đọc/ghi vào DB nào.
* Thực hiện `JOIN` dữ liệu giữa hai database khác nhau trở nên phức tạp.
* Tốn thêm phần cứng và tăng độ phức tạp.

#### Sharding

<p align="center">
  <img src="images/wU8x5Id.png">
  <br/>
  <i><a href="http://www.slideshare.net/jboner/scalability-availability-stability-patterns/">Source: Scalability, availability, stability, patterns</a></i>
</p>

**Sharding** phân tán dữ liệu của cùng một bảng/nghiệp vụ ra nhiều database khác nhau, mỗi database (**shard**) chỉ quản lý một phần dữ liệu (ví dụ chia bảng `users` theo chữ cái đầu của tên hoặc theo khu vực địa lý). Tương tự *Federation*, *Sharding* giảm tải đọc/ghi, giảm kích thước *index* (truy vấn nhanh hơn), tăng *cache hits*, cô lập lỗi theo shard và tăng *write throughput*.

##### Disadvantage(s): Sharding

* Phải sửa logic ứng dụng để làm việc với các *shards*, dẫn tới câu lệnh SQL phức tạp.
* Phân bổ dữ liệu có thể bị lệch (*hotspots / lopsided*), ví dụ một shard chứa nhiều *power users* bị quá tải hơn các shard khác. Việc cân bằng lại (*rebalancing*) rất phức tạp (có thể dùng [consistent hashing](http://www.paperplanes.de/2011/12/9/the-magic-of-consistent-hashing.html) để giảm lượng dữ liệu phải di chuyển).
* `JOIN` dữ liệu trên nhiều *shards* rất phức tạp và chậm.
* Tăng phần cứng và độ phức tạp hệ thống.

#### Denormalization

**Denormalization** (phi chuẩn hóa) đánh đổi một phần hiệu năng ghi để cải thiện mạnh hiệu năng đọc. Thay vì tách bảng và dùng `JOIN` tốn kém (đặc biệt khi đã dùng *Federation* hoặc *Sharding* xuyên qua nhiều server), dữ liệu được lưu dư thừa ở nhiều bảng (hoặc dùng *materialized views* trên PostgreSQL/Oracle). Trong thực tế, tỷ lệ đọc/ghi thường là 100:1 hoặc 1000:1 nên tránh được các phép `JOIN` nặng giúp tăng tốc hệ thống đáng kể.

* **Nhược điểm:** Dữ liệu bị trùng lặp, thiết kế ràng buộc đồng bộ phức tạp hơn, và hiệu năng ghi có thể kém đi khi hệ thống có tải ghi cao (*heavy write load*).

#### SQL Tuning

Trước khi tối ưu, cần **Benchmark** (giả lập tải cao bằng công cụ như `ab`) và **Profile** (bật *slow query log*) để tìm đúng điểm nghẽn:

* **Siết chặt schema:** Chọn đúng kiểu dữ liệu (`CHAR` cho chuỗi độ dài cố định, `DECIMAL` cho tiền tệ tránh sai số dấu phẩy động, không lưu file `BLOB` lớn trực tiếp trong DB mà lưu đường dẫn, dùng `NOT NULL` khi có thể).
* **Đánh index hợp lý:** Đánh *B-tree index* cho các cột hay dùng trong `SELECT`, `GROUP BY`, `ORDER BY`, `JOIN`. Lưu ý index tốn thêm RAM/ổ đĩa và làm chậm thao tác ghi.
* **Tránh `JOIN` tốn kém & Partition tables:** Tách phần dữ liệu nóng (*hot spots*) sang bảng riêng để giữ gọn trong RAM.

### Bảng so sánh nhanh: Các kỹ thuật Scale RDBMS

| Kỹ thuật | Giải quyết bài toán gì? | Đánh đổi (Trade-off) chính |
| :--- | :--- | :--- |
| **Master-Slave Replication** | Quá tải đọc (*Read-heavy*), tăng dự phòng | Độ trễ đồng bộ (*replication lag*); vẫn bị giới hạn bởi 1 Master ghi |
| **Master-Master Replication** | Tăng khả năng sẵn sàng cho cả ghi & đọc | Xử lý xung đột ghi (*conflict resolution*) phức tạp |
| **Federation** | DB nguyên khối quá lớn, tách theo nghiệp vụ | Khó `JOIN` chéo DB, cần sửa logic ứng dụng |
| **Sharding** | Một bảng quá khổng lồ vượt sức chứa 1 server | Lệch tải (*hotspots*), cực khó `JOIN` & *rebalance* dữ liệu |
| **Denormalization** | Query `JOIN` nhiều bảng quá chậm khi đọc | Tốn dung lượng lưu dư thừa, chậm và phức tạp khi cập nhật dữ liệu |

---

### NoSQL

**NoSQL** lưu trữ dữ liệu theo 4 mô hình chính: **Key-Value Store**, **Document Store**, **Wide Column Store**, hoặc **Graph Database**. Dữ liệu thường được phi chuẩn hóa (*denormalized*), việc kết hợp dữ liệu (*joins*) do code ứng dụng tự xử lý. Phần lớn NoSQL không đảm bảo *ACID transactions* chặt chẽ mà ưu tiên **[Eventual Consistency](./README-vi.md#cap-theorem)** theo mô hình **BASE**:

* **Basically Available** — Hệ thống luôn đảm bảo khả năng phản hồi.
* **Soft State** — Trạng thái hệ thống có thể thay đổi theo thời gian ngay cả khi không có tác động mới (do đồng bộ ngầm).
* **Eventual Consistency** — Dữ liệu sẽ nhất quán trên toàn hệ thống sau một khoảng thời gian.

1. **Key-Value Store** *(Trừu tượng: Hash Table — ví dụ: Redis, Memcached)*: Đọc/ghi $O(1)$ cực nhanh trên RAM/SSD; phù hợp cho *caching*, *session*, dữ liệu đơn giản thay đổi nhanh.
2. **Document Store** *(Trừu tượng: Key-Value với value là Document JSON/XML — ví dụ: MongoDB, CouchDB, DynamoDB)*: Cấu trúc schema linh hoạt, hỗ trợ truy vấn sâu vào các trường bên trong document; phù hợp với dữ liệu thay đổi cấu trúc thường xuyên.
3. **Wide Column Store** *(Trừu tượng: Nested Map `ColumnFamily<RowKey, Columns<ColKey, Value, Timestamp>>` — ví dụ: Google Bigtable, HBase, Cassandra)*: Chịu tải ghi cực lớn, *high availability & scalability*; phù hợp với tập dữ liệu khổng lồ (TB/PB), dữ liệu chuỗi thời gian/log.

<p align="center">
  <img src="images/n16iOGk.png">
  <br/>
  <i><a href="http://blog.grio.com/2015/11/sql-nosql-a-brief-history.html">Source: SQL & NoSQL, a brief history</a></i>
</p>

4. **Graph Database** *(Trừu tượng: Đồ thị Node & Edge — ví dụ: Neo4j, FlockDB)*: Tối ưu cho các mô hình dữ liệu có quan hệ chằng chịt nhiều-nhiều (*many-to-many*) như mạng xã hội, gợi ý kết nối, phát hiện gian lận.

<p align="center">
  <img src="images/fNcl65g.png">
  <br/>
  <i><a href="https://en.wikipedia.org/wiki/File:GraphDatabase_PropertyGraph.png">Source: Graph database</a></i>
</p>

---

### SQL or NoSQL

<p align="center">
  <img src="images/wXGqG5f.png">
  <br/>
  <i><a href="https://www.infoq.com/articles/Transition-RDBMS-NoSQL/">Source: Transitioning from RDBMS to NoSQL</a></i>
</p>

### Bảng so sánh nhanh: RDBMS (SQL) vs. NoSQL

| Tiêu chí | RDBMS (SQL) | NoSQL |
| :--- | :--- | :--- |
| **Cấu trúc dữ liệu** | Dữ liệu có cấu trúc chặt chẽ, schema cố định (*strict schema*) | Dữ liệu bán cấu trúc, schema linh hoạt (*dynamic schema*) |
| **Quan hệ & Truy vấn** | Dữ liệu quan hệ, cần `JOIN` phức tạp, tra cứu theo index rất nhanh | Không phụ thuộc quan hệ bảng, không cần `JOIN` phức tạp |
| **Đảm bảo giao dịch** | **ACID** chặt chẽ (ưu tiên *Consistency*) | **BASE** / *Eventual Consistency* (ưu tiên *Availability* & *Scale*) |
| **Khả năng mở rộng** | Có pattern scale rõ ràng nhưng khó scale ngang ở mức khổng lồ | Thiết kế sẵn để scale ngang hàng TB–PB dữ liệu, IOPS/throughput cực cao |
| **Ví dụ phù hợp** | Hệ thống tài chính, kế toán, quản lý đơn hàng, ERP | Clickstream & log tốc độ cao, bảng xếp hạng (*leaderboard*), giỏ hàng tạm, *hot tables* |

### Source(s) and further reading: Database

* [Scaling up to your first 10 million users](https://www.youtube.com/watch?v=kKjm4ehYiMs)
* [SQL vs NoSQL differences](https://www.sitepoint.com/sql-vs-nosql-differences/)
* [NoSQL databases a survey and decision guidance](https://medium.com/baqend-blog/nosql-databases-a-survey-and-decision-guidance-ea7823a822d#.wskogqenq)

---

## Cache

<p align="center">
  <img src="images/Q6z24La.png">
  <br/>
  <i><a href="http://horicky.blogspot.com/2010/10/scalable-system-design-patterns.html">Source: Scalable system design patterns</a></i>
</p>

**Caching** giúp cải thiện thời gian tải trang và giảm tải cho *servers* cũng như *databases*. Theo mô hình này, bộ điều phối sẽ kiểm tra trước xem *request* đã từng được thực hiện hay chưa để trả về kết quả cũ, tránh phải thực thi lại từ đầu. Đặt *cache* phía trước *database* cũng giúp hấp thụ các đợt *traffic* tăng đột biến (*spikes*) và phân bổ tải không đều đối với các dữ liệu phổ biến (*hot items*).

### Các tầng Caching phổ biến

* **Client caching:** Nằm ở phía *client* (OS hoặc trình duyệt).
* **CDN caching:** [CDNs](#content-delivery-network-cdn) đóng vai trò là một tầng *cache* phân tán toàn cầu.
* **Web server caching:** [Reverse proxies](#reverse-proxy-web-server) và *caches* như **Varnish** phục vụ trực tiếp nội dung tĩnh và động mà không cần chạm tới *application server*.
* **Database caching:** Hầu hết *database* đều có sẵn *cache* mặc định trong bộ nhớ, có thể tinh chỉnh thêm theo mẫu truy vấn thực tế.
* **Application caching:** Các *in-memory caches* như **Memcached** và **Redis** đóng vai trò *key-value stores* nằm giữa ứng dụng và tầng lưu trữ đĩa. Vì dữ liệu nằm trên RAM nên nhanh hơn rất nhiều so với đọc đĩa; đồng thời cần các thuật toán thay thế như **[Least Recently Used (LRU)](https://en.wikipedia.org/wiki/Cache_replacement_policies#Least_recently_used_(LRU))** để loại bỏ dữ liệu ít dùng (*cold entries*) và giữ dữ liệu nóng (*hot data*) trong RAM.
  * **Redis** có thêm các tính năng như: tùy chọn lưu bền vững (*persistence*) và cấu trúc dữ liệu tích hợp (*sorted sets*, *lists*).
  * Nên tránh *file-based caching* vì gây khó khăn khi nhân bản server và *auto-scaling*.

### Caching at the database query level vs. Caching at the object level

* **Database query level:** Hash câu query làm *key* và lưu kết quả vào *cache*. **Nhược điểm:** Khó xóa *cache* khi câu query phức tạp — chỉ cần 1 ô dữ liệu thay đổi, bạn phải tìm xóa toàn bộ các *cached queries* có liên quan tới ô đó.
* **Object level:** Xem dữ liệu như một *object* trong code ứng dụng. Ứng dụng tự tổng hợp dữ liệu từ DB thành *object* rồi *cache* lại (ví dụ: *User sessions*, *Fully rendered web pages*, *Activity streams*, *User graph data*). Khi dữ liệu gốc thay đổi thì chỉ cần xóa đúng *object* đó khỏi *cache*, đồng thời hỗ trợ xử lý bất đồng bộ rất tốt.

### When to update the cache (Các chiến lược cập nhật Cache)

#### 1. Cache-aside (Lazy Loading)

<p align="center">
  <img src="images/ONjORqk.png">
  <br/>
  <i><a href="http://www.slideshare.net/tmatyashovsky/from-cache-to-in-memory-data-grid-introduction-to-hazelcast">Source: From cache to in-memory data grid</a></i>
</p>

Ứng dụng tự chịu trách nhiệm đọc/ghi với *database*; *cache* không tương tác trực tiếp với DB:
1. Tìm dữ liệu trong *cache* → nếu không có (*cache miss*):
2. Đọc dữ liệu từ *database*.
3. Ghi dữ liệu đó vào *cache*.
4. Trả kết quả về.

```python
def get_user(self, user_id):
    user = cache.get("user.{0}", user_id)
    if user is None:
        user = db.query("SELECT * FROM users WHERE user_id = {0}", user_id)
        if user is not None:
            key = "user.{0}".format(user_id)
            cache.set(key, json.dumps(user))
    return user
```

* **Ưu điểm:** Chỉ những dữ liệu thực sự được yêu cầu mới được đưa vào *cache* (tránh lãng phí RAM). **Memcached** thường dùng theo cách này.
* **Nhược điểm:** Mỗi lần *cache miss* tốn 3 lượt đi (*trips*), làm tăng *latency*; dữ liệu trong *cache* có thể bị cũ (*stale*) nếu DB bị sửa trực tiếp (khắc phục bằng **TTL** hoặc kết hợp *write-through*).

#### 2. Write-through

<p align="center">
  <img src="images/0vBc0hN.png">
  <br/>
  <i><a href="http://www.slideshare.net/jboner/scalability-availability-stability-patterns/">Source: Scalability, availability, stability, patterns</a></i>
</p>

Ứng dụng coi *cache* là kho dữ liệu chính để đọc/ghi; bản thân *cache* chịu trách nhiệm ghi đồng bộ xuống *database*:
1. Ứng dụng thêm/cập nhật dữ liệu vào *cache*.
2. *Cache* ghi đồng bộ (*synchronously*) xuống *data store*.
3. Trả về kết quả.

* **Ưu điểm:** Dữ liệu trong *cache* luôn mới (không bị *stale*); các lần đọc sau cực nhanh.
* **Nhược điểm:** Thao tác ghi chậm hơn do phải ghi cả 2 nơi đồng bộ; nhiều dữ liệu được ghi vào *cache* có thể chẳng bao giờ được đọc lại (cần kết hợp **TTL**).

#### 3. Write-behind (Write-back)

<p align="center">
  <img src="images/rgSrvjG.png">
  <br/>
  <i><a href="http://www.slideshare.net/jboner/scalability-availability-stability-patterns/">Source: Scalability, availability, stability, patterns</a></i>
</p>

Ứng dụng thêm/cập nhật dữ liệu vào *cache*, sau đó *cache* ghi bất đồng bộ (*asynchronously*) xuống *database* (giúp tăng mạnh tốc độ ghi).
* **Nhược điểm:** Có rủi ro mất dữ liệu nếu *cache* bị sập trước khi dữ liệu kịp đẩy xuống *database*; cài đặt phức tạp hơn *cache-aside* và *write-through*.

#### 4. Refresh-ahead

<p align="center">
  <img src="images/kxtjqgE.png">
  <br/>
  <i><a href="http://www.slideshare.net/tmatyashovsky/from-cache-to-in-memory-data-grid-introduction-to-hazelcast">Source: From cache to in-memory data grid</a></i>
</p>

Cấu hình *cache* tự động làm mới (*refresh*) các *entries* được truy cập gần đây **trước khi** chúng hết hạn (*expiration*). Nếu dự đoán đúng dữ liệu sắp được dùng, *latency* sẽ giảm rõ rệt; ngược lại, dự đoán sai sẽ gây tốn tài nguyên vô ích.

### Bảng so sánh nhanh: 4 chiến lược cập nhật Cache

| Chiến lược | Cơ chế hoạt động | Ưu điểm | Nhược điểm / Trade-off |
| :--- | :--- | :--- | :--- |
| **Cache-aside** | App đọc cache; miss thì đọc DB rồi nạp vào cache | Chỉ lưu data có người đọc, dễ triển khai | Miss lần đầu chậm (3 bước); dễ bị *stale data* |
| **Write-through** | App ghi cache; cache ghi đồng bộ xuống DB | Cache luôn khớp DB, đọc ngay lập tức rất nhanh | Ghi chậm hơn; có thể chứa nhiều data ít đọc |
| **Write-behind** | App ghi cache; cache ghi bất đồng bộ xuống DB sau | Tốc độ ghi (*write throughput*) cực cao | Nguy cơ **mất dữ liệu** nếu cache sập trước khi flush |
| **Refresh-ahead** | Tự động nạp lại trước khi TTL hết hạn | Giảm hẳn *cache miss* cho *hot data* | Khó đoán chính xác, dễ tốn tải thừa cho DB |

### Disadvantage(s): Cache

* Phải duy trì tính nhất quán giữa *cache* và nguồn dữ liệu gốc (*source of truth* như DB) thông qua **[cache invalidation](https://en.wikipedia.org/wiki/Cache_algorithms)** — đây là một bài toán khó và làm tăng độ phức tạp.
* Phải chỉnh sửa kiến trúc ứng dụng để tích hợp thêm Redis hoặc Memcached.

### Source(s) and further reading

* [From cache to in-memory data grid](http://www.slideshare.net/tmatyashovsky/from-cache-to-in-memory-data-grid-introduction-to-hazelcast)
* [Scalable system design patterns](http://horicky.blogspot.com/2010/10/scalable-system-design-patterns.html)
* [AWS ElastiCache strategies](http://docs.aws.amazon.com/AmazonElastiCache/latest/UserGuide/Strategies.html)
* [Wikipedia](https://en.wikipedia.org/wiki/Cache_(computing))

---

## Asynchronism

<p align="center">
  <img src="images/54GYsSx.png">
  <br/>
  <i><a href="http://lethain.com/introduction-to-architecting-systems-for-scale/#platform_layer">Source: Intro to architecting systems for scale</a></i>
</p>

Luồng xử lý bất đồng bộ (**Asynchronous workflows**) giúp giảm thời gian phản hồi (*request times*) cho các tác vụ nặng mà bình thường sẽ phải chờ xử lý trực tiếp (*in-line*). Nó cũng giúp thực hiện trước các công việc tốn thời gian (ví dụ tổng hợp dữ liệu định kỳ).

### Message Queues

**Message Queues** nhận, lưu giữ và phân phối các thông điệp (*messages*). Khi một tác vụ quá chậm để chạy trực tiếp:
1. Ứng dụng đẩy một *job* vào *queue*, rồi báo ngay cho user là đã tiếp nhận yêu cầu.
2. Một *worker* lấy *job* từ *queue*, xử lý ở nền (*background*), và đánh dấu hoàn tất.

User không bị treo trình duyệt (*not blocked*). Ví dụ: khi bạn đăng một bài viết (*tweet*), bài viết hiển thị ngay trên *timeline* của bạn, nhưng việc phân phối bài viết đó tới hàng triệu *followers* sẽ chạy ngầm qua *queue*.

* **[Redis](https://redis.io/):** Dùng làm *message broker* đơn giản nhưng có thể mất *message*.
* **[RabbitMQ](https://www.rabbitmq.com/):** Phổ biến, dùng giao thức `AMQP`, cần tự quản lý các *nodes*.
* **[Amazon SQS](https://aws.amazon.com/sqs/):** Dịch vụ *managed*, nhưng có thể có *latency* cao hơn và có khả năng *message* bị giao 2 lần (*at-least-once delivery* → cần xử lý *idempotent*).

### Task Queues

**Task Queues** nhận các tác vụ kèm dữ liệu liên quan, thực thi chúng và trả kết quả, hỗ trợ lập lịch (*scheduling*) cho các tác vụ tính toán nặng chạy nền (ví dụ **[Celery](https://docs.celeryproject.org/en/stable/)** trong hệ sinh thái Python).

### Back Pressure

Nếu hàng đợi phình quá to vượt quá bộ nhớ RAM, hệ thống sẽ bị *cache misses*, đọc đĩa chậm và suy giảm hiệu năng dây chuyền. **[Back Pressure](http://mechanical-sympathy.blogspot.com/2012/05/apply-back-pressure-when-overloaded.html)** giúp giới hạn kích thước *queue*, giữ *throughput* cao và thời gian phản hồi ổn định cho các *jobs* đã nằm trong *queue*. Khi *queue* đầy, *client* sẽ nhận mã lỗi `HTTP 503` (Server Busy) để thử lại sau (thường kết hợp **[Exponential Backoff](https://en.wikipedia.org/wiki/Exponential_backoff)**).

### Bảng so sánh nhanh: Synchronous vs. Asynchronous Processing

| Tiêu chí | Synchronous (Đồng bộ) | Asynchronous (Bất đồng bộ qua Queue) |
| :--- | :--- | :--- |
| **Trải nghiệm user** | Phải chờ xử lý xong mới nhận phản hồi | Phản hồi tức thì ("Đang xử lý"), tác vụ chạy nền |
| **Độ chịu tải (Spike)** | Server dễ quá tải/sập khi request dồn dập | *Queue* đóng vai trò bộ đệm (*buffer*), giúp *workers* xử lý đều đặn |
| **Độ phức tạp** | Đơn giản, dễ debug | Phức tạp hơn (quản lý broker, retry, idempotency, dead-letter queue) |
| **Phù hợp với** | Tác vụ nhẹ, cần kết quả ngay lập tức (đăng nhập, kiểm tra tồn kho) | Gửi email/thông báo, xử lý video/ảnh, xuất báo cáo, fan-out |

### Disadvantage(s): Asynchronism

* Các tác vụ tính toán nhẹ hoặc luồng thời gian thực (*realtime workflows*) nên dùng xử lý đồng bộ, vì đưa *queues* vào sẽ làm tăng độ trễ và độ phức tạp không cần thiết.

### Source(s) and further reading

* [It's all a numbers game](https://www.youtube.com/watch?v=1KRYH75wgy4)
* [Applying back pressure when overloaded](http://mechanical-sympathy.blogspot.com/2012/05/apply-back-pressure-when-overloaded.html)
* [Little's law](https://en.wikipedia.org/wiki/Little%27s_law)

---

## Communication

<p align="center">
  <img src="images/5KeocQs.jpg">
  <br/>
  <i><a href="http://www.escotal.com/osilayer.html">Source: OSI 7 layer model</a></i>
</p>

### Hypertext Transfer Protocol (HTTP)

**HTTP** là giao thức ở tầng ứng dụng (*application layer*) hoạt động theo mô hình *request/response* để mã hóa và truyền dữ liệu giữa *client* và *server*, dựa trên các giao thức tầng dưới như **TCP** và **UDP**.

| Verb | Mô tả | Idempotent* | Safe | Cacheable |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | Đọc dữ liệu một *resource* | Có | Có | Có |
| `POST` | Tạo mới *resource* hoặc kích hoạt tiến trình xử lý dữ liệu | Không | Không | Có (nếu response có thông tin *freshness*) |
| `PUT` | Tạo mới hoặc thay thế toàn bộ *resource* | Có | Không | Không |
| `PATCH` | Cập nhật một phần *resource* | Không | Không | Có (nếu response có thông tin *freshness*) |
| `DELETE` | Xóa một *resource* | Có | Không | Không |

*\*Idempotent: Gọi lặp lại nhiều lần vẫn cho cùng một trạng thái/kết quả như gọi 1 lần.*

### Transmission Control Protocol (TCP) vs. User Datagram Protocol (UDP)

<p align="center">
  <img src="images/JdAsdvG.jpg">
  <br/>
  <i><a href="http://www.wildbunny.co.uk/blog/2012/10/09/how-to-make-a-multi-player-game-part-1/">Source: How to make a multiplayer game</a></i>
</p>

* **TCP** là giao thức hướng kết nối (*connection-oriented*, thiết lập bằng *handshake*). Mọi gói tin gửi đi được đảm bảo tới đích **đúng thứ tự và không bị lỗi** nhờ *sequence numbers*, *checksum*, *acknowledgement (ACK)*, tự động gửi lại (*retransmission*), *flow control* và *congestion control*.
  * **Trade-off:** Độ tin cậy cao nhưng tạo ra độ trễ và tốn bộ nhớ khi giữ nhiều kết nối mở (cần dùng **[Connection Pooling](https://en.wikipedia.org/wiki/Connection_pool)**). Phù hợp cho Web, Database, Email (SMTP), FTP, SSH.

<p align="center">
  <img src="images/yzDrJtA.jpg">
  <br/>
  <i><a href="http://www.wildbunny.co.uk/blog/2012/10/09/how-to-make-a-multi-player-game-part-1/">Source: How to make a multiplayer game</a></i>
</p>

* **UDP** là giao thức phi kết nối (*connectionless*). Các *datagrams* có thể tới đích **sai thứ tự hoặc bị mất** và không có *congestion control*.
  * **Trade-off:** Hiệu quả hơn và đạt *latency* thấp nhất do bỏ qua các bước kiểm tra của TCP; hỗ trợ *broadcast* (như DHCP). Phù hợp cho các tác vụ *real-time* nơi "dữ liệu đến trễ còn tệ hơn mất dữ liệu" như VoIP, Video Call, Livestream, Game Online.

### Remote Procedure Call (RPC) vs. Representational State Transfer (REST)

<p align="center">
  <img src="images/iF4Mkb5.png">
  <br/>
  <i><a href="http://www.puncsky.com/blog/2016-02-13-crack-the-system-design-interview">Source: Crack the system design interview</a></i>
</p>

* **RPC** *(ví dụ: gRPC/Protobuf, Thrift, Avro)* cho phép *client* gọi một hàm/thủ tục thực thi trên *remote server* giống như gọi hàm cục bộ (*local call*). Tập trung vào **hành vi (*exposing behaviors*)**, tốc độ rất cao nên thường dùng cho **giao tiếp nội bộ giữa các Microservices**.
  * **Nhược điểm:** *Client* bị gắn chặt (*tightly coupled*) với *service implementation*, khó *debug* và khó tận dụng *HTTP caching* có sẵn.
* **REST** là phong cách kiến trúc *stateless* sử dụng **URI** để định danh tài nguyên (*exposing data*), kết hợp các *HTTP verbs* (`GET`, `POST`, `PUT`, `DELETE`, `PATCH`) và *HTTP status codes* chuẩn. Dễ *cache*, giảm sự phụ thuộc giữa *client/server* nên rất phổ biến cho **Public APIs**.
  * **Nhược điểm:** Dễ gặp tình trạng *over-fetching* (trả thừa dữ liệu cho client cũ) hoặc *multiple round trips* khi cần lấy dữ liệu lồng nhau nhiều cấp (ví dụ: lấy bài blog + danh sách comment).

### Bảng so sánh nhanh: REST vs. RPC (gRPC) vs. GraphQL vs. WebSockets

| Giao thức / Style | Đặc điểm chính | Điểm mạnh | Phù hợp nhất cho |
| :--- | :--- | :--- | :--- |
| **REST** | Dựa trên HTTP + JSON + Resource URI, *stateless* | Chuẩn phổ biến nhất, dễ *cache* qua CDN/proxy, *loose coupling* | Public APIs, CRUD chuẩn, tích hợp đối tác bên ngoài |
| **RPC / gRPC** | Hợp đồng chặt (Protobuf), truyền nhị phân, chạy trên HTTP/2 | Payload siêu nhẹ, *latency* cực thấp, hỗ trợ *streaming* 2 chiều | Giao tiếp nội bộ tốc độ cao giữa các **Microservices** |
| **GraphQL** | *Client* tự chỉ định chính xác các trường dữ liệu cần lấy qua 1 endpoint | Tránh *over-fetching* và giảm số lần *round trips* trên mobile | BFF (Backend for Frontend), màn hình tổng hợp nhiều nguồn dữ liệu |
| **WebSockets** | Kết nối TCP hai chiều (*full-duplex*) giữ mở liên tục | Server chủ động đẩy dữ liệu (*push*) xuống client với độ trễ cực thấp | Chat real-time, bảng giá chứng khoán, thông báo trực tiếp, game |

### Source(s) and further reading

* [Networking for game programming (TCP vs UDP)](https://gafferongames.com/post/udp_vs_tcp/)
* [Do you really know why you prefer REST over RPC](https://apihandyman.io/do-you-really-know-why-you-prefer-rest-over-rpc/)
* [Difference between HTTP and TCP](https://www.quora.com/What-is-the-difference-between-HTTP-protocol-and-TCP-protocol)

---

## Bản quyền & Ghi nhận nguồn (Credits & License)

* Tài liệu gốc được biên soạn bởi **Donne Martin** tại [donnemartin/system-design-primer](https://github.com/donnemartin/system-design-primer).
* Nội dung tài liệu tuân thủ giấy phép gốc **Creative Commons Attribution 4.0 International License (CC BY 4.0)**.
