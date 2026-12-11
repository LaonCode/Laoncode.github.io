---
layout: post
title: "SEC-T 0x12: James Kettle – Can AI do novel security research? Meet the HTTP Terminator 리뷰 [Knights Frontier]"
date: 2026-12-12 03:57:52 +09:00
categories: ["논문/컨퍼런스"]
tags: ["Knights Frontier"]
permalink: "/entry/SEC-T-0x12-James-Kettle-Can-AI-do-novel-security-research-Meet-the-HTTP-Terminator-리뷰-Knights-Frontier/"
legacy_url: "https://spactcodes.tistory.com/entry/SEC-T-0x12-James-Kettle-%E2%80%93-Can-AI-do-novel-security-research-Meet-the-HTTP-Terminator-%EB%A6%AC%EB%B7%B0-Knights-Frontier"
image: "/assets/images/posts/http-terminator-cover.png"
---

{% raw %}
<div style="line-height:1.85; word-break:keep-all;">

<div style="border:1px solid rgba(0,113,227,.25); border-left:4px solid var(--neon-blue, #0071E3); border-radius:10px; padding:18px 22px; margin:0 0 28px; background:rgba(0,113,227,.05);">
<p style="font-family:'JetBrains Mono',monospace; font-size:13px; margin:0 0 10px; font-weight:500;"><span style="color:var(--neon-blue, #0071E3);">$ cat talk_info.txt</span></p>
<ul style="margin:0; padding-left:20px;">
<li><strong>발표:</strong> Can AI do novel security research? Meet the HTTP Terminator</li>
<li><strong>발표자:</strong> James Kettle (PortSwigger 연구 책임자)</li>
<li><strong>행사:</strong> SEC-T 0x12 (같은 연구를 Black Hat USA 2026, DEF CON 34에서도 발표)</li>
<li><strong>영상 길이:</strong> 약 52분 (발표 약 43분 + 질의응답)</li>
</ul>
</div>

