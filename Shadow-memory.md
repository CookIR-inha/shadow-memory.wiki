# Shadow memory
프로그램 메모리의 상태나 접근 가능 여부 등의 메타데이터를 관리하기 위한 별도의 메모리 영역이다.  

![shadow1](https://github.com/CookIR-inha/llvmpass/blob/main/documents/ShadowMemory/shadow1.png)
## Where to use?
Use-After-Free를 탐지하기 위해, 특정 메모리 주소에 접근할 때 그 주소로의 접근이 허용되는지 확인하기 위해 사용한다.

## Design
### Mapping
#### 직접 매핑 방식(direct mapping)
프로그램 메모리에 대응하는 섀도우 메모리 주소를 빠르게 찾기 위해 직접 매핑 방식을 사용한다.
#### 매핑 함수
`ShadowAddr = (Addr >> Scale) + Offset`  
* ShadowAddr: 섀도우 메모리 주소  
* Addr: 프로그램의 메모리 주소  
* Scale: 프로그램 메모리의 몇 바이트를 한 바이트에 매핑할지 결정하는 시프트 비트 수  
  * 예를들어 Scale = 3일 경우, 2^3 = 8이므로, 프로그램 메모리 8바이트를 섀도우 메모리 1바이트에 매핑한다. 따라서 섀도우 메모리는 프로그램이 사용할 수 있는 전체 가상 메모리의 1/8을 차지한다.  
  * Scale이 클수록, 섀도우 메모리가 차지하는 주소 공간이 작아지므로 주소 공간을 절약할 수 있다.  
  * 메모리 할당이 2^Scale 바이트로 정렬되어야 하므로, Scale이 클수록 메모리 할당자의 복잡도가 증가하고 적은 공간을 할당할 때 낭비되는 주소공간이 늘어날 수 있다. (내부 단편화)  
* Offset: 섀도우 메모리 영역의 시작 주소  

예를들어 Addr이 0xABABCDCD, Scale이 4, Offset이 0x20000000이라면, ShadowAddr = 0x0ABABCDC + 0x20000000이므로 ShadowAddr은 0x2ABABCDC가 된다.  
### Encoding
각 섀도우 메모리의 바이트(이하 섀도우 바이트)는 그에 대응되는 프로그램 메모리의 **상태**를 나타낸다.  
#### ASAN에 사용된 인코딩 방식 (예시)
* 값 `0`: 해당 섀도우 바이트에 매핑된 프로그램 메모리의 블록이 모두 **접근 가능**함을 나타낸다.  
![shadow2](https://github.com/CookIR-inha/llvmpass/blob/main/documents/ShadowMemory/shadow2.png)  
* 양수 값 `k`:  해당 블록의 첫 k바이트만 **접근 가능**함을 나타낸다.  
![shadow3](https://github.com/CookIR-inha/llvmpass/blob/main/documents/ShadowMemory/shadow3.png)  
* 음수 값: 해당 블록이 모두 **접근 불가능**함을 나타낸다.  
  * 각 음수 값은 접근 불가능한 메모리의 유형을 나타낼 수 있다.  
  * 예를들어 -1은 할당되지 않은 메모리, -2는 할당 해제된 메모리 등  

  ![shadow4](https://github.com/CookIR-inha/llvmpass/blob/main/documents/ShadowMemory/shadow4.png)  
## Implementation
### Shadow memory allocation
섀도우 메모리는 프로그램 메모리의 모든 주소가 매핑되어야 하므로 **사전에 할당**되어야 하며, 직접 매핑 방식을 사용하기 때문에 **고정된 주소**를 사용한다. 이를 위해 메모리 주소를 직접 지정하여 할당할 수 있는 **mmap**함수를 사용한다. 

### Program memory allocation/free
프로그램 메모리가 **할당**될 때, 해당 메모리에 대응하는 섀도우 메모리를 **접근 가능 상태**로 설정한다.  
프로그램 메모리가 **해제**될 때, 해당 메모리에 대응하는 섀도우 메모리를 **접근 불가 상태**로 설정한다.  

### Program memory read/write
프로그램 메모리에 **접근**할 때(r/w), 해당 메모리에 대응하는 섀도우 메모리 값을 통해 **접근 가능 여부**를 판단한다. 접근 불가능하다면 메모리 버그로 판단하고 **에러**를 보고한다.  

* 이슈 및 고려사항  
  * 64비트 시스템에서 프로세스의 가상주소의 유효한 비트는 47비트이다.  
    이 주소공간의 1/8인 16TiB만큼 할당하려 하면 에러가 난다.  
    먼저 해당 주소에 대해 예약만 하고 실제 사용할때 할당하는 lazy allocation이라는 방식이 있다고 한다.  
    그리고 ASAN에서는 어떻게 해결했는지 참고한다.
    - 일단 mmap호출시 옵션으로 MAP_NORESERVE 사용하니 에러 안뜸  
      근데 memset(shadow_memory, -1, SHADOW_SIZE);  
      으로 전체를 초기화 하니까 메모리 사용량 초과로 프로세스 죽음(Killed 뜸).  
    - 인코딩 방식을 변경하면 해결될 것 같음  
      memset으로 초기화 하지 않으면 mmap으로 할당받은 공간은 전부 0으로 초기화 되어있음  
      따라서 0이면 할당되지 않은 영역(접근 불가)  
      1~8이면 첫 k바이트만 접근 가능  
      음수면 할당 해제된 영역 등 다른 상태(접근 불가)
      이렇게 정의하면 처음에 초기화 할 필요도 없고 직관적임

  * 스택, 전역변수도 관리하는 것을 고려할 것  
    (함수 진입 시 섀도우 메모리를 업데이트하고, 함수 종료 시 복구)  
  * 다른 할당함수도 고려할 것 (calloc, realloc, aligned_alloc, valloc, posix_memalign??)  
  * free할 때 섀도우 메모리의 상태를 기록해야 하는데, free할 주소와 크기가 필요함
    그런데 pass가 적용될 소스코드의 free함수에는 size가 전달되지 않음. softbound에 사용할 메타데이터를 이용해 size를 알아내야 할 듯  

## Reference
https://www.usenix.org/system/files/conference/atc12/atc12-final39.pdf