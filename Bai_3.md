# BÀI 3: Thực hành Refactor & Nâng cấp Giao dịch (Refinement Process)

## 1. Phân tích các lỗ hổng nghiêm trọng của đoạn code thô ban đầu

Đoạn code ban đầu do lập trình viên tập sự viết chứa nhiều lỗi thiết kế hệ thống nghiêm trọng, có thể dẫn đến hậu quả mất mát dữ liệu tài chính hoặc treo hệ thống:

```java
public void placeOrder(Order order) {
    // Trừ kho
    for (OrderItem item : order.getItems()) {
        Product product = inventoryRepository.findById(item.getProductId()).orElse(null);
        product.setStock(product.getStock() - item.getQuantity());
        inventoryRepository.save(product);
    }
    // Thanh toán qua Gateway
    paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());
    // Lưu đơn hàng
    orderRepository.save(order);
}
```

### Các lỗ hổng cụ thể:
1.  **Thiếu Quản lý Giao dịch (Transaction Management):**
    *   Không có annotation `@Transactional` của Spring. Khi `paymentGateway.charge()` bị lỗi và ném ra exception, hoặc khi `orderRepository.save(order)` thất bại, việc trừ kho đã được lưu xuống database thông qua `inventoryRepository.save()` trong vòng lặp trước đó. Điều này tạo ra hiện tượng **Thất thoát kho hàng (Inventory Leakage)**: sản phẩm bị giảm số lượng trong kho nhưng đơn hàng chưa hề được thanh toán hay tạo thành công.
2.  **Lỗi Null Pointer Exception (NPE) tiềm ẩn:**
    *   Đoạn code dùng `.orElse(null)` khi tìm kiếm sản phẩm. Nếu một mã hàng trong đơn hàng không tồn tại trong DB, biến `product` sẽ là `null`. Việc gọi `product.getStock()` ngay dòng tiếp theo sẽ lập tức làm sập luồng xử lý bằng một exception `NullPointerException` mà không có thông báo nghiệp vụ rõ ràng.
3.  **Không kiểm tra số lượng tồn kho (Race Condition / Negative Stock):**
    *   Hệ thống trừ trực tiếp mà không so sánh: `product.setStock(product.getStock() - item.getQuantity())`. Nếu kho chỉ còn 2 sản phẩm nhưng khách hàng mua 5 sản phẩm, hệ thống vẫn cho phép mua và lượng tồn kho sẽ bị ghi âm (`-3`). Đồng thời, không có cơ chế ngăn chặn tranh chấp ghi (Race Condition) khi nhiều người mua cùng lúc.
4.  **Thiếu cơ chế xử lý ngoại lệ nghiệp vụ (Business Exceptions):**
    *   Các lỗi thanh toán từ Gateway bên thứ ba có thể là lỗi kết nối mạng hoặc thẻ hết tiền. Việc gọi trực tiếp mà không bao bọc và phân tích lỗi sẽ làm lộ thông tin kỹ thuật nhạy cảm ra ngoài và không thông báo đúng lỗi cho người dùng.
5.  **Thiếu ghi log (No Logging):**
    *   Hệ thống không ghi nhận bất kỳ dấu vết nào (Audit Trail) khi xử lý đơn hàng. Khi xảy ra sự cố, vận hành viên không thể điều tra xem đơn hàng thất bại ở bước trừ kho, bước thanh toán hay bước lưu DB.
6.  **Trả về kiểu `void` thiếu thông tin:**
    *   Phương thức trả về `void` khiến controller hoặc client gọi API không biết được mã giao dịch thanh toán hoặc thông tin xác nhận sau khi đặt hàng thành công.

---

## 2. Chi tiết nội dung 3 lượt Prompt tương ứng với 3 vòng cải tiến

Để hướng dẫn AI nâng cấp đoạn code thô trên lên cấp độ doanh nghiệp, chúng ta áp dụng quy trình **Refinement Chain** qua 3 vòng như sau:

