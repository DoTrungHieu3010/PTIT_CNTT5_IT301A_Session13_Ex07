# Phân tích lỗi: gom chuyến theo quận

## 1. Chạy tay kịch bản (mã hiện tại)

| Chuyến | groups sau chuyến |
|---|---|
| Khởi tạo | Ba Đình, Cầu Giấy, Hai Bà Trưng cùng trỏ vào [] |
| (CX101, Ba Đình) | 3 quận trên cùng là [CX101] |
| (CX102, Cầu Giấy) | 3 quận trên cùng là [CX101, CX102] |
| (CX103, Ba Đình) | 3 quận trên cùng là [CX101, CX102, CX103] |
| (CX104, Long Biên) | 3 quận trên là [CX101, CX102, CX103]; Khác: [CX104] |
| (CX105, Cầu Giấy) | 3 quận trên là [CX101, CX102, CX103, CX105]; Khác: [CX104] |
| (CX106, Ba Đình) | 3 quận trên là [CX101, CX102, CX103, CX105, CX106]; Khác: [CX104] |
| (CX107, Gia Lâm) | 3 quận trên là [CX101, CX102, CX103, CX105, CX106]; Khác: [CX107] |

Có 2 đối tượng list khác nhau trong groups.
Kiểm chứng bằng id: id(groups["Ba Đình"]) == id(groups["Cầu Giấy"]) == id(groups["Hai Bà Trưng"]), còn id(groups["Khác"]) khác 3 khóa trên nên len({id(v) for v in groups.values()}) bằng 2.

## 2. Vì sao các quận dùng chung list

dict.fromkeys(districts, []) chỉ tạo 1 list rỗng duy nhất rồi gán cùng tham chiếu đó cho mọi khóa. Vì list thay đổi được nên append vào một quận sẽ làm đổi tất cả các quận còn lại.

Viết lại khởi tạo:
groups = {district: [] for district in districts}

## 3. Lỗi của khóa "Khác"

Dòng gây lỗi là groups["Khác"] = [code]. Phép gán tạo list mới ghi đè giá trị cũ nên mất hết các chuyến trước.

Cách 1 (setdefault):
groups.setdefault("Khác", []).append(code)

Cách 2 (if):
if "Khác" not in groups:
    groups["Khác"] = []
groups["Khác"].append(code)

Hai cách có cùng độ phức tạp thời gian trung bình là O(1).

## 4. max(groups, key=len) so sánh gì

max(groups, key=len) duyệt các khóa và so sánh độ dài tên quận, không so sánh số chuyến.
Với kịch bản: Ba Đình dài 7, Cầu Giấy dài 8, Hai Bà Trưng dài 12, Khác dài 4. Hai Bà Trưng dài nhất nên được chọn dù không có chuyến nào.

Viết lại busiest:
def busiest(groups):
    if not groups:
        return None
    best_district = None
    best_count = -1
    for district, codes in groups.items():
        if len(codes) > best_count:
            best_district = district
            best_count = len(codes)
    return best_district

## 5. Quy tắc khi bằng nhau

Nếu đổi > sang >= thì khi bằng số chuyến, hàm sẽ cập nhật lại và chọn quận đứng sau cùng thay vì quận đứng trước.
Đặc tả cần quy tắc rõ để kết quả luôn nhất quán khi điều xe và dễ kiểm thử.

## 6. Độ phức tạp

Với n chuyến và k quận theo dõi, group_by_district sau khi sửa tốn O(n + k) thời gian trung bình và O(n + k) bộ nhớ.
Kiểm tra district in groups tốn O(1) trung bình vì groups là dict (bảng băm).
Không kiểm tra district in districts vì districts là list nên tìm kiếm tốn O(k) mỗi chuyến, làm tổng thời gian thành O(nk).

## 7. Thứ tự khóa

Các quận trong districts đứng trước theo đúng thứ tự ban đầu, khóa Khác đứng cuối cùng (chỉ có khi có chuyến ngoài danh sách).
Khác luôn đứng cuối không cần sắp xếp vì dict giữ thứ tự chèn khóa: các quận trong districts được chèn trước lúc khởi tạo, còn Khác chỉ được chèn sau đó trong vòng lặp.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Không có chuyến: trips = [], districts = ["Ba Đình", "Cầu Giấy"] | groups = {"Ba Đình": [], "Cầu Giấy": []}, busiest = "Ba Đình" | Đúng |
| Mọi chuyến ngoài danh sách: trips = [("CX1", "Long Biên"), ("CX2", "Gia Lâm")], districts = ["Ba Đình", "Cầu Giấy"] | groups = {"Ba Đình": [], "Cầu Giấy": [], "Khác": ["CX1", "CX2"]}, busiest = "Khác" | Đúng |
| Danh sách quận rỗng: trips = [], districts = [] | groups = {}, busiest = None | Đúng |
| Hai quận bằng số chuyến: trips = [("CX1", "Tây Hồ"), ("CX2", "Hoàn Kiếm")], districts = ["Tây Hồ", "Hoàn Kiếm", "Ba Đình"] | groups = {"Tây Hồ": ["CX1"], "Hoàn Kiếm": ["CX2"], "Ba Đình": []}, busiest = "Tây Hồ" | Đúng |
| Quận tên dài nhất nhưng ít chuyến nhất: trips = [("CX1", "Ba Đình"), ("CX2", "Ba Đình"), ("CX3", "Hai Bà Trưng")], districts = ["Ba Đình", "Hai Bà Trưng"] | groups = {"Ba Đình": ["CX1", "CX2"], "Hai Bà Trưng": ["CX3"]}, busiest = "Ba Đình" | Đúng |
