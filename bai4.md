# BÀI 4: TÍCH HỢP - THIẾT KẾ CHATMEMORY BỀN VỮNG (PERSISTENT MEMORY) CHO BOOKING AGENT

## 1. Giải pháp thiết kế và phân tách phiên chat

### 1.1. Vấn đề của InMemoryChatMemory

Trong môi trường Local, `InMemoryChatMemory` có thể đáp ứng tốt vì toàn bộ lịch sử hội thoại được lưu trực tiếp trong RAM của một JVM.

Tuy nhiên, khi hệ thống R-Hotels triển khai trên Kubernetes với nhiều Pods phía sau Load Balancer, cách lưu trữ này phát sinh hai vấn đề:

* Mỗi Pod có một vùng RAM riêng nên không thể dùng chung lịch sử hội thoại.
* Request thứ nhất có thể vào Pod A nhưng request tiếp theo có thể được Load Balancer chuyển sang Pod B.
* Pod B không biết lịch sử mà Pod A đã lưu.
* Khi Pod restart hoặc được thay thế, dữ liệu trong RAM bị mất hoàn toàn.

Vì vậy, cần thay thế `InMemoryChatMemory` bằng cơ chế lưu trữ tập trung trên MySQL thông qua JDBC.

Spring AI hiện cung cấp `JdbcChatMemoryRepository` để lưu Chat Memory vào cơ sở dữ liệu quan hệ. `MessageChatMemoryAdvisor` sẽ lấy lịch sử dựa trên `conversationId` và đưa các message trước đó vào context của request hiện tại.

### 1.2. Kiến trúc đề xuất

```text
                    Client
                      |
                      | conversationId
                      v
              +----------------+
              | Load Balancer  |
              +----------------+
                 /     |     \
                /      |      \
               v       v       v
          +-------+ +-------+ +-------+
          | Pod A | | Pod B | | Pod C |
          +-------+ +-------+ +-------+
              |         |         |
              +---------+---------+
                        |
                        v
                +---------------+
                |  ChatClient   |
                |       +       |
                | MessageChat   |
                | MemoryAdvisor |
                +---------------+
                        |
                        v
                +---------------+
                | JdbcChatMemory|
                | Repository    |
                +---------------+
                        |
                        v
                +---------------+
                |    MySQL      |
                | SPRING_AI_    |
                | CHAT_MEMORY   |
                +---------------+
```

Điểm quan trọng là **Pod không giữ lịch sử hội thoại trong RAM**. Tất cả Pod đều truy cập cùng một MySQL.

---

## 2. Phân tách phiên chat bằng conversationId

Mỗi cuộc hội thoại được xác định bằng một `conversationId`.

Ví dụ:

```text
conversationId = 550e8400-e29b-41d4-a716-446655440000
```

Client có thể gửi:

```http
POST /api/chat?conversationId=550e8400-e29b-41d4-a716-446655440000
```

Nếu đây là lần đầu khách hàng chat và chưa có `conversationId`, Backend tự tạo UUID:

```java
UUID.randomUUID().toString()
```

Sau đó sử dụng UUID này làm Session ID.

Việc sử dụng `conversationId` là rất quan trọng vì `MessageChatMemoryAdvisor` yêu cầu conversation ID khi truy xuất Chat Memory. Nếu không truyền ID, Spring AI sẽ không biết cần lấy lịch sử của cuộc hội thoại nào.

### Luồng xử lý

```text
Client gửi request
       |
       v
Có conversationId?
   /           \
 Có             Không
 |               |
 |          Tạo UUID mới
 |               |
 +-------+-------+
         |
         v
chat_memory_conversation_id
         |
         v
MessageChatMemoryAdvisor
         |
         v
Tìm lịch sử trong MySQL
         |
         v
Gửi context + câu hỏi cho LLM
         |
         v
Lưu message mới vào MySQL
         |
         v
Trả response + conversationId
```

---

# 3. Mã nguồn Java

## 3.1. Dependency

Với Spring AI phiên bản hiện tại, có thể sử dụng module JDBC Chat Memory:

### Gradle

```gradle
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-chat-memory-repository-jdbc'
    implementation 'org.springframework.boot:spring-boot-starter-jdbc'
    runtimeOnly 'com.mysql:mysql-connector-j'
}
```

