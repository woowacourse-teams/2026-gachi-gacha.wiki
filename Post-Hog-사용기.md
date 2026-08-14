<head></head><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><img src="attachment:610333c9-4287-48c3-9f4a-814cc2788140:image.png" alt="image.png"></p><h1 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">PostHog 적용기</h1><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">가챠샵 위치를 지도로 보여주는 앱을 만들고 있다. 지도에 마커를 잔뜩 찍어두긴 했는데, 정작 사용자가 어느 매장 마커를 누르는지, 상세 시트를 열고 나서 바로 닫는지를 알 방법이 없었다. 그래서 PostHog를 붙여보기로 했다.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">결론부터 말하면 스니펫 한 줄 붙이는 건 5분이면 끝나지만, 원하는 데이터를 제대로 보려면 그 뒤로 한참을 헤매게 된다.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">1. 설치</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">좌측 하단 Settings에 들어가면 프로젝트 토큰과 ID를 확인할 수 있고, 바로 붙여 쓸 수 있는 snippet도 제공된다. 일단 이것만<span class="Apple-converted-space"> </span><code>index.html</code>에 붙여봤다.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><img src="attachment:9ac68f32-06c2-4a72-a955-5e33fbad6b45:image.png" alt="image.png"></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">여기서 알게 된 점 하나.<span class="Apple-converted-space"> </span><code>phc_</code>로 시작하는 키는<span class="Apple-converted-space"> </span><strong>클라이언트 노출을 전제로 한 public project key</strong>라서<span class="Apple-converted-space"> </span><code>.env</code>에 숨길 이유가 없다. 어차피 브라우저 소스에 그대로 박히는 값이다.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">다만 보안이 아닌 다른 이유로<span class="Apple-converted-space"> </span><code>.env</code>에 넣는 건 여전히 유용하다. 나중에 개발용 프로젝트와 운영용 프로젝트를 분리하게 되면 키를 환경별로 갈아끼워야 하기 때문이다.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">2. 붙이자마자 얻는 것</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><img src="attachment:de119c52-0834-4f4c-85aa-bd107ebd8d67:image.png" alt="image.png"></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">세션 리플레이가 바로 동작한다. 사용자의 화면 조작이 영상처럼 재생되는데, 아무 조작이 없는 구간은<span class="Apple-converted-space"> </span><code>skipping</code>이라고 표시하면서 자동으로 건너뛴다.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">기본 대시보드에도 방문자 수 같은 지표가 쌓이기 시작한다.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><img src="attachment:bafdc696-5f3c-4540-90b9-b005579ee1cd:image.png" alt="image.png"></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">다만 이건 어디까지나<span class="Apple-converted-space"> </span><strong>표면적으로 보여지는 데이터</strong>다. "어느 매장이 인기 있나" 같은 건 여기에 없다.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">3. 툴바 붙이기</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">코드를 건드리지 않고 클릭 수를 확인하는 방법이 있다고 해서 툴바를 켜보기로 했다.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Settings의 Web analytics 항목에서 접속 중인 주소를 authorized URL로 등록하면<span class="Apple-converted-space"> </span><code>Launch</code><span class="Apple-converted-space"> </span>버튼이 생긴다.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">누르면 화면 하단에 툴바가 뜨고,<span class="Apple-converted-space"> </span><code>Authenticate</code>로 인증하는 구조다.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><a href="attachment:de119c52-0834-4f4c-85aa-bd107ebd8d67:image.png">image.png</a></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><img src="attachment:170fdc8b-be6c-4b9e-b3a4-abe7f3c6c145:image.png" alt="image.png"></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><img src="attachment:bd7b99a9-335f-4579-9e31-fd48edc30fe4:a1625e63-bf55-411c-95b5-79bde38bdfd2.png" alt="image.png"></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><img src="attachment:ad14711c-3e11-4c28-9fa9-094a840d92ac:image.png" alt="image.png"></p><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">인증이 안 되던 문제</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">여기서 한참을 막혔다. 인증 버튼을 눌러도 아무 반응이 없거나, 콘솔에 401이 반복해서 찍혔다.</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code>[PostHog Toolbar][api] Request failed: load_web_vitals { status: 401 }
[auth] Authentication initiated
[auth] Authentication confirmed by user
</code></pre><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code>confirmed by user</code>까지 나오는데 다음 요청이 또 401이 나는 게 이상했다. 인증은 되는데 결과가 유지되지 않는 상황이었다.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">원인은 접속 주소에 있었다. 배포 서버를<span class="Apple-converted-space"> </span><code>http://13.125.40.194</code>처럼<span class="Apple-converted-space"> </span><strong>http + IP 주소</strong>로 띄워두고 있었는데, PostHog는<span class="Apple-converted-space"> </span><code>https://us.posthog.com</code>이다. 브라우저는 보안 컨텍스트가 다르면 인증 쿠키를 실어보내지 않는다. 그래서 서버 입장에서는 매번 익명 요청으로 보였던 것이다.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code>http://localhost:3000</code>에서 다시 시도하니 정상 동작했다. localhost는 브라우저가 secure context로 예외 취급하기 때문이다. IP 주소는 그 예외에 들어가지 않는다.</p><blockquote style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><p>이건 로그를 보고 추론한 결론이라 공식 문서로 확인한 내용은 아니다. 비슷한 증상을 겪는다면 접속 프로토콜부터 의심해보길 권한다.</p></blockquote><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><img src="attachment:ad14711c-3e11-4c28-9fa9-094a840d92ac:image.png" alt="image.png"></p><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">툴바 구성</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">인증에 성공하면 기능 아이콘이 전부 펼쳐진다. 자주 쓸 만한 것들만 정리하면 이렇다.</p>
아이콘 | 기능
-- | --
돋보기 | Inspect — 요소를 클릭해 셀렉터와 속성 확인
커서 | Actions — 요소를 골라 액션으로 등록
번개 | Heatmap / Clickmap — 요소별 클릭 수 표시
토글 | Feature flags — 내 브라우저에서만 강제로 켜고 끄기
신호 | Events — 지금 이 페이지에서 나가는 이벤트 실시간 확인

