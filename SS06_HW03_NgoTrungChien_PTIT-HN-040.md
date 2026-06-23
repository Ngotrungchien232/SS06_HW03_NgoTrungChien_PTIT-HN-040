# BÀI 3: THỰC HÀNH REFACTOR & NÂNG CẤP GIAO DỊCH (REFINEMENT PROCESS - ROBUSTNESS & LOGGING)

---

# THÔNG TIN BÀI TẬP

## Bối cảnh

Sau khi khách hàng hoàn tất việc thanh toán trên SpeedyCart, hệ thống cần:

1. Trừ số lượng sản phẩm trong kho
2. Thực hiện thanh toán qua Payment Gateway
3. Lưu đơn hàng

Lập trình viên tập sự đã viết đoạn mã sau:

```java
public class OrderPlacementService {

    private InventoryRepository inventoryRepository;

    private PaymentGateway paymentGateway;

    private OrderRepository orderRepository;

    public void placeOrder(Order order) {

        for (OrderItem item : order.getItems()) {

            Product product = inventoryRepository
                    .findById(item.getProductId())
                    .orElse(null);

            product.setStock(
                    product.getStock() - item.getQuantity());

            inventoryRepository.save(product);
        }

        paymentGateway.charge(
                order.getCustomerId(),
                order.getTotalAmount());

        orderRepository.save(order);
    }
}
```

Đoạn code trên hoạt động được trong môi trường thử nghiệm nhưng hoàn toàn không đạt tiêu chuẩn Production.

---

# PHẦN 1. PHÂN TÍCH CÁC LỖ HỔNG NGHIÊM TRỌNG

## 1. Null Pointer Exception

```java
Product product = inventoryRepository
        .findById(id)
        .orElse(null);
```

Nếu sản phẩm không tồn tại:

```java
product.setStock(...)
```

sẽ gây:

```text
NullPointerException
```

---

## 2. Không kiểm tra tồn kho

Ví dụ:

```text
Kho còn: 5 sản phẩm
Khách mua: 10 sản phẩm
```

Kết quả:

```java
5 - 10 = -5
```

Tồn kho âm.

Sai nghiệp vụ.

---

## 3. Không kiểm tra Order hợp lệ

Các trường hợp:

```text
order == null

items == null

items.isEmpty()
```

đều không được xử lý.

---

## 4. Không xử lý lỗi thanh toán

Nếu Gateway trả lỗi:

```java
paymentGateway.charge(...)
```

hệ thống không có cơ chế quản lý lỗi.

---

## 5. Không có Transaction

Tình huống:

```text
Bước 1:
Đã trừ kho thành công

Bước 2:
Thanh toán thất bại
```

Kết quả:

```text
Kho bị giảm

Nhưng đơn hàng không tồn tại
```

Dữ liệu không nhất quán.

---

## 6. Không có Logging

Không thể biết:

- Ai đặt hàng
- Thanh toán thất bại ở đâu
- Tồn kho bị trừ bao nhiêu

Khó bảo trì và điều tra lỗi.

---

## 7. Không có Return Object

Phương thức:

```java
void placeOrder(...)
```

Không trả kết quả xử lý.

Khó tích hợp API.

---

# PHẦN 2. REFINEMENT CHAIN

---

# VÒNG 1 - ROBUSTNESS

## Prompt 1

Bạn là Senior Java Backend Engineer.

Hãy refactor đoạn mã OrderPlacementService theo các yêu cầu:

1. Kiểm tra:

- order != null
- items != null
- items không được rỗng

2. Nếu sản phẩm không tồn tại:

Ném ProductNotFoundException.

3. Nếu số lượng tồn kho không đủ:

Ném OutOfStockException.

4. Nếu Payment Gateway phát sinh lỗi:

Ném PaymentFailedException.

5. Không cho phép tồn kho âm.

6. Mã nguồn phải rõ ràng và dễ đọc.

Trả về mã nguồn Java hoàn chỉnh.

---

# VÒNG 2 - MAINTAINABILITY & CLEAN CODE

## Prompt 2

Tiếp tục cải tiến mã nguồn ở vòng trước.

Yêu cầu:

1. Sử dụng Spring Boot.

2. Thêm:

```java
@Transactional
```

để đảm bảo Atomicity.

3. Nếu thanh toán thất bại:

Rollback toàn bộ thay đổi tồn kho.

4. Sử dụng Lombok:

```java
@RequiredArgsConstructor
```

5. Sử dụng:

```java
@Slf4j
```

6. Ghi log:

INFO:

- Bắt đầu đặt hàng
- Kiểm tra tồn kho
- Thanh toán thành công
- Lưu đơn hàng thành công

ERROR:

- Hết hàng
- Thanh toán thất bại
- Lỗi hệ thống

7. Tuân thủ Clean Code.

Trả về phiên bản Production-ready.

---

# VÒNG 3 - CONTEXT SPECIFIC TUNING

## Prompt 3

Tiếp tục cải tiến phiên bản trước.

Yêu cầu:

1. Trả về:

```java
OrderPlacementResult
```

thay vì void.

2. Tạo class:

```java
OrderPlacementResult
```

gồm:

- orderId
- status
- message

3. Viết JUnit 5 Test.

4. Sử dụng Mockito.

5. Mock:

- InventoryRepository
- OrderRepository
- PaymentGateway

6. Viết test case:

Thanh toán thất bại.

