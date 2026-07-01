#           BÀI TẬP 5

# Thiết kế Giải pháp AI (AI Solution Architect) cho tính năng **Loyalty Points**

---

# 1. Phân tích yêu cầu nghiệp vụ

Business chỉ đưa ra 3 luật:

| STT | Quy tắc                                         |
| --- | ----------------------------------------------- |
| 1   | Mỗi 100.000 VNĐ được 1 điểm                     |
| 2   | Nếu mua vào Thứ 7 hoặc Chủ nhật → nhân đôi điểm |
| 3   | Khách VIP → cộng thêm 20% sau cùng              |

Đây là yêu cầu rất ngắn, nhưng để triển khai production cần bổ sung rất nhiều quy tắc kỹ thuật.

---

# Các giả định cần chuẩn hóa

| Nội dung      | Quy ước                     |
| ------------- | --------------------------- |
| Đơn vị tiền   | VNĐ                         |
| Điểm cơ bản   | floor(orderAmount / 100000) |
| Weekend Bonus | x2                          |
| VIP Bonus     | +20% sau khi nhân đôi       |
| Làm tròn      | floor điểm cuối             |
| Đơn hàng âm   | IllegalArgumentException    |
| 0 VNĐ         | 0 điểm                      |
| VIP + Weekend | được cộng dồn               |

---

# 2. Thiết kế luồng xử lý (What & Why)

## Input

```
orderAmount : long
purchaseDate : LocalDate
customerType : CustomerType

(CustomerType = NORMAL hoặc VIP)
```

---

## Output

```
rewardPoints : int
```

Ví dụ

```
Input

Order = 950000
Date = Saturday
Customer = VIP

Output

22 điểm
```

Giải thích

```
950000 /100000 = 9

Weekend
9 x2 =18

VIP
18 x120%=21.6

floor =21
```

---

# Luồng xử lý

```
                  +----------------------+
                  | Nhận dữ liệu đầu vào |
                  +----------+-----------+
                             |
                             v
          +------------------------------------+
          | orderAmount < 0 ?                  |
          +---------+--------------------------+
                    |
          YES       | NO
          |         |
          v         v
 Throw Illegal   basePoint =
 Exception       orderAmount/100000
                    |
                    v
          Có phải cuối tuần?
                 |
      +----------+----------+
      |                     |
     YES                   NO
      |                     |
basePoint*=2          giữ nguyên
      |
      v
Khách VIP?
      |
+-----+------+
|            |
YES         NO
|            |
point*=1.2   giữ nguyên
|
v
floor(point)
|
v
Return rewardPoint
```

---

# 3. Workflow AI tổng thể

Đây là workflow mà AI Solution Architect sẽ thiết kế.

```
Business Requirement

        │
        ▼

AI #1
Phân tích yêu cầu
+
làm rõ Edge Cases

        │
        ▼

AI #2
Thiết kế Java Class

        │
        ▼

AI #3
Sinh Production Code

        │
        ▼

AI #4
Sinh Javadoc

        │
        ▼

AI #5
Sinh Unit Test

        │
        ▼

AI #6
Review Code Coverage

        │
        ▼

AI #7
Refactor nếu cần

        │
        ▼

Final Production Source
```

---

# 4. Mega Prompt

Đây là Prompt có thể đưa trực tiếp vào ChatGPT, Claude, Gemini hoặc Copilot.

---

## MEGA PROMPT

