# mvvm_expample

建立一個MVVM架構的flutter app

主題是停車場的app

## Google Maps API Key 設定

本專案使用 Google Maps SDK，API Key **不會**放進版本控制，需在本機自行設定：

- **Android**：於 `android/local.properties`（此檔已被 gitignore）新增一行：
  ```
  MAPS_API_KEY=你的金鑰
  ```
- **iOS**：複製 `ios/Runner/Secrets.example.xcconfig` 為 `ios/Runner/Secrets.xcconfig`（此檔已被 gitignore），填入：
  ```
  MAPS_API_KEY = 你的金鑰
  ```

建議在 Google Cloud Console 為此金鑰加上 API 限制（僅 Maps SDK）與應用程式限制（bundle ID / package name + SHA-1）。

## android展示


![XRecorder_11112021_111705](https://user-images.githubusercontent.com/20552830/141241272-2615fb39-e94a-4319-9530-b2097c30f4fe.jpg)
![XRecorder_11112021_111722](https://user-images.githubusercontent.com/20552830/141241286-48cef459-ac49-40de-b0a2-766b763e326a.jpg)
![XRecorder_11112021_111733](https://user-images.githubusercontent.com/20552830/141241302-0f0ce5b5-9c87-4f7f-9caf-8b664873aa36.jpg)
![XRecorder_11112021_111738](https://user-images.githubusercontent.com/20552830/141241305-056f34ca-f61a-4833-9710-03fe1e3512cd.jpg)
![XRecorder_11112021_111748](https://user-images.githubusercontent.com/20552830/141241310-2e988651-5ac3-4b6f-806c-554863da388b.jpg)
![XRecorder_11112021_111833](https://user-images.githubusercontent.com/20552830/141241311-9b5128b5-2c6b-4abd-be66-24a6ea5cb8ca.jpg)

## 多國語系英文

![XRecorder_11112021_111850](https://user-images.githubusercontent.com/20552830/141241345-a02cf214-df62-48df-8e49-1dd36b9d4683.jpg)
![XRecorder_11112021_111900](https://user-images.githubusercontent.com/20552830/141241361-4bc367ca-bc6c-4cf0-be4a-7b75c6b8e937.jpg)

## ios展示

![IMG_0155](https://user-images.githubusercontent.com/20552830/141241451-d3b03cdc-4f98-4ddf-a07c-7d8572e85455.PNG)
![IMG_0156](https://user-images.githubusercontent.com/20552830/141241454-7c1ea3e5-895d-4024-94ad-2debcc458f95.PNG)
![IMG_0157](https://user-images.githubusercontent.com/20552830/141241465-8a15251d-f2ca-4b9b-bf8a-67624b9fe057.PNG)
![IMG_0158](https://user-images.githubusercontent.com/20552830/141241472-4dd2171f-dcfe-4b94-97bc-5b21ae8a9c9c.PNG)
![IMG_0159](https://user-images.githubusercontent.com/20552830/141241477-60c61fdb-7704-4d99-8962-574113bc47f2.PNG)
![IMG_0154](https://user-images.githubusercontent.com/20552830/141241440-bfd609d7-9099-489b-a501-acc6eda00e60.PNG)

## 列表搜索

https://user-images.githubusercontent.com/20552830/141242837-8be5d53d-239a-40b1-bcbe-f29605258a22.mov

## 列表點擊轉跳導航

https://user-images.githubusercontent.com/20552830/141242918-4f9138b9-e656-43da-928f-e184fda94e3b.mov

## 地圖操作

https://user-images.githubusercontent.com/20552830/141242985-5c7746c5-80b8-4840-805a-9b70781cf7d1.mov






