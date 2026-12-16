# Torrent Analyze writeup

<img src="./assets/00.png" alt="Problem" width="70%">

Bối cảnh: một đồng nghiệp sử dụng giao thức BitTorrent để tải một số file trong mạng công ty, yêu cầu tìm ra file đó

Đầu tiên chúng ta cần lọc ra các gói tin dùng giao thức BitTorrent, vì giao thức BitTorrent có nhiều loại nên trước hết phải xem thống kê các giao thức xuất hiện trong pcap

```text
Statistics > Protocol Hierarchy
```

<img src="./assets/01.png" alt="Problem" width="70%">

Chỉ có duy nhất BitTorrent loại bt-dht, thực hiện lọc theo giao thức

<img src="./assets/02.png" alt="Problem" width="70%">

Một chút về BitTorrent DHT Protocol: hoạt động theo cơ chế P2P (chia sẻ tệp ngang hàng), không có máy chủ trung tâm, cũng không có tracker để điều phối việc tải và chia sẻ tệp, nó cung cấp 4 truy vấn để các node trong mạng lưới tự giao tiếp với nhau:

- ping: check một node (máy tính khác) có trực tuyến hay không
- find_node: tìm thông tin liên lạc của một node
- get_peers: hỏi xin danh sách những người đang giữ một file cụ thể
- announce_peer: thông báo cho các node khác mình đang giữ một file cụ thể và sẵn sàng chia sẻ

Sâu hơn về truy vấn get_peers: gói tin này sẽ gửi id của file cụ thể, từ id ta có thể tra google để tìm ra tên file

Thực hiện lọc ra các truy vấn get_peer, từ đó xác định xem người đồng nghiệp kia đang muốn tải file gì

<img src="./assets/03.png" alt="Problem" width="70%">

Khi sắp xếp theo ip source, phát hiện lượng lớn truy vấn find_peers đến từ ip.src 192.168.73.132, info hash duy nhất là e2467cbf021192c241367b892230dc1e05c0580e (dạng hex stream). BitTorrent dht trong quá trình find peers thường bắn nhiều kết nối song song

<img src="./assets/04.png" alt="Problem" width="70%">

Tra cứu tên file từ hash info ở https://torrentfind.com/

<img src="./assets/05.png" alt="Problem" width="70%">

Cờ

```text
academy{ubuntu-19.10-desktop-amd64.iso}
```