```text
Bạn là Senior Java Developer đồng thời là Software Architect có trên 15 năm kinh nghiệm.

Nhiệm vụ:

Từ yêu cầu nghiệp vụ dưới đây hãy sinh toàn bộ mã nguồn đạt chuẩn Production.

==========================
BUSINESS REQUIREMENTS
==========================

- Cứ tiêu 100.000 VNĐ được 1 điểm.
- Nếu mua hàng vào Thứ 7 hoặc Chủ nhật thì nhân đôi điểm.
- Khách VIP được cộng thêm 20% sau khi đã áp dụng các ưu đãi khác.

==========================
YÊU CẦU KỸ THUẬT
==========================

1. Sử dụng Java 21.

2. Thiết kế hướng đối tượng.

3. Tạo enum CustomerType

NORMAL
VIP

4. Tạo class LoyaltyPointService

public int calculatePoint(
        long orderAmount,
        LocalDate purchaseDate,
        CustomerType customerType)

5. Validation

- orderAmount <0
throw IllegalArgumentException

6. Quy tắc

basePoint=floor(orderAmount/100000)

Nếu cuối tuần

basePoint*=2

Nếu VIP

basePoint*=1.2

Điểm cuối cùng luôn làm tròn xuống.

7. Viết đầy đủ Javadoc.

8. Code phải clean code.

9. Không được duplicated code.

10. Có đầy đủ comment.

==========================
UNIT TEST
==========================

Viết JUnit5 bao phủ đầy đủ:

- order =0
- order <100000
- order =100000
- order =250000
- order âm
- weekend
- weekday
- VIP
- NORMAL
- weekend + VIP
- đơn hàng rất lớn
- boundary value
- invalid input

Đảm bảo coverage trên 95%.

==========================
OUTPUT
==========================

Trả về lần lượt:

1. Enum

2. Service

3. Javadoc

4. Unit Test

5. Giải thích thuật toán

6. Danh sách Edge Cases đã xử lý.
```

---

# 5. Workflow Prompt nhiều bước (Professional Workflow)

Trong doanh nghiệp, thay vì dùng một Mega Prompt, thường chia thành nhiều Prompt nhỏ để AI kiểm soát chất lượng tốt hơn.

## Prompt 1

```text
Đóng vai Business Analyst.

Phân tích yêu cầu Loyalty Point.

Liệt kê đầy đủ:

- Functional Requirement
- Non-functional Requirement
- Validation Rule
- Edge Cases

Không viết code.
```
- Nội dung kết quả:
```
## Tóm tắt phân tích yêu cầu Loyalty Points

### Functional Requirements (FR)

* Tính **1 điểm** cho mỗi **100.000 VNĐ** chi tiêu.
* Nếu mua hàng vào **Thứ 7 hoặc Chủ Nhật**, **nhân đôi** số điểm.
* Khách hàng **VIP** được cộng thêm **20%** trên số điểm sau khi áp dụng ưu đãi cuối tuần.
* Thực hiện tính điểm theo đúng thứ tự: **Điểm cơ bản → Nhân đôi cuối tuần → Cộng 20% VIP**.
* Trả về kết quả điểm thưởng cuối cùng.

### Non-functional Requirements (NFR)

* Tính toán nhanh, chính xác và nhất quán.
* Đảm bảo khả năng xử lý đồng thời (thread-safe).
* Dễ bảo trì, mở rộng và cấu hình các chính sách điểm thưởng.
* Dễ kiểm thử và có khả năng truy vết kết quả tính điểm.

### Validation Rules

* Giá trị đơn hàng phải **≥ 0**.
* Đơn hàng phải có **ngày mua** hợp lệ để xác định cuối tuần.
* Thông tin hạng khách hàng phải hợp lệ (VIP hoặc thường).
* Quy định rõ cách xử lý kết quả điểm có số thập phân (nếu có).

### Edge Cases

* Đơn hàng dưới **100.000 VNĐ** → 0 điểm.
* Đơn hàng đúng **100.000 VNĐ** → 1 điểm.
* Đơn hàng cuối tuần nhưng không đủ điều kiện nhận điểm → vẫn 0 điểm.
* Khách VIP có 0 điểm cơ bản → vẫn 0 điểm.
* Giá trị đơn hàng rất lớn không được gây tràn số.
* Dữ liệu không hợp lệ (giá trị âm, thiếu ngày mua hoặc hạng khách hàng) phải được xử lý phù hợp.
```


↓

## Prompt 2

