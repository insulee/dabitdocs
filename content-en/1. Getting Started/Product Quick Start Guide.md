---
title: Product Quick Start Guide
---

> [!important] Be sure to check this!
> This is the most basic guide to connecting Dabit Solution LED display controllers and LED modules. For the best learning effect, we recommend that you connect the actual equipment and follow each step of the guide with **DabitOne**.


### 1. Check the power and the connections
- Connect the power to the controller and the LED modules
- Connect the controller to the LED modules
- Connect the controller to the PC/laptop/PLC (TTL, RS232, RS485, Ethernet, Wi-Fi, and so on)
- Download the latest version of DabitOne from [[Software Downloads]]

### 2. Communication settings

#### TTL/RS232 connection

1. `전광판 연결` (LED display connection) tab
2. Select `시리얼(COM)` (Serial (COM)) in `연결 방식` (Connection method)
3. Set the communication port: `포트` (Port) (check the connected port in Device Manager)
4. Set the communication speed: `통신 속도` (Baud rate) (the default speed is 115200. Check the set speed with `찾기` (Find) next to `통신 속도` (Baud rate))

#### Ethernet connection

> [!note] How to open dbNet
> - DabitOne: `전광판 연결` (LED display connection) > `dbNet 설정` (dbNet settings)

- Check the network information of the controller and connect the controller
	1. `전광판 연결` (LED display connection) > `dbNet 설정` (dbNet settings)
	2. `찾기` (Find)
	3. Select the MAC address of the controller that you want to connect in the list (each line shows board · IP · MAC · version)
	4. **Check the network information**, such as the IP, on the line in the list
	5. `연결` (Connect)
	6. Check that `네트워크(보통)` (Network (normal)) is selected in `연결 방식` (Connection method), and check `IP 주소` (IP address) and `포트` (Port)
- Change the network information of the controller, and then connect the controller
	1. `전광판 연결` (LED display connection) tab, top right `엔지니어 설정…` (Engineer settings…) > `연결·네트워크` (Connection · Network) tab > `네트워크 목록` (Network list)
	2. `찾기` (Find) (in the button row below: `찾기` (Find)/`적용` (Apply)/`연결` (Connect)/`재시작` (Restart))
	3. Select the MAC address of the controller that you want to connect in the list on the left (each line shows board · IP · MAC · version) — when you select it or double-click it, the fields on the right are filled in
	4. **Change the network information**: `IP 주소` (IP address), `서브넷` (Subnet), `게이트웨이` (Gateway), `포트` (Port), and so on
	5. `적용` (Apply)
	6. `찾기` (Find)
	7. Select the MAC address of the controller that you want to connect in the list
	8. Check that the network information changed
	9. `연결` (Connect)
	10. On the `전광판 연결` (LED display connection) tab, check the method selected in `연결 방식` (Connection method) (`네트워크(보통)` (Network (normal)) and so on), `IP 주소` (IP address), and `포트` (Port)
#### Reference
- **You can check the communication connection status with the `전광판 응답 확인` (Check display response) button**
- The settings are saved automatically as soon as you enter them. You do not need to save or close anything. If the physical connection and the settings are correct, the communication connection is complete when you check `연결 방식` (Connection method), `포트` (Port), `IP 주소` (IP address), and so on

> [!note] For more about the Ethernet connection, see [[2.1.1. Ethernet Communication Settings]]

### 3. Set the LED display size

- `화면 설정` (Screen settings) > `전광판 해상도` (LED display resolution)
- Enter `세로` (Height) (rows), `가로` (Width) (columns), and `배열` (Layout) for all the LED modules that you set up
	- `색심도` (Color depth) is a value that the controller reports. You do not enter it
- `전송` (Send)

> [!note] For details, see the following
> - LED modules: [[2.6.1. LED Module Guide]], [[2.6.2. LED Module Layout]]
> - How to set the LED display size: [[2.2.1. Screen Size Settings]]

### 4. Set the display signal

> [!important] Be sure to check this!
> Before you set the display signal, check the display signal of the module in [[3.1. LED Module Information and Display Signals]]
> For modules of other companies, ask [[Repair Service and Technical Inquiries|Dabit Solution]] whether they are compatible with the controller before you buy the controller, or send the module and request a compatibility test


- `화면 설정` (Screen settings) tab, top right `엔지니어 설정…` (Engineer settings…) > `표출신호 설정` (Display signal settings) tab
- Display signal: `the display signal of the module`
- `색 순서` (Color order): `RGB` — if a color that is different from the color you sent shows, change it one at a time, starting from RGB. How: [[2.3.1. Display Signal Settings]], «When the colors look different»
- `스캔 순서` (Scan order): `138 IC` (default value)
- `선택한 신호 적용` (Apply selected signal) — the color order and scan order are also sent with the signal at this time
### 5. Display test
- Test module: DABIT P3 2R6C 16S
- `메시지 표출` (Message display) > `HEX 프로토콜` (HEX protocol) > enter `글자색` (Text color): `1234567` and `표출 문구` (Display message): `적녹노파분청흰Aa12!@` («red, green, yellow, blue, pink, cyan, white» + Aa12!@) > `전송` (Send) on the `표출 문구` (Display message) line
	- This `전송` (Send) sends the `전체 패킷` (Full packet) in `ASCII 패킷` (ASCII packet) below (the values in the HEX fields are reflected automatically)
- Display screen
	![[guide2.png|350]]
- If the modules are smaller than 2 rows and 6 columns, check the display with the `이동` (Move) effect
	- `입장 효과` (Entry effect): `이동` (Move)
	- `퇴장 효과` (Exit effect): `이동` (Move)
**The video below makes the content easier to understand.**
<iframe width="560" height="315" src="https://www.youtube.com/embed/hQ26Y2i-_5c" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

Watch on the Dabit Solution YouTube channel: https://www.youtube.com/watch?v=hQ26Y2i-_5c (Korean)



---
