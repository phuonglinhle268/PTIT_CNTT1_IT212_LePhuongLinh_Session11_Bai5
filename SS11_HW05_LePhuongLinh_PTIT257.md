# Bài 5: BÀI TẬP SÁNG TẠO - XÂY DỰNG WORKFLOW TÍCH HỢP

# 1. Phân tích nghiệp vụ

Ban giám đốc TechShop yêu cầu xây dựng tính năng **Loyalty Points** với các quy tắc:

* Cứ mỗi **100.000 VNĐ** chi tiêu được **1 điểm thưởng**.
* Nếu đơn hàng được tạo vào **Thứ 7 hoặc Chủ Nhật**, tổng điểm sẽ được **nhân đôi**.
* Nếu khách hàng là **VIP**, tổng điểm sau khi áp dụng các ưu đãi trên sẽ được **cộng thêm 20%**.
* Hệ thống phải đạt tiêu chuẩn production, bao gồm:

    * Mã nguồn Java.
    * Javadoc.
    * Unit Test.
    * Bao phủ các trường hợp biên (Edge Cases)

# 2. Thiết kế luồng (What & Why)

## Input

| Dữ liệu      | Kiểu dữ liệu | Mô tả                            |
| ------------ | ------------ | -------------------------------- |
| orderAmount  | double       | Tổng giá trị đơn hàng            |
| purchaseDate | LocalDate    | Ngày mua hàng                    |
| isVip        | boolean      | Khách hàng có phải VIP hay không |

## Output

| Dữ liệu       | Kiểu dữ liệu | Mô tả                      |
| ------------- | ------------ | -------------------------- |
| loyaltyPoints | int          | Tổng điểm thưởng cuối cùng |

## Luồng xử lý

```text
           Người dùng đặt hàng
                    │
                    ▼
        Nhận orderAmount
        Nhận purchaseDate
        Nhận isVip
                    │
                    ▼
      Kiểm tra orderAmount hợp lệ
                    │
          ┌─────────┴─────────┐
          │                   │
     Không hợp lệ         Hợp lệ
          │                   │
   IllegalArgumentException   ▼
                    Tính điểm cơ bản
              points = orderAmount / 100000
                    │
                    ▼
        Có phải cuối tuần không?
          │                   │
         Có                  Không
          │                   │
   points = points × 2        │
          └─────────┬─────────┘
                    ▼
          Khách hàng VIP?
          │                   │
         Có                  Không
          │                   │
points = points × 1.2         │
          └─────────┬─────────┘
                    ▼
             Làm tròn điểm
                    │
                    ▼
          Trả về Loyalty Points
```

# 3. Workflow / Mega-Prompt

```text
Đóng vai Senior Java Developer, Software Architect và QA Engineer.

## Mục tiêu

Tôi cần xây dựng module Loyalty Points cho hệ thống E-commerce TechShop.

Yêu cầu của Business Analyst:

- Cứ mỗi 100.000 VNĐ chi tiêu được 1 điểm.
- Nếu mua hàng vào Thứ 7 hoặc Chủ Nhật thì nhân đôi số điểm.
- Nếu khách hàng là VIP thì cộng thêm 20% sau khi đã áp dụng tất cả ưu đãi khác.

## Nhiệm vụ

Thực hiện toàn bộ các bước dưới đây trong một lần trả lời.

### Bước 1

Phân tích nghiệp vụ.

Liệt kê:

- Business Rules
- Assumptions
- Edge Cases

### Bước 2

Sinh mã nguồn Java.

Yêu cầu:

- Java 17
- Tạo class LoyaltyPointCalculator
- Có phương thức:

public int calculatePoints(
        double orderAmount,
        LocalDate purchaseDate,
        boolean isVip)

### Bước 3

Bổ sung đầy đủ Javadoc.

Yêu cầu:

- Mô tả nghiệp vụ.
- Mô tả tham số.
- Mô tả giá trị trả về.
- Mô tả ngoại lệ.

### Bước 4

Refactor theo Clean Code.

Yêu cầu:

- Không dùng magic number.
- Đặt tên hằng số rõ ràng.
- Chia nhỏ logic nếu cần.

### Bước 5

Sinh Unit Test bằng JUnit 5.

Bao phủ các trường hợp:

1. Đơn hàng bình thường.
2. Đơn hàng cuối tuần.
3. Khách hàng VIP.
4. Cuối tuần + VIP.
5. Đơn hàng bằng 0.
6. Đơn hàng âm.
7. Đơn hàng nhỏ hơn 100.000 VNĐ.
8. Đơn hàng rất lớn.

### Bước 6

Giải thích ngắn gọn cách hoạt động của thuật toán.

## Ràng buộc

- Chỉ sử dụng Java Standard Library và JUnit 5.
- Không sử dụng Spring Boot.
- Không sử dụng Lombok.
- Không sử dụng Database.
- Nếu orderAmount < 0 phải ném IllegalArgumentException.
- Kết quả phải sẵn sàng đưa vào production.

## Định dạng đầu ra

Trả lời theo đúng thứ tự:

1. Business Rules
2. Edge Cases
3. Java Source Code
4. Javadoc
5. Unit Test
6. Giải thích thuật toán

Không giải thích ngoài yêu cầu.
```

# 5. Kết luận

Workflow trên được thiết kế theo mô hình Prompt Engineering với đầy đủ các thành phần:

* **Role:** Senior Java Developer, Software Architect và QA Engineer.
* **Task:** Phân tích nghiệp vụ, sinh mã nguồn, viết Javadoc, refactor và tạo Unit Test.
* **Context:** Tính năng Loyalty Points của hệ thống TechShop.
* **Constraints:** Java 17, không dùng Spring Boot, xử lý ngoại lệ, tuân thủ Clean Code và bao phủ các trường hợp biên.
* **Output Format:** Quy định rõ thứ tự đầu ra giúp AI tạo kết quả đầy đủ, nhất quán 
và có thể sử dụng trực tiếp trong quá trình phát triển phần mềm.