<p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">가장 큰 차이는 마지막 줄이다. autocapture는 클릭 당시의 DOM 상태만 안다. "닫기 버튼이 47번 눌렸다"까지는 알아도<span class="Apple-converted-space"> </span><strong>어느 매장의 시트에서 닫혔는지는 모른다.</strong><span class="Apple-converted-space"> </span>DOM에 그 정보가 없기 때문이다.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">반면<span class="Apple-converted-space"> </span><code>dwell_ms</code><span class="Apple-converted-space"> </span>같은 값은 수동으로만 얻을 수 있는데, "3초 만에 닫았다"는 건 원하는 정보가 시트에 없었다는 신호라서 오히려 이런 게 개선에 직접 쓰인다.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">7. 로컬 데이터가 섞이는 문제</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">스니펫이 달려 있으면 로컬이든 배포 서버든 전부 들어온다. 내가 개발하면서 새로고침한 것까지 데이터에 섞이고, PostHog의<span class="Apple-converted-space"> </span><strong>무료 사용량</strong>을 소모한다.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">여기서 짚고 갈 점. PostHog는 토큰을 소모하는 구조가 아니라 제품별 무료 사용량을 차감한다. 이벤트는 월 100만 건, 세션 리코딩은 월 5천 건이고 매 청구 월 시작 시점에 리셋된다. 개인 프로젝트 규모에서 이벤트 한도를 넘기긴 어렵지만,<span class="Apple-converted-space"> </span><strong>리코딩 5천 건은 생각보다 빨리 닳는다.</strong><span class="Apple-converted-space"> </span>개발하면서 하루 50번 새로고침하면 한 달에 1,500건이다.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">해결 방법은 두 가지다.</p><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">방법 1. 인사이트에서 필터링</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Settings → Product analytics →<span class="Apple-converted-space"> </span><strong>Filter out internal and test users</strong>에서<span class="Apple-converted-space"> </span><code>Current URL contains localhost</code><span class="Apple-converted-space"> </span>같은 조건을 추가한다. 설정 하단의 토글을 켜두면 새로 만드는 인사이트에 자동 적용된다.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">간단하지만 함정이 있다. 이 필터는<span class="Apple-converted-space"> </span><strong>수집 자체를 막지 않는다.</strong><span class="Apple-converted-space"> </span>이벤트는 그대로 서버에 저장되고 Activity 탭에도 계속 보인다. 화면에서만 숨겨질 뿐 사용량은 똑같이 차감된다.</p><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">방법 2. 코드로 전송 자체를 차단</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">사용량까지 아끼려면 애초에 안 보내야 한다.</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-jsx">const DEV_HOSTS = ['localhost', '127.0.0.1', '13.125.40.194', '54.180.163.89'];
const isDev = DEV_HOSTS.some((h) =&gt; location.hostname.includes(h));

