# Bài 1: Địa chỉ IP và mạng LAN

> **Mục tiêu bài này:** hiểu mạng LAN là gì, địa chỉ IP là gì, và làm sao biết 2 máy có "nhìn thấy" nhau không. Đây là thứ đầu tiên app gửi file cần: **muốn gửi cho máy B thì phải biết máy B ở đâu.**
>
> **Thời gian:** khoảng 1–2 buổi tối.

---

## 1. Mạng máy tính là gì?

Rất đơn giản: **mạng là nhiều máy tính được nối với nhau để gửi dữ liệu qua lại.** Nối bằng dây (cáp LAN) hay không dây (wifi) đều được.

**LAN** (Local Area Network, mạng cục bộ) là mạng trong một phạm vi nhỏ: nhà mày, văn phòng, quán cafe. Tất cả thiết bị bắt chung một cục wifi hay cắm chung một router thì nằm chung một LAN.

```
                 Internet
                    │
             ┌──────┴──────┐
             │   Router    │   ← cục wifi nhà mày
             │ 192.168.1.1 │
             └──────┬──────┘
        ┌───────────┼───────────┐
        │           │           │
   ┌────┴────┐ ┌────┴────┐ ┌────┴────┐
   │ Laptop A│ │ Laptop B│ │ Điện    │
   │  .1.10  │ │  .1.20  │ │ thoại   │
   └─────────┘ └─────────┘ │  .1.35  │
                           └─────────┘
        └──────── Mạng LAN 192.168.1.x ───────┘
```

App của mày sẽ gửi file từ Laptop A sang Laptop B **ngay bên trong LAN này**. Dữ liệu chỉ đi qua router nhà mày, không ra Internet. Vì thế gửi qua LAN rất nhanh và không tốn dung lượng mạng.

---

## 2. Địa chỉ IP: "số nhà" của mỗi máy

### 2.1. Ví dụ dễ hình dung

Coi mạng LAN như **một khu chung cư**:

| Mạng máy tính | Chung cư |
|---|---|
| Mạng LAN | Toà chung cư |
| Router | Bác bảo vệ ở sảnh, biết hết mọi phòng, và là lối duy nhất ra phố (Internet) |
| Địa chỉ IP | Số phòng |
| Gói tin (packet) | Bưu kiện, ghi rõ phòng gửi và phòng nhận |

Muốn gửi bưu kiện cho phòng nào thì phải biết **số phòng**. Trong mạng, số phòng chính là **địa chỉ IP**.

### 2.2. Cấu trúc địa chỉ IPv4

Một địa chỉ IPv4 trông như thế này:

```
192.168.1.20
```

- Gồm **4 số**, ngăn cách bởi dấu chấm. Mỗi số gọi là một **octet**.
- Mỗi số nằm trong khoảng **0 – 255**.
- Lý do: mỗi số thực chất là **8 bit** (1 byte), mà 8 bit thì biểu diễn được 2⁸ = 256 giá trị (0 → 255).
- Tổng cộng IPv4 dài **32 bit** (4 byte).

Viết dưới dạng nhị phân (máy tính thực sự "thấy" IP như thế này):

```
  192   .   168   .    1    .   20
11000000.10101000.00000001.00010100
```

> 💡 Là dân backend, mày có thể coi IPv4 chỉ là **một số nguyên `uint32`** được viết cho dễ đọc. Trong Go, `net.IP` thực chất là `[]byte`.

> **IPv6** là phiên bản mới, dài 128 bit, trông kiểu `fe80::1c2b:3aff:fe4d:1234`. Trong LAN, IPv4 vẫn là thứ dùng phổ biến nhất, nên **khoá học này chỉ dùng IPv4** cho đơn giản.

### 2.3. IP private và IP public

Không phải IP nào cũng như nhau:

