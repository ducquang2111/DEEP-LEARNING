# Học sâu · Deep Learning

**Nguyễn Đức Quang** · MSSV 3123580037 · Lớp DDU1231  
Khoa Toán – Ứng dụng, Trường Đại học Sài Gòn  
Giảng viên hướng dẫn: TS. Đỗ Như Tài

Kho bài tập cá nhân của học phần Học sâu. Hai bài thực hành sử dụng PyTorch, từ tính gradient trên tensor đến huấn luyện mạng đa lớp để dự đoán giá nhà. Các bài tự luận trình bày cách tính và thiết kế mạng cho dữ liệu dạng bảng, ảnh và văn bản.

## Thực hành với PyTorch

| Bài | Nội dung | Tài liệu |
| --- | --- | --- |
| [Lab 01 · Làm quen với PyTorch](./Tổng%20quan%20về%20học%20sâu%20%281009%29/lab01.ipynb) | 11 bài tập về tensor, phép nhân ma trận, Autograd và Gradient Descent. | [Báo cáo](./Tổng%20quan%20về%20học%20sâu%20%281009%29/lab01_NguyenDucQuang_3123580037.docx) · [Bản ZIP](./Tổng%20quan%20về%20học%20sâu%20%281009%29/lab01_NguyenDucQuang_3123580037.zip) |
| [Lab 02 · House Prices](./02%20-%20Qui%20trình%20học%20sâu%20%281709%29/Lab02_House_Prices_PyTorch.ipynb) | Khám phá dữ liệu, xử lý giá trị thiếu, mã hóa biến phân loại và so sánh hồi quy Ridge với MLP theo RMSE trên thang log. | [Báo cáo](./02%20-%20Qui%20trình%20học%20sâu%20%281709%29/Bao_cao_Lab02_Deep_Learning_House_Prices.pdf) · [Kết quả dự đoán](./02%20-%20Qui%20trình%20học%20sâu%20%281709%29/submission_pytorch.csv) |

## Bài tập theo chủ đề

| Mã | Chủ đề | Nội dung |
| --- | --- | --- |
| LT01 | [Bài đọc tổng quan](./Tổng%20quan%20về%20học%20sâu%20%281009%29/DL_LT01_NguyenDucQuang_3123580037_DDU1231_DocPaper.docx) | Học sâu và Giải Nobel Vật lý 2024 |
| BT01 | [Hồi quy tuyến tính](./03%20-%20Hồi%20quy%20tuyến%20tính%20và%20phân%20lớp/BT01_Regression_NguyenDucQuang_3123580037.pdf) | Ước lượng hệ số bằng phương pháp bình phương tối thiểu · [Đề phần 1](./03%20-%20Hồi%20quy%20tuyến%20tính%20và%20phân%20lớp/DL_01_Regression.docx) · [Đề phần 2](./03%20-%20Hồi%20quy%20tuyến%20tính%20và%20phân%20lớp/DL_01_Regression_P2.docx) |
| BT02 | [Hồi quy logistic](./04%20-%20Hồi%20quy%20logistic%20và%20đồ%20thị%20tính%20toán/BT02_ComputationGraph_NguyenDucQuang_3123580037.docx) | Biểu diễn phép tính bằng đồ thị tính toán |
| BT03 | [Perceptron](./05%20-%20Perceptron%20và%20Mạng%20học%20sâu/BT03_PerceptronDL_Nguyễn%20Đức%20Quang_3123580037.docx) | Phân lớp bằng Perceptron |
| BT04 | [Mạng đa lớp (MLP)](./06%20-%20MLP%20và%20Mạng%20học%20sâu/BT04_MLP_NguyenDucQuang_3123580037.docx) | Lan truyền xuôi, lan truyền ngược và cập nhật trọng số |
| BT05 | [Mạng tích chập (CNN)](./09%20-%20Mô%20hình%20mạng%20RNN/BT05_CNN_NguyenDucQuang_3123580037.docx) | Phép tích chập và Max Pooling |
| BT06 | [Mạng nơ-ron truy hồi (RNN)](./10%20-%20Mô%20hình%20xử%20lý%20ngôn%20ngữ%20tự%20nhiên/BT06_RNN_NguyenDucQuang_3123580037.docx) | Xử lý chuỗi và lan truyền ngược theo thời gian (BPTT) |
| BT07 · NLP | [Xử lý ngôn ngữ tự nhiên](./10%20-%20Mô%20hình%20xử%20lý%20ngôn%20ngữ%20tự%20nhiên/BT07_DL_NLP_NguyenDucQuang_3123580037.docx) | Biểu diễn văn bản bằng TF-IDF và bài tập Autoencoder |
| BT07 · LM | [Mô hình ngôn ngữ](./11%20-%20Mô%20hình%20ngôn%20ngữ/BT07_LM_NguyenDucQuang_3123580037.docx) | Quy tắc chuỗi, xác suất câu, log-likelihood và N-gram · [Bài giảng](./11%20-%20Mô%20hình%20ngôn%20ngữ/DL08_Language_Model.pdf) |

