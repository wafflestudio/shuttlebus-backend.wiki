## API
> [GET /api/v1/stations/{station_id}](https://github.com/wafflestudio/shuttlebus-backend/wiki/API#정류장-상세정보) 정류장 상세정보   
> [GET /api/v1/buses/{bus_id}](https://github.com/wafflestudio/shuttlebus-backend/wiki/API#버스-상세정보) 버스 상세정보   
> [GET api/v1/stations](https://github.com/wafflestudio/shuttlebus-backend/wiki/API#정류장만-검색) 정류장만 검색   
> [GET /api/v1/find](https://github.com/wafflestudio/shuttlebus-backend/wiki/API#통합-검색) 통합 검색    
> [GET /api/v1/findpath](https://github.com/wafflestudio/shuttlebus-backend/wiki/API#길찾기) 길찾기   
> [GET /api/v1/feedback](https://github.com/wafflestudio/shuttlebus-backend/wiki/API#피드백) 피드백   
***
## 정류장 상세정보
- **URL**  

  /api/v1/stations/{station_id}

- **Method**  

  `GET`

- **URL Params**

  None

- **Data Params**
  
  None

- **Success Response**
    - **Code:** 200   
      **Content**
      ```
      {
        "id": String  // Station id,
        "name": String  // Station name,
        "direction": String  // 어디 방면,
        "buses": [
          {
            "id": String  // Bus id,
            "name": String  // Bus name,
            "is_shuttle": Bool  // 셔틀버스면 true 아니면 false,
            "arrival_time": Int  // 몇 분 후 도착(없으면 None),
            "before_stops": Int  // 몇 정거장 전(없으면 None)
          },
          ...buses
        ](없으면 빈 list)
      }
      ```
- **Error Response**   
    - station이 존재하지 않는 경우   
      **Code:** 400   
      **Content**
      ```
      {   
        "errorcode": 10001,   
        "message": "Invalid station id"   
      }
      ```
- **Sample Call**:
- **Notes**: 
## 버스 상세정보
- **URL**  

  /api/v1/buses/{bus_id}

- **Method**  

  `GET`

- **URL Params**

  None

- **Data Params**
  
  None

- **Success Response**
    - **Code:** 200   
      **Content**
      ```
      {
        "id": String  // Bus id,
        "name": String  // Bus name,
        "is_shuttle": Bool  // 셔틀버스면 true 아니면 false,
        "departure_station": String  // 출발지,
        "arrival_station": String  // 도착지,
        "allocation": Int  // 배차간격(분 단위),
        "first_bus": Time(%H:%M)  // 첫차 시간 ex. 6:00,
        "last_bus": Time(%H:%M)  // 막차 시간 ex. 23:50,
        "turnning_point_idx": int  // 회차지 idx(없으면 None),
        "stations": [  // 정류장 list
          {
            "idx": int  // 정류장들 인덱싱(출발지는 0, 1씩 증가)
            "id": String  // Station id,
            "name": String  // Station name,
          },
          ...
        ]
        "operating_bus": [  // 운행중인 버스 list
          {
            "idx": int  // 운행 버스가 있는 정류장 idx값(8이면 버스는 8과 9사이에 있음),
            "top": int  // 전 정거장에서 얼마나 떨어져있는지 나타냄
            "plateNo": String  // 버스 번호판(셔틀버스는 None),
          },
          ...
        ]
      }
      ```
- **Error Response**   
    - bus가 존재하지 않는 경우   
      **Code:** 400   
      **Content**
      ```
      {   
        "errorcode": 20001,   
        "message": "Invalid bus id"   
      }
      ```
- **Sample Call**:
- **Notes**: 
## 정류장만 검색
- **URL**  

  /api/v1/stations

- **Method**  

  `GET`

- **URL Params**

  **Required**:

  `?query={string}`

- **Data Params**
  
  None

- **Success Response**
    - **Code:** 200   
      **Content**
      ```
      {
        "result": [  // 정렬기준은 가장 정확도가 높은 것 우선
          {
            "id": String  // station id
            "name": String  // station name
            "to": String  // 방면
            "dir": Int  // 1:시계, 2: 반시계, 3: 등산, 4: 하산
          },
          ...
        ]
      }
      ```
- **Error Response**   
  None   
- **Sample Call**:
- **Notes**:
## 통합 검색
- **URL**  

  /api/v1/find

- **Method**  

  `GET`

- **URL Params**
  
  **Required**:

  `?query={string}`

- **Data Params**

  None

- **Success Response**
    - **Code:** 200   
      **Content**
      ```
      {
        "station_result": [  // 정류장 검색 결과, 정렬기준은 가장 정확도가 높은 것 우선
          {
            "id": String  // station id
            "name": String  // station name
            "to": String  // 방면
            "dir": Int  // 1:시계, 2: 반시계, 3: 등산, 4: 하산
          },
          ...
        ]
        "bus_result": [  // 버스 검색 결과, 정렬기준은 가장 정확도가 높은 것 우선
          {
            "id": String  // bus id
            "name": String  // bus name
          },
          ...
        ]
      }
      ```
- **Error Response**   
  None   
- **Sample Call**:
- **Notes**:
## 길찾기
- **URL**  

  /api/v1/findpath

- **Method**  

  `GET`

- **URL Params**

  **Required**:

  `?from={station_id}&to={station_id}`

- **Data Params**

  None

- **Success Response**
    - **Code:** 200   
      **Content**
      ```
      {
        "station_id": String // 정류장 id (departing)
        "bus": [ // 출발지 - 목적지 잇는 버스들 리스트, 정렬기준은 "expected_time" 오름차순
          { 
            "id": String // 버스 id
            "arrive_in": String // 몇 분 후에 버스 도착하는지
            "expected_time": String // 목적지까지 걸리는 예상 시간
          }
          ...
        ](없으면 빈 list)
      }
      ```
- **Error Response**   
    - station이 존재하지 않는 경우   
      **Code:** 400   
      **Content**
      ```
      {   
        "errorcode": 10001,   
        "message": "invalid station id"   
      }
      ```
    - 출발지와 목적지가 같은 경우   
      **Code:** 400   
      **Content**
      ```
      {   
        "errorcode": 10002,   
        "message": "Same station chosen"   
      }
      ```
- **Sample Call**:
- **Notes**:
## 피드백
- **URL**  

  /api/v1/feedback

- **Method**  

  `POST`

- **URL Params**
  
  None

- **Data Params**

  **Required**:

  `type=[String]`  // 피드백 타입 (기능/디자인/운영)  
  `content=[String]`   

- **Success Response**
    - **Code:** 200   
      **Content**
      ```
      {
      }
      ```
- **Error Response**   
  None
- **Sample Call**:
- **Notes**: