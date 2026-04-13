Fade In / Fade Out (Chuyển mục mượt mà):

Tại sao: Thay vì các section (Trang chủ, Bài viết) ẩn/hiện ngay lập tức một cách thô cứng khi bạn click vào menu, hàm .fadeOut() và .fadeIn() của jQuery sẽ tạo ra độ trễ chuyển cảnh mềm mại. Nó giúp mắt người dùng dễ làm quen với sự thay đổi nội dung hơn.

Staggered Fade-In (Hiệu ứng xuất hiện tuần tự cho danh sách bài viết):

Tại sao: Khi người dùng nhấp vào mục "Bài viết", thay vì hiển thị toàn bộ lưới thẻ bài viết (C++, Chứng khoán...) cùng một lúc, hiệu ứng này kết hợp .delay() và .fadeIn() để từng thẻ bài viết hiện ra lần lượt nối tiếp nhau. Đây là một kỹ thuật UI/UX cực kỳ phổ biến giúp tạo điểm nhấn thị giác (visual interest) mạnh mẽ, khiến trang blog của bạn trông hiện đại và code có "hồn" hơn.

Back to Top (Nút cuộn lên đầu trang mượt mà):

Tại sao: Blog của bạn có danh sách bài học C++ và các bài phân tích. Khi nội dung ngày càng dài ra, người dùng cuộn xuống sâu sẽ rất lười phải vuốt ngược lên để tìm menu. Nút này sẽ tự động mờ dần hiện ra (.fadeIn()) khi người dùng cuộn xuống một khoảng nhất định, và khi click vào, nó dùng .animate({scrollTop: 0}) để trượt êm ái lên đầu trang.
