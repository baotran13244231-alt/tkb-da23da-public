# Cách cập nhật TKB (dùng lại các năm sau)

Quy trình đã chạy thành công. Lần sau chỉ cần nói với Hermes: "cập nhật TKB lên GitHub". Skill `tvu-student-portal` có đầy đủ bẫy đăng nhập; file này là bản tóm tắt tự chứa.

## 1. Đăng nhập

- `browser_exec(session="tvu")`: `new_tab("https://ttsv.tvu.edu.vn/#/home")`, đợi tải.
- `browser_vault(action=list)` → lấy handle đang có; nếu rỗng thì `save_login` ngay trên trang TVU. Luôn `target="browser"`. Không gõ mật khẩu trong chat.
- Kiểm tra `document.querySelector('input[name="password"]').value.length > 0`.
- Trong cùng call: điền username từ `identifier` của vault, click "Đăng nhập", đợi 6s, xác nhận tên sinh viên trong `document.body.innerText`.
- Chuyển trang bằng `js("location.hash='#/tkb-hocky'")` + đợi 6s. Không dùng `goto_url` sau khi đăng nhập (mất phiên).

## 2. Trích bảng

Bảng có 23 cột. Chọn đúng học kỳ trước khi trích. Chạy:

```javascript
(() => {
 const t=document.querySelectorAll('table')[0], rs=[...t.rows], grid=Array.from({length:rs.length},()=>[]);
 rs.forEach((r,ri)=>{let ci=0; [...r.cells].forEach(cell=>{
   while(grid[ri][ci]!==undefined) ci++;
   const v=cell.innerText.trim(), rh=cell.rowSpan||1, cw=cell.colSpan||1;
   for(let y=ri;y<Math.min(rs.length,ri+rh);y++) for(let x=ci;x<ci+cw;x++) grid[y][x]=v;
   ci+=cw;
 });});
 const headers=grid[0], courses=[];
 for(const row of grid.slice(1)){
   if(!row[0]) continue;
   let c=courses.find(x=>x['Mã MH']===row[0]);
   if(!c){c={}; headers.forEach((h,i)=>{if(h)c[h]=row[i]||''});c.sessions=[];courses.push(c)}
   if(row[15]){const s={}; for(let i=9;i<=22;i++) if(headers[i])s[headers[i]]=row[i]||'';c.sessions.push(s)}
 }
 return JSON.stringify({semester:document.body.innerText.match(/Học kỳ \d+ - Năm học \d+ - \d+/)?.[0]||'', courses});
})()
```

## 3. Ghi JSON và tách theo tháng

- `json.loads` chuỗi trả về. Bản công khai: KHÔNG thêm tên, mã sinh viên, lớp, ngành.
- Với mỗi buổi, đọc ngày trong `Thời gian học` (`dd/mm/yy đến dd/mm/yy`). Ghi buổi vào folder `<YYYY-MM>/` tương ứng với tháng bắt đầu; nếu khoảng thời gian qua nhiều tháng thì ghi vào từng tháng đó.
- Mỗi folder chứa `thoi-khoa-bieu.json` với cấu trúc `{thang, hoc_ky, mon_hoc:[{ma_mon, ten_mon, tin_chi, lop, buoi:[...]}]}`. Giữ các trường có giá trị, bỏ trường rỗng.
- Cập nhật `index.json` ở gốc với danh sách tháng, số buổi và số ký tự.
- Kiểm chứng: mỗi file < 10.000 ký tự (Gemini chỉ đọc trọn đoạn đầu), và số buổi các tháng khớp với bảng gốc (buổi kéo dài nhiều tháng được tính ở mỗi tháng).

## 4. Đẩy lên GitHub

```bash
cd D:/workspaceAgent/tkb-da23da-public
git add .
git commit -m "Update semester timetable"
git push
gh api repos/baotran13244231-alt/tkb-da23da-public/contents/index.json  # đọc lại, so nội dung
```

Giữ repo công khai chỉ với dữ liệu đã lọc. Nếu cần bản có thông tin cá nhân, dùng repo riêng `tkb-da23da` — không public repo đó vì lịch sử commit cũ chứa dữ liệu gốc.