Spring AI cung cấp sẵn `JdbcChatMemoryRepository` và hỗ trợ MySQL thông qua dialect JDBC.

---

# 4. Cấu hình DatabaseChatMemoryConfig

Tạo file:

```text
src/main/java/com/rhotels/config/DatabaseChatMemoryConfig.java
```

```java
package com.rhotels.config;

import org.springframework.ai.chat.memory.ChatMemory;
import org.springframework.ai.chat.memory.MessageWindowChatMemory;
import org.springframework.ai.chat.memory.repository.ChatMemoryRepository;
import org.springframework.ai.chat.memory.repository.jdbc.JdbcChatMemoryRepository;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.client.advisor.MessageChatMemoryAdvisor;
import org.springframework.ai.chat.model.ChatModel;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.jdbc.core.JdbcTemplate;

@Configuration
public class DatabaseChatMemoryConfig {

    /**
     * Repository lưu Chat Memory trực tiếp vào MySQL.
     */
    @Bean
    public ChatMemoryRepository jdbcChatMemoryRepository(
            JdbcTemplate jdbcTemplate) {

        return JdbcChatMemoryRepository.builder()
                .jdbcTemplate(jdbcTemplate)
                .build();
    }

    /**
     * ChatMemory sử dụng JDBC Repository.
     *
     * MessageWindowChatMemory giúp giới hạn số lượng
     * message được đưa vào context của LLM.
     */
    @Bean
    public ChatMemory jdbcChatMemory(
            ChatMemoryRepository jdbcChatMemoryRepository) {

        return MessageWindowChatMemory.builder()
                .chatMemoryRepository(jdbcChatMemoryRepository)
                .maxMessages(20)
                .build();
    }

    /**
     * ChatClient sử dụng MessageChatMemoryAdvisor
     * để tự động lấy và lưu lịch sử hội thoại.
     */
    @Bean
    public ChatClient chatClient(
            ChatModel chatModel,
            ChatMemory jdbcChatMemory) {

        return ChatClient.builder(chatModel)
                .defaultAdvisors(
                        MessageChatMemoryAdvisor
                                .builder(jdbcChatMemory)
                                .build()
                )
                .build();
    }
}
```

`JdbcChatMemoryRepository` sử dụng `JdbcTemplate` để lưu message vào database. `MessageWindowChatMemory` quản lý cửa sổ message được giữ lại, còn `MessageChatMemoryAdvisor` chịu trách nhiệm lấy lịch sử và đưa vào request gửi cho LLM.

---

# 5. REST Controller

Tạo file:

```text
src/main/java/com/rhotels/controller/ChatController.java
```

```java
package com.rhotels.controller;

import java.util.UUID;

import org.springframework.ai.chat.memory.ChatMemory;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/chat")
public class ChatController {

    private final ChatClient chatClient;

    public ChatController(ChatClient chatClient) {
        this.chatClient = chatClient;
    }

    @PostMapping
    public ResponseEntity<ChatResponse> chat(
            @RequestParam(required = false) String conversationId,
            @RequestBody ChatRequest request) {

        /*
         * Nếu Client chưa gửi conversationId,
         * tạo một UUID mới cho cuộc hội thoại.
         */
        if (conversationId == null || conversationId.isBlank()) {
            conversationId = UUID.randomUUID().toString();
        }

        /*
         * Gửi câu hỏi tới ChatClient.
         *
         * ChatMemory.CONVERSATION_ID chính là key
         * mà MessageChatMemoryAdvisor sử dụng để
         * xác định lịch sử của cuộc hội thoại.
         */
        String answer = chatClient
                .prompt()
                .user(request.message())
                .advisors(advisor -> advisor.param(
                        ChatMemory.CONVERSATION_ID,
                        conversationId
                ))
                .call()
                .content();

        /*
         * Trả conversationId về cho Client để Client
         * sử dụng cho các request tiếp theo.
         */
        return ResponseEntity.ok(
                new ChatResponse(
                        conversationId,
                        answer
                )
        );
    }

    public record ChatRequest(
            String message
    ) {
    }

    public record ChatResponse(
            String conversationId,
            String answer
    ) {
    }
}
```

Spring AI yêu cầu `ChatMemory.CONVERSATION_ID` khi sử dụng các memory advisor. `MessageChatMemoryAdvisor` sử dụng ID này để xác định conversation cần đọc và cập nhật.

---

# 6. Cấu hình MySQL

