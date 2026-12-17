작가 디긋(DIGUT) 공식 홈페이지 / GitHub Pages 배포 안내

1. 이 압축파일을 컴퓨터에서 먼저 압축 풀기 합니다.
2. GitHub에 로그인하고 3단계에서 만든 홈페이지 저장소를 엽니다.
3. Add file > Upload files (화면에 따라 + > Upload files) 를 클릭합니다.
4. 압축을 푼 DIGUT_홈페이지 폴더 안의 내용물을 모두 올립니다.
   중요: ZIP 파일 자체를 올리거나 DIGUT_홈페이지 폴더 통째로 한 단계 더 넣지 마세요.
   index.html과 style.css가 저장소의 맨 바깥(최상위)에 있어야 합니다.
   works 폴더와 assets 폴더도 원래 폴더 구조 그대로 올려야 합니다.
5. Commit changes 버튼을 눌러 저장합니다.
6. Settings > Pages > Build and deployment에서
   Source: Deploy from a branch, Branch: main, Folder: /(root)를 선택하고 Save.
7. 공개된 사이트 주소에 접속하여 홈 / 작품 서재 / 갤러리 / 작가노트를 확인합니다.

*** 중요: 이 ZIP은 GitHub 사용자 이름이 digut일 것을 가정하고 제작했습니다.
GitHub 사용자 이름이 digut이 아니거나 사이트 주소가 다르다면 다음을 수정해야 합니다.
- sitemap.xml: https://digut.github.io/ 문자열을 실제 사이트 주소로 수정
- robots.txt: 사이트맵 주소를 실제 주소로 변경
- 각 HTML의 canonical 링크: 실제 사이트 주소로 변경
(이 세 부분은 네이버/구글 등록 전에 수정하는 것이 좋습니다.)

외부 링크는 URL을 제공받지 않아 임의로 만들지 않았습니다.
이미지는 사용자가 올린 두 장의 원본을 용량을 줄인 WEBP로 포함했습니다.
홈페이지는 기본적으로 무료 공개 저장소에서 작동하도록 일반 HTML/CSS/JS로 제작했습니다.

문의/추가수정: 작품 이미지, 소개글, 외부 SNS 주소를 주면 해당 부분을 추가할 수 있습니다.