### Vòng 1 (Robustness) - Đảm bảo tính an toàn dữ liệu đầu vào và nghiệp vụ
*   **Mục tiêu:** Khắc phục các lỗi validation, kiểm tra tồn kho và bao bọc ngoại lệ nghiệp vụ.
*   **Nội dung Prompt:**
    ```text
    Bạn đang thực hiện nhiệm vụ Refactor code Java. Đây là lượt chat Vòng 1 trong chuỗi Refinement.
    Hãy cải tiến phương thức `placeOrder` của lớp `OrderPlacementService` dưới đây để tăng tính an toàn (Robustness):
    1. Kiểm tra tính hợp lệ của dữ liệu đầu vào (Order, OrderItems không được null hoặc rỗng).
    2. Kiểm tra sự tồn tại của sản phẩm trong kho. Nếu không tìm thấy sản phẩm, hãy ném ngoại lệ `ProductNotFoundException`.
    3. Kiểm tra số lượng sản phẩm tồn kho. Nếu sản phẩm hết hàng hoặc số lượng mua vượt quá lượng tồn kho, hãy ném ngoại lệ `OutOfStockException`.
    4. Bắt các ngoại lệ phát sinh khi gọi cổng thanh toán `paymentGateway.charge()`. Nếu thanh toán thất bại, ném ngoại lệ `PaymentFailedException` kèm thông tin chi tiết.
    
    Hãy viết các lớp Exception tùy chỉnh (Custom Exceptions) này dưới dạng RuntimeException.
    ```

### Vòng 2 (Maintainability & Clean Code) - Quản lý giao dịch và Ghi Log hệ thống
*   **Mục tiêu:** Đảm bảo tính toàn vẹn dữ liệu (ACID) và khả năng giám sát hệ thống.
*   **Nội dung Prompt:**
    ```text
    Đây là lượt chat Vòng 2 trong chuỗi Refinement. Dựa trên code đã tối ưu ở Vòng 1, hãy thực hiện nâng cấp tiếp theo:
    1. Đưa vào quản lý giao dịch bằng cách sử dụng annotation `@Transactional` (Spring Framework) cho phương thức `placeOrder`. Hãy giải thích tại sao cơ chế này đảm bảo được tính Atomicity (nguyên tử) - nếu thanh toán lỗi thì số lượng tồn kho phải được rollback hoàn trả lại.
    2. Áp dụng thư viện Lombok để tự động generate Constructor (`@RequiredArgsConstructor`) thay vì tiêm thủ công.
    3. Tích hợp Logger sử dụng `@Slf4j` của Lombok. Thực hiện ghi log chi tiết ở cấp độ INFO trước và sau mỗi bước quan trọng (Bắt đầu xử lý, Trừ kho thành công, Thanh toán thành công, Đơn hàng hoàn tất).
    4. Ghi log lỗi cấp độ ERROR tại các khối catch trước khi ném các ngoại lệ nghiệp vụ đi.
    ```

### Vòng 3 (Context-specific Tuning) - Chuẩn hóa đầu ra và Viết Unit Test với Mockito
*   **Mục tiêu:** Định dạng phản hồi nghiệp vụ đầu ra và viết kịch bản kiểm thử tự động toàn diện.
*   **Nội dung Prompt:**
    ```text
    Đây là lượt chat Vòng 3 (vòng cuối cùng) trong chuỗi Refinement. Hãy hoàn thiện mã nguồn bằng cách:
    1. Thay vì trả về `void`, hãy cấu trúc một lớp kết quả trả về `OrderPlacementResult` chứa các trường thông tin: `orderId`, `transactionId` từ Gateway, trạng thái đặt hàng (Enum: SUCCESS, FAILED) và thời gian hoàn tất.
    2. Viết một class kiểm thử JUnit 5 (`OrderPlacementServiceTest`) sử dụng Mockito (`mockito-junit-jupiter`).
    3. Trong class Test, viết test case cụ thể kiểm thử kịch bản: Thanh toán thất bại.
       - Mock `inventoryRepository` trả về sản phẩm hợp lệ và cho phép trừ kho.
       - Mock `paymentGateway.charge()` ném ra một lỗi runtime.
       - Xác nhận rằng phương thức `placeOrder` sẽ ném ra ngoại lệ `PaymentFailedException`.
       - Đảm bảo rằng ngoại lệ này được ném ra để Spring Transaction manager kích hoạt cơ chế rollback kho (giải thích cách mock kiểm tra xem rollback diễn ra).
    
    Hãy cung cấp toàn bộ mã nguồn hoàn chỉnh sau 3 vòng cải tiến cho cả Service, Exception, Result và Test class.
    ```

