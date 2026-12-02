# FMCG Demand Forecasting

Mình dự báo số lượng bán theo tuần cho một công ty hàng tiêu dùng nhanh (FMCG), để phục vụ việc lên kế hoạch nhập hàng. Quy trình gồm làm sạch dữ liệu, khám phá (EDA), huấn luyện mô hình Linear Regression, rồi dựng dashboard Power BI.

**Công cụ:** Python (pandas, scikit-learn, matplotlib) trên Google Colab, Power BI

**Dữ liệu:** Doanh số bán lẻ FMCG theo ngày, từ 21/01/2022 đến 31/12/2024 (190.754 dòng, 14 cột), gồm `date`, `sku`, `brand`, `segment`, `category`, `channel`, `region`, `pack_type`, `price_unit`, `promotion_flag`, `delivery_days`, `stock_available`, `delivered_qty`, `units_sold`.

## Câu hỏi nghiệp vụ

Mỗi tuần công ty bán khoảng bao nhiêu sản phẩm, để chủ động kế hoạch nhập hàng và tồn kho?

## Quy trình

1. **Làm sạch** (`notebooks/01_Cleaning.ipynb`): kiểm tra thiếu và trùng (không có), xóa 3 dòng có giá trị âm ở `stock_available`, `delivered_qty` và `units_sold`, xuất `data/FMCG_Clean.csv` (190.754 dòng từ 190.757 dòng gốc).
2. **EDA** (`notebooks/02_EDA.ipynb`): xem xu hướng bán, so sánh danh mục, kênh và khuyến mãi.
3. **Mô hình** (`notebooks/03_Model.ipynb`): cộng dồn theo tuần bằng `pd.Grouper(freq='W')`, bỏ tuần đầu và tuần cuối (chưa đủ 7 ngày), tạo đặc trưng `lag_1`, `lag_2` và tuần trong năm, chia time-based (26 tuần cuối làm tập test, không xáo trộn), huấn luyện Linear Regression, xuất `data/fmcg_forecast.csv`.
4. **Dashboard** Power BI (`dashboard/FMCG_Dashboard.pbix`).

## Kết quả mô hình

Mô hình được đánh giá trên 26 tuần cuối. MAE khoảng **840 sản phẩm/tuần**, tương đương khoảng **3%** số bán trung bình trên tập test (thẻ Sai số % trên dashboard).

Đường dự đoán bám sát xu hướng thực tế, nhưng thường trễ khoảng 1 tuần khi số bán đổi chiều đột ngột.

![Thực tế và dự đoán trên tập test](images/actual_vs_predicted.png)

Hướng cải thiện: bổ sung thông tin khuyến mãi và ngày lễ, thử các mô hình khác.

## Insight từ dashboard

![FMCG Demand Forecasting Dashboard](images/dashboard.png)

- Cả giai đoạn bán gần **3,8 triệu** sản phẩm, trung bình mỗi tuần khoảng **24,7 nghìn**.
- **Yogurt** là danh mục bán chạy nhất (khoảng 1,6 triệu), **Juice** thấp nhất.
- Số bán trung bình mỗi dòng cao hơn rõ khi có khuyến mãi (**Có KM khoảng 34**, **Không KM khoảng 17**), nên khuyến mãi giúp đẩy sản lượng.
- 3 kênh (E-commerce, Retail, Discount) chiếm tỷ trọng gần đều, mỗi kênh khoảng 33%.
- 3 khu vực (PL-North, PL-Central, PL-South) cũng bán khá ngang nhau, không vùng nào áp đảo.

## Cấu trúc project

| File | Nội dung |
|---|---|
| `notebooks/01_Cleaning.ipynb` | Kiểm tra thiếu/trùng, xóa 3 dòng giá trị âm, xuất `FMCG_Clean.csv` |
| `notebooks/02_EDA.ipynb` | Khám phá danh mục, kênh, khuyến mãi và doanh thu theo tháng |
| `notebooks/03_Model.ipynb` | Dự báo tuần bằng Linear Regression, xuất `fmcg_forecast.csv` |
| `data/FMCG_Clean.csv` | Dữ liệu đã làm sạch (190.754 dòng) |
| `data/fmcg_forecast.csv` | 26 tuần test: thực tế và dự đoán |
| `dashboard/FMCG_Dashboard.pbix` | Dashboard Power BI |
| `images/dashboard.png` | Ảnh dashboard |

Chạy lần lượt 3 notebook để ra file CSV dùng cho EDA, mô hình và Power BI.

## Tác giả

Nguyễn Thị Tường Vi — [GitHub](https://github.com/nguyenthituongvi-1596)
