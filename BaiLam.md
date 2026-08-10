# Câu 1:
#### Lỗi 1: 
Thiếu kiểm tra kết quả ở phần trừ tiền khách hàng nếu khách hàng không đủ tiền trả -> hậu quả gây thất thoát tài chính cho tài xế và công ty
#### Lỗi 2: 
Thiếu kiểm tra trạng thái của chuyến đi trước khi thực hiện trừ tiền -> hậu quả có thể gây ra việc trừ tiền cho những chuyến đi đã bị hủy
#### 
Lỗi 3: Chưa đảm bảo cho các chuyến đi dưới 1km -> hậu quá là các chuyến đi bị hủy thường xuyên là các chuyến đi dưới 1km, dẫn đến việc khách hàng không hài lòng và có thể gây mất uy tín cho công ty.
# Câu 2:
#### Giải pháp cho lỗi 1: 
Thêm kiểm tra số dư tài khoản của khách hàng trước khi thực hiện trừ tiền. 
Nếu số dư không đủ, thông báo cho khách hàng và không thực hiện trừ tiền.

VD Code: if(riderPaymentService.chargeRider(ride.getRiderId(), totalFare) == false){ throw new new RuntimeException("So du cua khach hang khong du"));}
#### Giải pháp cho lỗi 2: 
Thêm kiểm tra trạng thái của chuyến đi trước khi thực hiện trừ tiền. Nếu chuyến đi đã bị hủy, không thực hiện trừ tiền và thông báo cho khách hàng.

VD Code: if(ride.getStatus() == RideStatus.CANCELED){ throw new RuntimeException("Chuyen di da bi huy");}
#### Giải pháp cho lỗi 3: 
Thêm quy định niêm yết rõ ràng về các chuyến đi dưới 1km, có thể áp dụng mức phí tối thiểu hoặc chính sách khác để đảm bảo khách hàng không bị hủy chuyến đi một cách không công bằng.

VD Code: if (request.getDistanceInKm()< 1) { 

    double totalFare = BASE_PRICE_PER_KM * request.getSurgeMultiplier()) - request.getDiscountAmount();

} else {

    double totalFare = (request.getDistanceInKm() * BASE_PRICE_PER_KM *
    request.getSurgeMultiplier())
    - request.getDiscountAmount();
}
# Câu 3:
#### Nếu phải chọn một giải pháp ưu tiên sửa trước tiên, tôi sẽ chọn giải pháp cho lỗi 1: Thêm kiểm tra số dư tài khoản của khách hàng trước khi thực hiện trừ tiền. Lý do là vì lỗi này có thể gây ra hậu quả trực tiếp về tài chính cho cả tài xế và công ty, dẫn đến mất uy tín và niềm tin từ tài xế và khách hàng. Việc đảm bảo rằng khách hàng có đủ tiền để thanh toán trước khi trừ tiền là rất quan trọng để duy trì sự tin tưởng và tránh các vấn đề pháp lý hoặc tranh chấp tài chính.