---

## 3. Minh chứng chạy thực tế (Text log phản hồi ở lượt chat cuối cùng)

Dưới đây là toàn bộ phản hồi từ AI chứa mã nguồn Java đã tối ưu hoàn chỉnh cùng với Unit Test Mockito:

***

### PHẢN HỒI CỦA AI (Lượt chat cuối cùng):

Chào bạn, tôi đã tổng hợp và hoàn thiện toàn bộ mã nguồn Java của dịch vụ `OrderPlacementService` cùng các lớp hỗ trợ và JUnit Test Mockito sau chuỗi 3 vòng cải tiến. 

Dưới đây là mã nguồn chuẩn Production-ready:

---

### A. Định nghĩa các Custom Exceptions & DTO đầu ra

#### File: `ProductNotFoundException.java`
```java
package com.speedycart.exception;

public class ProductNotFoundException extends RuntimeException {
    public ProductNotFoundException(String message) {
        super(message);
    }
}
```

#### File: `OutOfStockException.java`
```java
package com.speedycart.exception;

public class OutOfStockException extends RuntimeException {
    public OutOfStockException(String message) {
        super(message);
    }
}
```

#### File: `PaymentFailedException.java`
```java
package com.speedycart.exception;

public class PaymentFailedException extends RuntimeException {
    public PaymentFailedException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

#### File: `OrderPlacementResult.java` (Kết quả phản hồi)
```java
package com.speedycart.dto;

import lombok.Builder;
import lombok.Value;
import java.time.LocalDateTime;

@Value
@Builder
public class OrderPlacementResult {
    String orderId;
    String transactionId;
    OrderStatus status;
    LocalDateTime completedAt;

    public enum OrderStatus {
        SUCCESS, FAILED
    }
}
```

---

### B. Mã nguồn Service đã được Refactor tối ưu

#### File: `OrderPlacementService.java`
```java
package com.speedycart.service;

import com.speedycart.dto.OrderPlacementResult;
import com.speedycart.exception.OutOfStockException;
import com.speedycart.exception.PaymentFailedException;
import com.speedycart.exception.ProductNotFoundException;
import com.speedycart.model.Order;
import com.speedycart.model.OrderItem;
import com.speedycart.model.Product;
import com.speedycart.repository.InventoryRepository;
import com.speedycart.repository.OrderRepository;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.time.LocalDateTime;
import java.util.UUID;

@Slf4j
@Service
@RequiredArgsConstructor
public class OrderPlacementService {

    private final InventoryRepository inventoryRepository;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;

