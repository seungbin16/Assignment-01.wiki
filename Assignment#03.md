![1](https://user-images.githubusercontent.com/112973688/191057491-48956b2b-2406-44e8-87c6-87d324608ab4.png)
필요 함수 packages 다운로드

![2](https://user-images.githubusercontent.com/112973688/191057659-df5cacd7-4406-47ce-b164-daa547a9b599.png)
shape에 shp파일 불러오기

![3](https://user-images.githubusercontent.com/112973688/191057770-8cf3d401-69c3-47ee-8f3f-3cb4f06d977b.png)
명령어 plot와 summary 사용해보기

![4](https://user-images.githubusercontent.com/112973688/191057875-62bfcc54-1937-4933-9b1d-18d4d9960801.png)
mycsv에 fly-tipping-borough .csv파일 불러오기

![5](https://user-images.githubusercontent.com/112973688/191058118-239ae9dc-e2e7-4a1b-9ec8-d478231b63fd.png)
merge 명령어로 shp파일과 csv파일 결합 후, tmap 함수 package를 이용해 결과 도출!



***
사용한 script
***



install.packages(c("RColorBrewer", "sp", "rgeos", 
                   "tmaptools", "sf", "downloader", "rgdal", 
                   "geojsonio","classInt", "tmap","maptools","raster"))
#필요한 packages install

library(sf) #library명령어를 이용한 sf 함수 packages 사용

shape = st_read("C:/Users/USER/Desktop/측량2 3주차 과제/wk3/wk2/statistical-gis-boundaries-london/statistical-gis-boundaries-london/ESRI/London_Borough_Excluding_MHW.shp")
#shape에 London_Borough_Excluding_MHW.shp 파일 불러오기

plot(shape)

summary(shape)

mycsv = read.csv("C:/Users/USER/Desktop/측량2 3주차 과제/wk3/wk2/fly-tipping-borough .csv",fileEncoding = "euc-kr", skip = 1)
#mycsv에 fly-tipping-borough .csv파일 불러오기 ##fileEncoding 명령어로 엑셀에서 한글 깨짐 해결

mycsv #csv파일 확인 후 by.y에 들어갈 파일명 찾기

shape = shape%>%
  merge(.,
        mycsv,
        by.x="GSS_CODE",
        by.y="행레이블")
#shp파일과 csv파일 결합

library(tmap) #library명령어를 이용한 tmap 함수 packages 사용

shape%>%
  head(., n=10)

tmap_mode("plot")

shape%>%
  qtm(., fill = "X2012.13")
***
