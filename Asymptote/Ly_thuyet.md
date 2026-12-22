# Lý Thuyết Cốt Lõi Về Ngôn Ngữ Đồ Họa Asymptote

Tài liệu này hệ thống hóa các khái niệm nền tảng, cú pháp, nguyên lý dựng hình 2D/3D và các quy tắc quan trọng của ngôn ngữ **Asymptote**, được tổng hợp từ giáo trình *An Asymptote tutorial* (Charles Staats III).

> **Hệ thống tài liệu:**
> - [Ly_thuyet.md](file:///home/phongvt/workspace/Asymptote/Ly_thuyet.md): Kiến thức nền tảng, kiểu dữ liệu và nguyên lý vẽ hình trong Asymptote.
> - [2D.md](file:///home/phongvt/workspace/Asymptote/2D.md) & [3D.md](file:///home/phongvt/workspace/Asymptote/3D.md): Bảng tra cứu cú pháp và ví dụ hoàn chỉnh cho đồ họa 2D và 3D.

---

## 1. Cấu trúc chương trình & Cách biên dịch

### 1.1. Tệp nguồn `.asy` và lệnh biên dịch
Tạo tệp mã nguồn văn bản thuần có phần mở rộng `.asy`, ví dụ `hello_world.asy`:

```asy
settings.outformat = "pdf";     // Định dạng xuất: "pdf", "png" hoặc mặc định "eps"
defaultpen(fontsize(10pt));     // Cỡ chữ mặc định toàn cục là 10pt
label("Hello world!");
```

Chạy trình biên dịch tại thư mục chứa tệp:

```bash
asy hello_world.asy
```

Kết quả tạo ra tệp `hello_world.pdf`. Nếu bỏ qua dòng `settings.outformat`, kết quả mặc định là tệp `hello_world.eps`.

### 1.2. Quy tắc cú pháp cơ bản
- Mọi câu lệnh phải kết thúc bằng dấu chấm phẩy `;`.
- Chú thích một dòng dùng `// ...`; chú thích nhiều dòng đặt trong cặp `/* ... */`.
- Cho phép viết phép nhân ngầm giữa hằng số và biến hoặc đơn vị phía sau (ví dụ `0.5 linewidth`, `2X`, `0.4 truecm`).
- Khi sử dụng thêm gói mở rộng toán học trong nhãn, khai báo bằng hàm `usepackage("amsmath");` của Asymptote.

---

## 2. Cách đọc khai báo hàm, Kiểu dữ liệu & Cấu trúc điều khiển

### 2.1. Cách đọc khai báo hàm
Trong tài liệu chính thức của Asymptote, khai báo hàm thường có dạng:

```asy
void label(picture pic=currentpicture, Label L, pair position,
           align align=NoAlign, pen p=currentpen, filltype filltype=NoFill)
```

- **Tham số bắt buộc:** Không có dấu `=` (ở đây là `Label L` và `pair position`).
- **Tham số tùy chọn:** Có dấu `=` đi kèm giá trị mặc định. Có thể bỏ qua hoặc truyền theo tên dưới dạng `tên_tham_số = giá_trị`:
  ```asy
  label("Hello world", (0,0), align=E, p=fontsize(10pt));
  ```
- **Nhiều dạng gọi cho cùng một tên hàm:** Một số hàm được định nghĩa với nhiều bộ tham số khác nhau (nạp chồng hàm). Do đó, lệnh `label("Hello world!");` vẫn chạy hợp lệ dù thiếu tọa độ `position`.
- **Tái sử dụng thuộc tính:** Asymptote không có từ khóa gom nhiều thuộc tính khác nhau thành một tên kiểu chung; thay vào đó, ta lưu từng thuộc tính vào biến riêng (`pen`, `arrowbar`, `margin`, `Label`) để dùng lại.

### 2.2. Biến và các kiểu dữ liệu cơ bản
Lần đầu tiên tạo biến mới, bắt buộc phải ghi rõ kiểu dữ liệu ở phía trước; khi gán lại giá trị mới cho biến đó thì không ghi lại tên kiểu. Riêng kiểu số thực được đặt tên là `real`.

```asy
real xmax = 2;      // Khai báo biến mới kiểu số thực
xmax = 3;           // Gán lại giá trị cho biến đã khai báo
```

| Kiểu dữ liệu | Ý nghĩa | Ví dụ |
| :--- | :--- | :--- |
| `int`, `real`, `bool` | Số nguyên, số thực, giá trị logic (`true`/`false`) | `int n = 5; real dx = 0.05;` |
| `pair` | Cặp tọa độ hoặc vector 2D `(x, y)` | `pair botleft = (-1, 0);` |
| `triple` | Bộ ba tọa độ hoặc vector 3D `(x, y, z)` | `triple c = (1, 0, -2);` |
| `path` / `path3` | Đường dẫn (tập hợp các đoạn thẳng, đường cong nối tiếp) trong 2D / 3D | `path s = (0,0) .. (1,1) -- (2,0);` |
| `guide` / `guide3` | Dạng trung gian khi dựng đường (Asymptote tự động đổi sang `path`/`path3`) | `guide[][] g = contour(...);` |
| `pen` | Bút vẽ: quy định màu sắc, độ dày nét, kiểu nét đứt, cỡ chữ | `pen p = blue + linewidth(1pt);` |
| `Label` | Nhãn văn bản hoặc công thức toán (`string` tự chuyển sang `Label`) | `Label L = Label("$x$", align=E);` |
| `arrowbar` | Kiểu dữ liệu dùng chung cho cả đầu mũi tên (`Arrow`) và thanh chắn (`Bars`) | `arrowbar axisarrow = Arrow(TeXHead);` |
| `margin` | Khoảng lề chừa lại ở đầu và cuối đường dẫn khi vẽ mũi tên | `margin m = DotMargin;` |
| `transform` / `transform3` | Phép biến đổi hình học (tịnh tiến, phóng/thu, quay, đối xứng) | `transform t = shift(1,2) * rotate(45);` |
| `surface` | Bề mặt hoặc khối hình trong không gian 3D | `surface s = unitsphere;` |
| `picture` / `frame` | Đối tượng hình vẽ (`currentpicture`) / khung hình đã đóng gói | `frame pic2d = finish();` |

### 2.3. Mảng, Vòng lặp `for` & Định nghĩa hàm
- **Mảng (`kiểu[]`):** Chứa danh sách các giá trị cùng kiểu, đánh chỉ số từ `0` đến `a.length - 1`:
  ```asy
  real[] levels = new real[] {0, 0.5, 1};   // Khởi tạo trực tiếp
  int[] nonzero;                            // Khai báo mảng rỗng
  for (int i = -2; i <= 2; ++i) {
      if (i != 0) nonzero.push(i);          // Thêm phần tử vào cuối mảng
  }
  for (int val : nonzero) {
      // Duyệt lần lượt từng phần tử trong mảng nonzero
  }
  ```
- **Lưu ý toán tử tăng trong vòng lặp:** Asymptote không hỗ trợ `n++` (vì toán tử `n--` tương ứng sẽ xung đột với ký hiệu đoạn thẳng `p -- q`). Phải luôn viết **`++n`** (hoặc `n += 1`).
- **Hàm tự định nghĩa:**
  ```asy
  real f(real x) { return sqrt(x); }
  pair F(real t) { return (t^2, t); }
  ```

---

## 3. Hệ đơn vị, Kích thước hình & Đối tượng kích thước cố định

### 3.1. Đơn vị mặc định, `unitsize()` và `size()`
- **Đơn vị mặc định:** `1 đơn vị tọa độ = 1 point` ($\approx 0.0353\text{ cm}$). Nếu không chỉ định kích thước, hình vẽ có tọa độ nhỏ sẽ hiển thị rất bé.
- **`unitsize(1cm);`**: Quy định 1 đơn vị tọa độ bằng đúng `1 cm`.
- **`size(...)`**: Tự động thu phóng toàn bộ hình vẽ sao cho vừa khung kích thước mong muốn:
  - `size(3cm);`: Giữ nguyên tỉ lệ chiều cao/chiều rộng; cả hai chiều không vượt quá `3 cm`.
  - `size(2cm, 3cm);`: Giữ nguyên tỉ lệ; chiều rộng $\le 2\text{ cm}$ và chiều cao $\le 3\text{ cm}$.
  - `size(4cm, 0);`: Cố định chiều rộng đúng `4 cm`, chiều cao tự tính theo tỉ lệ tự nhiên (tương tự `size(0, 4cm);` cố định chiều cao).
  - `size(5cm, 5cm, keepAspect=false);`: Ép chính xác cả chiều rộng và chiều cao theo hai số đo đã chọn, cho phép thay đổi tỉ lệ (hình tròn có thể bị kéo thành hình elip).

### 3.2. Phân biệt kích thước co giãn và kích thước cố định
Khi thay đổi giá trị trong `size(...)`, các tọa độ hình học được thu phóng theo tỉ lệ, trong khi cỡ chữ (`fontsize`), độ dày nét (`linewidth`) và đầu mũi tên giữ nguyên kích thước vật lý.

1. **Vẽ điểm bằng `dot()` thay cho `fill(circle(...))`:** Trên đồ thị có `keepAspect=false`, hình tròn tô đặc `fill(circle(...))` sẽ bị biến dạng thành elip. Lệnh `dot((x, y), pen)` đảm bảo dấu chấm luôn tròn và giữ nguyên kích thước.
2. **Vẽ đối tượng có kích thước cố định tại tọa độ co giãn:** Truyền tọa độ `pair` làm tham số thứ nhất của `draw(pair, path)` hoặc dùng `arrow(pair b, pair dir, real length=...)`:
   ```asy
   path tick = (0,0) -- (0, -0.15cm);               // Chiều dài vật lý cố định 1.5 mm
   draw((1.4, 0), tick, L=Label("$x$", position=EndPoint));
   arrow((1.4, 1.2), W, length=0.3cm, margin=DotMargin);
   ```
3. **Dịch chuyển một khoảng cố định không phụ thuộc tỉ lệ:**
   - Trong **2D**, dùng hàm tự định nghĩa `drawshifted(path g, pair trueshift, ...)` (trì hoãn phép tịnh tiến bằng `pic.add(new void(frame f, transform t){...})` sau khi phép co giãn `t` đã được xác định; lưu ý `min(currentpicture)` và `max(currentpicture)` sẽ bỏ qua các phần tử kích thước cố định bên trong `drawshifted`).
   - Trong **3D**, kết hợp `unitsize()` với đơn vị chuẩn hóa `truecm`:
     ```asy
     real unit = 1.1cm;
     real truecm = cm / unit;       // 1 truecm luôn tương ứng đúng 1 cm vật lý
     unitsize(unit);
     real margin = 0.4 truecm;      // Lề luôn giữ đúng 0.4 cm bất kể thay đổi biến unit
     ```

---

## 4. Nguyên lý đồ họa 2D

### 4.1. Đường dẫn (`path`), đường dẫn rời rạc (`path[]`) và thứ tự vẽ
- **Toán tử nối:** `--` (đoạn thẳng), `..` (đường cong trơn), `---` (đoạn thẳng giữ mượt tiếp tuyến ở hai đầu mút), `::` (nối cong căng hơn `..`), `&` (ghép nối hai đường dẫn liên tiếp). Hướng tiếp tuyến tại điểm nút được chỉ định bằng `{up}`, `{down}`, `{left}`, `{right}` hoặc `{(dx, dy)}`; đặt hướng cả trước và sau điểm để tạo góc nhọn.
- **Khép kín đường dẫn:** `-- cycle` (nối thẳng về điểm đầu) và `.. cycle` (nối cong trơn về điểm đầu).
- **Toán tử nhấc bút `^^`:** Ghép nhiều đường dẫn rời nhau thành một mảng `path[]`. Hàm `draw(path[] g, ...)` **không hỗ trợ** các tham số `L=`, `arrow=`, `bar=`, chỉ nhận `p=`, `legend=`, `marker=`.
- **Thứ tự vẽ chồng lớp:** Trong 2D, lệnh chạy sau vẽ đè lên lệnh chạy trước. Cần gọi `fill(...)` **trước** khi gọi `draw(...)` trục tọa độ, đường cong hoặc mũi tên.
- **Lệnh cắt `clip(path)`:** Lệnh `clip(p);` **cắt toàn bộ phần hình đã được vẽ trước nó**, và không ảnh hưởng tới các lệnh vẽ nằm sau nó.

### 4.2. Tham số đường dẫn (*path time*) & Định luật Janet
Các hàm như `subpath(p, a, b)`, `point(p, t)`, `dir(p, t)` sử dụng tham số vị trí dọc đường dẫn gọi là *path time*. Giá trị *path time* được đánh số theo **chỉ số các điểm nút** khi khởi tạo `path` (không tỉ lệ với độ dài cung). Nếu chèn thêm một điểm nút vào giữa, toàn bộ *path time* phía sau sẽ thay đổi.

**Định luật Janet:** *Sau khi một đường dẫn đã được tạo, không được sử dụng nó theo bất kỳ cách nào phụ thuộc vào cách nó được tạo ra. Nếu thay thế đường dẫn bằng một đường dẫn khác có hình dạng giống hệt, phần mã phía sau vẫn phải cho cùng một kết quả.*

**Cách thực hiện đúng:** Không tự gán cứng *path time*; hãy lấy giá trị qua các hàm hình học:
- `times(path p, real x)`: Trả về mảng `real[]` các *path time* nơi `p` cắt đường thẳng đứng qua `(x, 0)`.
- `intersect(path p, path q)` và `intersections(path p, path q)`: Trả về *path time* tại một hoặc toàn bộ giao điểm (sắp xếp theo thứ tự xuất hiện trên `p`).
- `reltime(path p, real r)`: Trả về *path time* ứng với tỉ lệ độ dài cung $r \in [0, 1]$.
- `length(path p)`: Trả về số đoạn (tức giá trị *path time* tối đa của `p`; khác với `length(pair)` dùng để tính độ dài vector).

### 4.3. Phép biến đổi hình học (`transform`)
Các phép biến đổi (`shift`, `scale`, `xscale`, `yscale`, `rotate`, `identity`) được tổ hợp bằng toán tử `*` và **tác dụng theo thứ tự từ phải sang trái**:
```asy
// Nén chiều cao còn 1/2, quay 45 độ quanh gốc, rồi tịnh tiến sang trái 2 đơn vị
path q = shift(-2, 0) * rotate(45) * yscale(0.5) * unitcircle;
```

### 4.4. Đồ thị hàm số và đường cong ẩn
- **Đồ thị hàm số (`import graph;`):** Mặc định `graph(f, a, b)` nối các điểm lấy mẫu bằng đoạn thẳng (`operator --`), dễ bị gãy góc ở vùng có độ dốc lớn (như $y=\sqrt{x}$ gần $x=0$). Có thể khắc phục bằng cách tăng `n`, viết dạng tham số $(t^2, t)$, dùng `operator ..` cho đường cong đơn giản, hoặc dùng **`Hermite`** (`graph(f, 0, pi, n=200, Hermite)`) đối với hàm dao động nhanh để tránh tạo vòng xoắn giả. Với đồ thị dày đặc (như $\sin(1/x)$), dùng bút `thin()` (mảnh đúng 1 pixel ở mọi mức phóng đại).
- **Đường cong ẩn $f(x, y) = c$ (`import contour;`):** Hàm `contour(f, a, b, new real[] {0})` trả về `guide[][]`. Khi vẽ kết quả này, khung hình chỉ tự động ôm khít phần đường cong; muốn giữ đủ miền chữ nhật giới hạn bởi `a` và `b` cần vẽ thêm trục hoặc `draw(a ^^ b, invisible);`.

### 4.5. Nhãn (`Label`) và nền che chữ
- Căn lề nhãn bằng hướng chuẩn (`N`, `S`, `E`, `W`, `NE`, `NW`, `SE`, `SW`, `NoAlign`), tọa độ tâm `(0,0)`, tổ hợp tuyến tính như `2.5E + S/2`, hoặc căn tương đối theo hướng đi của đường dẫn (`align=Relative(W)` bên trái, `Relative(E)` bên phải).
- Tham số tùy chọn của `Label(...)` gồm `size`, `position`, `align`, `p`, `embed` (`Rotate`), `filltype`. Khi nhãn đè lên nét vẽ, dùng `filltype=Fill(white)` (hoặc màu nền tương ứng) để che đoạn nét phía sau chữ.

---

## 5. Nguyên lý đồ họa 3D

### 5.1. Nạp module & các thiết lập `settings.*`
> **Quy tắc bắt buộc:** Mọi thiết lập `settings.outformat`, `settings.prc`, `settings.render`, `settings.embed` **phải đặt trước** dòng `import three;` hoặc bất kỳ module nào tự nạp `three` (như `graph3`).

- **`settings.prc = false;`:** Tắt nhúng dữ liệu 3D tương tác (PRC) trong tệp PDF để giữ một góc nhìn cố định, giúp các nhãn không bị che khuất khi xoay. *(Nếu bật `settings.prc = true;` mà hình bị trắng trên một số hệ thống cũ, cần thêm `settings.embed = true;`)*.
- **`settings.render`:**
  - `render = 0`: Xuất vector 3D thuần, nhưng thuật toán xử lý khuất mặt hiện vẫn có thể vẽ lộ các đường nằm khuất bên trong khối.
  - `render = 8` hoặc `16`: Kết xuất raster theo mật độ pixel trên mỗi point. Khi xuất `"pdf"`, giá trị `render` cao có thể bị giới hạn độ phân giải của tệp PDF. Để đạt độ nét cao cho khối 3D trong tệp PDF mà chữ và nét 2D vẫn giữ dạng vector, đặt `settings.outformat = "pdf";`, `settings.render = 16;`, và thêm ở cuối tệp:
    ```asy
    shipout(scale(4.0) * currentpicture.fit());
    ```

### 5.2. Phép biến đổi 3D & Phép chiếu (`currentprojection`)
- **Phép biến đổi (`transform3`):** Tương tự 2D (`shift`, `rotate(angle, axis)`, `rotate(angle, u, v)`, `reflect(u, v, w)`). Lưu ý: hàm `scale(real r)` trả về phép biến đổi **2D** và sẽ báo lỗi khi áp dụng cho đối tượng 3D; trong không gian 3D phải dùng **`scale3(real r)`** (hoặc `scale(a, b, c)`, `xscale3(r)`, `yscale3(r)`, `zscale3(r)`).
- **Ba phép chiếu cơ bản:**
  1. `orthographic(...)` *(khuyên dùng mặc định)*: Phép chiếu trực giao (kích thước vật thể không thay đổi theo khoảng cách tới camera). Đặt `currentprojection = orthographic(5, 0, 10, up=Y);` (tọa độ `y` bằng `0`, `up=Y`) để trục $x$ và $z$ nằm ngang tuyệt đối còn trục $y$ thẳng đứng.
  2. `perspective(...)`: Phép chiếu phối cảnh (vật ở gần camera trông lớn hơn ở xa). Để cỡ chữ không thay đổi theo khoảng cách, thêm `Embedded.targetsize = true; Billboard.targetsize = true;` sau khi nạp `three`.
  3. `oblique` (`obliqueZ`, `obliqueX`, `obliqueY`): Phép chiếu xiên, thường gây biến dạng không tự nhiên với mặt tròn xoay và đầu mũi tên.

### 5.3. Nguồn sáng (`light`) & Chất liệu (`material`)
- **Quy tắc chọn nhanh:** Với mặt phẳng cần giữ đúng màu gốc không bị sẫm theo góc chiếu, đặt `light=nolight` (hoặc bọc màu bằng `emissive(...)` ở nơi không có tham số `light`). Với mặt cong, chọn màu `surfacepen` sáng hơn màu mong muốn (ví dụ `white` để ra khối xám sáng). Nguồn sáng `White` hơi pha sắc xanh lam rất nhẹ.
- **Ba thành phần chính của `material(...)` (mô hình phản chiếu Phong):**
  - `diffusepen`: Thành phần khuếch tán phụ thuộc góc với nguồn sáng.
  - `emissivepen`: Thành phần tự phát sáng, hoàn toàn độc lập với nguồn sáng (quyết định độ sáng vùng tối nhất).
  - `specularpen`: Thành phần phản xạ gương tạo điểm sáng bóng.
  - Tạo độ trong suốt bằng cách cộng `+ opacity(alpha)`.

### 5.4. Thứ tự che khuất, mặt phẳng có lỗ khoét & nhãn 3D
Thứ tự hiển thị trong 3D phụ thuộc hoàn toàn vào **khoảng cách từ đối tượng tới camera**, không phụ thuộc thứ tự gọi lệnh:
1. **Mặt phẳng có lỗ khoét:** Hai bề mặt đồng phẳng nằm chồng lên nhau sẽ gây nhiễu hiển thị ngẫu nhiên. Cần truyền cho `surface(...)` một `path[]` gồm đường bao ngoài và đường bao lỗ **ngược chiều nhau** (`viền_ngoài ^^ reverse(viền_lỗ)`).
2. **Mũi tên 3D:** Mũi tên khối `Arrow3()` thường tối hơn thân đoạn thẳng; cân bằng bằng `light=currentlight` ở `draw(...)` hoặc dùng `arrowheadpen=material(...)`. Mũi tên phẳng gắn trong mặt phẳng $xy$ cần kèm `normal=Z` và `emissive(...)`, ví dụ `Arrow3(TeXHead2(normal=Z), emissive(black))`.
3. **Nhãn 3D:** Nhãn mặc định tự xoay hướng về phía camera nên dễ bị mặt phẳng cùng tọa độ che mất một phần. Khắc phục bằng hàm `towardcamera(pt, distance)` dịch vị trí nhãn về phía camera. Áp dụng `transform3` lên đối tượng `Label` sẽ ép nhãn nằm trên mặt phẳng $xy$ thay vì hướng về camera.

### 5.5. Các phương pháp dựng bề mặt (`surface`)
1. **Khối dựng sẵn:** `unitsphere`, `unitdisk`, `unitplane`, `unitcube`, `unitcylinder`, `unitcone`, `unitsolidcone`, `unithemisphere`.
2. **Mặt phẳng từ đường dẫn 2D:** `surface(path p)` (ổn định hơn `surface(path3)`).
3. **Hình trụ và hình nón trên đáy bất kỳ (`extrude`):** `extrude(path3 base, triple axis)` cho hình trụ; `extrude(path3 base, triple vertex -- cycle)` cho hình nón.
4. **Mặt tròn xoay:** `surface(triple c, path3 g, triple axis)` (gọi theo từ khóa `surface(g, c=O, axis=Z)`, kèm tùy chọn `n`, `angle1`, `angle2`, `color`).
5. **Mặt tham số & Đồ thị hàm hai biến (`import graph3;`):** `surface(F, a, b, nu, nv, Spline)` và `surface(f, a, b, nx, ny, Spline)`. Từ khóa `Spline` làm bề mặt trơn mượt; nếu thay đổi `nu` (hoặc `nx`) mà muốn giữ nguyên chiều còn lại, phải truyền tường minh `nv=nmesh` (hoặc `ny=nmesh`). Điều kiện lọc miền `bool(pair)` nếu có phải đặt sau `Spline`.
6. **Mặt định nghĩa ẩn $f(x, y, z) = 0$:**
   - `import smoothcontour3;` (`implicitsurface`): Cho bề mặt mịn (có từ Asymptote 2.33), đặt `overlapedges=true` để hạn chế khe hở giữa các mảnh vá.
   - `import contour3;` (`surface(contour3(...))`): Biên dịch nhanh hơn và có sẵn từ lâu, nhưng bề mặt dạng lưới đa giác thô và tốn bộ nhớ khi tăng độ phân giải.

---

## 6. Đóng gói & Ghép nhiều khung hình (`frame`)

Trong các hình vẽ phức hợp gồm nhiều thành phần độc lập (như hình 2D, hình 3D và khung chú thích), có thể tách từng phần bằng `frame`:
- Gọi `frame f = bbox(backgroundpen, Fill);` (hoặc `currentpicture.fit()`) để đóng gói hình hiện tại thành một `frame`, sau đó đặt `currentpicture = new picture;` để vẽ phần tiếp theo.
- Ở cuối tệp, dùng `add(frame, position=..., align=...);` để ghép các khung hình lại theo tọa độ tương đối và xuất kết quả bằng `shipout(...)`.