posthog.init(KEY, {
  api_host: '&lt;https://us.i.posthog.com&gt;',
  opt_out_capturing_by_default: isDev,
});
</code></pre><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code>opt_out_capturing_by_default</code>는 라이브러리는 정상적으로 로드하되 전송만 하지 않는 옵션이다. 덕분에 개발 중에 확인이 필요하면 콘솔에서<span class="Apple-converted-space"> </span><code>posthog.opt_in_capturing()</code><span class="Apple-converted-space"> </span>한 줄로 켤 수 있다.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">요청을 완전히 0으로 만들고 싶다면<span class="Apple-converted-space"> </span><code>init</code><span class="Apple-converted-space"> </span>자체를 조건부로 건너뛰면 된다. 대신 그렇게 하면 미초기화 상태에서<span class="Apple-converted-space"> </span><code>capture()</code>를 호출할 때 경고가 뜰 수 있다.</p><blockquote style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><p>어느 쪽이 정답인지는 아직 확신이 없다. 장기적으로는 개발용 프로젝트를 따로 만들어 키를 분리하는 게 정석인 것 같다. 직접 확인해보길 권한다.</p></blockquote><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">남은 고민</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code>capture</code>를 여기저기 남발하면 코드 가독성이 나빠질 것 같은 냄새가 난다. 컴포넌트마다 트래킹 코드가 끼어드는 구조는 오래 못 갈 것 같다.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">일단 생각해둔 방향은 이벤트 정의를 한 파일로 모으는 것이다.</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-tsx">type GachaEvent =
  | { name: 'marker clicked'; props: { store_id: string; has_gacha: boolean } }
  | { name: 'sheet opened'; props: { store_id: string } };

export const track = &lt;E extends GachaEvent&gt;(name: E['name'], props: E['props']) =&gt;
  posthog.capture(name, props);
</code></pre><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">이러면 오타 난 이벤트 이름을 컴파일 타임에 잡을 수 있다. 이벤트 이름은 한 번 잘못 들어가면 PostHog에 그대로 남아서 나중에 정리가 번거롭다고 한다.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">마무리</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">처음에 snippet을 넣을 때는 너무 간단해 보였다. 실제로 붙이는 건 정말 간단하다. 하지만 "우리 앱에서 알고 싶은 것"을 보려면 결국 autocapture가 뭘 잡고 뭘 못 잡는지 이해해야 하고, 그걸 이해하고 나면 코드를 건드릴 수밖에 없다는 결론에 도달한다.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">툴바 인증 하나에 반나절을 쓴 걸 생각하면, 도입 전에 배포 환경을 https + 도메인으로 정리해두는 게 여러모로 나았을 것 같다.</p>!image.png

# PostHog 적용기

가챠샵 위치를 지도로 보여주는 앱을 만들고 있다. 지도에 마커를 잔뜩 찍어두긴 했는데, 정작 사용자가 어느 매장 마커를 누르는지, 상세 시트를 열고 나서 바로 닫는지를 알 방법이 없었다. 그래서 PostHog를 붙여보기로 했다.

