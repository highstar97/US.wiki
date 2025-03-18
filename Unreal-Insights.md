#  Unreal Insights

## ✔️ Unreal Insights를 통한 원인 추적 및 분석
> <img src="https://github.com/user-attachments/assets/24df9acd-3595-49b0-9572-458395c95c68" width="700" height="350" />

* 총 10만 개의 메일 데이터를 Data Batch Size(한 번에 처리하는 데이터 양)만큼씩 처리했을 때, `AddItem()`과 `SetListItems()`의 성능 비교 분석

## ✔️ 분석 결과

#### ⏰ 총 처리 시간
* 0.23초 만에 10만 개의 데이터를 처리할 수 있을 정도로 'SetListItems()' 방식이 압도적 성능을 보임

> <img src="https://github.com/user-attachments/assets/3448aaf5-ea15-402f-8825-dfb97660c894" width="600" height="300" />
> <img src="https://github.com/user-attachments/assets/93d9d046-d8f5-4b2d-9d1b-6f7d7d767c89" width="400" height="400" />

#### 📈 최저 FPS
* 데이터가 많아질수록 급격히 저하되는 'AddItems()' 방식에 비해 'SetListItems()' 는 안정적으로 유지

> <img src="https://github.com/user-attachments/assets/ab3a2671-b025-4421-92a1-6f84462a26b2" width="600" height="300" />
> <img src="https://github.com/user-attachments/assets/7aea8123-87c6-4f22-a15f-8a36ee16f4d4" width="400" height="400" />

#### ⏰ 한 프레임에서 걸린 최대 시간
* 'SetListItems( )' 방식은 Data Batch Size와 상관없이 일정하게 좋은 성능 유지

> <img src="https://github.com/user-attachments/assets/fb1a444b-3756-4194-be68-979dd2bb53c6" width="600" height="300" />
> <img src="https://github.com/user-attachments/assets/2553ed66-b502-423e-8b63-67fb2355fa04" width="400" height="400" />