Trong `application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/rhotels
spring.datasource.username=root
spring.datasource.password=123456

spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

spring.ai.chat.memory.repository.jdbc.initialize-schema=always
```

Trong môi trường Production nếu sử dụng Flyway/Liquibase để quản lý database, nên đặt:

```properties
spring.ai.chat.memory.repository.jdbc.initialize-schema=never
```

và quản lý bảng bằng migration.

Spring AI hỗ trợ các chế độ `embedded`, `always` và `never` cho việc khởi tạo schema JDBC Chat Memory.

---

# 7. Bảng dữ liệu Chat Memory

Spring AI sử dụng bảng:

```text
SPRING_AI_CHAT_MEMORY
```

Bảng lưu thông tin của từng message và liên kết chúng với `conversation_id`.

Có thể hình dung:

| conversation_id | message_type | content                    |
| --------------- | ------------ | -------------------------- |
| conv-001        | USER         | Tôi muốn đặt phòng         |
| conv-001        | ASSISTANT    | Bạn muốn đặt phòng ở đâu?  |
| conv-001        | USER         | Tôi muốn đặt ở Hà Nội      |
| conv-001        | ASSISTANT    | Bạn muốn đặt ngày nào?     |
| conv-002        | USER         | Tôi muốn đặt phòng Đà Nẵng |

Như vậy:

```text
conv-001
    ├── USER
    ├── ASSISTANT
    ├── USER
    └── ASSISTANT

conv-002
    └── USER
```

Hai cuộc hội thoại hoàn toàn độc lập với nhau.

Ở các phiên bản Spring AI mới, bảng JDBC Chat Memory có thêm `sequence_id` để đảm bảo thứ tự message ổn định, đặc biệt quan trọng với MySQL vì độ chính xác timestamp có thể khiến các message cùng thời điểm bị sắp xếp không xác định.

---

# 8. Ví dụ sử dụng API

## Request lần đầu

Client chưa có `conversationId`:

```http
POST /api/chat
Content-Type: application/json
```

```json
{
    "message": "Tôi muốn đặt phòng tại Hà Nội"
}
```

Backend tự tạo:

```text
conversationId =
550e8400-e29b-41d4-a716-446655440000
```

Response:

```json
{
    "conversationId": "550e8400-e29b-41d4-a716-446655440000",
    "answer": "Tất nhiên. Bạn muốn đặt phòng vào ngày nào?"
}
```

---

## Request lần thứ hai

Client giữ lại `conversationId` và gửi lại:

```http
POST /api/chat?conversationId=550e8400-e29b-41d4-a716-446655440000
Content-Type: application/json
```

```json
{
    "message": "Tôi muốn ở 3 đêm"
}
```

Backend sẽ sử dụng:

```text
conversationId
       ↓
MySQL
       ↓
Lấy lịch sử cũ
       ↓
MessageChatMemoryAdvisor
       ↓
LLM
```

Do đó AI có thể hiểu rằng câu:

> "Tôi muốn ở 3 đêm"

đang tiếp tục cuộc hội thoại đặt phòng trước đó.

---

# 9. Cơ chế hoạt động khi Scale-out

Giả sử hệ thống có 3 Kubernetes Pods:

```text
                 Load Balancer
                /      |      \
               /       |       \
           Pod A     Pod B     Pod C
             |         |         |
             +---------+---------+
                       |
                       v
                    MySQL
```

Khách hàng gửi request 1:

```text
Request 1
    ↓
Pod A
    ↓
MySQL
    ↓
conversationId = conv-001
```

Request 2 có thể bị Load Balancer chuyển sang Pod C:

```text
Request 2
    ↓
Pod C
    ↓
conversationId = conv-001
    ↓
MySQL
    ↓
Đọc lịch sử conv-001
```

Pod C không cần biết Pod A đã xử lý request trước đó.

Đây chính là ưu điểm quan trọng của việc đưa Chat Memory ra khỏi RAM của từng JVM.

---

# 10. Vì sao giải pháp này giải quyết được vấn đề?

### 10.1. Không phụ thuộc vào Pod

`InMemoryChatMemory`:

```text
Pod A → RAM A
Pod B → RAM B
Pod C → RAM C
```

Các Pod không chia sẻ memory.

Trong khi đó:

```text
Pod A ─┐
Pod B ─┼──→ MySQL
Pod C ─┘
```

