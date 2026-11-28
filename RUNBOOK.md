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

## 3. Ghi JSON

- `json.loads` chuỗi trả về; thêm `exported_at` = ISO-8601 giờ địa phương.
- Bản công khai: KHÔNG thêm tên, mã sinh viên, lớp, ngành. Bản riêng có thể giữ khối `student`.
- Kiểm chứng: tổng `len(c.sessions)` phải bằng `document.querySelectorAll('table')[0].rows.length - 1`.

## 4. Đẩy lên GitHub

```bash
cd D:/workspaceAgent/tkb-da23da-public
git add thoi-khoa-bieu-hk1-2027-2028.json
git commit -m "Update semester timetable"
git push
gh api repos/baotran13244231-alt/tkb-da23da-public/contents/<tên-file>  # đọc lại, so nội dung
```

Giữ repo công khai chỉ với dữ liệu đã lọc. Nếu cần bản có thông tin cá nhân, dùng repo riêng `tkb-da23da` — không public repo đó vì lịch sử commit cũ chứa dữ liệu gốc.