    /**
     * Thực hiện đặt đơn hàng.
     * Sử dụng @Transactional để đảm bảo tính nguyên tử (Atomicity): 
     * Nếu có bất kỳ RuntimeException nào xảy ra (như OutOfStock hoặc PaymentFailed),
     * tất cả các thao tác thay đổi cơ sở dữ liệu (cập nhật tồn kho) sẽ được tự động rollback.
     */
    @Transactional(rollbackFor = Exception.class)
    public OrderPlacementResult placeOrder(Order order) {
        // Vòng 1: Kiểm tra dữ liệu đầu vào rỗng/null
        if (order == null) {
            log.error("Yêu cầu đặt hàng bị từ chối: Đơn hàng null.");
            throw new IllegalArgumentException("Đơn hàng không được để trống (null).");
        }
        if (order.getItems() == null || order.getItems().isEmpty()) {
            log.error("Yêu cầu đặt hàng bị từ chối: Danh sách sản phẩm rỗng. Order ID: {}", order.getId());
            throw new IllegalArgumentException("Giỏ hàng phải chứa ít nhất một mặt hàng.");
        }

        log.info("Bắt đầu xử lý đặt hàng cho khách hàng: {}, Order ID: {}", order.getCustomerId(), order.getId());

        // 1. Trừ số lượng sản phẩm trong kho (Inventory)
        for (OrderItem item : order.getItems()) {
            String productId = item.getProductId();
            int qtyToBuy = item.getQuantity();

            log.info("Đang kiểm tra tồn kho cho sản phẩm ID: {}, Số lượng mua: {}", productId, qtyToBuy);

            Product product = inventoryRepository.findById(productId)
                    .orElseThrow(() -> {
                        log.error("Không tìm thấy sản phẩm ID: {} trong kho.", productId);
                        return new ProductNotFoundException("Sản phẩm ID " + productId + " không tồn tại.");
                    });

            if (product.getStock() < qtyToBuy) {
                log.error("Sản phẩm ID: {} không đủ hàng. Tồn kho hiện tại: {}, Yêu cầu: {}", 
                        productId, product.getStock(), qtyToBuy);
                throw new OutOfStockException("Sản phẩm ID " + productId + " đã hết hàng hoặc không đủ tồn kho.");
            }

            // Trừ kho và lưu lại
            product.setStock(product.getStock() - qtyToBuy);
            inventoryRepository.save(product);
            log.info("Cập nhật kho thành công cho sản phẩm ID: {}, Kho còn lại: {}", productId, product.getStock());
        }

        // 2. Thanh toán qua Cổng thanh toán (Payment Gateway)
        String transactionId;
        try {
            log.info("Đang gọi cổng thanh toán xử lý số tiền: {} cho Khách hàng ID: {}", 
                    order.getTotalAmount(), order.getCustomerId());
            
            // charge() trả về mã giao dịch transactionId nếu thành công
            transactionId = paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());
            
            log.info("Thanh toán thành công. Mã giao dịch: {}", transactionId);
        } catch (Exception e) {
            log.error("Giao dịch thanh toán thất bại cho Khách hàng: {}, Số tiền: {}. Lỗi: {}", 
                    order.getCustomerId(), order.getTotalAmount(), e.getMessage());
            // Kích hoạt rollback bằng cách ném RuntimeException
            throw new PaymentFailedException("Cổng thanh toán từ chối giao dịch: " + e.getMessage(), e);
        }

        // 3. Lưu đơn hàng vào Database
        order.setTransactionId(transactionId);
        order.setStatus("PAID");
        orderRepository.save(order);
        log.info("Đã lưu đơn hàng vào DB thành công. Order ID: {}", order.getId());

        // Trả về kết quả xác nhận đặt hàng thành công
        return OrderPlacementResult.builder()
                .orderId(order.getId())
                .transactionId(transactionId)
                .status(OrderPlacementResult.OrderStatus.SUCCESS)
                .completedAt(LocalDateTime.now())
                .build();
    }
}
```

---

### C. Lớp Kiểm thử JUnit 5 Mockito

Lớp kiểm thử này mô phỏng kịch bản **Thanh toán thất bại**. Khi đó, một `PaymentFailedException` được ném ra. Nhờ Spring `@Transactional`, khi Exception này thoát ra khỏi Service, toàn bộ giao dịch cập nhật kho trước đó sẽ bị rollback. 

Chúng ta kiểm chứng tính đúng đắn bằng cách xác nhận Exception được ném ra và không có lệnh lưu đơn hàng nào được kích hoạt.

#### File: `OrderPlacementServiceTest.java`
```java
package com.speedycart.service;

