# Testing the scanner

1. Từ thư mục gốc dự án (`Bai2`), mở PowerShell rồi di chuyển vào thư mục chứa mã nguồn:

   ```
   cd .\incompleted\
   ```

2. Biên dịch chương trình bằng `make` (yêu cầu GCC + make đã cài sẵn):

   ```
   make
   ```

   Lệnh này sinh ra executable `scanner.exe` (hoặc `scanner` trên Linux).

3. Chạy thử với một tệp KPL bất kỳ trong thư mục `test`, ví dụ:

   ```
   .\scanner.exe ..\test\example8.kpl
   ```


4. Sau khi thử nghiệm, có thể dọn file trung gian bằng:

   ```
   make clean
   ```