```text
Dựa trên tài liệu phân tích ở trên.

Thiết kế class Java.

Xuất UML đơn giản.

Không viết Unit Test.
```
- Nội dung kết quả của prompt
```
Thiết kế Class Java (Tóm tắt)

 Các lớp chính

* **Customer**: Lưu thông tin khách hàng (mã khách hàng, tên, hạng VIP).
* **Order**: Lưu thông tin đơn hàng (mã đơn, giá trị đơn hàng, ngày mua).
* **LoyaltyPointCalculator**: Chứa nghiệp vụ tính điểm thưởng theo các quy tắc của hệ thống.
* **LoyaltyPointResult**: Lưu kết quả tính điểm (điểm cơ bản, áp dụng ưu đãi cuối tuần, áp dụng VIP, điểm cuối cùng).

 UML đơn giản

```
Customer        Order
    \             /
     \           /
      \         /
   LoyaltyPointCalculator
              |
              |
   LoyaltyPointResult
```

Luồng xử lý

1. Nhận thông tin **Customer** và **Order**.
2. **LoyaltyPointCalculator** tính điểm cơ bản.
3. Áp dụng ưu đãi cuối tuần (nếu có).
4. Áp dụng ưu đãi VIP (nếu có).
5. Trả về **LoyaltyPointResult** chứa kết quả điểm thưởng cuối cùng.
```

↓

## Prompt 3

```text
Sinh Production Code.

Yêu cầu:

- Java 21
- SOLID
- Clean Code
- Javadoc
```

↓

## Prompt 4

```text
Sinh Unit Test JUnit5.

Bao phủ toàn bộ:

- Happy Path

- Boundary Value

- Exception

- Invalid Input

- Edge Case

Coverage trên 95%.
```

↓

## Prompt 5

```text
Đóng vai Senior Code Reviewer.

Review toàn bộ source.

Nếu phát hiện lỗi logic hoặc chưa đủ test thì tự sửa.

Sau đó xuất bản Final Version.
```

---

# 6. Text Log kiểm chứng (mẫu để nộp)

Đề bài yêu cầu **không dùng ảnh**, mà phải nộp toàn bộ log văn bản. Bạn có thể trình bày theo mẫu sau (thay thế bằng nội dung thực tế từ lần chạy AI của bạn):

```text
User:
Bạn là Senior Java Developer...

(ChatGPT trả lời)

Đã phân tích yêu cầu.

Sinh CustomerType.java

...

Sinh LoyaltyPointService.java

...

Sinh Javadoc

...

Sinh LoyaltyPointServiceTest.java

...

Giải thích Edge Cases

...

Kết thúc.
```

> Do nội dung code sinh ra quá dài, nên không insert vào đây
---

# 7. Kết quả Workflow

Sau khi chạy đầy đủ Workflow, AI sẽ sinh ra bộ mã nguồn hoàn chỉnh gồm:

| Thành phần               | Kết quả                                             |
| ------------------------ | --------------------------------------------------- |
| Business Analysis        | Phân tích yêu cầu đầy đủ                            |
| Validation Rules         | Kiểm tra dữ liệu đầu vào                            |
| UML                      | Thiết kế lớp                                        |
| CustomerType.java        | Enum NORMAL, VIP                                    |
| LoyaltyPointService.java | Logic tính điểm đạt chuẩn production                |
| Javadoc                  | Tài liệu API đầy đủ                                 |
| JUnit5 Test              | Bao phủ Happy Path, Boundary, Exception, Edge Cases |
| Code Review              | Đề xuất tối ưu và xác nhận chất lượng               |

Quy trình này đáp ứng đầy đủ yêu cầu của đề bài: từ việc chuyển hóa yêu cầu kinh doanh thô thành thiết kế luồng xử lý rõ ràng, xây dựng Mega Prompt/Workflow chuyên nghiệp để AI sinh mã nguồn Java, Javadoc và Unit Test, đồng thời chuẩn bị phần **Text Log** làm minh chứng khi nộp bài.