import com.speedycart.exception.PaymentFailedException;
import com.speedycart.model.Order;
import com.speedycart.model.OrderItem;
import com.speedycart.model.Product;
import com.speedycart.repository.InventoryRepository;
import com.speedycart.repository.OrderRepository;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.util.Collections;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class OrderPlacementServiceTest {

    @Mock
    private InventoryRepository inventoryRepository;

    @Mock
    private PaymentGateway paymentGateway;

    @Mock
    private OrderRepository orderRepository;

    @InjectMocks
    private OrderPlacementService orderPlacementService;

    private Order testOrder;
    private Product testProduct;

    @BeforeEach
    void setUp() {
        // Tạo sản phẩm mẫu có sẵn trong kho
        testProduct = new Product();
        testProduct.setId("PROD-001");
        testProduct.setName("Sản phẩm A");
        testProduct.setStock(10); // Kho ban đầu có 10

        // Tạo item đặt mua
        OrderItem orderItem = new OrderItem();
        orderItem.setProductId("PROD-001");
        orderItem.setQuantity(2); // Đặt mua 2 sản phẩm

        // Tạo đơn hàng mẫu
        testOrder = new Order();
        testOrder.setId("ORD-999");
        testOrder.setCustomerId("CUST-111");
        testOrder.setItems(Collections.singletonList(orderItem));
        testOrder.setTotalAmount(new BigDecimal("800000"));
    }

    @Test
    @DisplayName("Đặt hàng thất bại khi Cổng thanh toán báo lỗi - Đảm bảo ném PaymentFailedException")
    void placeOrder_ShouldThrowPaymentFailedException_WhenPaymentGatewayThrowsException() {
        // 1. GIA THUYẾT (Mock các hành vi)
        // Tìm thấy sản phẩm trong kho
        when(inventoryRepository.findById("PROD-001")).thenReturn(Optional.of(testProduct));
        
        // Mô phỏng việc trừ kho thành công
        when(inventoryRepository.save(any(Product.class))).thenReturn(testProduct);

        // Mô phỏng Cổng thanh toán gặp lỗi sập mạng hoặc thẻ hết tiền (ném RuntimeException)
        when(paymentGateway.charge(eq("CUST-111"), any(BigDecimal.class)))
                .thenThrow(new RuntimeException("Kết nối tới cổng thanh toán bị gián đoạn."));

        // 2. THỰC THI & KIỂM CHỨNG
        // Kiểm tra xem phương thức có ném đúng ngoại lệ mong muốn hay không
        PaymentFailedException exception = assertThrows(PaymentFailedException.class, () -> {
            orderPlacementService.placeOrder(testOrder);
        });

        // Xác nhận thông điệp lỗi được chuyển tiếp chính xác
        assertTrue(exception.getMessage().contains("Cổng thanh toán từ chối giao dịch"));
        
        // 3. KIỂM TRA MOCK (Verify)
        // Xác nhận kho đã thực hiện kiểm tra và cập nhật giảm số lượng xuống 8 (10 - 2)
        verify(inventoryRepository, times(1)).findById("PROD-001");
        verify(inventoryRepository, times(1)).save(testProduct);
        assertEquals(8, testProduct.getStock());

        // Xác nhận không lưu đơn hàng vào DB vì luồng xử lý bị ngắt nửa chừng
        verify(orderRepository, never()).save(any(Order.class));
        
        /* 
         * LƯU Ý VỀ ROLLBACK: 
         * Trong Unit Test chạy với Mockito độc lập (không nạp Spring Context), 
         * chúng ta không trực tiếp kiểm chứng được lệnh ROLLBACK trên DB thật. 
         * Tuy nhiên, việc khẳng định phương thức placeOrder() ném ra RuntimeException 
         * (ở đây là PaymentFailedException) chính là điều kiện đủ để Spring Transaction Manager 
         * thực thi rollback toàn bộ database transaction khi chạy thực tế trong Spring Boot container.
         */
    }
}
```

***
*(Kết thúc phản hồi từ AI)*