| Loại | Dải địa chỉ | Dùng ở đâu |
|---|---|---|
| **Private** (nội bộ) | `10.x.x.x`<br>`172.16.x.x` – `172.31.x.x`<br>`192.168.x.x` | Chỉ dùng **bên trong LAN**. Hàng triệu nhà trên thế giới cùng dùng `192.168.1.10` mà không đụng nhau, vì mỗi nhà là một "toà chung cư" riêng |
| **Public** (công cộng) | Các dải còn lại | Địa chỉ của router nhà mày **trên Internet**, do nhà mạng (Viettel, FPT...) cấp |
| **Loopback** | `127.0.0.1` (tên khác: `localhost`) | Chỉ **chính máy mình**. Gửi tới đây thì gói tin không rời khỏi máy |

👉 **App của mày chỉ làm việc với IP private** (máy trong LAN), và dùng `127.0.0.1` để test khi chỉ có một máy.

> 💡 `127.0.0.1` cực kỳ hữu ích: ở các bài sau mày sẽ chạy cả bên gửi lẫn bên nhận **trên cùng một máy**, mở 2 cửa sổ terminal, gửi qua `127.0.0.1`. Không cần 2 máy vẫn học được.

### 2.4. Ai cấp IP cho máy mình? DHCP

Mày chưa bao giờ phải tự gõ IP khi bắt wifi đúng không? Đó là nhờ **DHCP**: khi máy kết nối, router tự cấp cho nó một IP còn trống.

Hệ quả quan trọng cho app của mày:
- **IP của một máy có thể đổi** (khi tắt mở lại, hoặc sau một thời gian).
- Vì vậy không nên bắt người dùng nhớ IP. Bài sau sẽ có phần **tự tìm máy (discovery)** để giải quyết chuyện này.

---

## 3. Xem IP của máy mình

### macOS

```bash
ipconfig getifaddr en0      # IP của card wifi (thường là en0, có máy là en1)
ifconfig                    # xem đầy đủ mọi card mạng
```

### Windows

```powershell
ipconfig
```

Tìm dòng `IPv4 Address`, ví dụ:

```
Wireless LAN adapter Wi-Fi:
   IPv4 Address. . . . . . . . . . . : 192.168.1.20
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . : 192.168.1.1
```

Ba dòng này chứa đủ 3 khái niệm của bài:
- **IPv4 Address**: số phòng của máy mình
- **Subnet Mask**: cho biết "toà chung cư" rộng bao nhiêu (giải thích ở phần 4)
- **Default Gateway**: IP của router (bác bảo vệ)

### Linux

```bash
ip addr
```

---

## 4. Subnet: làm sao biết 2 máy có cùng mạng?

Đây là phần khó nhất bài, đọc chậm thôi.

### 4.1. Một IP gồm 2 phần

Một địa chỉ IP thực ra được chia làm 2 phần:

```
192.168.1   .   20
└──┬────┘       └┬┘
 Phần MẠNG    Phần MÁY
 (tên toà)    (số phòng)
```

- **Phần mạng** (network): giống nhau với mọi máy trong cùng một LAN.
- **Phần máy** (host): khác nhau giữa các máy.

Câu hỏi đặt ra: **chia ở chỗ nào?** Lấy 3 số đầu làm phần mạng, hay 2 số, hay chia lẻ giữa chừng? → **Subnet mask** trả lời câu hỏi đó.

### 4.2. Subnet mask

```
IP:           192.168.1.20
Subnet mask:  255.255.255.0
```

Viết ra nhị phân sẽ thấy ngay:

```
IP    : 11000000.10101000.00000001.00010100
Mask  : 11111111.11111111.11111111.00000000
        └──────── 24 bit 1 ──────┘└─8 bit 0┘
              = phần MẠNG          = phần MÁY
```

- Chỗ nào mask là **bit 1** → bit đó của IP thuộc **phần mạng**
- Chỗ nào mask là **bit 0** → bit đó của IP thuộc **phần máy**

