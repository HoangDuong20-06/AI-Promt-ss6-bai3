. Phân tích các lỗ hổng nghiêm trọng của đoạn code ban đầu

Đoạn code gốc:

public void placeOrder(Order order) {

    for (OrderItem item : order.getItems()) {
        Product product = inventoryRepository.findById(item.getProductId()).orElse(null);
        product.setStock(product.getStock() - item.getQuantity());
        inventoryRepository.save(product);
    }

    paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());

    orderRepository.save(order);
}
Lỗ hổng 1: NullPointerException
Product product = inventoryRepository.findById(...).orElse(null);
product.setStock(...)

Nếu sản phẩm không tồn tại:

product == null

→ Ném NullPointerException.

Lỗ hổng 2: Không kiểm tra dữ liệu đầu vào

Không kiểm tra:

order == null
order.getItems() == null
order.getItems().isEmpty()

Hệ thống có thể crash ngay từ đầu.

Lỗ hổng 3: Có thể trừ kho âm

Ví dụ:

Stock = 5
Customer mua = 10

Code vẫn chạy:

5 - 10 = -5

→ Kho âm.

Lỗ hổng 4: Không xử lý Payment Gateway
paymentGateway.charge(...)

Nếu gateway timeout:

PaymentGatewayException

không được bắt hoặc chuyển đổi sang exception nghiệp vụ.

Lỗ hổng 5: Mất tính nhất quán dữ liệu

Trình tự hiện tại:

1. Trừ kho
2. Save kho
3. Thanh toán
4. Save order

Nếu:

Bước 1 thành công
Bước 2 thành công
Bước 3 thất bại

thì:

Kho đã bị trừ
Đơn hàng không tồn tại
Tiền chưa thanh toán

→ Dữ liệu sai lệch nghiêm trọng.

Lỗ hổng 6: Không có Transaction

Thiếu:

@Transactional

Không đảm bảo ACID.

Lỗ hổng 7: Không có Logging

Không thể biết:

Order nào lỗi
Sản phẩm nào lỗi
Thanh toán lỗi ở đâu

Khó vận hành Production.

2. Refinement Chain gồm 3 vòng
Vòng 1 — Robustness
Prompt 1
Bạn là Senior Java Backend Engineer.

Hãy refactor đoạn code OrderPlacementService sau theo hướng Robustness.

Yêu cầu:

1. Validate dữ liệu đầu vào:
   - order không được null
   - order.items không được null hoặc empty

2. Với mỗi sản phẩm:
   - kiểm tra product tồn tại
   - kiểm tra stock >= quantity

3. Nếu:
   - sản phẩm không tồn tại
   - stock không đủ

   thì ném OutOfStockException.

4. Khi gọi PaymentGateway:
   - bắt toàn bộ exception từ gateway
   - chuyển đổi thành PaymentFailedException.

5. Không được để xảy ra NullPointerException.

6. Sinh đầy đủ:
   - OrderPlacementService
   - OutOfStockException
   - PaymentFailedException

7. Giải thích các thay đổi đã thực hiện.
Vòng 2 — Maintainability & Clean Code
Prompt 2
Tiếp tục cải tiến kết quả ở vòng trước.

Yêu cầu:

1. Sử dụng Spring Boot chuẩn doanh nghiệp.

2. Đưa method placeOrder() vào transaction bằng:
   @Transactional

3. Đảm bảo:
   - nếu thanh toán thất bại
   - inventory rollback hoàn toàn

4. Sử dụng Lombok:
   - @RequiredArgsConstructor
   - @Slf4j

5. Ghi log INFO:
   - bắt đầu đặt hàng
   - kiểm tra kho
   - thanh toán
   - lưu đơn hàng
   - hoàn thành

6. Ghi log ERROR:
   - hết hàng
   - thanh toán thất bại
   - exception ngoài dự kiến

7. Tuân thủ Clean Code:
   - tách method nhỏ
   - tránh code lặp
   - đặt tên rõ ràng

8. Trả về mã nguồn Java hoàn chỉnh.
Vòng 3 — Context-Specific Tuning
Prompt 3
Tiếp tục nâng cấp kết quả vòng 2 thành phiên bản Production-ready.

Yêu cầu:

1. placeOrder() phải trả về:

   OrderPlacementResult

   gồm:
   - orderId
   - paymentStatus
   - message

