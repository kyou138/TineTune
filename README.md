# 틴 & 튠 홈페이지

로그인 없이 누구나 들어올 수 있는 일반 홈페이지입니다. GitHub Pages에 무료로 올리고, 오너는 `/admin` 관리 화면에서 그림·소설·사진을 올립니다.

## 1. 저장소 만들기 (처음 한 번)

1. github.com에 가입하고 로그인합니다.
2. 오른쪽 위 **+ → New repository**를 누릅니다. 이름은 `tintune`, **Public**을 고른 뒤 **Create repository**를 누릅니다.
3. 새 저장소 화면에서 **uploading an existing file**(또는 **Add file → Upload files**)을 누릅니다.
4. 이 폴더(`tintune-site`) **안의 내용 전부**를 끌어다 놓습니다. 대상은 `index.html`, `admin`, `content`, `images`, `.nojekyll`, `README.md`입니다. 그다음 **Commit changes**를 누릅니다.
   - `.nojekyll`처럼 점으로 시작하는 파일이 안 보이면 빼고 올려도 됩니다.

## 2. 관리 화면 연결

1. 저장소에서 `admin/config.yml`을 열고 연필 아이콘(편집)을 누릅니다.
2. `repo: 내아이디/tintune`의 `내아이디`를 본인 GitHub 아이디로 바꾼 뒤 **Commit changes**를 누릅니다.

## 3. 홈페이지 켜기

1. 저장소 **Settings → Pages**로 갑니다.
2. Source를 **Deploy from a branch**, Branch를 **main / (root)**로 고르고 **Save**를 누릅니다.
3. 1~2분 뒤 `https://내아이디.github.io/tintune/` 주소가 열립니다. 이 주소를 공유하면 됩니다.

## 4. 오너 로그인용 토큰 만들기

1. GitHub 오른쪽 위 프로필 → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**으로 갑니다.
2. 이름은 아무거나(예: `tintune 관리`) 적고, 만료일은 원하는 만큼 고릅니다.
3. **Repository access**는 **Only select repositories → tintune**으로 고릅니다.
4. **Permissions → Repository permissions → Contents**를 **Read and write**로 바꿉니다.
5. **Generate token**을 누르고 나온 토큰을 복사합니다. 이 토큰은 비밀번호처럼 다른 사람에게 보여 주지 마세요.

## 5. 올리기

1. `https://내아이디.github.io/tintune/admin/`을 엽니다(홈페이지 맨 아래 '오너 관리' 링크로도 들어갈 수 있음).
2. **Sign in with Token**을 누르고 토큰을 붙여 넣습니다.
3. 메뉴별로 쓰는 법은 다음과 같습니다.
   - **갤러리 → 그림 목록**: '그림 추가'로 파일, 제목, 분류, 날짜, 설명을 넣고 저장합니다.
   - **소설 → 소설 목록**: 제목, 분류, 날짜, 한 줄 소개, 본문을 넣고 저장합니다.
   - **대표·프로필 사진**: 사진을 고르고 **확대(%)**, **가로·세로 위치**로 보이는 부분을 맞춥니다. 확대 100은 원래 크기, 위치 50은 가운데입니다.
4. 저장하면 1~2분 뒤 홈페이지에 반영됩니다.

**공개 끄기**: 홈페이지에서만 숨겨집니다. 저장소가 Public이라 파일 자체는 저장소에서 볼 수 있습니다.

## 6. 다른 오너 초대

1. 저장소 **Settings → Collaborators → Add people**에서 상대 GitHub 아이디를 초대합니다.
2. 초대받은 사람은 수락한 뒤, 4번처럼 자기 토큰을 만들어 같은 관리 화면에 로그인합니다.
   - 토큰을 만들 때 Repository access에서 `내아이디/tintune`을 고릅니다.
