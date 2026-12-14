WORDMASTER 통합 관리자형 홈페이지 설치 안내

포함 파일
- index.html : 방문자가 사용하는 영어 단어 타자 게임
- admin.html : 관리자 로그인, 단어장/공지/게임 설정 관리
- config.js : Supabase 프로젝트 연결 정보
- supabase-schema.sql : 데이터베이스 및 접근 권한 설정

중요한 구조
- 단어장, 공지, 기본 출제 방식, 기본 속도, 게임 시간/목숨은 Supabase에 저장됩니다.
- 홈페이지 방문자는 공개 데이터만 읽을 수 있습니다.
- 등록된 관리자만 관리자 화면에서 내용을 수정할 수 있습니다.
- 게임 화면/기능의 소스 코드 자체를 업그레이드하려면 새 index.html 등을 GitHub에 올려 Netlify 재배포를 해야 합니다. 홈페이지 주소는 그대로 유지됩니다.

1. Supabase 준비
1) https://supabase.com 에서 무료 프로젝트를 만듭니다.
2) Project Settings > API에서 Project URL과 anon/public key를 복사합니다.
3) 이 폴더의 config.js를 메모장으로 열어 다음 값을 교체합니다.
   SUPABASE_URL: 'https://YOUR-PROJECT.supabase.co'
   SUPABASE_ANON_KEY: 'YOUR_SUPABASE_ANON_KEY'
   실제 URL과 anon/public 키로 바꾸세요. service_role 키는 절대 넣지 마세요.
4) Supabase의 SQL Editor에서 supabase-schema.sql 전체를 실행합니다.

2. 관리자 계정 등록
1) Supabase > Authentication > Users에서 관리자 이메일/비밀번호로 사용자를 생성합니다.
2) 해당 사용자의 UUID를 복사합니다.
3) SQL Editor에서 아래 구문을 실제 값으로 바꾸어 실행합니다.
   insert into public.admin_users (user_id, email)
   values ('사용자-UUID', '관리자이메일@example.com');
4) admin.html에서 해당 이메일과 비밀번호로 로그인합니다.
   관리자 가입을 공개 홈페이지에 열어두지 마세요. 관리자 등록은 소유자가 직접 하세요.

3. Netlify 배포
1) https://github.com 에 로그인하고 새 비공개 저장소(repository)를 만듭니다.
2) index.html, admin.html, config.js 세 파일을 저장소 최상위에 업로드합니다.
   README와 SQL 파일도 함께 보관해도 됩니다.
3) https://app.netlify.com 에 로그인 > Add new site > Import an existing project를 선택합니다.
4) GitHub 저장소를 연결하고 Build command는 비워 두고 Publish directory는 . 로 설정해 배포합니다.
5) 배포 후 Netlify가 발급한 주소가 게임 주소입니다. 관리자 주소는 같은 주소 뒤에 /admin.html 을 붙입니다.
6) 이후 코드 수정은 GitHub에 새 파일을 올리면 Netlify가 자동 배포합니다. 기존 사이트 주소는 유지됩니다.

운영 팁
- 관리자 URL은 공개되어 있어도 괜찮지만, 관리자 계정과 비밀번호를 공유하지 마세요.
- config.js에 들어가는 anon/public 키는 브라우저 공개용 키입니다. 실제 보안은 SQL의 RLS 정책과 admin_users 등록으로 통제합니다.
- service_role 키, 데이터베이스 비밀번호는 브라우저 파일에 절대 넣지 마세요.
- 첫 배포 후 반드시 로그아웃 상태에서 관리자 페이지가 수정 기능을 허용하지 않는지 확인하세요.