2. Viết đầy đủ class:
   OrderPlacementResult

3. Viết JUnit 5 Test sử dụng:
   - Mockito
   - @ExtendWith(MockitoExtension.class)

4. Mock:
   - InventoryRepository
   - OrderRepository
   - PaymentGateway

5. Viết test case:

   paymentShouldRollbackWhenGatewayFails()

6. Kiểm tra:
   - PaymentFailedException được ném ra
   - orderRepository.save() không được gọi

7. Giải thích tại sao @Transactional giúp rollback inventory.

8. Trả về:
   - OrderPlacementService hoàn chỉnh
   - OrderPlacementResult
   - JUnit Test
   - Giải thích ngắn gọn.
3. Minh chứng phản hồi cuối cùng (Production-ready)
OrderPlacementResult
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class OrderPlacementResult {

    private Long orderId;
    private String paymentStatus;
    private String message;
}
OrderPlacementService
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

    @Transactional
    public OrderPlacementResult placeOrder(Order order) {

        validateOrder(order);

        log.info("Starting order placement. customerId={}",
                order.getCustomerId());

        reserveInventory(order);

        processPayment(order);

        orderRepository.save(order);

        log.info("Order saved successfully. orderId={}",
                order.getId());

        return OrderPlacementResult.builder()
                .orderId(order.getId())
                .paymentStatus("SUCCESS")
                .message("Order placed successfully")
                .build();
    }

    private void validateOrder(Order order) {

        if (order == null) {
            throw new IllegalArgumentException("Order cannot be null");
        }

        if (order.getItems() == null ||
            order.getItems().isEmpty()) {

            throw new IllegalArgumentException(
                    "Order items cannot be empty");
        }
    }

    private void reserveInventory(Order order) {

        for (OrderItem item : order.getItems()) {

            Product product =
                    inventoryRepository.findById(
                            item.getProductId())
                    .orElseThrow(() ->
                            new OutOfStockException(
                                    "Product not found: "
                                            + item.getProductId()));

            if (product.getStock() < item.getQuantity()) {

                log.error(
                        "Out of stock. productId={}, stock={}, requested={}",
                        product.getId(),
                        product.getStock(),
                        item.getQuantity());

                throw new OutOfStockException(
                        "Insufficient stock for product "
                                + product.getId());
            }

            product.setStock(
                    product.getStock()
                            - item.getQuantity());

            inventoryRepository.save(product);

            log.info(
                    "Inventory updated. productId={}, remainingStock={}",
                    product.getId(),
                    product.getStock());
        }
    }

    private void processPayment(Order order) {

        try {

            log.info(
                    "Calling payment gateway. customerId={}, amount={}",
                    order.getCustomerId(),
                    order.getTotalAmount());

            paymentGateway.charge(
                    order.getCustomerId(),
                    order.getTotalAmount());

            log.info("Payment successful.");

        } catch (Exception ex) {

            log.error(
                    "Payment failed for customerId={}",
                    order.getCustomerId(),
                    ex);

            throw new PaymentFailedException(
                    "Payment processing failed",
                    ex);
        }
    }
}
OutOfStockException
public class OutOfStockException extends RuntimeException {

    public OutOfStockException(String message) {
        super(message);
    }
}
PaymentFailedException
public class PaymentFailedException extends RuntimeException {

    public PaymentFailedException(String message,
                                  Throwable cause) {
        super(message, cause);
    }
}
JUnit 5 + Mockito Test
import static org.junit.jupiter.api.Assertions.assertThrows;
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
    void paymentShouldRollbackWhenGatewayFails() {

        Product product = new Product();
        product.setId(1L);
        product.setStock(20);

        OrderItem item = new OrderItem();
        item.setProductId(1L);
        item.setQuantity(5);

        Order order = new Order();
        order.setCustomerId(100L);
        order.setTotalAmount(
                new BigDecimal("100.00"));
        order.setItems(List.of(item));

        when(inventoryRepository.findById(1L))
                .thenReturn(Optional.of(product));

        doThrow(new RuntimeException("Gateway timeout"))
                .when(paymentGateway)
                .charge(anyLong(), any());

        assertThrows(
                PaymentFailedException.class,
                () -> service.placeOrder(order));

        verify(orderRepository, never())
                .save(any(Order.class));
    }
}