결론부터 말하면 스니펫 한 줄 붙이는 건 5분이면 끝나지만, 원하는 데이터를 제대로 보려면 그 뒤로 한참을 헤매게 된다.

---

## 1. 설치

좌측 하단 Settings에 들어가면 프로젝트 토큰과 ID를 확인할 수 있고, 바로 붙여 쓸 수 있는 snippet도 제공된다. 일단 이것만 `index.html`에 붙여봤다.

!image.png

여기서 알게 된 점 하나. `phc_`로 시작하는 키는 **클라이언트 노출을 전제로 한 public project key**라서 `.env`에 숨길 이유가 없다. 어차피 브라우저 소스에 그대로 박히는 값이다.

다만 보안이 아닌 다른 이유로 `.env`에 넣는 건 여전히 유용하다. 나중에 개발용 프로젝트와 운영용 프로젝트를 분리하게 되면 키를 환경별로 갈아끼워야 하기 때문이다.

---

## 2. 붙이자마자 얻는 것

!image.png

세션 리플레이가 바로 동작한다. 사용자의 화면 조작이 영상처럼 재생되는데, 아무 조작이 없는 구간은 `skipping`이라고 표시하면서 자동으로 건너뛴다.

기본 대시보드에도 방문자 수 같은 지표가 쌓이기 시작한다.

!image.png

다만 이건 어디까지나 **표면적으로 보여지는 데이터**다. "어느 매장이 인기 있나" 같은 건 여기에 없다.

---

## 3. 툴바 붙이기

코드를 건드리지 않고 클릭 수를 확인하는 방법이 있다고 해서 툴바를 켜보기로 했다.

Settings의 Web analytics 항목에서 접속 중인 주소를 authorized URL로 등록하면 `Launch` 버튼이 생긴다.

누르면 화면 하단에 툴바가 뜨고, `Authenticate`로 인증하는 구조다.

[image.png](attachment:de119c52-0834-4f4c-85aa-bd107ebd8d67:image.png)

!image.png

!image.png

!image.png

### 인증이 안 되던 문제

여기서 한참을 막혔다. 인증 버튼을 눌러도 아무 반응이 없거나, 콘솔에 401이 반복해서 찍혔다.

```
[PostHog Toolbar][api] Request failed: load_web_vitals { status: 401 }
[auth] Authentication initiated
[auth] Authentication confirmed by user
```

`confirmed by user`까지 나오는데 다음 요청이 또 401이 나는 게 이상했다. 인증은 되는데 결과가 유지되지 않는 상황이었다.

원인은 접속 주소에 있었다. 배포 서버를 `http://13.125.40.194`처럼 **http + IP 주소**로 띄워두고 있었는데, PostHog는 `https://us.posthog.com`이다. 브라우저는 보안 컨텍스트가 다르면 인증 쿠키를 실어보내지 않는다. 그래서 서버 입장에서는 매번 익명 요청으로 보였던 것이다.

`http://localhost:3000`에서 다시 시도하니 정상 동작했다. localhost는 브라우저가 secure context로 예외 취급하기 때문이다. IP 주소는 그 예외에 들어가지 않는다.

> 이건 로그를 보고 추론한 결론이라 공식 문서로 확인한 내용은 아니다. 비슷한 증상을 겪는다면 접속 프로토콜부터 의심해보길 권한다.
> 

!image.png

### 툴바 구성

인증에 성공하면 기능 아이콘이 전부 펼쳐진다. 자주 쓸 만한 것들만 정리하면 이렇다.

| 아이콘 | 기능 |
| --- | --- |
| 돋보기 | Inspect — 요소를 클릭해 셀렉터와 속성 확인 |
| 커서 | Actions — 요소를 골라 액션으로 등록 |
| 번개 | Heatmap / Clickmap — 요소별 클릭 수 표시 |
| 토글 | Feature flags — 내 브라우저에서만 강제로 켜고 끄기 |
| 신호 | Events — 지금 이 페이지에서 나가는 이벤트 실시간 확인 |

---

