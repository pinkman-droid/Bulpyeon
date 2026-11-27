# 불편 접수창구

일상의 불편을 누구나 접수하고, 서로 "나도 불편해요"로 공감하고, 운영자가 골라 **불편 전시관**에 거는 사이트입니다.

- `index.html`: 공개 사이트. 접수 양식, 창구 현황, 게시판, 불편 전시관(`#exhibit`)
- `admin.html`: 운영자 창구. 숨김/복구, 전시 선정(주제·큐레이터의 말), 삭제, 금칙어 관리
- `config.js`: Supabase 주소와 공개 키를 넣는 곳
- `supabase/schema.sql`: 데이터베이스 설계도 (한 번만 실행)

## 설정 순서 (처음 한 번, 약 20분)

### 1. Supabase 프로젝트 만들기
1. https://supabase.com 에 가입하고 **New project**를 만듭니다. 지역은 `Northeast Asia (Seoul)`이 가깝습니다.
2. 왼쪽 메뉴 **SQL Editor → New query**에 `supabase/schema.sql` 내용을 통째로 붙여넣고 **Run**을 누릅니다.

### 2. 내 관리자 계정 만들기
1. **Authentication → Users → Add user → Create new user**에서 내 이메일과 비밀번호로 계정을 만듭니다. (Auto Confirm 체크)
2. 다시 **SQL Editor**에서 이메일만 바꿔 실행합니다.
   ```sql
   insert into public.admins (user_id) select id from auth.users where email = '내이메일@example.com';
   ```
3. 아무나 가입하지 못하게 **Authentication → Sign In / Providers**에서 *Allow new users to sign up*을 끕니다.

### 3. config.js 채우기
**Project Settings → API Keys**(또는 상단 **Connect**)에서 두 값을 복사해 `config.js`에 넣습니다.
- `SUPABASE_URL`: `https://xxxx.supabase.co`
- `SUPABASE_ANON_KEY`: **anon** 또는 **publishable** 키 (공개돼도 되는 키)
- ⚠️ `service_role` / `secret` 키는 절대 넣지 마세요. 그 키가 있으면 누구나 모든 데이터를 지울 수 있어요.
- `OPERATOR`: 삭제 요청을 받을 인스타그램 계정 (예: `@my_insta`)

### 4. GitHub Pages로 공개하기
1. 저장소 **Settings → Pages → Build and deployment**에서 Source를 `Deploy from a branch`, Branch를 `main` / `(root)`로 저장합니다.
2. 1~2분 뒤 `https://<아이디>.github.io/<저장소이름>/` 주소가 생깁니다. 이 주소를 인스타그램 프로필에 걸면 끝.
3. 전시관으로 바로 보내고 싶으면 주소 끝에 `#exhibit`를 붙이세요.

## 안전장치
- 접수: 같은 접속지에서 10분에 5건, 전체 1시간에 300건까지
- 공감: 기기당 글 하나에 한 번(다시 누르면 취소), 접속지당 10분에 60번까지
- 신고: 3건 쌓이면 자동 숨김(전시 중인 글은 운영자가 판단)
- 링크, 전화번호, 이메일 주소, 금칙어가 들어간 글은 접수 단계에서 차단
- 원본 IP는 저장하지 않고 소금 친 해시만 도배 방지용으로 이틀간 보관

## 운영 팁
- 매일 한 번 운영자 창구의 **신고 있음** 필터를 확인하세요.
- **공감 많은 순** 필터가 전시 후보 고르기에 좋습니다.
- 접수번호는 데이터베이스 번호라서 중간에 빈 번호가 생길 수 있어요(실패한 접수도 번호를 하나 씁니다).
