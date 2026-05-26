1. Tại sao dự án đạt 90% Line Coverage nhưng vẫn có nhiều bug logic?
   Line Coverage chỉ đo lường:
   “Có bao nhiêu dòng code đã được chạy qua khi thực thi test.”
   Nó không đảm bảo rằng:
   Mọi nhánh điều kiện đều được kiểm tra.
   Mọi trường hợp biên (edge case) đều được xử lý.
   Logic nghiệp vụ hoạt động đúng trong tất cả tình huống.
   Điều này dẫn đến hiện tượng:
   Test chạy qua rất nhiều dòng code.
   Coverage report nhìn rất đẹp.
   Nhưng các nhánh logic quan trọng vẫn chưa được kiểm thử.

Nguyên nhân khiến Line Coverage cao nhưng chất lượng test thấp
1. Chỉ test Happy Path
   Chỉ test: dữ liệu đúng
   luồng thành công
   input hợp lệ
   mà bỏ qua null, exception, dữ liệu bất thường…
2. Dòng code được chạy nhưng logic chưa được xác minh
   Dù code được chạy:
   Coverage vẫn tăng.
   Nhưng không biết logic đúng hay sai.
3. Không test các nhánh điều kiện
   Các cấu trúc như: if / else, switch, try-catch, while, for có nhiều đường đi logic khác nhau.
   Line Coverage chỉ cần chạy qua dòng đó 1 lần là đủ.
4. Không test exception

2. Phân biệt Line Coverage và Branch Coverage
   Tiêu chí	Line Coverage	Branch Coverage
   Mục tiêu	Đo số dòng code được chạy	Đo số nhánh logic được chạy
   Quan tâm đến	Dòng lệnh	Điều kiện true/false
   Phát hiện bug logic	Kém	Tốt hơn nhiều
   Có phát hiện thiếu else không	Thường không	Có
   Dễ đạt % cao 	Dễ	Khó hơn

3. Tại sao Branch Coverage quan trọng hơn?
   Branch Coverage giúp kiểm tra:
   cả nhánh TRUE và FALSE
   cả SUCCESS và FAILURE
   cả EXCEPTION và NORMAL FLOW
   Phản ánh: “Logic đã được kiểm thử đầy đủ chưa?” thay vì đã chạy được hay chưa

4. Ví dụ minh họa
   Ví dụ 1 — if/else
   public String getRoleMessage(String role) {

   if (role.equals("ADMIN")) {
   return "Full Access";
   }

   return "Limited Access";
   }
   Bộ test hiện tại
   @Test
   void testAdminRole() {
   getRoleMessage("ADMIN");
   }
   Kết quả
   Line Coverage
   Dòng if được chạy
   Dòng return được chạy
   => Coverage rất cao.
   Branch Coverage thấp
   Vì:
   chưa test nhánh FALSE
   chưa test role = USER

Bug tiềm ẩn
Nếu code viết sai:
if (role == "ADMIN")
thì:
test hiện tại có thể vẫn pass
nhưng production lỗi với String khác reference.
Branch Coverage sẽ ép phải test getRoleMessage("USER") và phát hiện lỗi.

Ví dụ 2 — try/catch
public void processPayment() {

    try {
        paymentGateway.pay();
        saveOrder();
    } catch (Exception e) {
        rollback();
    }
}


Bộ test hiện tại
@Test
void testPaymentSuccess() {
processPayment();
}
Kết quả
Line Coverage
try block chạy
nhiều dòng được cover
=> Coverage cao.
Branch Coverage thấp
Vì:
chưa test nhánh catch

Bug tiềm ẩn
rollback();
có thể:
không hoạt động
gây lỗi mới
không restore dữ liệu
Nhưng test không phát hiện.

Branch Coverage sẽ yêu cầu
when(paymentGateway.pay())
.thenThrow(new RuntimeException());
để đảm bảo:
catch block chạy
rollback hoạt động đúng 