### 4.3. Cách viết gọn CIDR: `/24`

Thay vì viết `255.255.255.0`, người ta đếm số bit 1 trong mask rồi viết:

```
192.168.1.20/24
```

`/24` nghĩa là "24 bit đầu là phần mạng". Mấy cách viết hay gặp:

| CIDR | Subnet mask | Số máy tối đa trong mạng | Hay gặp ở đâu |
|---|---|---|---|
| `/24` | `255.255.255.0` | 254 | **Wifi gia đình** (phổ biến nhất) |
| `/16` | `255.255.0.0` | 65.534 | Mạng công ty lớn |
| `/8` | `255.0.0.0` | ~16 triệu | `127.0.0.0/8` (loopback) |

> Vì sao `/24` chỉ được 254 máy chứ không phải 256? Phần máy có 8 bit = 256 giá trị, nhưng 2 giá trị bị giữ lại:
> - `192.168.1.0` (phần máy toàn bit 0) = **địa chỉ của cả mạng**, không gán cho máy nào
> - `192.168.1.255` (phần máy toàn bit 1) = **địa chỉ broadcast**, gửi tới đây là gửi cho **tất cả máy trong mạng**. Nhớ cái này nhé, bài discovery sẽ dùng tới!

### 4.4. Kiểm tra 2 máy có cùng mạng: phép AND

Máy tính làm thế này: lấy **IP AND mask** (AND từng bit) để ra **địa chỉ mạng**. Hai máy cho ra cùng địa chỉ mạng → **cùng mạng**.

Ví dụ 1: máy A `192.168.1.10/24` và máy B `192.168.1.50`

```
A:    192.168.1.10   AND 255.255.255.0  =  192.168.1.0
B:    192.168.1.50   AND 255.255.255.0  =  192.168.1.0
                                           ───────────
                                           Giống nhau → CÙNG MẠNG ✅
```

Ví dụ 2: máy A `192.168.1.10/24` và máy C `192.168.2.50`

```
A:    192.168.1.10   AND 255.255.255.0  =  192.168.1.0
C:    192.168.2.50   AND 255.255.255.0  =  192.168.2.0
                                           ───────────
                                           Khác nhau → KHÁC MẠNG ❌
```

> 💡 Mẹo nhẩm nhanh với `/24`: **3 số đầu giống nhau là cùng mạng.** 90% trường hợp mày gặp sẽ là `/24`.

### 4.5. Cùng mạng và khác mạng thì khác gì nhau?

- **Cùng mạng:** máy A gửi gói tin **thẳng** tới máy B.
- **Khác mạng:** máy A đưa gói tin cho **router (default gateway)** và nhờ nó chuyển tiếp.

App gửi file qua LAN của mày giả định 2 máy **cùng mạng**. Nếu sau này app báo "không tìm thấy máy", việc đầu tiên là kiểm tra 2 máy có cùng mạng không.

> ⚠️ **Bẫy thường gặp:** một máy bắt wifi `192.168.1.x`, máy kia bắt wifi "khách" (guest) `192.168.2.x` của cùng router → khác mạng → app không thấy nhau. Ngoài ra nhiều wifi công cộng bật **"AP isolation"** (cách ly thiết bị), chặn các máy trong cùng wifi nói chuyện với nhau, dù IP trông như cùng mạng.

---

## 5. Thực hành: kiểm tra 2 máy có thấy nhau không bằng `ping`

`ping` gửi một gói tin nhỏ tới máy kia và chờ trả lời, giống hỏi "ê, mày còn đó không?".

```bash
ping 192.168.1.1        # ping router
ping 127.0.0.1          # ping chính máy mình (lúc nào cũng phải thành công)
ping 192.168.1.20       # ping máy khác trong LAN
```

Kết quả khi thành công:

```
64 bytes from 192.168.1.1: icmp_seq=0 ttl=64 time=3.2 ms
64 bytes from 192.168.1.1: icmp_seq=1 ttl=64 time=2.9 ms
```

