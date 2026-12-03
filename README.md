<div align="center">

<img src="./Docs/banner.svg" width="100%" alt="Nojin9 Banner"/>

<br/>

### 언니의 옷장에서 시작되는, 우리 사이의 특별한 이야기

옷을 빌리고, 돌려주고, 감사의 마음까지 전하는 iOS 옷장 공유 서비스

<br/>

![iOS](https://img.shields.io/badge/iOS-171819?style=flat-square&logo=apple&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-FA7343?style=flat-square&logo=swift&logoColor=white)
![SwiftUI](https://img.shields.io/badge/SwiftUI-007AFF?style=flat-square&logo=swift&logoColor=white)
![Vision](https://img.shields.io/badge/Vision-FF2580?style=flat-square)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white)

[**Figma Design**](https://www.figma.com/design/97Qvb8ZgCxWBFCLvitJoir/C4-FiKii?node-id=1-3)
 ·
[**Data Management**](./Docs/DataManagement.md)

Apple Developer Academy @ POSTECH · Challenge 4

</div>

<br/>

## 💌 About Nojin9

> **옷을 나누는 일이, 마음을 나누는 일이 될 수 있도록.**

가까운 사이에서 옷을 빌려 입는 일은 자연스럽지만,
빌리고 싶은 옷을 확인하고, 허락을 구하고,
반납 일정을 기억하는 과정은 번거로울 수 있습니다.

Nojin9은 서로의 옷장을 공유하고, 하트를 사용해 원하는 옷을 빌리며,
반납 후 감사 편지까지 남길 수 있는 서비스입니다.

단순히 옷을 빌리는 것을 넘어,
서로의 취향과 일상을 공유하는 따뜻한 경험을 제공합니다.

<br/>

## Main Features

| Feature | Description |
| :--- | :--- |
| **공유 옷장** | 언니들의 옷장을 둘러보고 카테고리별로 원하는 물품을 탐색합니다. |
| **내 옷장** | 내가 가지고 있는 옷을 등록하고 공유할 수 있습니다. |
| **자동 배경 제거** | Vision Framework를 활용해 옷 사진의 배경을 제거하고 스티커 형태의 이미지로 구성합니다. |
| **빌려오기** | 대여 기간과 필요한 하트를 확인하고 원하는 물품을 빌립니다. |
| **돌려주기** | 빌린 물품의 반납 기한과 상태를 확인하고 반납합니다. |
| **감사 편지** | 사진과 메시지를 통해 옷을 빌려준 사람에게 고마움을 전합니다. |

<br/>

## App Preview

<div align="center">

<table>
  <tr>
    <th>공유 옷장</th>
    <th>빌려오기</th>
    <th>돌려주기</th>
    <th>감사 편지</th>
  </tr>
  <tr>
    <td><img src="./Docs/home.png" width="190" alt="공유 옷장"/></td>
    <td><img src="./Docs/rental.png" width="190" alt="빌려오기"/></td>
    <td><img src="./Docs/return.png" width="190" alt="돌려주기"/></td>
    <td><img src="./Docs/letter.png" width="190" alt="감사 편지"/></td>
  </tr>
  <tr>
    <td align="center">언니의 옷장 탐색</td>
    <td align="center">하트를 사용한 대여</td>
    <td align="center">물품 상태 확인 및 반납</td>
    <td align="center">사진과 마음을 담은 편지</td>
  </tr>
</table>

</div>

<br/>

## User Flow

```mermaid
flowchart LR
    A["공유 옷장"] --> B["물품 선택"]
    B --> C["빌려오기"]
    C --> D["돌려주기"]
    D --> E["감사 편지"]

    classDef pink fill:#FFE5F0,stroke:#FF2580,color:#171819,stroke-width:1.5px;
    class A,B,C,D,E pink;
```

<br/>

## Tech Stack

| Category | Technology |
| :--- | :--- |
| Platform | iOS |
| Language | Swift |
| UI Framework | SwiftUI |
| Image Processing | Vision, Core Image, Core Graphics, ImageIO |
| State Management | Combine, ObservableObject |
| Data Management | AppDataStore, AppDataSnapshot, MockData |
| Design | Figma |
| Collaboration | Git, GitHub |

<br/>

## Technical Highlights

### 01. Vision 기반 의류 배경 제거

사용자가 촬영하거나 선택한 사진에서 전경을 추출하여,
실제 옷장에 걸려 있는 것과 같은 스티커 형태의 이미지를 생성합니다.

- `VNGenerateForegroundInstanceMaskRequest`를 활용한 전경 인스턴스 마스크 생성
- Core Image를 활용한 배경 제거 및 이미지 합성
- 흰색 외곽선을 적용한 스티커 형태의 이미지 생성
- 이미지 방향 보정을 통한 회전 문제 개선
- 비동기 이미지 처리를 통한 UI 작업 부담 완화

```mermaid
flowchart LR
    A["원본 사진"] --> B["이미지 방향 보정"]
    B --> C["Vision 전경 추출"]
    C --> D["배경 제거"]
    D --> E["외곽선 적용"]
    E --> F["옷장 등록"]

    classDef pink fill:#FFE5F0,stroke:#FF2580,color:#171819;
    class A,B,C,D,E,F pink;
```

**Related Files**

- [VisionClothCutoutService.swift](./Nojin9/Features/ClothCutout/VisionClothCutoutService.swift)
- [ClothCutoutService.swift](./Nojin9/Features/ClothCutout/ClothCutoutService.swift)
- [UIImage+Orientation.swift](./Nojin9/Features/ClothCutout/UIImage+Orientation.swift)

<br/>

### 02. 카테고리 기반 옷장 구성

사용자가 등록한 물품을 카테고리에 따라 분류하고,
내 옷장과 공유 옷장에 표시합니다.

- 상의, 하의, 기타 카테고리별 물품 분류
- 사용자별 옷장 데이터 관리
- 물품 등록 및 대여 상태에 따른 화면 업데이트
- 옷장 전체 보기와 물품 상세 화면 연결

<br/>

### 03. 대여 및 반납 상태 관리

`AppDataStore`를 중심으로 사용자, 물품, 대여 정보를 관리하여
여러 화면에서 일관된 상태를 유지할 수 있도록 구성합니다.

| 사용자 행동 | 데이터 변화 |
| :--- | :--- |
| 물품 등록 | 옷장에 새로운 물품 추가 |
| 빌려오기 | 하트 차감 및 대여 상태 변경 |
| 대여 중 | 빌린 물품 상태 표시 |
| 돌려주기 | 반납 상태 업데이트 |

**Related Files**

- [AppDataModels.swift](./Nojin9/Data/AppDataModels.swift)
- [AppDataStore.swift](./Nojin9/Data/AppDataStore.swift)
- [AppDataSnapshot.swift](./Nojin9/Data/AppDataSnapshot.swift)
- [MockData.swift](./Nojin9/Data/MockData.swift)

<br/>

## Project Structure

```text
Nojin9
├── App
├── Core
├── Data
│   ├── AppDataModels.swift
│   ├── AppDataStore.swift
│   ├── AppDataSnapshot.swift
│   └── MockData.swift
│
├── Features
│   ├── Onboarding
│   ├── Home
│   ├── MyCloset
│   ├── FriendCloset
│   ├── Upload
│   ├── ClothCutout
│   ├── Rental
│   ├── Return
│   ├── Review
│   ├── MyPage
│   └── DesignSystem
│
└── Assets.xcassets
```

<br/>

## Design System

Nojin9은 실제 옷장을 연상시키는 일러스트와 스티커 형태의
물품 이미지, 따뜻한 핑크 컬러를 통해 친근한 공유 경험을 전달합니다.

| Primary | Secondary | Black | White |
| :---: | :---: | :---: | :---: |
| ![#FF2580](https://img.shields.io/badge/FF2580-FF2580?style=for-the-badge) | ![#FFE5F0](https://img.shields.io/badge/FFE5F0-FFE5F0?style=for-the-badge&logoColor=black) | ![#171819](https://img.shields.io/badge/171819-171819?style=for-the-badge) | ![#FFFFFF](https://img.shields.io/badge/FFFFFF-FFFFFF?style=for-the-badge&logoColor=black) |

[View Design System on Figma](https://www.figma.com/design/97Qvb8ZgCxWBFCLvitJoir/C4-FiKii?node-id=208-1167)

<br/>

## Getting Started

### Installation

```bash
git clone https://github.com/DeveloperAcademy-POSTECH/2026-C4-M9-nojin9.git

cd 2026-C4-M9-nojin9

git checkout develop

open Nojin9.xcodeproj
```

Xcode에서 시뮬레이터 또는 실제 기기를 선택한 후 실행합니다.

> 본 프로젝트는 Apple Developer Academy의 Challenge 4에서
> 제작한 Working Prototype입니다.
> MockData를 기반으로 핵심 사용자 경험과 상태 변화를 구현했으며,
> 실제 서버 연동, 로그인 및 영구 저장은 프로토타입 범위에 포함되지 않습니다.

<br/>

## Team Nojin9

<div align="center">

**Apple Developer Academy @ POSTECH**

2026 · Challenge 4 · Team Nojin9

<a href="https://github.com/DeveloperAcademy-POSTECH/2026-C4-M9-nojin9/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=DeveloperAcademy-POSTECH/2026-C4-M9-nojin9"/>
</a>

<br/>

[Meet Our Contributors](https://github.com/DeveloperAcademy-POSTECH/2026-C4-M9-nojin9/graphs/contributors)

</div>

<br/>

---

<div align="center">

**Share a closet, Share a little love.**

Made with love by Team Nojin9 💗

</div>