## 4. 코드 없이 버튼 클릭 수 세기

!image.png

Actions 기능으로 액션을 추가할 수 있다. 개발자 도구를 켜두고 대상 요소를 확인하면 편하다.

바텀시트의 닫기 버튼이 이렇게 잡혔다.

```html
<button aria-label="매장 상세 닫기" type="button" class="css-pyj9cn">×</button>
```

셀렉터는 클래스명 대신 `aria-label`을 썼다.

```
button[aria-label="매장 상세 닫기"]
```

Emotion을 쓰고 있어서 클래스명이 `css-pyj9cn` 같은 해시로 나오는데, 스타일 한 줄만 바꿔도 값이 달라진다. 그러면 액션이 조용히 0을 반환하기 시작한다. `aria-label`은 사람이 정한 값이라 훨씬 안정적이다.

저장한 뒤 **버튼을 몇 번 클릭해주고**

!image.png

Product analytics 탭에서 New로 인사이트를 만든다.

!image.png

이벤트 선택 드롭다운에 `actions: 1`이 보인다. 그것을 클릭하면

!image.png

이런 식으로 통계를 볼 수 있다.

### 왜 코드 수정 없이 됐을까

autocapture 덕분이다. PostHog는 아래 태그들에 대해 **클릭, 입력 변경, 폼 제출**을 자동으로 기록한다.

`a`, `button`, `form`, `input`, `select`, `textarea`, `label`

닫기 버튼이 `<button>`이었기 때문에 데이터는 이미 쌓이고 있었던 것이다. 액션은 새로 수집을 시작하는 게 아니라, **이미 들어와 있는 autocapture 이벤트 중 조건에 맞는 것만 골라내는 저장된 필터**다.

그래서 액션을 만들기 전에 발생한 클릭도 소급해서 집계된다. 이게 액션의 가장 큰 장점이다.

---

## 5. 그런데 지도 마커는 안 잡혔다

정작 제일 알고 싶었던 마커 클릭은 아무리 해도 잡히지 않았다. Clickmap을 켜도 `0 elements`, Inspect로 마커를 클릭해도 선택 자체가 안 됐다.

이유는 단순했다. 마커를 카카오맵 `CustomOverlay` 안에서 `createPortal`로 렌더링하고 있는데, 그 요소가 `div`라서 autocapture 대상 태그가 아니었다.

여기서 알게 된 건, **툴바의 Inspect / Clickmap / Actions가 전부 autocapture 위에 얹힌 기능**이라는 점이다. 원본 이벤트가 없으면 어떤 기능으로도 우회할 수 없다. 액션에 셀렉터를 아무리 정교하게 써넣어도 걸러낼 대상이 없으니 영원히 0으로 남는다.

---

## 6. 수동 capture

결국 코드에 직접 심는 수밖에 없다.

```jsx
posthog.capture('sheet closed', {
  store_id: store.id,
  has_gacha: store.hasGacha,
  dwell_ms: Date.now() - openedAt,   // 얼마나 보다가 닫았나
  snap_point: currentSnap,            // 시트를 펼쳤었나
});
```

autocapture와 비교하면 차이가 명확하다.

|  | autocapture + 액션 | 수동 capture |
| --- | --- | --- |
| 코드 수정 | 불필요 | 필요 |
| 과거 데이터 | 소급 적용 | 심은 시점 이후만 |
| 대상 | 특정 태그만 | 제한 없음 |
| 담을 정보 | DOM 정보만 | 원하는 대로 |

가장 큰 차이는 마지막 줄이다. autocapture는 클릭 당시의 DOM 상태만 안다. "닫기 버튼이 47번 눌렸다"까지는 알아도 **어느 매장의 시트에서 닫혔는지는 모른다.** DOM에 그 정보가 없기 때문이다.

반면 `dwell_ms` 같은 값은 수동으로만 얻을 수 있는데, "3초 만에 닫았다"는 건 원하는 정보가 시트에 없었다는 신호라서 오히려 이런 게 개선에 직접 쓰인다.

---