- `time=3.2 ms`: thời gian đi và về. Trong LAN thường dưới 10ms.
- Trên macOS/Linux, `ping` chạy mãi cho tới khi bấm `Ctrl + C`.

Khi thất bại thì sẽ thấy `Request timeout` hoặc `Destination Host Unreachable`.

> ⚠️ **Windows chặn ping từ bên ngoài theo mặc định** (do firewall). Ping máy Windows bị timeout chưa chắc là mạng hỏng. Đây là lần đầu mày gặp **firewall**, nó sẽ còn quay lại nhiều lần.

---

## 6. Code Go: tự viết công cụ xem IP

Giờ làm bằng Go những gì vừa làm bằng lệnh. Package dùng ở đây là `net`, package mày sẽ dùng suốt khoá học.

> **Cách chạy code mẫu:** mỗi chương trình để trong một thư mục riêng. Ví dụ:
> ```bash
> mkdir xem-ip && cd xem-ip
> go mod init xem-ip
> # dán code vào file main.go
> go run .
> ```

### 6.1. Liệt kê IP của máy

Thư mục: `xem-ip`, file `main.go`

```go
package main

import (
	"fmt"
	"net"
)

func main() {
	// Lấy danh sách tất cả card mạng: wifi, dây LAN, loopback, card ảo của Docker/VPN...
	ifaces, err := net.Interfaces()
	if err != nil {
		panic(err)
	}

	for _, iface := range ifaces {
		// Bỏ qua card đang tắt (không có cờ "up")
		if iface.Flags&net.FlagUp == 0 {
			continue
		}

		// Mỗi card có thể có nhiều địa chỉ (IPv4, IPv6...)
		addrs, err := iface.Addrs()
		if err != nil {
			continue
		}

		for _, addr := range addrs {
			// addr thường có kiểu *net.IPNet = IP + subnet mask
			ipnet, ok := addr.(*net.IPNet)
			if !ok {
				continue
			}

			ip4 := ipnet.IP.To4() // trả về nil nếu đây là IPv6
			if ip4 == nil {
				continue // bài này chỉ quan tâm IPv4
			}

			kind := "LAN/khác"
			switch {
			case ip4.IsLoopback():
				kind = "loopback (chính máy mình)"
			case ip4.IsPrivate():
				kind = "private (IP trong mạng LAN)"
			}

			ones, _ := ipnet.Mask.Size() // số bit 1 trong mask, ví dụ 24
			fmt.Printf("%-8s IP=%-15s mask=%s (/%d)  -> %s\n",
				iface.Name, ip4, net.IP(ipnet.Mask), ones, kind)
		}
	}
}
```

**Chạy** (đứng trong thư mục `xem-ip`):

```bash
go run .
```

**Kết quả mẫu** (trên một máy Mac):

```
lo0      IP=127.0.0.1       mask=255.0.0.0 (/8)  -> loopback (chính máy mình)
en1      IP=192.168.1.32    mask=255.255.255.0 (/24)  -> private (IP trong mạng LAN)
```

**Giải thích các chỗ quan trọng:**

| Code | Ý nghĩa |
|---|---|
| `net.Interfaces()` | Một máy có nhiều **card mạng** (network interface): wifi, cổng LAN, loopback, card ảo của Docker/VPN. Mỗi card có thể có IP riêng. Đây là lý do một máy có thể có **nhiều IP** cùng lúc |
| `iface.Flags&net.FlagUp == 0` | `Flags` là một bitmask. Phép `&` kiểm tra bit "UP" có bật không, nếu không bật thì card đang tắt nên bỏ qua |
| `addr.(*net.IPNet)` | Type assertion. `net.IPNet` chứa cả `IP` lẫn `Mask`, chính là cặp "IP + subnet mask" của phần 4 |
| `ip.To4()` | Trả về nil nếu là IPv6, dùng để lọc |
| `IsLoopback()`, `IsPrivate()` | Kiểm tra IP thuộc dải loopback/private ở bảng mục 2.3 |
| `ipnet.Mask.Size()` | Đếm số bit 1 trong mask, ra con số `/24` |