## Bài tập M01–M05

| Mã | Nội dung | Bài làm |
| --- | --- | --- |
| M01 | Huấn luyện mạng nơ-ron bằng Batch Gradient Descent | [Word](./M01%20-%20BatchGD_Regression/M01%20-%20BatchGD_Regression_NguyenDucQuang_3123580037.docx) |
| M02 | Bài tập mô phỏng mạng MLP | [PDF](./M02%20-%20Mock%20MLP/M02%20-%20Mock_MLP_NguyenDucQuang_3123580037.pdf) |
| M03 | Huấn luyện bằng SGD và bài tập về MLP, RNN | [Word](./M03%20-%20SGD,%20MLP%20và%20RNN/M03%20-%20SGD_MLP_RNN_NguyenDucQuang_3123580037.docx) · [PDF](./M03%20-%20SGD,%20MLP%20và%20RNN/M03%20-%20SGD_MLP_RNN_NguyenDucQuang_3123580037.pdf) |
| M04 | Xử lý ngôn ngữ tự nhiên và phân loại văn bản nhị phân bằng RNN · [Đề NLP](./M04%20-%20NLP%20RNN/M04%20-%20%5BNLP%5D%20Assignement-1%20%2807.02.2026%29.pdf) · [Đề RNN](./M04%20-%20NLP%20RNN/M04%20-%20RNN_Binary_Text_Classification.pdf) | [PDF](./M04%20-%20NLP%20RNN/M04_NLP_NguyenDucQuang_3123580037.pdf) |
| M05 | Thiết kế mạng nơ-ron · [Đề bài](./M05%20-%20Neural%20network%20Design/M05%20-%20Exercise_Neural_Network_Design.pdf) | [PDF](./M05%20-%20Neural%20network%20Design/M05%20-%20NN%20Design_NguyenDucQuang_3123580037.docx.pdf) |

## Chạy notebook trên macOS

Trong Terminal, tải kho bài tập và tạo môi trường Python riêng.

```bash
git clone https://github.com/ducquang2111/DEEP-LEARNING.git
cd DEEP-LEARNING
python3 -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab torch numpy pandas matplotlib seaborn scikit-learn
jupyter lab
```

Trong JupyterLab, mở notebook và chọn **Run → Run All Cells** để chạy từ đầu. Với Lab 02, giữ [train.csv](./02%20-%20Qui%20trình%20học%20sâu%20%281709%29/train.csv), [test.csv](./02%20-%20Qui%20trình%20học%20sâu%20%281709%29/test.csv) và [sample_submission.csv](./02%20-%20Qui%20trình%20học%20sâu%20%281709%29/sample_submission.csv) cùng thư mục với notebook. Notebook xuất `submission.csv` trong thư mục kết quả. Bản dự đoán có sẵn trong kho mang tên `submission_pytorch.csv`.