## 7. 로컬 데이터가 섞이는 문제

스니펫이 달려 있으면 로컬이든 배포 서버든 전부 들어온다. 내가 개발하면서 새로고침한 것까지 데이터에 섞이고, PostHog의 **무료 사용량**을 소모한다.

여기서 짚고 갈 점. PostHog는 토큰을 소모하는 구조가 아니라 제품별 무료 사용량을 차감한다. 이벤트는 월 100만 건, 세션 리코딩은 월 5천 건이고 매 청구 월 시작 시점에 리셋된다. 개인 프로젝트 규모에서 이벤트 한도를 넘기긴 어렵지만, **리코딩 5천 건은 생각보다 빨리 닳는다.** 개발하면서 하루 50번 새로고침하면 한 달에 1,500건이다.

해결 방법은 두 가지다.

### 방법 1. 인사이트에서 필터링

Settings → Product analytics → **Filter out internal and test users**에서 `Current URL contains localhost` 같은 조건을 추가한다. 설정 하단의 토글을 켜두면 새로 만드는 인사이트에 자동 적용된다.

간단하지만 함정이 있다. 이 필터는 **수집 자체를 막지 않는다.** 이벤트는 그대로 서버에 저장되고 Activity 탭에도 계속 보인다. 화면에서만 숨겨질 뿐 사용량은 똑같이 차감된다.

### 방법 2. 코드로 전송 자체를 차단

사용량까지 아끼려면 애초에 안 보내야 한다.

```jsx
const DEV_HOSTS = ['localhost', '127.0.0.1', '13.125.40.194', '54.180.163.89'];
const isDev = DEV_HOSTS.some((h) => location.hostname.includes(h));

posthog.init(KEY, {
  api_host: '<https://us.i.posthog.com>',
  opt_out_capturing_by_default: isDev,
});
```

`opt_out_capturing_by_default`는 라이브러리는 정상적으로 로드하되 전송만 하지 않는 옵션이다. 덕분에 개발 중에 확인이 필요하면 콘솔에서 `posthog.opt_in_capturing()` 한 줄로 켤 수 있다.

요청을 완전히 0으로 만들고 싶다면 `init` 자체를 조건부로 건너뛰면 된다. 대신 그렇게 하면 미초기화 상태에서 `capture()`를 호출할 때 경고가 뜰 수 있다.

> 어느 쪽이 정답인지는 아직 확신이 없다. 장기적으로는 개발용 프로젝트를 따로 만들어 키를 분리하는 게 정석인 것 같다. 직접 확인해보길 권한다.
> 

---

## 남은 고민

`capture`를 여기저기 남발하면 코드 가독성이 나빠질 것 같은 냄새가 난다. 컴포넌트마다 트래킹 코드가 끼어드는 구조는 오래 못 갈 것 같다.

일단 생각해둔 방향은 이벤트 정의를 한 파일로 모으는 것이다.

```tsx
type GachaEvent =
  | { name: 'marker clicked'; props: { store_id: string; has_gacha: boolean } }
  | { name: 'sheet opened'; props: { store_id: string } };

export const track = <E extends GachaEvent>(name: E['name'], props: E['props']) =>
  posthog.capture(name, props);
```

이러면 오타 난 이벤트 이름을 컴파일 타임에 잡을 수 있다. 이벤트 이름은 한 번 잘못 들어가면 PostHog에 그대로 남아서 나중에 정리가 번거롭다고 한다.

---

## 마무리

처음에 snippet을 넣을 때는 너무 간단해 보였다. 실제로 붙이는 건 정말 간단하다. 하지만 "우리 앱에서 알고 싶은 것"을 보려면 결국 autocapture가 뭘 잡고 뭘 못 잡는지 이해해야 하고, 그걸 이해하고 나면 코드를 건드릴 수밖에 없다는 결론에 도달한다.

툴바 인증 하나에 반나절을 쓴 걸 생각하면, 도입 전에 배포 환경을 https + 도메인으로 정리해두는 게 여러모로 나았을 것 같다.