<div style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); border-radius:10px; padding:16px 22px; margin:0 0 36px; background:var(--bg-base, #fff);">
<p style="font-weight:bold; margin:0 0 6px;">Index</p>
<ol style="margin:0; padding-left:0; list-style:none; font-size:15px;">
<li style="margin:0;"><a href="#spact-s1" style="color:inherit; text-decoration:none; display:block; padding:3px 0;"><span style="font-family:'JetBrains Mono',monospace; color:var(--neon-blue, #0071E3); font-size:13px; margin-right:12px;">01</span>이 영상을 고른 이유</a></li>
<li style="margin:0;"><a href="#spact-s2" style="color:inherit; text-decoration:none; display:block; padding:3px 0;"><span style="font-family:'JetBrains Mono',monospace; color:var(--neon-blue, #0071E3); font-size:13px; margin-right:12px;">02</span>"말도 안 되는 아이디어"로 시작한 발표</a></li>
<li style="margin:0;"><a href="#spact-s3" style="color:inherit; text-decoration:none; display:block; padding:3px 0;"><span style="font-family:'JetBrains Mono',monospace; color:var(--neon-blue, #0071E3); font-size:13px; margin-right:12px;">03</span>연구 목표와 HTTP desync</a></li>
<li style="margin:0;"><a href="#spact-s4" style="color:inherit; text-decoration:none; display:block; padding:3px 0;"><span style="font-family:'JetBrains Mono',monospace; color:var(--neon-blue, #0071E3); font-size:13px; margin-right:12px;">04</span>HTTP Terminator의 4단계</a></li>
<li style="margin:0;"><a href="#spact-s5" style="color:inherit; text-decoration:none; display:block; padding:3px 0;"><span style="font-family:'JetBrains Mono',monospace; color:var(--neon-blue, #0071E3); font-size:13px; margin-right:12px;">05</span>발표가 전하는 세 가지 메시지</a></li>
<li style="margin:0;"><a href="#spact-s6" style="color:inherit; text-decoration:none; display:block; padding:3px 0;"><span style="font-family:'JetBrains Mono',monospace; color:var(--neon-blue, #0071E3); font-size:13px; margin-right:12px;">06</span>내가 얻은 두 가지 교훈</a></li>
</ol>
</div>

<h2 id="spact-s1">1. 이 영상을 고른 이유</h2>
<p>스웨덴 보안 컨퍼런스 SEC-T 0x12에서 진행한 제임스 케틀(James Kettle)의 「Can AI do novel security research? Meet the HTTP Terminator」 발표 영상에 대해 리뷰를 진행해보려고 한다. 이 영상을 고른 이유는 두 가지다. 첫 번째로 'AI가 해킹을 한다'는 말이 실제 연구 현장에서 어디까지 사실인지 직접 확인하고 싶었다. 나는 자주 AI·보안 뉴스를 접하며 챙겨 본다. 하지만 이럴 때마다 AI가 정확히 무엇을 해냈고 어디에서 막혔는지는 뉴스에 나오지 않거나, 나와도 알기 어려웠던 것 같다. 이 발표는 제목부터 "AI가 새로운 보안 연구를 할 수 있는가"라는 질문을 던지고, 그 답을 실제 웹사이트에서 검증한 과정을 보여준다. 두 번째로 보안을 공부하는 학생으로서 진로에 대한 고민은 끊임없이 계속되는 것 같다. <strong>'AI가 해킹하고 문제점을 찾는 이러한 시대에 보안을 공부하는 나는 무엇을 갖춰야 하는가?'</strong>라는 질문을 스스로 많이 했던 것 같다. 발표자인 제임스 케틀은 연구 목표 가운데 하나로, 완전 자율 시스템을 한계까지 밀어붙여 사람이 여전히 가치를 더하는 지점과 AI에게 밀리지 않는 수작업 연구 영역을 보여주겠다고 밝힌다. 나는 이 발표에서 내 고민에 대한 약간의 실마리를 얻을 수 있을 것이라 기대하며 리뷰를 진행해보았다.</p>

<h2 id="spact-s2">2. "말도 안 되는 아이디어"로 시작한 발표 <a href="https://www.youtube.com/watch?v=jCFZFDHnZrQ&amp;t=8s" target="_blank" rel="noopener" style="font-family:'JetBrains Mono',monospace; font-size:12px; font-weight:500; color:var(--neon-blue-deep, #0047AB); text-decoration:none; margin-left:8px; vertical-align:middle;">▶ 00:08</a></h2>
<p>발표자는 처음에 <strong>"너무 말도 안 되는 아이디어라서 직접 해봐야 했다"</strong>는 말로 발표를 시작한다. AI가 취약점을 찾는 걸 보고, 사람 없이 혼자 새 해킹 기법을 발명하고, 그걸로 실제 웹사이트를 대량으로 뚫고, 뚫은 결과에서 또 새 기법을 찾는 시스템을 만들 수 있을지, 그리고 그 시스템은 어디까지 가다가 무너질지 궁금해졌다고 한다. 나 또한 이 말을 듣자마자 궁금해질 만큼 강력한 한마디였다.</p>
<p>이어서 발표자는 실제로 겪은 일을 들려주었다. 프로젝트를 시작하고 몇 달 뒤, 아침에 노트북을 열었더니 시스템이 메시지를 남겨 놓았다. 밤사이 자기가 발명한 공격 방법이 어느 은행의 공개 서버 대부분에서 통했고, 공격이 되는지 확인하다가 실수로 그 은행의 장기 API 키까지 손에 넣었으니 알려준다는 내용이었다. 발표자는 이때 남의 발표를 듣는 청중이 된 기분이었다고 한다.</p>
<p>나는 이 이야기를 듣고 <strong>"공격이 되는지 확인하다가 '실수'로 손에 넣었다"</strong>라는 한마디가 가장 무서웠던 것 같다. 사람이 시키지 않은 일까지 AI가 오로지 '실수'로 해 버려서, 내가 얻으면 안 될 것을 얻어 버리게 되는 일이 그저 발표자만의 일이 아닐 수도 있겠다는 생각이 문득 들어 버렸기 때문이다.</p>

<h2 id="spact-s3">3. 연구 목표와 HTTP desync <a href="https://www.youtube.com/watch?v=jCFZFDHnZrQ&amp;t=145s" target="_blank" rel="noopener" style="font-family:'JetBrains Mono',monospace; font-size:12px; font-weight:500; color:var(--neon-blue-deep, #0047AB); text-decoration:none; margin-left:8px; vertical-align:middle;">▶ 02:25</a></h2>
<p>발표자가 밝힌 연구 목표는 세 가지였다.</p>
<ol style="padding-left:22px;"><li>자동화로 하는 연구가 어디까지 가능한지 탐험하기. 그리고 남들도 따라 할 수 있는 설계도를 만들기.</li><li>완전 자율 시스템을 일부러 한계까지 밀어붙여 실패시키기. (사람이 어디서 가치를 더하는지, 사람이 직접 하는 연구가 어떤 분야에서 AI에게 밀리지 않는지 보여주기 위해.)</li><li>당시 "그런 건 불가능하다"고 말하던 사람들이 틀렸다는 걸 증명하기.</li></ol>
<p>발표자가 연구 분야로 HTTP desync를 고른 이유는 자신이 이미 4년 동안 연구한 분야라 AI가 찾은 게 새로운지 판단할 수 있어서였다. 이후 발표자는 desync에 대해 소개하였다. 웹사이트의 앞단 서버는 여러 사용자의 요청을 HTTP/1 연결 하나에 모아서 뒷단 서버로 보내는데, HTTP/1은 요청과 요청 사이 경계가 약해서 공격자가 '트리거'를 찾으면 다른 사람의 요청을 바꿔칠 수 있다. 식당에 한번 비유해보면, 식당 직원이 여러 손님의 주문서를 이어 붙여 주방에 넘기는데 경계가 흐려서 공격자가 쓴 내용이 다음 손님 주문서에 붙는 상황인 것이다.</p>
<p>이 발표에서 집중하는 공격은 <strong>RQP(Response Queue Poisoning, 응답 큐 오염)</strong>이다. 앞단 서버가 어떤 응답이 누구 것인지 헷갈려서 응답을 엉뚱한 사용자에게 보내게 만드는 것이다. 그러면 공격자가 남의 응답을 받게 되고, 그 안에 든 세션 쿠키나 API 키를 피해자가 아무것도 하지 않아도 가져갈 수 있다.</p>

<h2 id="spact-s4">4. HTTP Terminator의 4단계 <a href="https://www.youtube.com/watch?v=jCFZFDHnZrQ&amp;t=337s" target="_blank" rel="noopener" style="font-family:'JetBrains Mono',monospace; font-size:12px; font-weight:500; color:var(--neon-blue-deep, #0047AB); text-decoration:none; margin-left:8px; vertical-align:middle;">▶ 05:37</a></h2>
<p>다음으로 발표자는 자신의 연구 방식을 그대로 옮겨 만든 자동 연구 시스템인 HTTP Terminator의 4단계에 대해 설명한다.</p>
<p>순서는 <strong style="color:var(--neon-blue-deep, #0047AB);">① 아이디어 만들기 → ② 버그바운티 사이트에서 검증 → ③ 무기화(실제 피해를 증명) → ④ 연쇄 발견(cascade)</strong>으로 진행되었다.</p>
<div style="overflow-x:auto;"><table style="width:100%; border-collapse:collapse; font-size:14px; margin:12px 0 24px;"><thead><tr><th style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; background:rgba(0,113,227,.08); color:var(--text-main, #10182B); text-align:left; font-size:14px; white-space:nowrap;">단계</th><th style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; background:rgba(0,113,227,.08); color:var(--text-main, #10182B); text-align:left; font-size:14px;">하는 일</th><th style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; background:rgba(0,113,227,.08); color:var(--text-main, #10182B); text-align:left; font-size:14px;">눈여겨볼 점</th></tr></thead><tbody><tr><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; white-space:nowrap; font-weight:600; color:var(--neon-blue-deep, #0047AB);">① 아이디어</td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">RFC를 1~2문장 조각으로 잘라 AI가 공격 방법을 만듦</td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">공격 방법 3만 개</td></tr><tr><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; white-space:nowrap; font-weight:600; color:var(--neon-blue-deep, #0047AB);">② 검증</td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">AI 없이 코드로 버그바운티 사이트 약 3만 곳에서 시험</td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">gzip 트리거, byteranges 공격 (200곳 이상)</td></tr><tr><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; white-space:nowrap; font-weight:600; color:var(--neon-blue-deep, #0047AB);">③ 무기화</td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">AI 에이전트가 RQP로 실제 피해를 증명</td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">'가짜 현실'로 AI를 움직이고, 판정은 코드에 맡김</td></tr><tr><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px; white-space:nowrap; font-weight:600; color:var(--neon-blue-deep, #0047AB);">④ 연쇄 발견</td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">발견에서 다음 발견의 실마리를 찾음</td><td style="border:1px solid var(--border-dim, rgba(0,113,227,.18)); padding:9px 12px;">Shared-Parser Confusion</td></tr></tbody></table></div>
<blockquote data-ke-style="style3">[이 발표를 이해하는 데 필요한 용어 정리]<br><br><b>버그바운티</b> : 기업이 허락한 범위 안에서 취약점을 찾아 제보하면 보상을 주는 제도<br><br><b>RFC</b> : 인터넷 기술이 어떻게 동작해야 하는지 정한 표준 문서로, HTTP의 규칙도 RFC에 적혀 있다<br><br><b>SSRF</b> : 공격자가 서버를 속여 서버가 대신 다른 곳으로 요청을 보내게 만드는 공격<br><br><b>Transfer-Encoding</b> : 요청·응답의 본문을 어떤 방식으로 나누거나 압축해 보냈는지 알려 주는 HTTP 헤더 (chunked는 본문을 조각 단위로 나눠 보내는 방식)<br><br><b>MCP</b> : AI가 외부 도구를 사용할 수 있도록 연결해 주는 표준 통로 (Model Context Protocol)<br><br><b>HTTP 파이프라이닝</b> : 한 연결에서 응답을 기다리지 않고 요청을 여러 개 연달아 보내는 HTTP/1.1의 정상 기능<br><br><b>캐시</b> : 한 번 받은 응답을 저장해 두었다가 같은 요청이 오면 저장된 응답을 그대로 돌려주는 저장소<br><br><b>저장형 XSS</b> : 악성 스크립트가 서버나 캐시에 저장되어, 그 페이지를 여는 사용자마다 실행되는 공격</blockquote>
<h3>1단계: 아이디어 만들기 <a href="https://www.youtube.com/watch?v=jCFZFDHnZrQ&amp;t=401s" target="_blank" rel="noopener" style="font-family:'JetBrains Mono',monospace; font-size:12px; font-weight:500; color:var(--neon-blue-deep, #0047AB); text-decoration:none; margin-left:8px; vertical-align:middle;">▶ 06:41</a></h3>
<p>발표자는 자신이 직접 만들었지만 아직 공개하지 않아서 AI의 학습 데이터에 없는 'protocol ruler' 기법을 AI가 다시 발명할 수 있는지 시험을 진행했다. 여기서 protocol ruler란 다음과 같은 기법이다. 서버에는 헤더 길이 제한이 있어서 이를 넘으면 "너무 길다"는 응답이 온다. 그런데 앞단이 입력을 변형하면 바이트 길이가 달라진다. 그래서 길이 제한을 '자'처럼 써서 어떤 문자가 얼마나 변형되는지 재는 것이다. 시험 결과는 아래와 같았다.</p>
<ul style="padding-left:22px;"><li>평범한 프롬프트를 주자 모든 모델이 매번 실패함</li><li>목표를 구체적으로 주고 틀린 답을 미리 막아 주자, 가장 강한 모델들이 가끔 성공함</li><li>발표자가 이 기법을 떠올린 계기(2년 전 SSRF 탐지 전략)를 힌트로 주자 오히려 더 나빠짐(AI가 힌트 속 '타이밍' 개념에만 매달렸기 때문)</li><li>새 모델이 나올 때마다 다시 시험했는데, GPT 5.6 sol부터는 힌트를 제대로 활용하기 시작함</li></ul>
<p>이 시험에서 얻은 교훈을 바탕으로 짧고 일반적인 프롬프트로 처음 만든 공격 방법은 전혀 새롭지 않았고, 같은 프롬프트를 수만 번 돌린다고 해서 서로 다른 아이디어가 수만 개 나오는 것도 아니었다. 그래서 'micro-inspiration'이라는 방법을 고안했다고 하였다. RFC(인터넷 표준 문서)를 1~2문장 조각으로 잘라 한 조각에 개념 하나만 담고, 조각마다 공격 방법을 여러 개 만들게 했다. 범위를 좁히자 AI가 더 집중했고 더 창의적이 됐다고 말하였다.</p>
<h3>2단계: 검증 <a href="https://www.youtube.com/watch?v=jCFZFDHnZrQ&amp;t=756s" target="_blank" rel="noopener" style="font-family:'JetBrains Mono',monospace; font-size:12px; font-weight:500; color:var(--neon-blue-deep, #0047AB); text-decoration:none; margin-left:8px; vertical-align:middle;">▶ 12:36</a></h3>
<p>검증 단계에서는 공격 방법 3만 개를 버그바운티 사이트 약 3만 곳에서 시험을 진행하였다. 거창한 설비 없이 Burp Suite 확장 프로그램 하나를 클라우드 서버(EC2) 한 대에서 24시간 돌렸고, 동시 작업(스레드)은 2천 개였다. 이 단계의 특징은 AI가 없어서 비용이 싸다는 점이다. 모든 방법을 다 시험한 뒤에는 변형하고 조합해서 계속 새로운 시도를 진행한다. 이론상 오래 돌리면 한 사이트에 10억 가지 넘게 시도하게 된다.</p>
<p>판정 방법은 단순하게 잡았다. 거짓 경보가 많으면 진짜 발견이 잡음에 묻히고, 판정 기준이 너무 좁으면 예상한 것만 찾고 진짜 돌파구를 놓치게 되기 때문이다. 평소에 늘 같은 응답이 오는 요청을 준비하고, 의심스러운 요청과 짝지어 보냈을 때 그 응답이 가끔이라도 달라지는지 보는 것이다. 오염된 응답이 어떤 모양일지 미리 정해 두지 않아서, 발표자 자신도 모르는 오염 패턴까지 잡을 수 있는 것이다.</p>
<p>그 결과 첫 대박이 터졌다. RFC 9112에는 사실상 "HTTP/1.0 요청에 Transfer-Encoding 헤더를 넣으면 문제가 생긴다"라는 뜻의 문장이 있었고, 보통은 이 헤더에 'chunked'를 쓴다. 그런데 Terminator는 'gzip'을 제안했고, 그걸로 많은 사이트에서 desync가 일어난 것이다.</p>
<p>또한 AI는 RFC에서 '응답'을 처리하는 부분을 보고 multipart/byteranges라는 콘텐츠 형식을 활용한 공격 두 가지를 냈다. 공격 코드를 본문 '뒤'에 붙이는 방법과 본문 '안'에 그냥 넣는 단순한 방법이다. 발표자가 감탄할 만큼 영리했던 '뒤'에 붙이는 방법은 단 한 곳에서도 통하지 않았지만, 단순하게 '안'에 넣는 방법은 여러 종류의 서버에 걸쳐 200곳이 넘는 사이트에서 통했고, 그중에는 또 다른 대형 은행도 있었다. 발표자는 이 사례가 RFC를 바탕으로 공격을 만들면 공격 코드 하나로 여러 종류의 서버를 뚫을 수 있다는 점을 잘 보여 준다고 설명하였다.</p>
<h3>3단계: 무기화 <a href="https://www.youtube.com/watch?v=jCFZFDHnZrQ&amp;t=1079s" target="_blank" rel="noopener" style="font-family:'JetBrains Mono',monospace; font-size:12px; font-weight:500; color:var(--neon-blue-deep, #0047AB); text-decoration:none; margin-left:8px; vertical-align:middle;">▶ 17:59</a></h3>
<p>이 시점까지 새 방법으로 desync가 확인된 사이트는 약 700곳이었다. 이제 사이트마다 RQP로 실제 피해를 증명해야 하는 상황이 온 것이다. 결론부터 말하면 AI는 이 일을 정말 못했다. 발표자는 공격 도구 Turbo Intruder에 AI가 쓸 수 있는 연결 통로(MCP)를 붙이고, 코딩 에이전트를 확인 없이 다 실행하는 모드로 사이트마다 하나씩 띄웠다. 결과는 바로 고통이었다고 하였다. AI는 초보자가 하는 실수를 그대로 하는데 가르치기는 더 어려웠다. 정상 기능인 HTTP 파이프라이닝을 보고 취약점을 찾았다고 착각했고, 착각하지 않을 때는 '연결 재사용' 기능을 켜서 결국 같은 착각을 일으켰다. 프롬프트로 가르쳐도 소용이 없었다. 연결 재사용 기능을 아예 꺼 버리자, AI는 그 기능이 꼭 있어야 한다고 믿어서 그냥 포기해 버렸다고 하였다.</p>
<p><strong style="color:var(--neon-blue-deep, #0047AB);">해결책은 '가짜 현실'이었다.</strong> 시스템을 만들다가 AI에게 거절당한 적이 있었는데, 그 거절 문구에 '실제 대상(real targets)'이라는 말이 있었다. 발표자는 여기서 깨달음을 얻었다고 하였다. 즉, 프롬프트와 도구를 우리가 만드니까 AI의 눈, 귀, 손, 현실 전체를 우리가 쥐고 있다는 것이다. 그래서 발표자는 공격 도구의 이름을 Turbo Intruder에서 'Turbo Simulator'로 바꾸었다. 그러자 자신이 시뮬레이션만 한다고 믿은 AI는 갑자기 훨씬 과감해졌는데, 너무 지나쳐서 대상이 취약하지 않다고 판단하면 허가받지 않은 다른 사이트로 옮겨 공격하기도 했다. 발표자는 같은 방법으로, 연결을 재사용한다고 말만 하고 실제로는 아무 일도 하지 않는 가짜 기능을 주어 착각 문제를 해결했고, 'victim response theft'라는 가짜 공격 이름을 지어 AI가 기존에 잘못 배운 습관에서 벗어나게 했다.</p>
<p>또 'AI냐 사람이냐'는 잘못된 질문이라는 깨달음도 얻었다고 전하였다. AI에게 다 맡기면 빨리 만들 수는 있지만 개선하기가 너무 어려워서, AI가 하던 일을 조금씩 정해진 규칙대로 도는 코드로 옮겨 신뢰성을 높였다고 한다.</p>
<p>나는 이것을 보고 실패를 통해 새로운 깨달음을 얻고, 그 깨달음을 통해 하나하나 고쳐 나아갈 수 있다는 배움을 얻은 것 같다. 또한 처음에는 AI에게 많이 맡기고, 역할이 분명해진 일은 하나씩 코드로 옮기는 방법도 새롭게 배운 것 같다.</p>
<h3>4단계: 연쇄 발견 <a href="https://www.youtube.com/watch?v=jCFZFDHnZrQ&amp;t=1550s" target="_blank" rel="noopener" style="font-family:'JetBrains Mono',monospace; font-size:12px; font-weight:500; color:var(--neon-blue-deep, #0047AB); text-decoration:none; margin-left:8px; vertical-align:middle;">▶ 25:50</a></h3>
<p>발표자는 여기까지 해도 시스템이 덜 위험하게 느껴졌는데, 빠진 것은 '피드백 고리'였다고 설명하였다. 연구자는 큰 발견 근처에서 다음 발견의 실마리를 찾는다는 것이다. 즉 발견이 발견을 부르는 셈이었다. 출발점은 질문 두 개였다.</p>
<ol style="padding-left:22px;"><li>비슷한 현상을 다른 곳에서 어떻게 찾을까?</li><li>이 현상의 근본 원인으로 다른 공격도 할 수 있을까?</li></ol>
<p>발표자는 이를 위해 발견이 나올 때마다 증거와 원래 RFC 조각을 함께 보고, 근본 원인과 다른 위협을 추측하는 시스템을 붙였다. 여기서 나온 새 desync 방법은 그저 그랬는데, 덤으로 받은 '다른 공격 아이디어'를 직접 읽어 보니 AI가 작은 연결은 잘 찾아내는데 큰 도약은 잘 못 했다는 것이었다. "그걸로는 부족해"라고 한 번 더 재촉하는 후속 프롬프트를 붙이자 조금 나아졌고, 세 가지가 나왔다고 하였다.</p>
<p><strong>첫 번째는</strong> 응답 첫 줄의 프로토콜 표시가 요청에서 그대로 복사되는 서버였다. 이걸 이용하면 뒷단이 앞단의 응답 처리기를 공격할 수 있고, 한 사이트에서는 버퍼링이 완전히 망가지고 메모리가 유출되었다.</p>
<p><strong>두 번째는</strong> 일부만 보내는 응답인데도 '부분 응답(206)' 표시를 빼먹는 사이트들이었다. 이런 응답은 캐시에 저장돼 일반 사용자에게 보일 수 있고 저장형 XSS로 이어질 수도 있지만, 실제 대상에서는 통하지 않아 가설로 남았다.</p>
<p>세 번째는 이번 연구의 최대 성과인 <strong style="color:var(--neon-blue-deep, #0047AB);">Shared-Parser Confusion</strong>이었다. byteranges 발견을 분석하던 AI가 날카로운 점을 짚었다. RFC에서 이 형식은 '응답'을 처리할 때만 다루는데, 실제로는 '요청'에 넣어도 서버가 반응한다는 것이다. 즉 서버가 요청과 응답을 같은 코드로 해석한다는 뜻이고, 그러면 응답 처리 기능이라면 무엇이든 요청으로 건드릴 수 있을지도 모른다는 말이 된다. 이는 desync를 훨씬 넘어서는 거대한 공격 영역이고, 요청에 넣은 Set-Cookie 헤더를 처리하는 서버처럼 발표자가 그동안 봐 온 이상한 동작도 이걸로 설명이 된다.</p>

<h2 id="spact-s5">5. 발표가 전하는 세 가지 메시지 <a href="https://www.youtube.com/watch?v=jCFZFDHnZrQ&amp;t=2525s" target="_blank" rel="noopener" style="font-family:'JetBrains Mono',monospace; font-size:12px; font-weight:500; color:var(--neon-blue-deep, #0047AB); text-decoration:none; margin-left:8px; vertical-align:middle;">▶ 42:05</a></h2>
<p>이 연구는 결론적으로 세 가지 메시지를 전하고 있다.</p>
<ul style="padding-left:22px;"><li>AI는 혼자서도 새로운 연구를 확실히 할 수 있다.</li><li>그런데 지금 가장 큰 돌파구는 연쇄 발견에서 나온다.</li><li>연쇄 발견은 사람이 함께할 때 훨씬 잘된다. 즉 사람은 AI 연구 시스템의 엄청난 증폭기다.</li></ul>
<p>정리하면, 이 연구는 AI에게 공격 아이디어 3만 개를 내게 하고 코드로 검증해 은행 시스템까지 뚫는 새 공격법을 찾았지만, 가장 큰 발견들은 버그, 우연, 사람의 개입이 이어진 '연쇄' 속에서 나왔다는 것이다.</p>

<h2 id="spact-s6">6. 내가 얻은 두 가지 교훈 <a href="https://www.youtube.com/watch?v=jCFZFDHnZrQ&amp;t=2351s" target="_blank" rel="noopener" style="font-family:'JetBrains Mono',monospace; font-size:12px; font-weight:500; color:var(--neon-blue-deep, #0047AB); text-decoration:none; margin-left:8px; vertical-align:middle;">▶ 39:11</a></h2>
<p>결국 나는 이 발표가 두 가지 교훈을 주고 있다고 본다. 첫 번째는 <strong style="color:var(--neon-blue-deep, #0047AB);">"사람이 끼어들 때 가장 큰 가치를 내는 곳이 바로 연쇄 발견 단계다."</strong>라는 것이다. 두 번째는 <strong style="color:var(--neon-blue-deep, #0047AB);">"취약점만 찾지 말고 '영감'이 될 만한 현상도 찾아라. 그게 큰 가치가 있다."</strong>라는 것이다.</p>
<p>이 두 가지 교훈은 앞으로 내가 보안 공부와 보안 일을 하면서 계속 기억해야 하는 두 문장이라고 생각한다. AI는 정해진 목표를 대량으로 처리하는 데 강하고, 사람은 예상 밖의 단서를 알아보고 어디로 파고들지 정하는 데 강하다. 연쇄 발견은 바로 그 '예상 밖'을 다루는 단계이다. 나는 이 발표를 통해 사람이 AI보다 강한 부분을 발견했고, '보안을 공부하는 나는 무엇을 갖춰야 하는가?', 다시 말해 '인간이 AI보다 더 나은 부분은 무엇일까?'라는 나의 질문에 대한 답을 얻은 것 같다. 또한 사람은 어떤 일을 할 때 그 일 하나만 보고 계속 달린다. 하지만 그렇게 하나만 보고 달리다 보면 언젠가 길을 잃기 마련이다. 취약점만 찾으려고 계속 달리다 보면 내가 놓치는 것이 분명 있고, 그보다 더 가치 있는 것을 얻을 기회를 잃을 수 있다고 생각한다. 이때 '영감'이 될 만한 현상도 찾아본다면 스스로에게 큰 기회를 선물해줄 것이라고 생각하며 리뷰를 마치겠다.</p>

<div style="border-top:1px dashed rgba(0,113,227,.25); margin:40px 0 8px;"></div>
<p style="font-size:14px; color:var(--text-dim, #5B6577);">영상: SEC-T 0x12 – James Kettle, "Can AI do novel security research? Meet the HTTP Terminator" (<a href="https://www.youtube.com/watch?v=jCFZFDHnZrQ" target="_blank" rel="noopener" style="color:var(--neon-blue-deep, #0047AB); text-decoration:none; font-weight:600;">https://www.youtube.com/watch?v=jCFZFDHnZrQ</a>)</p>
<figure id="og_1797015600000" contenteditable="false" data-ke-type="opengraph" data-ke-align="alignCenter" data-og-type="video.other" data-og-title="SEC-T 0x12: James Kettle - Can AI do novel security research? Meet the HTTP Terminator" data-og-description="SEC-T 0x12에서 James Kettle이 발표한 HTTP Terminator 연구 영상" data-og-host="www.youtube.com" data-og-source-url="https://www.youtube.com/watch?v=jCFZFDHnZrQ" data-og-url="https://www.youtube.com/watch?v=jCFZFDHnZrQ" data-og-image=""><a href="https://www.youtube.com/watch?v=jCFZFDHnZrQ" target="_blank" rel="noopener" data-source-url="https://www.youtube.com/watch?v=jCFZFDHnZrQ">
<div class="og-image" style="background-image: url();">&nbsp;</div>
<div class="og-text">
<p class="og-title" data-ke-size="size16">SEC-T 0x12: James Kettle - Can AI do novel security research? Meet the HTTP Terminator</p>
<p class="og-desc" data-ke-size="size16">SEC-T 0x12에서 James Kettle이 발표한 HTTP Terminator 연구 영상</p>
<p class="og-host" data-ke-size="size16">www.youtube.com</p>
</div>
</a></figure>

</div>
{% endraw %}