Đảm bảo:

- PaymentFailedException được ném ra
- Transaction rollback
- OrderRepository.save() không được gọi

7. Trả về toàn bộ mã nguồn cuối cùng.

---

# PHẦN 3. MINH CHỨNG CHẠY THỰC TẾ

# OrderPlacementResult

```java
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;

@Data
@Builder
@AllArgsConstructor
public class OrderPlacementResult {

    private Long orderId;

    private String status;

    private String message;
}
```

---

# PaymentFailedException

```java
public class PaymentFailedException
        extends RuntimeException {

    public PaymentFailedException(String message) {
        super(message);
    }
}
```

---

# OutOfStockException

```java
public class OutOfStockException
        extends RuntimeException {

    public OutOfStockException(String message) {
        super(message);
    }
}
```

---

# ProductNotFoundException

```java
public class ProductNotFoundException
        extends RuntimeException {

    public ProductNotFoundException(String message) {
        super(message);
    }
}
```

---

# OrderPlacementService (Production Ready)

```java
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
@Slf4j
public class OrderPlacementService {

    private final InventoryRepository inventoryRepository;

    private final PaymentGateway paymentGateway;

    private final OrderRepository orderRepository;

    @Transactional(
            rollbackFor = Exception.class)
    public OrderPlacementResult placeOrder(
            Order order) {

        validateOrder(order);

        log.info(
                "Start processing order for customer={}",
                order.getCustomerId());

        try {

            for (OrderItem item : order.getItems()) {

                Product product =
                        inventoryRepository
                                .findById(
                                        item.getProductId())
                                .orElseThrow(
                                        () ->
                                                new ProductNotFoundException(
                                                        "Product not found: "
                                                                + item.getProductId()));

                if (product.getStock()
                        < item.getQuantity()) {

                    log.error(
                            "Out of stock. productId={}",
                            item.getProductId());

                    throw new OutOfStockException(
                            "Not enough stock");
                }

                product.setStock(
                        product.getStock()
                                - item.getQuantity());

                inventoryRepository.save(product);

                log.info(
                        "Stock updated. productId={}, remaining={}",
                        product.getId(),
                        product.getStock());
            }

            paymentGateway.charge(
                    order.getCustomerId(),
                    order.getTotalAmount());

            log.info(
                    "Payment success. customerId={}",
                    order.getCustomerId());

            Order savedOrder =
                    orderRepository.save(order);

            log.info(
                    "Order saved. orderId={}",
                    savedOrder.getId());

            return OrderPlacementResult
                    .builder()
                    .orderId(savedOrder.getId())
                    .status("SUCCESS")
                    .message("Order placed successfully")
                    .build();

        } catch (PaymentFailedException ex) {

            log.error(
                    "Payment failed: {}",
                    ex.getMessage());

            throw ex;

        } catch (Exception ex) {

            log.error(
                    "Unexpected error",
                    ex);

            throw ex;
        }
    }

    private void validateOrder(Order order) {

        if (order == null) {
            throw new IllegalArgumentException(
                    "Order cannot be null");
        }

        if (order.getItems() == null
                || order.getItems().isEmpty()) {

            throw new IllegalArgumentException(
                    "Order items cannot be empty");
        }
    }
}
```

---

# JUnit Test (Mockito)

```java
import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

import java.math.BigDecimal;
import java.util.List;
import java.util.Optional;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;

import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

@ExtendWith(MockitoExtension.class)
class OrderPlacementServiceTest {

    @Mock
    private InventoryRepository inventoryRepository;

    @Mock
    private PaymentGateway paymentGateway;

    @Mock
    private OrderRepository orderRepository;

    @InjectMocks
    private OrderPlacementService service;

    @Test
    void shouldThrowExceptionWhenPaymentFails() {

        Product product = new Product();

        product.setId(1L);
        product.setStock(10);

        OrderItem item = new OrderItem();

        item.setProductId(1L);
        item.setQuantity(2);

        Order order = new Order();

        order.setCustomerId(100L);
        order.setItems(List.of(item));

        order.setTotalAmount(
                new BigDecimal("500000"));

        when(
                inventoryRepository.findById(1L))
                .thenReturn(
                        Optional.of(product));

        doThrow(
                new PaymentFailedException(
                        "Gateway unavailable"))
                .when(paymentGateway)
                .charge(
                        anyLong(),
                        any());

        assertThrows(
                PaymentFailedException.class,
                () -> service.placeOrder(order));

        verify(
                orderRepository,
                never())
                .save(any());

        verify(
                paymentGateway,
                times(1))
                .charge(
                        anyLong(),
                        any());
    }
}
```

---

# KẾT LUẬN

Sau 3 vòng Refinement:

## Vòng 1

Bổ sung:

- Validation
- OutOfStockException
- ProductNotFoundException
- PaymentFailedException

## Vòng 2

Bổ sung:

- @Transactional
- Lombok
- Logging
- Rollback tự động

## Vòng 3

Bổ sung:

- OrderPlacementResult
- JUnit 5
- Mockito
- Test kịch bản thanh toán thất bại

Kết quả cuối cùng là một phiên bản OrderPlacementService đạt tiêu chuẩn Production-ready, có khả năng bảo trì, mở rộng, kiểm thử và đảm bảo tính nhất quán dữ liệu theo nguyên tắc ACID trong hệ thống Spring Boot doanh nghiệp.
