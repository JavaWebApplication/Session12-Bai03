Phần 1 - Phân tích: Lợi ích của việc sử dụng application.properties
Việc đưa các thông số cấu hình vào file application.properties thay vì viết cứng (hard-code) trong code Java mang lại các lợi ích sau:

Quản lý tập trung: Tất cả các tham số cấu hình (tên, hotline, thông tin database...) được gom về một nơi duy nhất, giúp lập trình viên dễ dàng theo dõi và quản lý.

Dễ dàng bảo trì và cập nhật: Khi cần thay đổi thông tin (ví dụ: đổi Hotline hoặc tên bệnh viện), bạn chỉ cần sửa file text mà không cần phải tìm kiếm và sửa đổi mã nguồn ở nhiều file Java khác nhau.

Phân tách cấu hình theo môi trường: Spring Boot cho phép tạo nhiều file cấu hình khác nhau (ví dụ: application-dev.properties, application-prod.properties) để ứng dụng tự động chạy với các thông số phù hợp tùy theo môi trường triển khai.

Không cần biên dịch lại (Re-compile): Trong thực tế triển khai, bạn có thể thay đổi tham số cấu hình của ứng dụng đã đóng gói mà không cần phải thực hiện lại quy trình Build/Compile mã nguồn.

Bảo mật: Giúp tách biệt thông tin nhạy cảm (như mật khẩu cơ sở dữ liệu) ra khỏi mã nguồn để tránh lộ thông tin khi chia sẻ code qua các hệ thống quản lý phiên bản (Git).

Phần 2 - Thực thi: Khai báo và đọc cấu hình
//application.properties
hospital.name=Bệnh viện Đa khoa Quốc tế
hospital.hotline=1900-1234
hospital.db-ip=192.168.1.100

//HospitalInfoLogger.java
package com.example.demo.config;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.boot.CommandLineRunner;
import org.springframework.stereotype.Component;

@Component
public class HospitalInfoLogger implements CommandLineRunner {

    // Sử dụng @Value để đọc dữ liệu từ application.properties
    @Value("${hospital.name}")
    private String hospitalName;

    @Value("${hospital.hotline}")
    private String hospitalHotline;

    @Value("${hospital.db-ip}")
    private String databaseIp;

    @Override
    public void run(String... args) throws Exception {
        System.out.println("=========================================");
        System.out.println("THÔNG TIN CẤU HÌNH BỆNH VIỆN:");
        System.out.println("Tên đơn vị: " + hospitalName);
        System.out.println("Hotline hỗ trợ: " + hospitalHotline);
        System.out.println("Database Server IP: " + databaseIp);
        System.out.println("=========================================");
    }
}