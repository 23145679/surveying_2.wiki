Assignment #04
Chapter 3에서  3.5 Part 1 projections 부분 따라하기  
- gadm36_AUS.gpkg 다운 받고, 내용 보기  
- 이 자료의 투영 정보 확인하기  
- EPSG 코드로 CRS 설정하기  
- 다른 CRS로 재투영하기  
- WorldClim data 다운받기  
- 1월부터 12월까지의 평균 온도 자료 R로 불러들이기  
- raster stack하기  
- 호주의 주요도시 위치 및 이름 설정하기  
- raster::extract() 함수로 주요도시의 매월 평균온도 추출하기  

***

1.Gpkg 내용 확인
![gpkg내용 확인1](https://user-images.githubusercontent.com/112858449/193859807-fb1c74e9-6b69-4c9b-868d-1480066d7759.PNG)
![2)gpkg내용확인](https://user-images.githubusercontent.com/112858449/193859835-a461b607-6a4b-4ba5-a7d6-71cb1ece9e2e.PNG)  
2.다른 CRS로 재투영하기  
![3)다른 CRS로 재투영하기](https://user-images.githubusercontent.com/112858449/193860045-d5a38fdd-7893-488e-aa8c-0a0eedbe5cb6.PNG)  

3.기후 다운로드  
![4)기후 다운로드](https://user-images.githubusercontent.com/112858449/193860144-cf2701cc-273d-4219-86ba-0553d97bfad9.PNG)  

4.데이터 로드 & plot으로 확인
![5)데이터 로드캡처](https://user-images.githubusercontent.com/112858449/193860248-e34fb390-15ce-41ea-be04-141da4a3b5f3.PNG)  

![6)plot으로 확인](https://user-images.githubusercontent.com/112858449/193860494-fce01c77-eac1-4a18-a1f9-a55e071207f9.PNG)  

5.dir_info로 세부 정보 확인  

![7)dir_info로세부정보 확인](https://user-images.githubusercontent.com/112858449/193860634-40173136-23d0-4f5b-8008-4c525ef38a64.PNG)  

6.파일 tif 필터링하기  

![8)listfile 필터링](https://user-images.githubusercontent.com/112858449/193860864-70ea519f-af05-4578-b07f-1e388bda7d70.PNG)  

7.래스터 스택에 로드하기  

![9)래스터 스택에 로드하기](https://user-images.githubusercontent.com/112858449/193860937-2eb47c7a-82bb-4014-be55-64a0dbbe344e.PNG)  

8.레이어 이름 바꾸기  

![10)레이어 이름 바꾸기](https://user-images.githubusercontent.com/112858449/193860983-0d3c390d-37a9-4a39-a8e0-9f74b81bc482.PNG)  

9.캔버라에 대한 데이터를 추출하고 평균온도 표현하기  
 
![11)결과](https://user-images.githubusercontent.com/112858449/193861374-a8a67777-8b2f-4000-8490-2a70e07794aa.PNG)




