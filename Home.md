# Welcome to the Temp wiki!
- This is temporary workspace.

## 0428
- js watch

http://www.jacklmoore.com/notes/mouse-position/

## 0429
- mysql text
 http://stackoverflow.com/questions/13932750/tinytext-text-mediumtext-and-longtext-maximum-storage-sizes

|   Type | Maximum length |
|-----------|-------------------------------------|
  TINYTEXT |           255 (2 8−1) bytes
      TEXT |        65,535 (216−1) bytes = 64 KiB
MEDIUMTEXT |    16,777,215 (224−1) bytes = 16 MiB
  LONGTEXT | 4,294,967,295 (232−1) bytes =  4 GiB

- field limit size
 ALTER TABLE <table_name> MODIFY <col_name> VARCHAR(65536);

- javascript array cloning
 http://programmingsummaries.tistory.com/143
>    var a = [0, 1, 2, 3];
>    var b = JSON.parse(JSON.stringify( a )); 
>    var c = a.slice(); 

- 코드 한줄엔 몇 가지의 개념이 있나. 개념은 선언문과 얼마나 유사하나 ?
 질문과 답, 한마디로 답을 할 수 있는 것을 개념이라고 할 수 있을까?