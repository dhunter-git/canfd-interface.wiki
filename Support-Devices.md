# 개요
다음과 같은 순서로 호환성을 개발할 예정입니다. 아래는 현 시점에서 CAN-FD 를 지원하는 거의 대부분의 대형 업체 목록입니다.

# CAN-FD to USB Interface 주요 제조 업체 및 기본 상품 
| Country | Device Maker | Unit name | Price | Description |
| --- | --- | --- | --- | --- |
| Germany | PEAK-System | PCAN-USB FD | 270 EUR | I have it! |
| Sweden | Kvaser | Leaf v3 | 407 USD | |
| Germany | VECTOR Informatik | VN1610 | ~2000 USD | non-official price |
| US | Intrepid Control System | VALUECAN 4-2A | 320 USD | |
| Germany | ETAS | ES582.1 | ~3500 USD | non-official price |

# 개발 커멘트
Intrepid의 장비가 저렴하지만, 한번도 사용해본 적이 없고 API가 rolling stage 상태로 개발 우선 순위가 다소 낮습니다.
ETAS는 ES582.1 에서 CAN-FD를 하드웨어적으로 지원합니다.
그러나 Busmaster의 HW 지원 주석에 보면 CAN-FD를 Open Source 에는 제공하지 않는다고 되어있습니다.
추가로 EBI-IP 자체가 CAN 외에도 다양한 인터페이스를 지원하다보니 지나치게 복잡합니다.

EBI-IP가 x64 전용이다보니 개발도 일단 x64를 위주로 진행할 생각입니다.

# USB VID
각 회사를 적절히 분류할 enum 으로 USB-IF의 Vendor ID를 쓰고자 합니다.
| Company | USB-IF Vendor ID [dec] |
| --- | --- |
| PEAK‐System‐Technik | 3186 |
| Vector Informatik GmbH | 4680 |
| KVASER AB | 3069 |
| Robert Bosch GmbH | 4236 |
| Intrepid Control Systems, Inc. | 2364 |

# 각 회사의 드라이버 및 API
각 회사의 드라이버들은 다음 링크에서 받을 수 있습니다. 문서 작성 시점 최신 버전도 같이 기재합니다. 
* PEAK Device driver 4.6.1 : https://www.peak-system.com/PCAN-USB-FD.365.0.html?&L=1
하단의 Downloads -> Device driver setup for windows
* Kvaser Drivers 5.48.995 : https://kvaser.com/download/
* Vector Driver Setup 25.10.0 : https://www.vector.com/int/en/download/vector-driver-setup-25-10-0-for-windows-10-and-11/
* Intrepid Product Drivers : https://intrepidcs.com/support/support-resources/
* ETAS HSP V14.4.0 : https://www.etas.com/ww/en/downloads/software-downloads-overview/hsp-hardware-service-pack/
  * HSP : Hardware Support Pack

각 회사의 API는 다음 링크에서 받을 수 있습니다.
* PEAK PCAN-Basic V4.10.0.964 : https://www.peak-system.com/PCAN-Basic.239.0.html?&L=1
  * Can redistribute : [[EULA: PEAK System|https://www.peak-system.com/EULA.495.0.html?&L=1]]
* Kvaser CANlib SDK 5.48.995 : https://kvaser.com/developer/canlib-sdk/
  * Can redistribute some dll file : REDISTRIBUTABLES.txt in CANlib
* VECTOR XL Driver Library 24.40.32 : https://www.vector.com/int/en/download/xl-driver-library/
  * Redistribute prohibited : [[Vector TERMS OF USE for Free Software|https://cdn.vector.com/cms/content/corporate/terms-and-conditions/Vector_Terms_of_Use_for_Free_Software.pdf]]
* Intrepid libicsneo (git rolling) : https://github.com/intrepidcs/libicsneo
  * Binary redistribute with copyright notice : [[LICENSE file|https://github.com/intrepidcs/libicsneo/blob/master/LICENSE]]
* ETAS BOA EBI-IP v2.41.0 20240725 : https://www.etas.com/ww/ko/downloads/?path=%2Fproducts_ES500&page=1&order=asc&layout=table
  * BOA : Basic OpenAPI
  * EBI-IP : ECU and Bus interface packages
  * Can Delivery said in BOA Users Guide.pdf
  * by BOA_EBI_Distribution_Package_Installer_x86/x64.exe or EBI-IP

reference : https://github.com/rbei-etas/busmaster/wiki/Hardware-support
