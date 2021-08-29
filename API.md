## API
> [GET /api/v1/stations/{station_id}](https://github.com/wafflestudio/shuttlebus-backend/wiki/API#정류장-상세정보) 정류장 상세정보   
> [GET /api/v1/buses/{bus_id}](https://github.com/wafflestudio/shuttlebus-backend/wiki/API#버스-상세정보) 버스 상세정보   
> [GET /api/v1/shuttlebuses/{bus_id}](https://github.com/wafflestudio/shuttlebus-backend/wiki/API#셔틀버스-상세정보) 셔틀버스 상세정보   
> [GET api/v1/stations](https://github.com/wafflestudio/shuttlebus-backend/wiki/API#정류장만-검색) 정류장만 검색   
> [GET /api/v1/find](https://github.com/wafflestudio/shuttlebus-backend/wiki/API#통합-검색) 통합 검색    
> [GET /api/v1/findpath](https://github.com/wafflestudio/shuttlebus-backend/wiki/API#길찾기) 길찾기   
> [GET /api/v1/stationlist](https://github.com/wafflestudio/shuttlebus-backend/wiki/API#정류장리스트) 정류장리스트   
> [POST /api/v1/feedback](https://github.com/wafflestudio/shuttlebus-backend/wiki/API#피드백) 피드백   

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
        "direction_rep": String  // 어디 방면(대표 하나만),
        "longitude": String  // 경도 WGS 84 기준,
        "latitude": String  // 위도 WGS 84 기준,
        "buses": [
          {
            "id": String  // Bus id,
            "name": String  // Bus name,
            "is_shuttle": Bool  // 셔틀버스면 true 아니면 false,
            "arrival_time": String  // 몇 분 후 도착[몇 정거장 전], 없으면 ""
            "direction": String // 노선 별 다음 정거장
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
        "range": String // 시점 종점(sep=",") ex. 낙성대역,제2공학관
        "is_shuttle": Bool  // 셔틀버스면 true 아니면 false,
        "allocation": Int  // 배차간격(분 단위),
        "first_bus": Time(%H:%M)  // 첫차 시간 ex. 6:00,
        "last_bus": Time(%H:%M)  // 막차 시간 ex. 23:50,
        "stations": [  // 정류장 list
          {
            "idx": int  // 정류장들 인덱싱(출발지는 0, 1씩 증가)
            "id": String  // Station id,
            "name": String  // Station name,
          },
          ...
        ]
        "operating_buses": [  // 운행중인 버스 list
          {
            "station_id": int  // 해당 버스가 곧 도착할 정류장 id
            "arriving_at": String  // 해당 버스가 곧 도착할 정류장 이름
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
## 셔틀버스 상세정보
- **URL**  

  /api/v1/shuttlebuses/{bus_id}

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
        "id": String  // Bus id
        "name": String  // Bus name
        "is_shuttle": Bool  // 셔틀버스면 true 아니면 false
        "operating_section": String  // 운행 구간
        "time_required": String  // 소요 시간 (정/역순환 셔틀의 경우 NULL)
        "dispatch_interval": [  // 배차 간격
          {
            "time": String  // 기간 (07:00 ~ 08:50)
            "interval": String  // 배차 (5분 간격)
          },
          ...
        ]
        "stations": [  // 정류장 list
          {
            "idx": int  // 정류장들 인덱싱(출발지는 0, 1씩 증가)
            "id": String  // Station id,
            "name": String  // Station name,
          },
          ...
        ]
      }
      ```
- **Error Response**   
    - 해당 id의 버스가 존재하지 않는 경우   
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

  태그 없을 때: `?query={string}`  // query가 없어 null이면 모든 정류장 response
  or   
  태그 있을 때:`?query={string}&tag={string}`  // tag는 하나만 있을 수 있음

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
            "to": String  // 방면 (다음 정류장)
            "type": Int  // 1:시계, 2: 반대, 3: 편도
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

  태그 없을 때: `?query={string}`  // query가 없어 null이면 모든 정류장과 버스를 response
  or   
  태그 있을 때:`?query={string}&tag={string}`  // tag는 하나만 있을 수 있음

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
            "to": String  // 방면 (다음 정류장)
            "type": Int  // 1:시계, 2: 반대, 3: 편도
          },
          ...
        ]
        "bus_result": [  // 버스 검색 결과, 정렬기준은 가장 정확도가 높은 것 우선
          {
            "id": String  // bus id
            "name": String  // bus name
            "type": Int  // 1: 시내, 2: 셔틀, 3: 마을, 4: 야간
          },
          ...
        ]
      }
      ```
- **Error Response**   
  None   
- **Sample Call**:
- **Notes**:
## 길찾기 (v1에서는 포함하지 않음.)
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

  `content=[String]`   

- **Success Response**
    - **Code:** 200   
      **Content**
      ```
      {
            "content": "샤틀버스 좋아요~!"
      }
      ```
- **Error Response**   
  None
- **Sample Call**:
- **Notes**: index를 제목으로, feedback을 내용으로 자동으로 메일이 보내지도록 설정.

## 정류장리스트
- **URL**  

  /api/v1/stationlist/

- **Method**  

  `GET`

- **URL Params**

  **Required**:
  
  None

- **Data Params**
  
  None

- **Success Response**
    - **Code:** 200   
      **Content**
      ```
      [
         {"direction_rep": "버스 방향",
          "name": "정류장 이름",
          "id": "정류장 ars-id"
          "latitude": "위도",
          "longitude": "경도"
         },
        ...
         {
          ...
         }          
      ]
      ```
- **Error Response**   
  None   
- **Sample Call**:
- **Notes**: