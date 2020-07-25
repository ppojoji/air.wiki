
# 측정소 목록 
Kselect>[시도별]<select>
<select>[측정소 목록]</select>


# 스키마

## station(관측소)

```
<stationName>신풍동</stationName>
<addr>경기 수원시 팔달구 신풍로 23번길 68선경도서관</addr>
<year>1986</year>
<oper>경기도보건환경연구원</oper>
<photo>http://www.airkorea.or.kr/airkorea/station_photo/NAMIS/station_images/131111/INSIDE_OTHER_1.jpg</photo>
<vrml/>
<map>http://www.airkorea.or.kr/airkorea/station_map/131111.gif</map>
<mangName>도시대기</mangName>
<item>SO2, CO, O3, NO2, PM10, PM2.5</item>
<dmX>37.283798</dmX>
<dmY>127.010472</dmY>
```

* seq (pk)
* sido - 
* station_name
* station_addr
* station_lat(경도?) - dmX
* station_lng(위도?) - dmY


## pmdata

관측소별 관측 정보

```
<dataTime>2020-07-25 04:00</dataTime>
<mangName>도시대기</mangName>
<so2Value>0.002</so2Value>
<coValue>0.3</coValue>
<o3Value>0.014</o3Value>
<no2Value>0.015</no2Value>
<pm10Value>4</pm10Value>
<pm10Value24>7</pm10Value24>
<pm25Value>1</pm25Value>
<pm25Value24>2</pm25Value24>
<khaiValue>25</khaiValue>
<khaiGrade>1</khaiGrade>
<so2Grade>1</so2Grade>
<coGrade>1</coGrade>
<o3Grade>1</o3Grade>
<no2Grade>1</no2Grade>
<pm10Grade>1</pm10Grade>
<pm25Grade>1</pm25Grade>
<pm10Grade1h>1</pm10Grade1h>
<pm25Grade1h>1</pm25Grade1h>
```

* data_time - 2020-07-25 04:00
* pm25 -
* pm10 -
* station(FK: station.seq ) - 어느 관측소의 데이터인지...



## users

미세먼지 수치를 통보받고 싶은 가입자들

* seq(PK)
* email
* nickname


Key entity - 가장 근본이 되는 테이블(엔티티)


## user_data

* user(FK)
* station(FK)
* pm10 - 35
* pm 25 - 80