Tất cả Pod cùng truy cập một nguồn dữ liệu trung tâm.

---

### 10.2. Không mất dữ liệu khi restart

Với InMemory:

```text
Server restart
      ↓
RAM bị xóa
      ↓
Chat Memory mất
```

Với JDBC:

```text
Server restart
      ↓
Pod mới được tạo
      ↓
Kết nối MySQL
      ↓
Đọc lại conversationId
      ↓
Lịch sử vẫn còn
```

Do lịch sử nằm trong database nên việc restart hoặc thay thế Pod không làm mất Chat Memory.

---

### 10.3. Session được phân tách

Giả sử có:

```text
User A → conversationId = A123
User B → conversationId = B456
```

Khi User A gửi message:

```text
A123 → chỉ lấy lịch sử A123
```

Khi User B gửi message:

```text
B456 → chỉ lấy lịch sử B456
```

Vì vậy lịch sử hội thoại không bị trộn giữa các session.

---

# 11. Cơ chế đồng bộ dữ liệu

Quá trình đồng bộ có thể mô tả như sau:

```text
Client
  |
  | conversationId + message
  v
REST Controller
  |
  | ChatMemory.CONVERSATION_ID
  v
MessageChatMemoryAdvisor
  |
  +---- Đọc lịch sử ----> MySQL
  |
  +---- Gửi context ----> LLM
  |
  +---- Lưu message ----> MySQL
```

MySQL trở thành **nguồn dữ liệu dùng chung (Shared Persistent Storage)** của toàn bộ các backend instances.

Do đó hệ thống không cần:

* Sticky Session.
* Ghi nhớ session trong RAM.
* Đồng bộ RAM giữa các Pods.
* Phụ thuộc vào một server cụ thể.

Load Balancer có thể tự do phân phối request tới bất kỳ Pod nào.

---

# 12. Một lưu ý quan trọng về Session-safety

Trong hệ thống thực tế, chỉ có `conversationId` là chưa đủ để đảm bảo bảo mật tuyệt đối.

Ví dụ:

```text
User A:
conversationId = abc123

User B:
biết được abc123
```

Nếu API chỉ kiểm tra `conversationId`, User B có thể thử truy cập conversation của User A.

Vì vậy Production nên kết hợp:

```text
Authenticated User ID
        +
conversationId
```

Ví dụ:

```text
user_id = 1001
conversation_id = abc123
```

Backend cần kiểm tra:

```text
conversationId abc123
        ↓
Có thuộc user_id 1001?
        ↓
       Có
        ↓
Cho phép truy cập
```

Không nên tin tưởng hoàn toàn `conversationId` do Client gửi lên.

---

# 13. Kết luận

Giải pháp sử dụng `JdbcChatMemoryRepository` kết hợp với `MessageWindowChatMemory` và `MessageChatMemoryAdvisor` giúp R-Hotels chuyển từ mô hình Chat Memory trong RAM sang mô hình lưu trữ bền vững trên MySQL.

Kiến trúc này có các ưu điểm:

* **Persistent:** Lịch sử không mất khi Pod restart.
* **Scale-out:** Nhiều Kubernetes Pods có thể dùng chung Chat Memory.
* **Session-safe:** Mỗi conversation được xác định bằng `conversationId` riêng.
* **Load Balancer friendly:** Không cần Sticky Session.
* **Centralized:** MySQL trở thành nguồn dữ liệu Chat Memory dùng chung.
* **Maintainable:** Việc quản lý Chat Memory được tách khỏi Controller thông qua `MessageChatMemoryAdvisor`.

Mô hình cuối cùng:

```text
             CLIENT
                |
                | conversationId
                v
        +----------------+
        | Load Balancer  |
        +----------------+
          /      |      \
         v       v       v
      Pod A    Pod B    Pod C
         \       |       /
          \      |      /
           v     v     v
        MessageChatMemory
             Advisor
                |
                v
      JdbcChatMemoryRepository
                |
                v
             MySQL
                |
                v
   SPRING_AI_CHAT_MEMORY
```

Nhờ đó, AI Booking Agent có thể duy trì ngữ cảnh hội thoại ổn định ngay cả khi hệ thống được triển khai trên nhiều máy chủ và nhiều Kubernetes Pods.

**Tài liệu tham khảo:** Spring AI Chat Memory Documentation.
