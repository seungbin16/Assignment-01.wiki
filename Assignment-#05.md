1.GeoPackage 새 데이터베이스를 생성하고 gis_osm_pois_a_free_1 파일을 추가
![1](https://user-images.githubusercontent.com/112973688/197812894-cd21ede5-40c0-4e14-8cce-0c930b5b8260.png)

![2](https://user-images.githubusercontent.com/112973688/197813170-e692777f-323e-416a-897f-ac12f21cc79b.png)


***

2.gis_osm_pois_a_free_1 파일 재투영

![3](https://user-images.githubusercontent.com/112973688/197813304-416721ee-0ff6-43ca-9948-11f3d3b31487.png)

3.재투영 한 파일에서 hotel값만 추출

![4](https://user-images.githubusercontent.com/112973688/197813449-b26f31d9-4ba1-477e-a21c-e08f43029582.png)

![5](https://user-images.githubusercontent.com/112973688/197813496-1c10d0fa-a8e1-4b16-81da-73713912ba31.png)


***

4. London Borough 지도 추가

![6](https://user-images.githubusercontent.com/112973688/197814110-2266420a-5f80-43f5-a908-31d8288a55da.png)

5.hotel값 추출 데이터를 London Borough 지도에 위치로 추출

![7](https://user-images.githubusercontent.com/112973688/197814381-df5fc4b8-4911-4acf-a369-481081b1c87b.png)

![8](https://user-images.githubusercontent.com/112973688/197814448-84983e3c-cabe-4562-a24a-3f2de29b9f34.png)


***

6. 위치로 추출된 데이터 값을 London Borough 지도에 결합 (summary임에 주의, 한국어로 (요약)붙어있는 툴박스 찾아야함)

![9](https://user-images.githubusercontent.com/112973688/197814901-ba013543-6a10-48e5-b2d7-4c24ba82990e.png)

7. Airbnb 데이터 불러오기

![10](https://user-images.githubusercontent.com/112973688/197815083-007cf52e-5084-4916-b14b-0c4414942277.png)


![11](https://user-images.githubusercontent.com/112973688/197815131-15ad8724-5a57-4ebc-a2c1-ed1e1cd272ab.png)

***

8. Airbnb 데이터 레이어 재투영

![12](https://user-images.githubusercontent.com/112973688/197815246-69d1ec96-0eda-45d4-ad99-8d36c50003a9.png)

9. Airbnb 데이터 표현식으로 추출을 통한 선택적인 속성 추출 (표현식은 교재에 있음)

![16](https://user-images.githubusercontent.com/112973688/197815724-39167409-071e-4627-97f0-4ab9ba94819c.png)

![17](https://user-images.githubusercontent.com/112973688/197815752-e0685d8c-b099-4a03-a58b-e2bc5c6c32ed.png)


***

10. hotel 파일과 동일하게 위치로 추출까지 진행

![18](https://user-images.githubusercontent.com/112973688/197816126-8a0d743e-ec2b-4d95-9183-9f6bd45e6422.png)

11. 교재에서 Airbnb의 모든 속성을 결합하라 하였음으로 재투영된 Airbnb 데이터와 ondon Borough 지도에 결합 (summary임에 주의)

![20](https://user-images.githubusercontent.com/112973688/197816531-96482f65-71dd-4395-82c5-52fd160db4dd.png)


***

12. Hotel 데이터 단계별 심볼 나타내기

![13](https://user-images.githubusercontent.com/112973688/197816921-beb19dc4-aa47-4fa3-88ed-8b68e14f938c.png)

![14](https://user-images.githubusercontent.com/112973688/197817003-b339b483-5270-47e8-82c0-fed1de6a0aca.png)

***

13. 스타일 저장

![15](https://user-images.githubusercontent.com/112973688/197817074-a83201b1-61e7-47a8-9178-162cdfc6431d.png)

14.Airbnb 데이터 Hotel 데이터의 스타일 불러온 후 단계별 심볼 나타내기

![21](https://user-images.githubusercontent.com/112973688/197817327-c49d88ad-1907-42c9-8f75-e6a484a052fb.png)

![22](https://user-images.githubusercontent.com/112973688/197817378-89e8ebb6-fede-4d3f-9e4b-6ae00a9a5e91.png)


***

15. 새 조판 만들기

![23](https://user-images.githubusercontent.com/112973688/197818003-9332c9c4-12f3-4ba1-8bdc-247d600aa920.png)

16. Airbnb 데이터 맵, Hotel 데이터 맵 각각 조판에 옮기고 레이어 잠금

![24](https://user-images.githubusercontent.com/112973688/197818213-63fba9df-c618-418b-bb9b-b3f0657f5d76.png)

![25](https://user-images.githubusercontent.com/112973688/197818239-dc1e7be6-621b-4c12-8a2a-265db7f01276.png)

17. 범위와 위치 및 크기 조정 (너비 150mm, 높이 170mm로 조정하였음)

![26](https://user-images.githubusercontent.com/112973688/197819639-ce514362-960d-4075-afb3-9b7a7ec351c0.png)

18. 여러 항목 추가

![27](https://user-images.githubusercontent.com/112973688/197819713-89b086b5-bdc7-4004-99f6-081a4f16e02a.png)

![28](https://user-images.githubusercontent.com/112973688/197819736-85a28e51-2acd-463e-9f17-bb764f816864.png)

19. 인터넷에서 영국 지도 다운받아 QGIS에 추가 후 조판에 추가

![29](https://user-images.githubusercontent.com/112973688/197821193-a1095531-44c8-481f-af4f-0aed2991ec23.png)

20.완성

![30](https://user-images.githubusercontent.com/112973688/197821240-082900d5-8d1f-4198-9e07-409fd161d7a2.png)