> 💡 **Liên hệ với app:** sau này app cần biết IP LAN của chính nó để hiển thị kiểu "Máy này: 192.168.1.32", hoặc để biết broadcast tới đâu. Đoạn code này sẽ được dùng lại.

### 6.2. Kiểm tra 2 IP có cùng mạng

Thư mục: `cung-mang`, file `main.go` (tạo như hướng dẫn ở trên)

```go
package main

import (
	"fmt"
	"net"
	"os"
)

func main() {
	if len(os.Args) != 3 {
		fmt.Println("Cách dùng: cung-mang <IP-máy-A/prefix> <IP-máy-B>")
		fmt.Println("Ví dụ:     cung-mang 192.168.1.10/24 192.168.1.50")
		os.Exit(1)
	}

	// ParseCIDR tách "192.168.1.10/24" thành:
	//   ipA   = 192.168.1.10   (IP của máy A)
	//   netA  = 192.168.1.0/24 (dải mạng mà máy A thuộc về)
	ipA, netA, err := net.ParseCIDR(os.Args[1])
	if err != nil {
		fmt.Println("IP máy A không hợp lệ:", err)
		os.Exit(1)
	}

	ipB := net.ParseIP(os.Args[2])
	if ipB == nil {
		fmt.Println("IP máy B không hợp lệ")
		os.Exit(1)
	}

	fmt.Println("Máy A          :", ipA)
	fmt.Println("Mạng của máy A :", netA)
	fmt.Println("Subnet mask    :", net.IP(netA.Mask))

	// Contains làm đúng phép AND bit giải thích trong bài:
	// (ipB AND mask) == địa chỉ mạng của A ?
	if netA.Contains(ipB) {
		fmt.Println("=>", ipB, "CÙNG mạng với máy A: nói chuyện trực tiếp được")
	} else {
		fmt.Println("=>", ipB, "KHÁC mạng: gói tin phải đi qua router (gateway)")
	}
}
```

**Chạy thử:**

```bash
go run . 192.168.1.10/24 192.168.1.50
```

```
Máy A          : 192.168.1.10
Mạng của máy A : 192.168.1.0/24
Subnet mask    : 255.255.255.0
=> 192.168.1.50 CÙNG mạng với máy A: nói chuyện trực tiếp được
```

```bash
go run . 192.168.1.10/24 192.168.2.50
```

```
...
=> 192.168.2.50 KHÁC mạng: gói tin phải đi qua router (gateway)
```

**Giải thích:**
- `net.ParseCIDR("192.168.1.10/24")` trả về **3 giá trị**: IP gốc, dải mạng (`*net.IPNet` với IP đã được AND với mask thành `192.168.1.0`), và lỗi.
- `netA.Contains(ipB)` làm đúng phép tính ở mục 4.4: `ipB AND mask` rồi so với `192.168.1.0`.

---

## 7. Tóm tắt bài

- **LAN** là mạng cục bộ, gồm các máy cùng nối vào một router hoặc wifi.
- **Địa chỉ IP** là số nhà của máy. IPv4 có 4 số từ 0–255, tổng cộng 32 bit.
- **IP private** (`192.168.x.x`, `10.x.x.x`, `172.16–31.x.x`) dùng trong LAN. **`127.0.0.1`** là chính máy mình.
- **DHCP** tự cấp IP, nên **IP có thể thay đổi**.
- **Subnet mask / CIDR** (`/24`) chia IP thành phần mạng và phần máy.
- 2 máy **cùng mạng** khi `IP AND mask` ra cùng kết quả. Với `/24`: 3 số đầu giống nhau.
- `x.x.x.255` (với `/24`) là **địa chỉ broadcast**, gửi cho cả mạng.
- **`ping`** kiểm tra 2 máy có thấy nhau không. Cẩn thận firewall Windows.
- Trong Go: `net.Interfaces()`, `net.IPNet`, `net.ParseCIDR`, `IPNet.Contains`.

---

## 8. Bài tập

1. **Xem IP:** chạy `ipconfig`/`ifconfig` và chương trình `xem-ip`. Máy mày có IP gì, mask bao nhiêu, gateway là gì? Có card ảo nào lạ không (Docker, VPN...)?
2. **Ping:** ping router, ping `127.0.0.1`, ping điện thoại của mày (xem IP trong phần cài đặt wifi của điện thoại).
3. **Tính tay:** các cặp sau có cùng mạng không? Tính bằng tay trước rồi kiểm tra lại bằng chương trình `cung-mang`.
   - a) `10.0.5.1/16` và `10.0.200.7`
   - b) `192.168.0.100/24` và `192.168.1.100`
   - c) `172.16.4.1/24` và `172.16.4.254`
4. **Sửa code:** sửa `xem-ip` để in thêm **địa chỉ broadcast** của từng card. (Gợi ý: broadcast = IP OR (NOT mask), tính trên từng byte. Phép NOT trong Go là `^`.)

<details>
<summary>👉 Đáp án bài 3 (bấm để xem, tự làm trước đã!)</summary>

- a) **Cùng mạng.** `/16` nghĩa là 2 số đầu là phần mạng: `10.0` = `10.0` ✅
- b) **Khác mạng.** `/24` nghĩa là 3 số đầu: `192.168.0` ≠ `192.168.1` ❌
- c) **Cùng mạng.** `172.16.4` = `172.16.4` ✅

</details>

<details>
<summary>👉 Gợi ý code bài 4</summary>

```go
bcast := make(net.IP, 4)
mask := ipnet.Mask
if len(mask) == 16 { // mask đôi khi được lưu dạng 16 byte
	mask = mask[12:]
}
for i := 0; i < 4; i++ {
	bcast[i] = ip4[i] | ^mask[i]
}
fmt.Println("broadcast:", bcast)
```

Với `192.168.1.32/24`: byte cuối `32 | ^0 = 32 | 255 = 255` → `192.168.1.255`.

</details>

---

## 9. Câu hỏi tự kiểm tra

<details>
<summary>1. Vì sao mỗi số trong IPv4 không vượt quá 255?</summary>

Vì mỗi số là 8 bit, mà 8 bit chỉ biểu diễn được 2⁸ = 256 giá trị (0 → 255).
</details>

<details>
<summary>2. Nhà tao và nhà mày đều có máy dùng IP 192.168.1.10. Có xung đột không?</summary>

Không. Đó là IP private, chỉ có ý nghĩa bên trong từng LAN riêng. Ra Internet thì cả 2 nhà dùng IP public (khác nhau) của router.
</details>

<details>
<summary>3. Vì sao app không nên bắt người dùng nhập IP cố định rồi lưu lại mãi?</summary>

Vì DHCP có thể cấp IP khác cho máy sau khi khởi động lại hoặc kết nối lại. IP lưu cũ có thể không còn đúng.
</details>

<details>
<summary>4. Có 1 máy thôi thì test app gửi file kiểu gì?</summary>

Dùng `127.0.0.1` (localhost): chạy bên nhận và bên gửi ở 2 terminal trên cùng một máy.
</details>

---

## ⏭️ Bài tiếp theo

**Bài 2: Port, TCP và UDP.** Biết IP mới chỉ tìm được đúng "toà nhà". Trên một máy có rất nhiều chương trình cùng dùng mạng (trình duyệt, Zalo, Spotify...), vậy gói tin biết đưa cho chương trình nào? Và tại sao gửi file phải dùng TCP chứ không phải UDP?
